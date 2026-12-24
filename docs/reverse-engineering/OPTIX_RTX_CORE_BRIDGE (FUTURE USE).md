# Ghost Project — OptiX RTX Core Bridge (Future-Use Plan)

> **Document status:** HISTORICAL - Archived future-use design (2026-08/09); superseded by the implemented OptiX backends and OPTIX_STATUS. See [status convention](../../README.md#document-status-convention).


> **2026-09-16 super-session:** full nrend compiler-stack recon → `NREND_SLANG_RECON.md`;
> consolidated all-backend implementation plan → `GHOST_OPTIX_FULL_IMPLEMENTATION_PLAN.md`.
> ABI-87 48-slot map recovered offline from headers embedded in nrend.dll itself.

> **Status: ARCHIVED FOR FUTURE USE — 2026-09-03. The contingency trigger never fired:
> Isaac Sim's viewport was achieved WITHOUT this plan** (pxr compatibility path, see
> `GHOST_HYDRA_RENDERER_PLAN.md` 🏆). **This plan is retained as the future research
> direction for full RTX-class rendering fidelity (ray-traced GI/reflections, RTX
> sensors, Iray-class output) on non-NVIDIA hardware.** 
> Date: 2026-08-31; reclassified 2026-09-03.
> Prerequisite: `OPTIX_OIDN_BRIDGE_PLAN.md` (function-table infrastructure is shared).

## V0 RECON ADDENDUM — 2026-09-16 (capture-shim strategy)

Manual Binja recon + `src/tools/ptx_dump.py` on nrend.dll (~283 MB instance):

- **No embedded PTX exists.** Carve found 0 blobs. nrend synthesizes PTX at runtime:
  embedded **Slang** compiler (`-DSLANG_CUDA_ENABLE_OPTIX` strings) → CUDA-C source →
  **NVRTC** (dynamically loaded `nvrtc`, resolver + `nvrtcVersion` call at ~0x1808ADxxx;
  full fn table incl. `nvrtcGetPTXSize`/`nvrtcGetPTX`) → `optixModuleCreate*`.
  Clang/NVPTX diagnostic strings inside nrend suggest part of the compiler is statically linked too.
- **ABI pinned empirically:** `optixQueryFunctionTable(0x57, 0, 0, 0, &data_1861c2d00, 0x180)`
  → ABI **87**, table 384 B = **48 slots**. Matches OptiX 8.x / the "OptiX 8.1" string.
  Table global: `data_1861c2d00`, ~27 xrefs = executable call census.
- **Consequence:** corpus capture is runtime-only. Approach: `src/ghost_optix_capture.cpp`
  (nvoptix.dll replacement, 96 index-logging table stubs, auto-dumps any pointer arg whose
  contents look like PTX, sentinel-scribbles out-params to reveal handle flow slot→slot).
  After one captured run, `capture.log` + dumped `.ptx` files give the real corpus incl.
  specialization, and the slot↔API map.

> **2026-09-16 follow-up — nrend compiler-stack recon complete; see `NREND_SLANG_RECON.md`.**
> Headline: nrend statically embeds the **full Slang 2025.4 compiler**, the entire kernel
> source tree as a text VFS (incl. OptiX SDK headers + Slang stdlib), template-driven
> specialization, and dynamically loads NVRTC (CPU-only) to make PTX at runtime. New top
> interception point: **NVRTC shim** (source+PTX capture). Bonus: `slang.dll` 2024.14.2
> ships in `omni.gpu_foundation` deps — a working Slang→SPIR-V compiler already on-disk.

## RECON RESULTS — 2026-08-31 (Phase 0 complete, gate PASSED)

Full-tree string scan (`exts/ extscache/ kit/ extsInternal/`, ASCII + UTF-16)
for `nvoptix` — the **complete** consumer universe is 9 binaries:

| Consumer | Role | API surface | Verdict |
|---|---|---|---|
| `omni.hydra.rtx/bin/deps/nrend.dll` (345 MB) | NV RTX renderer **core** | **FULL OptiX RT** + denoiser | **This plan is required for RTX rendering** |
| `rtx.optixdenoising.plugin.dll` | Denoiser plugin | Denoiser only | OIDN plan covers |
| `rtx.optixdenoising73.plugin.dll` | Denoiser plugin (7.3 ABI) | Denoiser only | OIDN plan covers |
| `iray/libneuray.dll`, `libiray.dll` | iray offline renderer | loads nvoptix | Dead on this stack, ignore |
| `omni.iray.libs` + `omni.index.libs` `libnvindex.dll` | nvindex | loads nvoptix | Same |
| `iray/optix_prime.1.dll` | Legacy Prime runtime | **0 direct nvoptix refs** (self-contained) | Ignore |
| `gpu_foundation/deps/cupti64_2025.1.0.dll` | Profiler | refs nvoptix | Moot — we ship a no-op CUPTI stub |
| `gpu_foundation/deps/nvperf_grfx_host.dll` | Perf tooling | refs nvoptix | Moot |

**Pinned facts from nrend.dll:**
- Target ABI: **OptiX 8.1** (string `"OptiX 8.1 version"`, plus `optixReorder` = shader
  execution reordering, opacity micromaps, `optixModuleCreateWithTasks`/`optixTaskExecute`,
  `optixMakeHitObject`/`optixTraverse` = OptiX 8 hit-object execution model,
  `OptiX Cooperative Vector Wrapper`).
- **No Vulkan ray-tracing fallback exists in nrend** (0 hits for `vkCmdTraceRays`,
  `VK_KHR_acceleration_structure`, `VK_KHR_ray_tracing_pipeline`). Ray tracing is
  100% OptiX. The escape hatch "switch renderer to Vulkan RT" is dead.
- nrend **statically links the OptiX host API wrapper** (namespace strings
  `optix_host_api`, `optix_impl`, `optix_internal`) — it does GetProcAddress on
  `nvoptix.dll` and fills an `OptixFunctionTable` global.
- nvoptix.dll discovery: display-class registry walk
  (`CM_Get_Device_ID_List`, class GUID `{4d36e968-e325-11ce-bfc1-08002be10318}`),
  loads nvoptix.dll **from the directory next to the OpenGL driver** (nvoglv64).
  Our stubs already co-deploy nvoptix + nvldumd → deployment is correct.
- Device intrinsics (`optixTrace`, `optixReportIntersection`, `optix_set_payload`,
  `optix_get_payload`, `optixMakeHitObject`, `optixTraverse`, …) present as
  embedded device-program strings → the PTX rewrite approach at
  `optixModuleCreate` is applicable exactly as designed.

**Conclusion:** the denoiser-only OIDN plan is Phase 1 of a longer road; full
RTX rendering requires this plan with **ABI pinned to OptiX 8.1**.

---

## ALTERNATIVE ROUTES EVALUATED — 2026-08-31 (**SUPERSEDED 2026-09-02/03**)

> **Outcome note:** the viewport problem was subsequently solved via a route none of
> these rows predicted — the registry-provisioned **pxr compatibility engine**
> (`omni.hydra.pxr`, discovered via `omni.app.hydra.bat` + `--/app/vulkan=true`).
> See `GHOST_HYDRA_RENDERER_PLAN.md` 🟢/🏆. This table is retained as the record of
> what was considered and why.

| Route | Status | Verdict |
|---|---|---|
| Storm renderer (`omni.hydra.storm`) | Delegate shim `hdStorm.dll` (80 KB) still ships in `omni.usd.libs`, but the Storm *extension* is absent from Kit 106, `omni.kit.renderer.core` has no Storm strings, and Isaac docs (6.0) list only RTX Real-Time / RTX-RT2 / PathTracing / Minimal. Non-RTX Hydra renderers unsupported (IsaacSim GH #548). **Superseded: the registry-provisioned `omni.hydra.pxr` engine (Kit 104/107 builds) resolved the viewport via compatibility mode — the shipped solution.** | Dead as extension route — but its *goal* was achieved by the pxr engine (see GHOST_HYDRA_RENDERER_PLAN) |
| nrend raster / "compatibility mode" fallback | The only "compatibility mode" string in nrend is Slang compiler error text. No raster path exists. | Dead |
| Forcing non-RT via Vulkan spoof (hide VK_KHR_ray_tracing) | Changes device *creation*, not the renderer — Isaac has no non-RTX renderer to switch to. | Dead |
| Porting an open Hydra delegate (Storm/Embree) into Kit 106 | Kit 106 windowing provides no GL context for hdStorm; viewport framework officially single-renderer. Research-grade effort for an unofficial hack. | Impractical |
| Headless local + external viz | Used during development where needed; not a viewport substitute long-term. | Available |
| Partial OptiX shim (fake context, success-stubs) | May initialize the viewport shell/UI with a black scene. Cheap (≈1 day) to test once the OIDN bridge infra exists. Only worth it as a byproduct. | Optional byproduct |
| **Full OptiX 8.1 RT bridge (this plan)** | The only path to local full-fidelity RTX-class rendering. **Future-use, activates with institutional resources.** | Endgame |

Recommended sequence: headless + external viz immediately; free-cloud viewport in
parallel; OIDN denoiser bridge (phase 1 of denoiser plan) next; then this plan.

---

## Reality check: what OptiX RTX actually is

OptiX = closed-source **compiler + runtime + traversal core**:

1. App compiles ray programs (raygen/miss/closest-hit/any-hit/callables) to **PTX**.
2. `optixModuleCreate` hands the PTX to NVIDIA's runtime, which:
   links it against internal traversal kernels, expands device intrinsics
   (`optixTrace`, `optixReportIntersection`, `optixGetSbtGASIndex`, …), and
   produces a GPU pipeline targeting RT cores.
3. `optixAccelBuild` builds GPU BVHs via the driver.
4. `optixLaunch` dispatches raygen over a grid with an SBT (shader binding table).

No open implementation of that stack exists for AMD. **However** — the single
most important architectural fact for this project:

> **Our nvoptix proxy receives the app's PTX at `optixModuleCreate` — before
> anything reaches ZLUDA. We control compilation end-to-end.**

We can rewrite OptiX intrinsics into our own device-side traversal library and
hand the modified PTX to ZLUDA's `cuModuleLoadData`. That avoids writing a CUDA
compiler — ZLUDA already lowers PTX → AMDGCN.

---

## Architecture decision tree (three backends)

| | **Backend S** — Shape shim | **Backend H** — HIP RT via PTX rewrite (**recommended**) | **Backend V** — Vulkan RT ray queries (maximal) |
|---|---|---|---|
| What | API-shape stubs so apps *load* without crashing; RT launches return `OPTIX_ERROR_UNSUPPORTED` | Rewrite OptiX intrinsics in PTX → ZLUDA kernels calling a HIP RT traversal library | PTX→SPIR-V compiler stage; programs become Vulkan compute shaders using `rayQueryEXT` on a Vulkan-built AS |
| RT cores | no | software traversal (compute kernels walking BVH) | **yes** |
| Effort | days | 2–4 months | 6–12+ months (compiler project) |
| Perf | n/a | ~5–20% of native OptiX for primary rays (precedent: Blender Cycles HIP renders production-quality via compute BVH on the same hardware class) | closest to native |
| When | always build first (S1) | the real fallback | only if H is proven insufficient for the specific workload |

**Recommendation: Backend H.** Everything stays in CUDA/PTX/AMDGCN land where
ZLUDA already works and `amdhip64_7.dll` is already in-proc. Backend V's
PTX→SPIR-V stage is a research-grade compiler; keep it documented as the
escalation path, not the default.

---

## Staged roadmap

### S0 — Recon & proof of need (days)
- Tracer on current stub: log every resolved `optix*` call for a full session.
- Batch import scan of `exts/`, `extscache/`, `kit/` for `nvoptix.dll` importers.
- Identify *which extension/workload* drives the calls (dumpbin + kit ext load order).
- **Go/no-go gate:** no non-denoiser OptiX RT callers → stop here forever.

### S1 — Shape shim (Backend S, days) — build regardless
- Full OptiX 7.3 function table filled with tracing stubs.
- Context/module/pipeline/accel creation return success with inert handles, so
  plugin enumeration never hits Error 103-style hard failures at load time.
- `optixLaunch`/`optixAccelBuild` return `OPTIX_ERROR_UNSUPPORTED` + trace line
  (matches current 7001 behavior but with far better diagnostics).

### S2 — Backend H core: HIP RT bridge (the main effort)
**Host API mapping:**

| OptiX host call | Implementation |
|---|---|
| `optixModuleCreate` | Run PTX rewrite pass (S2.2), then `cuModuleLoadData` via ZLUDA |
| `optixProgramGroupCreate` | Registry entry: (module, entry name, kind) — defer binding to launch |
| `optixPipelineCreate` | Materialize a dispatch thunk: one generated kernel per raygen with a `switch` over registered hit/miss program indices (SBT emulation — no SPIR-V function pointers exist, so dispatch is a generated switch) |
| `optixAccelBuild` | Map build inputs → HIP RT: triangles/AABBs → `hiprtGeometry`, instances → `hiprtScene`; `hiprtBuildBVH` |
| `optixLaunch` | Upload params + SBT records to device buffers, launch rewritten raygen kernel on the caller's stream |
| `optixDenoiser*` | Already covered by the OIDN bridge plan |

**Device intrinsics rewrite pass (S2.2, the heart):**
- Input: app PTX (text). Parse calls to `optix*` device functions.
- `optixTrace(...)` → call into our device traversal library (HIP RT-based),
  with payload via pointer struct (OptiX payload registers → struct on stack).
- `optixGetPayload/SetPayload`, `optixGetRayFlags`, `optixGetWorldRay*`,
  `optixGetTriangle*`, `optixGetInstance*`, `optixGetSbt*`, `optixGetHitKind`
  → read from a ray-state struct threaded through the traversal calls.
- `optixReportIntersection`, `optixTerminateRay`, `optixIgnoreIntersection`
  → return-code protocol through the anyhit candidate loop (mirrors HIP RT's
  candidate-iteration model; semantically closest to OptiX's anyhit).
- Implementation level: start with a PTX textual rewrite (calls to mangled
  extern declarations we provide in a companion PTX module, linked by ZLUDA);
  escalate to an LLVM-level pass only if textual matching proves unreliable.

**SBT emulation (S2.3):**
- SBT records (app-defined header + OptiX-internal fields) copied verbatim into
  a device buffer at `optixLaunch`; hit/miss indexing resolved by our generated
  switch against `sbtIndex` returned by the traversal (instance/geometry/primitive
  index chain), preserving OptiX's GAS/IAS stride semantics.

### S3 — Correctness & perf hardening (weeks)
- Feature gates by build-input type: triangles first; then AABBs/custom
  primitives; instances; motion blur/curves last (or never — log unsupported).
- Anyhit-heavy and callable-heavy programs as separate test tracks.
- Tracer: rays/s, traversal time histogram, BVH build time — feeds run report.
- Per-shape benchmark vs. native NVIDIA if a reference GPU is ever available;
  otherwise vs. Blender Cycles HIP as a plausibility reference.

### S4 — Escalation to Backend V (only on proven need)
- PTX→SPIR-V via LLVM (PTX parse → LLVM IR → SPIR-V backend), mapping
  `optixTrace` → `rayQueryEXT` ops; raygen kernels become Vulkan compute
  shaders; AS built via `VK_KHR_acceleration_structure` on the existing
  spoofed Vulkan device. Reuses everything above except the traversal library.
- Treat as a separate project with its own plan; do not start it as part of S2/S3.

---

## Risks & kill criteria

| Risk | Mitigation / kill criterion |
|---|---|
| PTX rewrite pass too fragile (compiler versions, inline asm, template-heavy modules) | Textual pass validated against the actual plugin PTX in S0 recon dump. If more than ~20% of intrinsics unmatched → kill Backend H, fall back to escape hatches |
| OptiX semantics gaps (exception programs, continuation callables, curves) | Explicitly unsupported + logged. Kill criterion: target workload *requires* them |
| HIP RT API churn vs HIP SDK 7.1 | Pin HIP RT release matching SDK; HIP RT is open-source (GPUOpen) — vendor the source if needed |
| Perf below usable threshold | Measured in S3; kill criterion: workload frame time dominated by traversal AND Backend V unaffordable → escape hatch |
| Scope creep into "rewrite OptiX" | Hard rule: denoiser never blocks on this plan; ship value independently |

## Escape hatches (cheaper than any backend)

Before starting S2, exhaust these:
1. **Extension-level patch**: Kit's denoising/RT abstractions are extension
   plugins — replacing/patching the *caller* (e.g. forcing the renderer's
   non-OptiX path) may cost a one-line kit setting.
2. **Alternate renderer**: run the workload under Hydra Storm / USD native
   paths that don't touch OptiX at all.
3. **CPU for the specific op**: Embree/OIDN CPU for offline passes where
   latency doesn't matter.

## Files to be touched (when activated)

- `src/ghost_optix_core.cpp` (new) — host API implementation (S1/S2)
- `src/optix_abi.h` (new, shared with denoiser plan) — full 7.3 function table + structs
- `src/ghost_optix_rt_lib.cu` (new) — device-side traversal library (HIP RT based)
- `src/tools/ptx_rewrite.py` or `.cpp` (new) — the intrinsic rewrite pass (S2.2)
- `src/main.rs` — deploy lists, env switch `GHOST_OPTIX_MODE=stub|denoiser|core`
- `src/ghost_tracer.h` — RT-specific trace entries (rays/s, build times)
