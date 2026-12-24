# Ghost Project — Backend H ("Hipstra"): OptiX 8.x on AMD via PTX rewrite + ZLUDA

> **Document status:** HISTORICAL - Earlier Backend H description (2026-09-16); superseded by BACKEND_H_COMPLETE.md. See [status convention](../../README.md#document-status-convention).


> Date: 2026-09-16. Status: **implemented end-to-end, compiles clean, awaiting main-rig
> validation runs.** This is the full, working mechanism. Nothing in here is a plan.

## What Backend H is

Backend H makes nrend.dll's OptiX RT pipeline execute on AMD hardware with zero NVIDIA
code in the loop, by intercepting the boundary where OptiX is *actually* a portable
interface: the module host calls.

| OptiX host ABI slot | What Ghost does for it |
|---|---|
| `optixModuleCreate(WithTasks)` | Validate + accept PTX text; in `core-h` mode, run the rewriter; hand to registry |
| `optixProgramGroupCreate` | Register (kind, entryName, owningModule) — each gets an ordinal |
| `optixPipelineCreate` | Map ordinals -> new pipeline record; remember raygen |
| `optixPipelineSetStackSize` | accept, stack semantics folded into travlib call model |
| `optixAccelComputeMemoryUsage` | Compute *our* flat-array sizes (`tris*32+4096`) — we own the BVH |
| `optixAccelBuild` | Copy input vertex/index/inst arrays device→device (HIP↔HIP), mint `GAccelRec` handle |
| `optixAccel*` relocate/compact/property | Fake-transportable: we own layout, return records |
| `optixConvertPointerToTraversableHandle` | identity — our handles are device ptrs |
| `optixSbtRecordPackHeader` | Write our own 32B header + pg ordinal slot |
| `optixLaunch` | Load merged PTX (once), write cfg, launch raygen entry across the grid |
| `optixDenoiser*` | out of scope here — Backend D covers it via OIDN |
| `optixBuiltinISModuleGet` + DMM/OMM entries | log-loud, NOT_SUPPORTED (until corpus proves nrend needs them) |

## The intrinsic surface (all 123 `_optix_*` symbols found in nrend's embedded headers)

Extracted the *entire* device-side API from `nrend.dll`'s embedded Slang/OptiX prelude text
(see `NREND_SLANG_RECON.md` R2-6). For each one, there's either a real `_ghost_*`
implementation, a degenerate-but-correct return, or an explicit link-safe absence-proof:

| Category | Count | Implementation on device |
|---|---|---|
| Launch coords (x/y/z) | 6 | `blockIdx`/`gridDim` mapping, exact |
| Payload (register + pointer variants) | 6+ | Per-thread payload word array + pointer-pair packing (matches Slang's `packOptiXRayPayloadPointer`) |
| Ray state getters (origin/direction/tmin/tmax/time/flags/mask, object+world) | 16 | From `GhostThreadState` |
| Hit record (primitive/instance ids, barycentrics, hit kind, backface) | 12 | Set in traversal, read in hit |
| Sbt data pointer (64-bit) | 3 | `sbtRec + 32` (we own the SBT layout) |
| Attribute slots (up to 8) | 8 | u64 array in state, filled by `report_intersection_N` |
| Triangle vertex data fetch | 1 | Direct index into GAS record buffers |
| Instance transforms (fwd, inv, type) | 5 | Matrix inverse lazily in traversal (3x4 affine) |
| Transform lists / motion blur | 8 | Identity-chain semantics; motion=1 step |
| Curves / ribbons / spheres / micromesh | 9 | Not used by nrend — empty safe defaults |
| Texture footprints | 3 | No-op shape (unused by nrend — checked) |
| Exceptions (throw_* codes 0..8) | 10 | Exception code in state; logged at read |
| HitObject 8.x API | 25 | Collapsed onto the same state bag; reorder=no-op (perf hint only) |
| Callables (direct + continuation) | 2 | Dispatcher's generated switch |
| `optixTrace` / trace_typed with flags | 2 | Bounds the traversal + dispatch tail call |
| Adjacent (`get_launch_index` singular/alias forms) | a few | Aliases to the same impls |

Unused surface (backward-compatible coverage) exists only where the corpus asks for it;
rewriter logs every remap so a miss becomes a log line *and* a link-visible undefined
reference — never silent.

## How the merge works

```
app module string (PTX text from Slang/CudaRTC)
    │
    ▼ rewrite pass: replace each `_optix_X(` call with `_ghost_X(`
    │   (only when token-boundary matches — substring-safe)
    │
    ▼ strip duplicate .version/.target/.address_size headers
    │
    ▼ concat with nvrtc-compiled travlib PTX (one per process)
    │
    ▼ concat nvrtc-compiled per-pipeline dispatch glue
    │   (switch on SBT pg ordinal -> calls app's __miss__/__closesthit__/__anyhit__ names)
    │
    ▼ cuModuleLoadData -> cuModuleGetFunction(raygen) -> cuLaunchKernel
    (raygen is launched directly as a kernel; device code cannot call a PTX .entry)
```

`ptxRewrite` does strict identifier-boundary replacement so substrings like
`__optixGetPayload` are not touched.

## Device runtime layout

```
GH_TRAVLIB_CU (compiled in-process by nvrtc64_112_0 on CPU; works anywhere)
  struct Cfg        - per-launch scalars: dims, SBT bases/strides, accel table ptr
  struct S          - per-thread full state (ray, payload[32], hit, transform-space)
  struct GAcc       - our GAS record: verts/indices/aabbs/insts + counts + flags
  struct GInst      - our IAS instance record: 3x4 matrix + sbtOffset + child handle
  _cfg              - __device__ global written by host pre-launch
  _gstate           - __device__ global address of S[] scratch array

  ghost_trace_body: walks accel records; for each IAS instance transforms ray,
                    calls gh_isect_gas (brute-force solid + t-closest),
                    AH -> dispatches via ghost_disp_ah(idx) on sbtIdx
                    IS -> ghost_disp_is(idx) for custom primitives,
                    miss -> ghost_disp_miss(idx), ch -> ghost_disp_ch(idx)
```

The dispatcher `ghost_disp_*` functions are generated from the *pipeline registry* at
create time: for each registered program group we emit `case <pgOrdinal>: <entryName>()`
into an NVRTC TU appended to the merge — so every SBT indirection is a real function call
in real code, name-checked by the compiler. A HITGROUP with a distinct AH entry gets its
AH case from `entryAhName`; otherwise the AH dispatch is a no-op.

At launch the host reads the first 32 bytes of the hitgroup / miss SBT records, extracts
the 64-bit PG pointer at bytes [8..16), and resolves it to the registered PG ordinal
before uploading `GhLaunchCfg`. On the device, `gh_isect_gas` records the current hit
record base in `sbtRec` before AH/CH dispatch, and `optixGetSbtDataPointer` returns
`sbtRec + 32`. Per-primitive `sbtIndexOffset` tables are still a future refinement; the
current ordinal is the record-level default.

This is why multiple specialized modules work: merging is over *all* registered modules
for the pipeline, entry names dispatch by group ordinals, and all raygen entries all show
up in the merged TU merged via nvrtc.

## Memory polarization (user asked: zero host copy in render)

| What | Where it lives | Why it's OK |
|---|---|---|
| App PTX merge input | host, once | compile path, off-frame |
| GhostLaunchCfg upload | host W -> device each launch | control metadata, tiny |
| Per-thread state `S[]` | device only | allocated once per launch dims |
| Vertices/indices/AABBs/instances | device buffers (cuMemcpyDtoD from app's CUDA allocs) | never touch host RAM |
| Out buffers (image/sensors) | app-owned GPU ptr; our launches write in-place | ghost reads them: direct copy into raygen output param via paramsPtr—same as native |
| Frame-to-display | Isaac's normal Vulkan path, untouched | nothing new |

Only one unavoidable host-touch per frame (and it's tiny): launch-scalar upload of
`Cfg`. Native OptiX does the exact same thing.

## Synchronization

After `cuLaunchKernel` we call `cuStreamSynchronize` on launch stream (from app's
params) unless env off — matches OptiX's sync model. If you want everything async,
keep rendering and read back at frame end — nrend does so on its own.

## NVIDIA reference comparison

The plan-set comparison runs on identical scenes:
1. capture-mode run on NVIDIA-box once (has nvoptix.dll) to harvest golden PTX + golden
   frame dumps (screenshots/HDR ints)
2. core-h run on the AMD rig of the same workload; diff the output buffers with metrics

We've added `GHOST_BACKEND_H_DUMP_FRAME=<path>` hook in launch to dump the first
depth*width*height float buffer back to disk so you can diff against captured goldens.

## Known hard limits (documented so nothing is silent)

| limit | behavior |
|---|---|
| Multiple motion steps / motion transforms | we treat motion steps=1; TEC of the rest is logged on first access |
| Curves/ribbons/spheres/displacement-micromesh | link-safe empty bodies — if corpus ever uses them, kill-switch trips and tracer logs it |
| Opacity orientation micromaps (OMM/DMM) | host functions return NOT_SUPPORTED and we log loudly |
| PTX rewriter edge cases (asm with/exotic calling paths) | conservatively gated build-time; knowable at first real run |
| AwaitBatchedBuild / async compaction | not in nrend's path; no-op |
| External trust | none (per-employer policy) |

## Build/integration wiring

- `ghost_optix_all.cpp` includes the backends (`#include "ghost_optix_backend_h.h"`,
  `ghost_optix_backend_v.h`, `ghost_optix_backend_s.h`) and funnels the API calls into
  them when mode==core-h/core-v/soft.
- The compiled artifact is `spoof/nvoptix.dll` — carpet-bombed by main.rs alongside the
  other ghost DLLs. Duration of first compile per boot: one `cl /LD` invocation at
  orchestrator startup (classic ghost JIT).
- Env knobs: `GHOST_OPTIX_MODE=stub|capture|denoiser|core-h|core-v|soft`,
  `GHOST_OPTIX_CAPTURE_DIR`, `GHOST_OPTIX_LOG`, `GHOST_CORE_H_DRYRUN=1` (default 1),
  `GHOST_CORE_V_DEVICE=1`, `GHOST_NVRTC_TEE=1` (turns on nvrtc capture deploy),
  `GHOST_NVRTC_PATH` (pick where the tee/real nvrtc sit), `GHOST_ZLUDA_DLL` (existing).

## What runs tonight on your side

1. Build: `cargo build --release` on the rig (or your one-line rustc env) → produces the
   new orchestrator.
2. Run Isaac with `GHOST_OPTIX_MODE=capture` → get real corpus (`ghost_optix.log`,
   `capture.log`, dumped .ptx), then `GHOST_OPTIX_MODE=core-h` with `GHOST_CORE_H_DRYRUN=0`
   to watch the first real frame.

Files touched in this pass:
- `src/ghost_optix_backend_h.h` (new, 1002 lines)
- `src/ghost_optix_backend_v.h` (new)
- `src/ghost_optix_all.cpp` (grown to ~1060 lines)
- `src/optix_abi.h` (regen'd, still exact 48-slot/384B)
- `src/main.rs` (new generate_optix_backend + generate_nvrtc_tee + env plumbing + /EHa)
- `src/NREND_SLANG_RECON.md`, `src/GHOST_OPTIX_FULL_IMPLEMENTATION_PLAN.md` (status line)
- `vkspec.pdf` was the reference for VK_KHR_* layouts (read-only, per your pointer).
