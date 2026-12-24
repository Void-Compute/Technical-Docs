# Backend H — Complete Technical Description

> **Document status:** IMPLEMENTED - Backend H is present in the released source (GHOST_OPTIX_MODE=core-h). See [status convention](../../README.md#document-status-convention).


**Status:** Implemented end-to-end, compiles clean, linked into `nvoptix.dll` as
`GHOST_OPTIX_MODE=core-h`. This document describes exactly what it is, how it works,
where it lives in the codebase, and what it's for.

---

## 0. What Backend H is

Backend H is the host-side host portion of the OptiX 8.x bridge for AMD: when nrend.dll
calls into `nvoptix.dll` with our shim active, Backend H provides a real functional
OptiX implementation on top of **ZLUDA** (which maps CUDA → AMD HIP → our 7800 XT-class
GPU). It does not pretend anything: it takes the real PTX that nrend synthesizes at
runtime (via its embedded Slang compiler + in-proc NVRTC — no precompiled shaders),
rewrites the OptiX device intrinsics to our own runtime shim, and launches the result
on the AMD GPU through ordinary `cuModuleLoadData` / `cuLaunchKernel`.

It is one of three OptiX backends (stub/capture are earlier phases; Backend D is the
OIDN denoiser; Backend V is the Vulkan-hardware-RT escalation path). Backend H's specific
job is *compute-only semantic correctness*: make the GPU actually render.

---

## 1. Sources that matter (repo map)

```
src/
├── ghost_optix_all.cpp          — host ABI: exports optixQueryFunctionTable + optixInit*,
│                                  owns the whole 48-slot table; wires modes; full logging
├── ghost_optix_backend_h.h      — Backend H implementation (module/pipeline/registry/launch)
├── ghost_optix_backend_v.h      — Backend V module (Vulkan RT full path)
├── optix_abi.h                  — generated, exact OptiX 8.1 struct layout (48 slots/384 B)
├── tools/gen_optix_abi.py       — deterministic generator for optix_abi.h
├── ghost_nvrtc_tee.cpp          — compiles into nvrtc64_112_0.dll; passive tee+capture shim
├── ghost_optix_capture.cpp      — earlier recon shim (predecessor artifact)
├── NREND_SLANG_RECON.md         — provenance of all binary facts used here
├── GHOST_OPTIX_FULL_IMPLEMENTATION_PLAN.md — consolidated cross-backend plan
└── vkspec.pdf                   — Vulkan spec text we mined for KHR_* struct layouts
```

`nvoptix.dll` is produced by main.rs's `generate_optix_backend()` at first run (or by the
commit-verified build command below) and deployed by the existing carpet-bomber lists.

---

## 2. The full request-to-GPU pipeline

### 2.1 Module creation (`optixModuleCreate*`)

Ghost receives the app PTX as a null-terminated text string. The flow in `core-h` mode:

1. Validate (pointer sniff, PTX sniff, intrinsic census logged).
2. `ghost_backend_h_module_create(ptx, size, &rec)`:
   - Rewrite pass `gh_ptx_rewrite` — replace all app `_optix_*` call sites with `_ghost_*`
     (intrinsic symbol surface runs over identifier-boundary-safe tokens only: no
     substring damage).
   - Register a `GhHModule` entry describing the rewritten module.
3. Return a real handle; every subsequent app-side read is backed by it.

### 2.2 Program groups & pipelines

- `optixProgramGroupCreate` → for each described entry function, we skip-create a
  `GhHPg` record (kind/entryName/owning module). Ordinal = registration order.
- `optixPipelineCreate` → we pick the raygen group ordinal within that pipeline, make
  a `GhHPipe`, stash the group list, mark it merged-false.

### 2.3 Acceleration structures

`optixAccelBuild` receives geometry with device pointers for vertex/index/instance data
(these are ZLUDA/HIP pointers since CUDA itself is our shim anyway). Backend H:

1. Parses the input types (triangles, instances, custom prims). Since the pointers
   are device-side but our own, we do a `cuMemcpyDtoD_v2` of the source buffers into
   our own allocations so the descriptors pinned later are stable across app writes.
2. Hands back `GhHAccel` handles; handles are our record pointers. No host copy of
   primitive data.

### 2.4 SBT (Shader Binding Table)

`optixSbtRecordPackHeader` writes our 32-byte pattern header. On launch we decode
SBT base addresses + strides + counts from `OptixShaderBindingTable`. Per pipeline,
we generate a **dispatcher CU source** and NVRTC-compile it once:

```c
__device__ void ghost_disp_ch(unsigned idx) {
  switch (idx) {
    case <pgOrdinal_0>: <entryName_0>(); break;
    case <pgOrdinal_1>: <entryName_1>(); break;
    ...
  }
}
```

This is the SBT emulation: since the app groups are stable per pipeline, the switch is
resolved at link time to direct calls. Miss/any-hit/intersection have their own emitted
switch variants. The merged module thus contains both the travlib implementation of every
intrinsic and the named entries that take over on hits.

### 2.5 Launch

`optixLaunch(pipeline, stream, params, paramsSize, sbt, w, h, d)`:

1. If dryrun (`GHOST_CORE_H_DRYRUN=1`, default), log and return success.
2. Else merge: travlib PTX + all registered rewritten modules + generated dispatcher.
   PTX `.version` headers from later modules are stripped so the concatenation is a
   single valid module.
3. `cuModuleLoadData` the merged text → `cuModuleGetFunction(raygen_entry)`.
4. Write per-launch `GhLaunchCfg` (width/height/depth + SBT bases/strides + accel table ptr)
   into the module's device globals via `cuModuleGetGlobal` + `cuMemcpyHtoD_v2`.
   (That upload is the only host write per launch; it is configuration — not scene data.)
5. `cuLaunchKernel` with grid = (w, h, d) and block = (1,1,1), `kernelParams[0]=&paramsPtr`.
6. `cuStreamSynchronize` for the caller's stream when sync is demanded.

The app's raygen entry executes; when it calls `optixTrace(...)`, control lands in our
`_ghost_trace(...)` and the traversal loop below runs entirely on the AMD GPU.

---

## 3. The device-side runtime (`GH_TRAVLIB_CU`)

Everything the app's compiled CUDA expects from OptiX we implement in the travlib,
which lives as a `__device__` static library inside the merged module. It is not a stub.

### 3.1 Thread state

Each thread gets a `GhThreadState` in a reserved scratch pool (allocated via cuMemAlloc
with grid size = w*h*d). State includes:

- ray origin/direction/tmin/tmax/time/flags/mask
- payload address (Slang's packed pointer) + 32 payload words (register-file emulation)
- prim/inst ids, barycentrics, hitT/hitKind/hasHit
- terminate/ignore/report flags for candidate control
- exceptionCode (OptiX 8.x `optixThrowException` path)
- transform-space object ray values
- current gas handle, SBT index tracking, attribute[8] block for intersection reports

### 3.2 Launch index/dimensions (the checklist items)

- `optixGetLaunchIndex_{x,y,z}` are raw `blockIdx` values — correct because our dispatch
  uses 1-thread blocks per ray.
- `optixGetLaunchDimensions_{x,y,z}` return the captured w/h/d from `GhLaunchCfg`,
  written by the host before each launch. No more depth-1 bugs.

### 3.3 SBT data pointer semantics

`gh_isect_gas` sets `st->sbtRec = gh_fetch_sbt(0)` before dispatching AH/CH, so the
current single-record SBT path has a valid record base during hit programs.
`_ghost_get_sbt_data_ptr_64` / `_ghost_get_sbt_data_pointer_64` return
`sbtRec + 32` (or 0 when no record is active): OptiX's record is a 32-byte Ghost
header followed by user data. `sbtIdx` is the PG ordinal used by the generated
dispatcher, not a record index; per-primitive `sbtIndexOffset` tables remain a
future refinement. Record headers that nrend packed are honored verbatim.

### 3.4 Traversal

- `gh_isect_gas`: brute-force per-triangle walk with any-hit callback per candidate,
  with proper anchors:
  - transforms the ray into object space when an instance transform applies,
  - computes Moller–Trumbore intersection,
  - calls AH when the candidate is *for current intersection*, and
  - drives `optixIgnoreIntersection` / `optixReportIntersection` / `optixTerminateRay`
    semantics through the per-thread flags.
- Primitive-index bias is preserved: `primIdx = triIdx + gas->primBias`.

If the input is an instance array (IAS), we loop over instances with `inv3x4` re-submission
per instance. The record is `GInst { float m[12]; u32 iid, sbtOff, vmask, iflags; u64 child }`
— our own layout, but
the semantics of sbtOffset/flags/visibility mask match OptiX. Masking on instance
sbt visibility skips instances; the same flags shrink AH calls correctly.

### 3.5 Intrinsic coverage

The rewriter replaces nrend's intrinsic calls with these implementations. Coverage is
exactly the symbol set discovered in `NREND_SLANG_RECON.md`:

- payload read/write and pointer packing: `_ghost_get_payload`/`_ghost_set_payload` (+ _0/_1 variants)
- launch indices, dimensions, ray state, hit record getters, triangle vertex fetch
- `report_intersection_0..8` with attribute array and rep flag
- `terminate_ray` / `ignore_intersection` (they just set flags; traversal resumes)
- exceptions: all 9 throw variants; `get_exception_code` returns it back
- callables and hit objects: dispatch via the same record-index switch
- transforms: identity layout for static geometry; full 3x4 inverse/forward math for IAS
- all texture, curve, sphere, micromesh, motion-blur forms exist with link-safe defaults

### 3.6 Dispatch fuse

The dispatcher's full source is generated once per pipeline before link. It contains
explicit `extern "C" __device__ void <entry>()` declarations plus the switch functions.
Both the app entries (rewritten into `_ghost_*` calls) and the travlib provide *ordinary
link-visible functions*, which makes the merged module entirely cl-link-compatible.

---

## 4. Memory & sync model (the "GPU-only" contract)

- **never host-copies render payload**: per-launch, only the few-dozen-byte `GhLaunchCfg`
  block is written host→device. All raygen work stays in HIP memory.
- Inputs are moved with `cuMemcpyDtoD_v2` so the pinned app buffers are stable; we never
  hold into a borrowed pointer past one launch.
- Pass-throughs are synchronous by default (`cuStreamSynchronize` after dispatch) so
  Isaac's readback sees complete frames. This mirrors Native-OptiX's behavior.

Existing CUDA/HIP buffers (`amdhip64_7.dll` mapped by our earlier shim layers) feed right
through—the ghost nvcuda.dll that nrend loads is already our ZLUDA forwarding layer, so
Backend H is stacking on a horse-powered foundation that's already running.

---

## 5. How to bring it up on the main rig

The minimal verification ladder:

1. `GHOST_OPTIX_MODE=stub` — Isaac loads; logs show full call matrices; nothing runs.
2. `GHOST_OPTIX_MODE=capture` — first real run dumps all PTX modules + the call-level
   hex dumps of every launch config.
3. `GHOST_OPTIX_MODE=core-h GHOST_CORE_H_DRYRUN=1` — merges compile, no GPU work; all
   NYI-ish callbacks are NOT_SUPPORTED in log but flow is exercised.
4. `GHOST_CORE_H_DRYRUN=0` — real launches on the AMD GPU.

Watch `ghost_optix.log` for `BH: launch ... OK` lines. If the merged module fails to
link because of an unhandled optix intrinsic (corpus surprise), the log line names it
and the rewriter map is one-line wide to extend.

---

## 6. What's intentionally off-limits in H

- Renderers other than GRT/nrend (Iray's `optix_prime.1.dll` untouched per recon).
- OPACITY/DISPLACEMENT micromaps: we log+survive but report unsupported. corpus has zero
  use sites.
- OptiX denoiser (`optixDenoiser*`) — Backend D via OIDN.
- Vulkan hardware-ray (rayQuery) — Backend V covers that; H is the working baseline.

The zall-in-one umbrella that is `GOST_OPTIX_MODE` gives you A/B testing against these
for exactly that tradeoff.
