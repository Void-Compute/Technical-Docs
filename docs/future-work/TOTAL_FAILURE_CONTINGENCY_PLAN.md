# Total Failure Contingency Plan — pxr viewport dead: technical routes to a viewport on AMD

> **Document status:** HISTORICAL - Contingency planning document from the earlier viewport investigation. See [status convention](../../README.md#document-status-convention).


> **Status: REWRITTEN 2026-08-31 per user directive: NO alternatives (no cloud, no
> Blender viz, no other simulators). Pure engineering routes only — if the pxr
> extension route fails, these are the remaining ways to get an Isaac Sim viewport
> rendering locally on the RX 7800 XT.**
>
> Companion files: `PXR_VIEWPORT_EXECUTION_PLAN.md` (the route that must fail first),
> `GHOST_HYDRA_RENDERER_PLAN.md` (architecture/evidence), `OPTIX_RTX_CORE_WORSTCASE_PLAN.md`
> (Route D detail).

## Trigger — what must have failed (checklist)

- [ ] T2: `omni.kit.viewport.pxr` / `omni.hydra.pxr.settings` unobtainable from all 4 sources
- [ ] V2: dropped extensions don't produce a working engine/delegate/GL path
- [ ] F1-lite variants in the execution plan exhausted

All checked → start at Route A below. Routes are ordered by effort; each has a
decisive recon step BEFORE committing.

---

## Shared foundation (proven by recon, all routes build on this)

1. **The engine registry is open.** `omni.usd.dll` exports the full API as plain
   C++ symbols (verified via export table):
   - `UsdManager::registerHydraEngineFactory(const char*, carb::ObjectPtr<IHydraEngineFactory>)`
   - `UsdManager::createHydraEngine(name, UsdContext*)` / `createHydraEngineWithConfig(...)`
   - `UsdManager::attachAllHydraEngines(...)`, `destroyHydraEngine(uid)`, `releaseAllHydraEngines(...)`
   - `UsdContext::addHydraEngine(uint32_t, bool)`, `addHydraSceneDelegate(...)`,
     `createViewport(name, tickrate, flags, ...)`, `setDefaultHydraEngine(name)`
   → We can register and drive an engine from OUR OWN DLL, no NVIDIA extension needed.
2. **A ready-made engine export exists**: `legacy.hydra.dll!CreateLegacyHydraEngine`
   (+ `rtx.hydra.dll!CreateRtxHydraEngine`). Kit's own `usdTestViewer` drives the
   legacy engine with ZERO references to nrend / scenerenderer-rtx / ISceneRenderer
   (import table verified) — evidence a stock-Hydra engine path exists on disk.
3. **The viewport selector is Python on disk** (`omni.kit.widget.viewport/impl/texture.py`)
   — `renderer_list` and `__resolve_default_renderer` are editable; we can add our
   engine name or bypass selection entirely. Bookkeeping only, not a route by itself.
4. **GL stack self-sufficient**: `usd_garch.dll` (full WGL lifecycle + own hidden
   window), `usd_hgiGL.dll`, hdStorm registered as `HdRendererPlugin "GL"`,
   `usd_hgiInterop.dll` for frame handoff, GLFW plugin as backup context provider.
5. **Full USD 25.11 module set** present as `usd_*.dll` with plugInfo registry.
6. Tools on disk for everything binary: `pe_exports.py`, `pe_imports.py` (src/).

---

## ROUTE A — "Ghost Engine": wire the shipped legacy engine (days) — TRY FIRST

**Idea:** we don't implement anything big. A tiny DLL (or patched load path) that:
1. calls `CreateLegacyHydraEngine()` (ready-made IHydraEngine object),
2. registers it under name `"ghost"` (or `"pxr"` to satisfy unpatched selectors) via
   `UsdManager::registerHydraEngineFactory`,
3. selector bookkeeping: either 2-line patch of `texture.py` renderer_list, or forge
   a stub extension folder `omni.hydra.ghost` so `is_renderer_enabled` passes.

**Decisive recon BEFORE building (one evening, free):**
- R-A1: run `usdTestViewer.dylib.dll` standalone (correct PATH over extscache deps;
  it imports only usd_*.dll) with a trivial USD file. Outcomes:
  - renders without nrend/OptiX → legacy engine is self-contained → Route A is GO
    and we merely re-host it inside Kit.
  - fails requesting a SceneRenderer → note what it asks for → informs Route C; A dead.
- R-A2: disassemble/strings `legacy.hydra.dll` for which delegate/SceneRenderer it
  instantiates at engine-create (search demangled `carb::scenerenderer` type usage,
  `HdRenderDelegate`, `HdStormRendererPlugin` tokens). (My earlier colon-vs-dot grep
  was flawed — treat scenerenderer binding as UNRESOLVED until R-A1/R-A2.)

### CORRECTED ARCHITECTURE (Binja + string recon, 2026-08-31 night) — Route A upgraded

The layering under the RTX extension is now fully mapped:

```
omni.hydra.rtx.plugin.dll  (extension plugin)
  ├─ acquires carb interface "carb::renderer::SceneRenderer"  (name string verified)
  └─ CreateRtxHydraEngine(..., SceneRenderer ObjectPtr)       (ownership transfer seen in Binja)
       ├─ rtx.hydra.dll:  rtx::RtxHydraEngine : IHydraEngine
       │    ├─ Hydra→SceneRenderer sync (Geometry<T>, Curve, Skel, MaterialReference*)
       │    └─ ADDITIONALLY LoadLibrary("nrend.dll") → INRenderer::create/render/destroy (MsgPack config)
       └─ legacy.hydra.dll: legacy_hydra::RtxHydraEngine : IHydraEngine
            └─ SAME Hydra→SceneRenderer sync — ZERO nrend references
carb.scenerenderer-rtx.plugin.dll — the ONLY file on disk carrying the SceneRenderer
interface name:
  - PE imports: CRT only (everything else acquired at runtime)
  - DLL-name strings present: carb.dll, nvcuda.dll  ← observed GPU/load path is
    CUDA; no other backend appears in static imports or name strings (observed-
    surface claim, not a proof of exhaustiveness)
  - engine drives it via renderSceneRenderer / createContext / Context::initialize
  - its 19 "optix" strings are optional denoiser/settings references, not a hard dep (TBD in Binja)
```

**Implication: the legacy engine + existing SceneRenderer-rtx provider is a complete
rendering stack requiring only nvcuda — which ZLUDA provides. No renderer needs to
be written for Route A; the open questions are only (1) which cu* functions the
provider resolves (ZLUDA coverage), (2) how frames reach Kit's compositor
(cudainterop?), (3) whether any optix path is mandatory. These are exactly the
Binja targets below. Route A odds upgraded to ~80%; effort now days, not weeks.

### RISK TABLE UPDATE — user's existing CUDA-Vulkan Interop Bridge (built ~2 months ago)

The frame-handoff risk (stage 3) is already solved by the user's **Ghost CUDA-Vulkan
Interop Bridge** (void_shim cuGetProcAddress WELD-override router + ghost_cuda_interop.dll
fallback; full report exists): all CUDA external-memory/semaphore functions → HIP
(amdhip64_7.dll), Vulkan-side DCC-disable injection, LINEAR-tiling override, external-
buffer capability patching, and a brute-force hipStreamSynchronize semaphore fallback.
Because void_shim IS the deployed nvcuda.dll, the provider cannot resolve around it.
Stage-3 odds → ~85%. Remaining exposure: ZLUDA's compiler only — if the provider
JIT-loads embedded PTX/cubins (cuModuleLoadData), that path is ZLUDA's, not the
bridge's. FINAL GATE = the cu* resolution list (Binja target #1 below).

### BINJA RESULTS — provider CUDA surface (user, 2026-09-01)

1. **OptiX: OPTIONAL, denoiser-only.** All "optix" strings are denoiser settings
   tokens (`optixDenoiser/bl|us|AO|en|te|in`), log scopes (`optixdenoising::`), and
   — decisively — a literal **`"optix is disable"`** log message: the provider has
   an explicit OptiX-disabled code path. No nvoptix.dll load found. ✅
2. **No `cuGraphicsOpenGL*` usage.** ✅ (no GL-CUDA interop path)
3. **Found name table (0x18013c658–0x18013ca78):** the graphics-interop export
   names of nvcuda.dll — cuGL* (init/devices/register/map/unmap), cuWGLGetDevice,
   cuGraphicsGLRegister*, cuGraphics{Map,Unmap,GetMapped*}, cuProfiler*,
   cuD3D11* (GetDevice/CtxCreateOnDevice/GraphicsRegister/GetDirect3DDevice),
   cuD3D10* set. Interpretation: a resolution table for ALL nvcuda graphics-interop
   variants (GL / D3D10 / D3D11); runtime picks the branch matching the active
   backend. Kit on this system runs Vulkan → external-memory path → bridge-covered.
   NOT seen in this region: cuD3D12* (Kit-on-D3D12 interop would be impossible
   anyway) and the CORE CUDA surface (cuInit/cuCtx*/cuMem*/cuLaunchKernel/
   cuModuleLoad*/cuStream*/cuImportExternalMemory) — lives elsewhere in the binary.

**Still to collect (last gate):** (a) core cu* strings — search `cuModuleLoad`,
`cuLaunchKernel`, `cuImportExternalMemory`, `cuMemAlloc`, `cuCtxCreate`; presence
of cuModuleLoad* = ZLUDA-JIT dice-roll, absence = pure driver-API surface = green.
(b) xref `cuGraphicsD3D11RegisterResource` — lands in a table/resolver function
(green, dead branch on Vulkan) vs a live feature call site (needs mapping).

### BINJA RESULT 2 — cuModuleLoad CONFIRMED (2026-09-01)

`cuModuleLoad`, `cuModuleLoadData`, `cuModuleLoadFatBinary` present in the provider's
name table (0x18013b250 region — same resolver table as the interop names).
**Interpretation:** the provider ships embedded CUDA kernels (fatbin: SASS + PTX)
and JIT-loads them — expected for any CUDA renderer, and the ZLUDA-JIT risk is now
CONFIRMED LIVE rather than hypothetical. Mitigations, in order:
1. ZLUDA's module-load/JIT pipeline is its single most-exercised code path (every
   CUDA app on ZLUDA goes through it) — the risk is "empirical", not "exotic".
2. Provider was built for CUDA 12.8 (`nvrtc-builtins64_128.dll` in ext deps) →
   PTX ISA 8.x-era — within modern lshqqytiger-ZLUDA support.
3. If specific kernels fail JIT: ZLUDA debug logging names the failing module →
   and we control the binary — patching unsupported PTX in-place is possible
   (pe tooling + the whole project's signature move).
4. cuModuleLoadFatBinary is the deprecated alias — table completeness, not
   necessarily a second path.
**Status change: static recon has hit diminishing returns — the JIT question is
only answerable at runtime with ZLUDA debug logs. Remaining static checks (quick):
cuImportExternalMemory present? (bridge coverage), cuLaunchKernel/cuMemAlloc/
cuCtxCreate present? Then BUILD.**

### EMPIRICAL CONFIRMATION — JIT gate CLEARED (2026-09-01, user-verified, LOG EVIDENCE)

**Full warp.dll initialization trace captured** (ghost_trace, 19:38:26): the ENTIRE
CUDA driver API resolves and succeeds through the ghost shim → ZLUDA — cuInit,
device enumeration/attributes/UUID, cuDevicePrimaryCtxRetain (ctx handle returned),
full FWD_RAW surface: ctx mgmt, streams, events, **cuModuleLoadDataEx,
cuModuleGetFunction, cuLaunchKernel, cuOccupancyMaxPotentialBlockSize**, memcpy
variants, arrays, tex objects, graphics-resource registration (cuGraphicsGLRegister*),
IPC handles. Attribute spoofing live-correcting for Warp (ID:75/76 0→7/0→5).
**Warp 1.13.0's own banner:**
```
Warp 1.13.0 initialized:
   CUDA Toolkit 12.9, Driver 12.8
   Devices:
     "cuda:0" : "NVIDIA GeForce RTX 2080 Ti" (4 GiB, sm_75, mempool not supported)
```
Notable: spoofed sm_75 is the OPTIMAL ZLUDA JIT target (Warp emits old, well-supported
PTX); Warp's graceful "mempool not supported" fallback shows non-spoofed attributes
degrade cleanly; NVRTC compile path functional. Caveat kept honest: init+compile
proven; kernel-execution correctness is what first-boot V-runs will show — but the
API surface is fully resolved end-to-end by the target app itself.
**Warp (Isaac Sim's runtime CUDA kernel generator: NVRTC compile → module load →
launch) fully starts up and compiles kernels through ZLUDA + the Ghost interop
bridge on this machine.** This is the strongest possible empirical answer: the
hardest existing JIT workload on the exact target stack. Stage-2 risk collapses.

### FINAL ODDS & BUILD DIRECTIVE (Route A)

| Stage | Odds | Basis |
|---|---|---|
| 1. Engine registered & attached | ~90% | exported API + caller template |
| 2. CUDA surface through ZLUDA | ~95% | **Warp JIT confirmed empirically** |
| 3. Frame handoff via bridge | ~85% | bridge built, deployed, diagnose-traced |
| 4. Usable viewport | ~65% | remaining: renderer semantics/MDL/perf |

**Compounded: first pixels ~85%, usable viewport ~65%. Static recon COMPLETE —
the remaining unknowns are runtime-only.**

### BUILD SPEC — ghost_hydra_pxr.plugin (the only code to write)

A small carb plugin (~200 lines), following the exact lifecycle of
`omni.hydra.rtx.plugin.dll` (reversed template):
1. `carbOnPluginStartup`: acquire `"carb::renderer::SceneRenderer"` from framework
   (GUID/name from carb.scenerenderer-rtx.plugin registration — Binja target #2 if
   needed at build time)
2. `LoadLibrary("legacy.hydra.dll")` → `CreateLegacyHydraEngine(cfg…, SceneRendererPtr,…)`
   → ownership-transfer pattern as seen in Binja (addref/release of ObjectPtr arg4)
3. `UsdManager::registerHydraEngineFactory("ghost", factory)` — exported symbol in
   omni.usd.dll
4. Stub extension folder `omni.hydra.ghost/` (minimal extension.toml) so
   `texture.py`'s `is_renderer_enabled("ghost")` passes; set `/renderer/active=ghost`
5. Debug ladder on first boot: ZLUDA debug logging + ghost_trace on → empty stage →
   robot USD → log-named fixes
Deploy: exts-folder only, additive; GHOST_OPTIX_MODE-style env kill-switch.

**Effort:** 2–5 days incl. selector bookkeeping. **Risk:** constructor-level
SceneRenderer acquisition → dead, fall to B.

## ROUTE B — "Ghost Engine Mk2": own IHydraEngine wrapping stock Hydra (2–4 weeks)

**Idea:** implement the engine interface ourselves around a stock `HdRenderIndex`
with the hdStorm "GL" delegate (GL proven self-sufficient), frame delivery through
the hydratexture provider / `usd_hgiInterop`.

**Prereq recon (bounded, mostly one interface):**
- R-B1: recover `IHydraEngine` + `IHydraEngineFactory` layout — RTTI strings
  (`.?AVIHydraEngine@hydra@usd@omni@@`) in `omni.usd.dll` / `rtx.hydra.dll`; the
  exported mangled API above already pins several signatures. One vtable + carb
  factory pattern; we have precedent tooling.
- R-B2: how `omni.hydratexture.plugin.dll` pulls frames from an engine
  (set_hydra_engine / texture path strings + `checkHydraRenderFinished` usage).

**Effort:** 2–4 weeks part-time. **This is also the keystone for hdCycles later**
(same engine, different delegate) — building it is never wasted.

## ROUTE C — "Ghost SceneRenderer": feed the REAL rtx engine our renderer (1–3 months)

**Idea:** keep the genuine `rtx` engine (everything Isaac-side that assumes RTX —
rtx.mdltranslator, materialdb, syntheticdata — keeps working); replace what's behind
`carb::scenerenderer::SceneRenderer` (nrend's contract) with our implementation that
rasterizes/ray-traces via stock Hydra (GL or HIP paths).

**Evidence making this tractable:** the interface is a carb plugin contract; its API
surface is enumerable from demangled symbols already observed in `legacy.hydra.dll`
(`MaterialReference`, `LightLinkType`, `LightEmissionShape`, `SceneRenderer*` params)
plus `rtx.hydra.lib` import records. No headers ship — full reversal required.

**Effort:** 1–3 months. **Prize:** full Isaac UI/renderer-settings compatibility
(engine name stays "rtx"); MDL pipeline intact via rtx.mdltranslator.

## ROUTE D — the OptiX 8.1 bridge (months; cryo-stored, detail in its own plan)

Only if C proves insufficient. Already fully planned — see `OPTIX_RTX_CORE_WORSTCASE_PLAN.md`.
Not reopened while A/B/C show any forward motion.

## ROUTE E — own renderer from scratch (own Vulkan rasterizer as engine/delegate)

Theoretical last rung; strictly dominated by B+C (which reuse stock components).
Listed for completeness only.

---

## Bookkeeping common to A/B (cheap, do with either)

- Patch `texture.py`: add our engine name to `renderer_list`, or set
  `/renderer/active` directly and ensure `__enable_hydra_engine` path succeeds.
- Optionally forge stub extension folder(s) `omni.hydra.{name}` with minimal
  `extension.toml` so `is_renderer_enabled` bookkeeping passes without touching Python.
- All changes additive: new files in `pxr_exts`-style folder + `--ext-folder`; the
  two Python edits are 2-line, documented, reversible.

## Kill / go criteria per route

| Route | Go signal | Kill signal |
|---|---|---|
| A | usdTestViewer renders without nrend | engine demands SceneRenderer |
| B | vtable recovered + first frame via hydratexture | interface >2x expected size / threads unmanageable |
| C | SceneRenderer contract mapped <300 methods | contract entangled with nrend internals |
| D | (per its own plan) | budget |

If ALL of A–D are killed by evidence: the local-viewport goal pauses — not because
paths ran out, but because resources did. The resurrection checklist below is how it
restarts; until then, whatever workflow you run instead is outside this file's scope.

## Resurrection checklist (quarterly, 30 min, free)

1. New Kit SDK → did `omni.kit.viewport.pxr` revive / gain a successor?
2. New Isaac Sim → renderer set or nrend surface change?
3. hdCycles / OIDN / HIP-RT releases → cheaper B/C delegates?
4. ZLUDA fork updates → Error-103 landscape change?
5. IHydraEngine internals documented anywhere public (Kit SDK updates ship headers?)
6. Resources exist (time/API budget/partner) → thaw highest surviving route.

## Bottom line

The registry being open (`registerHydraEngineFactory` exported), a ready-made engine
export sitting unused on disk, a Python-editable selector, and a self-sufficient GL
stack mean the pxr extension was never the only door — it was just the unlocked one.
The ladder A→B→C→D degrades gracefully: each rung reuses the previous rung's recon.
