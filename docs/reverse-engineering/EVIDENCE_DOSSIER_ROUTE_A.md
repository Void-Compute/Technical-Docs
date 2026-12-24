# EVIDENCE DOSSIER — Route A (Ghost Engine) Feasibility

> **Document status:** HISTORICAL - Feasibility dossier for the earlier Route A investigation; retained for engineering provenance. See [status convention](../../README.md#document-status-convention).


> **Purpose:** Single-document compilation of the hard evidence supporting Route A —
> running Isaac Sim's viewport on an AMD RX 7800 XT via the shipped `legacy.hydra.dll`
> engine + the shipped SceneRenderer provider + the Ghost CUDA stack — **written so
> that every specialized term is explained**. Compiled 2026-09-01; wording
> recalibrated 2026-09-01 (see claim-strength legend). Companion files in §13.

## CLAIM-STRENGTH LEGEND

Every load-bearing statement is tagged with the tier of evidence behind it.
**Read claims through these tags** — they are the difference between "proven"
and "expected":

| Tag | Meaning | Trust level |
|---|---|---|
| `[PE]` | Verified by PE export/import table parsing | Hard — byte-level fact about the binary |
| `[STR]` | String-level evidence (name/token present in binary) | Solid for *existence*; does **not** prove call behavior |
| `[BINJA]` | Disassembly-level (specific functions read in HLIL) | Hard for the function examined |
| `[LOG]` | Runtime log capture from production Isaac Sim | Hard for what it shows; scoped to that run |
| `[DOC]` | NVIDIA-shipped documentation / SDK headers | Authoritative for intent; not for runtime |
| `[INFERRED]` | Conclusion drawn from the above — **the inference itself is stated** | Provisional until runtime-verified |

Wherever a conclusion outruns its tags, the gap is called out inline.

---

# PART I — BACKGROUND: WHAT EVERY PIECE IS, AND WHY IT MATTERS

*Explains the terms. If you know the NVIDIA ecosystem, skip to Part III.*

## 1.1 The stack, bottom to top

**Isaac Sim** is NVIDIA's robotics simulation platform — an application built on
**Kit**, NVIDIA's modular framework. Kit apps assemble from **extensions**
(Python + native plugin folders) glued by **carb** (Carbonite), a C plugin
framework where components register named *interfaces* others acquire at runtime.

3D display goes through **Hydra** — Pixar's open rendering architecture from USD.
Hydra separates *scene description* from *rendering* via pluggable "render
delegates" (Storm rasterizer, Embree CPU, Cycles, NVIDIA's…). Kit is Hydra 2.0
(scene indices). Isaac Sim's viewport asks a setting — `/renderer/active` — which
engine/delegate to use, resolving names like `"rtx"` to `omni.hydra.rtx`. `[DOC]`

**Why this matters:** rendering is a *component behind a boundary*, not the whole
program. The project rests on this — and unlike most of what follows, this part
is documented, not reversed. (§III-A, §III-G.)

## 1.2 nrend — the wall we did NOT climb

**nrend** (`nrend.dll`, 345 MB) is NVIDIA's closed-source RTX renderer core,
bundled in the `omni.hydra.rtx` extension: path tracing, real-time ray-traced
lighting, the works. `rtx.hydra.dll` drives it through a C++ interface
(`INRenderer::create / render / destroy`, MsgPack config). `[STR]` for the
interface/signature strings; the loading relationship is `[STR]` + `[INFERRED]`.

**Why it's a wall:** nrend's ray tracing goes through **OptiX** (§1.3). Our sweep
found it references the full OptiX ray-tracing API — `optixAccelBuild` (22 hits),
`optixLaunch` (10), `optixModuleCreate` (13), `"OptiX 8.1 version"`, OptiX-8-era
features (`optixReorder`, micromaps, hit-objects) — and **zero** Vulkan-RT strings
(`vkCmdTraceRays`: 0, `VK_KHR_acceleration_structure`: 0). `[STR]` Its only
"compatibility mode" string is Slang compiler error text. `[STR]` Rebuilding or
bridging it = months against a closed ABI (archived as Route D, cryo-stored).

## 1.3 OptiX — why ray tracing on AMD can't just be "ported"

**OptiX** is NVIDIA's ray-tracing API. Since v7 it is a *compiler and runtime*:
the app hands it ray programs (CUDA/PTX source), and OptiX fuses them with its own
traversal kernels targeting NVIDIA RT Cores. Closed-source, hardware-locked,
driver-tied, and guarded by "software validity" checks — the source of **Error
103** (`cudaErrorSoftwareValidityNotEstablished`, "integrity checks failed"),
the error that started this project. Our 4,801-binary hunt report mapped the
anti-tamper layer: WinVerifyTrust → Crypt32 → CUPTI → Error 103. `[STR]`

**Why it matters:** OptiX is the lock-in mechanism itself. Any plan that requires
nrend requires OptiX, and was rejected. Route A's evidence supports the weaker —
and accurate — claim: **no component in Route A's chain carries an observed
*mandatory* OptiX dependency**; the one OptiX reference found in the chain
(provider denoiser settings) has an explicit disable branch. Whether the chain is
OptiX-free *at runtime* is a first-boot verification item, not an established fact.

## 1.4 ZLUDA + the Ghost stack — CUDA on AMD, already working here

**ZLUDA** implements the CUDA driver API (`nvcuda.dll`) on non-NVIDIA GPUs by
translating to **HIP**, AMD's CUDA-equivalent runtime. Its preview build leaves
some functions unimplemented (they return error 801) — notably external-memory/
semaphore functions used to share GPU buffers between graphics and compute APIs.

The **Ghost stack** supplies what ZLUDA lacks: `void_shim.dll` deploys **as**
`nvcuda.dll` with a `cuGetProcAddress` router that intercepts CUDA symbol
resolution — spoofing device identity, bridging unimplemented external-memory
functions to real HIP calls, forwarding everything else to ZLUDA.

## 1.5 Warp — the proof-by-bystander

**Warp** is NVIDIA's Python framework for GPU kernels, used by Isaac Sim for
physics/compute. It is the most demanding CUDA customer conceivable: at startup
it *generates CUDA source*, compiles with NVRTC, loads via `cuModuleLoadDataEx`,
and launches via `cuLaunchKernel`. `[LOG]` — Warp 1.13.0 initializes through this
exact stack on this machine (banner in §III-E). Init + compile proven; kernel
*execution correctness* remains a first-boot item.

## 1.6 SceneRenderer and the legacy engine — the unlocked door

A **SceneRenderer** (`carb::renderer::SceneRenderer`) is Kit's internal renderer
contract: what an actual renderer implements so an *engine* can push geometry,
materials, lights and call "render this frame".

The shipped plugin `carb.scenerenderer-rtx.plugin.dll` **carries the interface
name strings** `carb::renderer::SceneRenderer` / `SceneRendererRTX` and the
standard carb registration exports `[STR]` `[PE]`. **The expected reading — that
it self-registers as the provider at runtime — is an inference, pending Binja
confirmation of its `InterfaceDesc` (name + GUID) and a first-boot observation.**
What is hard-established: it is the only file on disk carrying this interface's
name, its PE imports are CRT-only, and its observed dynamic-load surface is
`carb.dll` + `nvcuda.dll` (§III-C).

The **legacy engine** (`legacy.hydra.dll`, class `omni::usd::legacy_hydra::RtxHydraEngine`)
is an older, complete Hydra engine bridging Hydra scene data into a SceneRenderer
**with no nrend layer** — unlike `rtx.hydra.dll`, which adds nrend beneath
(`INRenderer` interface). `[BINJA]` `[STR]` It ships, exports a C factory, and
NVIDIA's own test viewer contains call sites driving it (§III-D). Route A is:
*register this engine under our own name and let the provider — expected to
self-register — render on AMD via the Ghost stack.*

## 1.7 External memory interop — how the frame leaves the renderer

Vulkan and CUDA cannot see each other's GPU memory by default. *External memory*
is the sharing mechanism: one API allocates, exports a Win32 handle, the other
imports it (`cuImportExternalMemory`), plus shared semaphores for ordering. ZLUDA
doesn't implement these (error 801); the **Ghost CUDA-Vulkan Interop Bridge**
fills the gap by translating to HIP, and handles AMD-specific layout hazards
(DCC compression, tile swizzling) on the Vulkan side.

---

# PART II — THE DECISION TREE: WHY ROUTE A

| Route | What it is | Why chosen/rejected |
|---|---|---|
| ~~Bridge nrend's OptiX~~ (Route D, cryo) | Rewrite OptiX intrinsics in app PTX → HIP RT traversal | Rejected for now: months of closed-ABI RE, software traversal at 5–20% native. On file as last resort. |
| ~~pxr viewport~~ (runbook on file) | NVIDIA's deprecated stock-delegate engine | Demoted: `omni.hydra.pxr` deprecated since Kit 106 `[DOC]`; extensions absent from install; sourcing uncertain. |
| **Route A: Ghost Engine** | Register the *shipped, nrend-free* legacy engine under our own name; let the shipped provider — whose observed GPU path is CUDA — render through the Ghost stack | **Chosen**: zero renderer code, zero closed-ABI implementation (we *consume* interfaces, not implement them), all components ship in the install, CUDA stack already proven on this machine. |
| Route B/C (escalations) | Own IHydraEngine / own SceneRenderer implementation | Only if Route A's first boot disproves an assumption; specified in the contingency plan. |

The common mistake this avoids: assuming "NVIDIA renderer" means "nrend". The
install contains *two* engines and *one* CUDA-path renderer behind a pluggable
boundary — the analysis found the combination nobody was guarding.

---

# PART III — THE HARD EVIDENCE

## III-A. The engine registry is open — `[PE]` `[DOC]`

`omni.usd.dll` **exports** (PE table, `pe_exports.py`):

- `UsdManager::registerHydraEngineFactory(char const* name, carb::ObjectPtr<IHydraEngineFactory>)`
- `UsdManager::createHydraEngine(char const*, UsdContext*)` / `createHydraEngineWithConfig(...)`
- `UsdManager::attachAllHydraEngines(UsdContext*)`, `destroyHydraEngine(unsigned int)`
- `UsdContext::addHydraEngine(unsigned int, bool)`, `addHydraSceneDelegate(...)`,
  `createViewport(char const* engineName, ...)`, `setDefaultHydraEngine(char const*)`

SDK header `UsdManager.h`: *"Used by IHydraEngines at load/unload to register
their factory class"*; `attachAllHydraEngines`: *"Adds all loaded hydra engines…
Used at startup"*. `UsdContext.h`: name-based selection *"for instance, 'rtx'"*.

**⇒ Established: a third-party engine can register itself by name through the
public API.** Runtime behavior of registration is `[INFERRED]` from header
documentation until first boot.

## III-B. The legacy engine exists and is nrend-free — `[PE]` `[BINJA]` `[STR]`

`legacy.hydra.dll` (2,033,760 bytes):

- **Exports `[PE]`**: `CreateLegacyHydraEngine`, mangled USD symbols
  (`pxrInternal_v0_25_11` → USD 25.11 ABI pin).
- **`CreateLegacyHydraEngine` disassembly `[BINJA]`**: allocates 0x5b0 bytes; RTTI
  names the class `omni::usd::legacy_hydra::RtxHydraEngine` implementing
  `omni::usd::hydra::IHydraEngine`; 9-arg ctor; arg4 is a carb ObjectPtr with
  ownership transfer (addref/release at vtable +8/+0x10).
- **Import table `[PE]`**: ONLY stock USD/Hydra (`usd_hd`, `usd_hdx`, `usd_pxOsd`,
  `usd_usdImaging`, `usd_usdVolImaging`, `usd_sdr`, `usd_usdGeom/Shade/Skel/Lux/
  Utils`, `usd_arch/gf/sdf/tf/vt/trace`), **`omni.usdMdl`** (MDL awareness),
  `carb.dll`, tbb, CRT. **No static import path to nrend / nvoptix / CUDA /
  Vulkan.** (Scoped claim: static imports. A runtime LoadLibrary with a
  constructed name cannot be excluded by imports alone — but no such name string
  exists either. `[STR]`)
- **Renders through the SceneRenderer `[STR]`**: demangled method
  `RtxHydraEngine::renderSceneRenderer`; signatures like
  `Geometry<HdBasisCurves>::updateInstances(HdSceneDelegate*, …, union
  carb::scenerenderer::MaterialReference*, bool)`.
- **Contrast `[STR]`**: `rtx.hydra.dll` references `nrend` (6×), carries the
  `nrend.dll` load string and `INRenderer` signatures (`create/render/destroy`,
  MsgPack) — the legacy engine has none of this layer.

## III-C. The SceneRenderer provider: observed CUDA-path, OptiX-optional — `[PE]` `[STR]` `[BINJA]`-partial

`carb.scenerenderer-rtx.plugin.dll` (1,662,048 bytes) — the **only file on disk
carrying** the SceneRenderer interface name (full-tree scan; other hits are
debugdraw *consumers* of the type, not providers).

**Established:**

- **Carries the interface name strings** `"carb::renderer::SceneRenderer"` +
  `"carb::renderer::SceneRendererRTX"` `[STR]`, plus standard carb registration
  exports (`carbOnPluginRegisterEx2` etc.) `[PE]`.
- **PE imports `[PE]`: CRT/MSVC runtime only.** No usd_*, no carb import, no
  graphics API import.
- **DLL-name strings `[STR]`: `carb.dll`, `nvcuda.dll`, `plugin.dll` — nothing
  else.** *Calibrated claim: the observed dynamic-load surface is CUDA; no other
  graphics/compute backend appears in static imports or name strings. This does
  not mathematically exclude dynamically-constructed load paths — nothing in the
  evidence suggests one.*
- **OptiX optional `[STR]`**: all 19 "optix" hits are denoiser settings tokens
  (`optixDenoiser/bl|us|AO|en|te|in`), log scopes (`optixdenoising::`), and a
  literal `"optix is disable"` message — an explicit disabled branch exists. No
  `nvoptix.dll` name string. *OptiX-free at runtime = first-boot item, not fact.*
- **No `cuGraphicsOpenGL*` strings** — no GL-interop path observed. `[STR]`
- **`cuModuleLoad` / `cuModuleLoadData` / `cuModuleLoadFatBinary` present
  `[STR]`** — capability to JIT-load embedded kernels confirmed at name level.
- Built for CUDA 12.8 (`nvrtc-builtins64_128.dll` ships alongside per
  extension.toml). `[STR]`

**Pending (named, not hidden):**

- Binja read of `carbOnPluginRegisterEx2` → `InterfaceDesc` (confirm interface
  name + GUID = the acquisition key we'd use).
- Xref of the `nvcuda.dll` string → confirm `LoadLibraryA` and enumerate the
  resolved `cu*` function list (the ZLUDA compatibility spec).
- Xref of `cuGraphicsD3D11RegisterResource` → resolver-table vs live call site.

## III-D. NVIDIA's own tooling was built around the pairing — `[STR]` `[PE]`

`usdTestViewer.dylib.dll` (268,896 bytes):

- Contains call sites for **both** `CreateLegacyHydraEngine` and
  `CreateRtxHydraEngine` `[STR]` `[PE]`.
- Contains the `"carb::renderer::SceneRenderer"` acquisition-name string `[STR]`.
- Imports only usd_*/carb-side libraries — no nrend linkage `[PE]`.

**Calibrated claim:** NVIDIA's own viewer tooling was *built to exercise* the
legacy-engine + SceneRenderer pairing. We have not executed it; "NVIDIA tested
this pairing at some point" is `[INFERRED]` from the call sites, and "the pairing
is supported by shipped code" is the hard part. First boot provides the runtime
confirmation.

## III-E. The CUDA stack works on THIS machine — `[LOG]`

Full `warp.dll` init captured in ghost_trace (Isaac Sim run, 2026-08-05):

- All core calls succeed through ghost shim → ZLUDA: `cuInit → 0`, device
  enumeration/attributes/UUID, `cuDevicePrimaryCtxRetain → 0` (real ctx handle),
  `cuMemGetInfo → 0`.
- **Entire FWD_RAW surface** resolves to live ZLUDA pointers: ctx
  create/destroy/push/pop/synchronize, streams, events, **`cuModuleLoadDataEx`,
  `cuModuleGetFunction`, `cuLaunchKernel`, `cuOccupancyMaxPotentialBlockSize`**,
  memcpy 2D/3D, arrays, tex objects, `cuGraphicsGLRegister*`, IPC family.
- **Attribute spoofing does live work**: ID:75 `0→7`, ID:76 `0→5` satisfy Warp's
  capability probes; ID:115 honestly stays 0 → Warp logs `"mempool not supported"`
  and degrades gracefully (the spoof avoided the one lie that would crash).
- **Warp 1.13.0's own banner:**
  ```
  Warp 1.13.0 initialized:
     CUDA Toolkit 12.9, Driver 12.8
     Devices:
       "cuda:0" : "NVIDIA GeForce RTX 2080 Ti" (4 GiB, sm_75, mempool not supported)
  ```
  Spoofed **sm_75** is the optimal ZLUDA JIT target (oldest, best-supported PTX
  ISA); the NVRTC compile path is functional.
- Corroboration: `carb.cudainterop.plugin.dll` and `omni.graph.core.plugin.dll`
  complete independent driver-API sessions in the same trace.

**Scope note `[LOG]`:** init + compile proven; kernel *execution correctness* is
what first-boot runs will demonstrate. The API surface is resolved end-to-end by
the target application itself.

## III-F. The frame-handoff bridge is built and deployed — `[PE]` `[STR]` `[LOG]`

Ghost CUDA-Vulkan Interop Bridge (user-built ~2 months prior, technical report):

- **All 8** CUDA external-memory/semaphore functions implemented → routed to HIP
  (`amdhip64_7.dll`), covering ZLUDA's unimplemented stubs (error 801).
- `void_shim.dll` **is** the deployed `nvcuda.dll`, with the `cuGetProcAddress`
  master router (WELD-override priority) — **provided deployment holds, the
  provider cannot resolve CUDA around the bridge** regardless of resolution style.
- Vulkan-side: DCC-disable injection, LINEAR-tiling override for export images,
  external-buffer capability patching (EXPORTABLE|IMPORTABLE).
- Semaphore brute-force fallback (`hipStreamSynchronize`) guarantees correctness.
- Deployed to System32 (satisfies `LOAD_LIBRARY_SEARCH_SYSTEM32`).

## III-G. Selector mechanics are Python on disk and name-driven — `[DOC]` `[STR]`

`omni.kit.widget.viewport-109.2.0/impl/texture.py` (L566+):

- `active = self.__settings.get("/renderer/active")`; hardcoded
  `renderer_list = ["rtx", "iray", "pxr", "index"]`; each name → extension
  `f"omni.hydra.{renderer}"` enablement check + `/renderer/enabled` gate.
- `__enable_hydra_engine` → `omni.usd.create_hydra_engine(name, usd_context)` —
  public, name-based.
- First-party multi-engine bookkeeping exists (`/app/viewport/omni_hydra_pxr_in_use`).
- Corroboration: `kit/apps/omni.app.hydra.kit` ships in this install — NVIDIA's
  own non-RTX viewport app config (`renderer.active='pxr'`, no omni.hydra.rtx).

---

# PART IV — WHAT WE BUILD (complete scope)

**~200 lines, one carb plugin `ghost_hydra_pxr`** — mirroring the reversed
lifecycle of `omni.hydra.rtx.plugin.dll` (Binja template):

1. `carbOnPluginStartup`: acquire `"carb::renderer::SceneRenderer"` from the carb
   framework (provider *expected* to have self-registered — InterfaceDesc
   confirmation is a named pre-build Binja item).
2. `LoadLibrary("legacy.hydra.dll")` → `CreateLegacyHydraEngine(..., SceneRendererPtr, ...)`
   (ownership-transfer pattern documented from Binja).
3. `UsdManager::registerHydraEngineFactory("ghost", factory)` — exported symbol.
4. Stub extension folder `omni.hydra.ghost/` + `/renderer/active=ghost`.
5. Kill-switch env var; additive-only deployment (no shipped files edited).

**No renderer is written. No interface is implemented.** The SceneRenderer is
*consumed*, not implemented; the engine is *registered*, not rewritten.

---

# PART V — RISKS, ODDS, FALSIFICATION

## Risk register

| # | Risk | Status | Mitigation |
|---|---|---|---|
| R1 | `IHydraEngine` vtable not public in SDK | Bounded | Dual-sample RTTI overlay: both engines implement the same interface; identical slots = interface. One class. |
| R2 | Provider JIT of embedded kernels fails | **Empirically favorable** | Warp (hardest JIT workload) confirmed through same stack `[LOG]`; PTX ISA 8.x within ZLUDA support; binary patching possible. |
| R3 | Kernel execution correctness beyond init | Runtime-only | First-boot debug ladder: empty stage → robot USD; per-kernel trace. |
| R4 | Frame-delivery path mismatch | Largely retired | External-memory = bridge-covered; brute-force fallback; no GL path observed. |
| R5 | Provider expects rtx-engine-specific state | Reduced | usdTestViewer built around the pairing `[STR]`; first boot confirms. |
| R6 | MDL translation depth | Cosmetic-first | omni.usdMdl imported by legacy engine; flat-material v1 accepted. |
| R7 | Perf through ZLUDA JIT | Open, measurable | sm_75 target optimal; raster tolerates JIT latency. |
| R8 | Provider never registers / expects rtx-engine handoff | Named, first-boot test | InterfaceDesc extraction + acquisition logic in Binja before build; `"optix is disable"` + zero nrend refs suggest engine-agnostic. |
| R9 | Selector bookkeeping edge cases | Trivial | texture.py editable; stub ext satisfies checks. |

## Odds

| Stage | Odds | Basis |
|---|---|---|
| 1. Ghost engine registered & attached | ~90% | Exported API `[PE]`; exact caller template reversed `[BINJA]`; pairing call-sites `[STR]` |
| 2. Provider CUDA surface through ZLUDA | ~95% | **Warp full-init trace through the same stack `[LOG]`** |
| 3. Frame handoff to Kit compositor | ~85% | Bridge built+deployed; provider's observed CUDA-path matches bridge scope |
| 4. Usable interactive viewport | ~65% | Remaining: execution correctness, MDL depth, perf |

**Compounded: first pixels ~85%, usable viewport ~65%.** These are judgments over
tagged evidence, not measurements — the falsification list below is what would
move them.

## Falsification criteria (what would disprove this)

1. Provider never self-registers the SceneRenderer interface (InterfaceDesc check
   + first boot).
2. ZLUDA JIT fails on the provider's embedded kernels in a way binary patching
   cannot fix.
3. The SceneRenderer interface version/name the legacy engine requests differs
   from what the provider registers (GUID mismatch — Binja-checkable preemptively).
4. Frame delivery requires CUDA-D3D12 interop absent from the name table (ruled
   out by Kit-on-Vulkan; stated for completeness).
5. Warp-style init proves the API surface, not the SceneRenderer's specific kernel
   semantics — a first-boot result of "context OK, frames garbage" would invalidate
   the stage-3/4 odds while leaving stages 1–2 intact.

None are supported by current evidence; all are first-boot-detectable within minutes.

---

# PART VI — ARTIFACT INDEX

| Artifact | Path | Role |
|---|---|---|
| Legacy engine | `apps/…/extscache/omni.hydra.rtx-1.0.3…/bin/deps/legacy.hydra.dll` | the engine (Binja-analyzed) |
| SceneRenderer provider | `…/bin/deps/carb.scenerenderer-rtx.plugin.dll` | the renderer (Binja-partial) |
| rtx engine (contrast) | `…/bin/deps/rtx.hydra.dll` | vtable overlay sample |
| Test harness | `…/bin/deps/usdTestViewer.dylib.dll` | pairing call-sites |
| Engine API | `…/omni.usd.core-1.8.3…/bin/omni.usd.dll` | exports verified |
| SDK headers | `kit/dev/include/omni/usd/UsdManager.h`, `UsdContext.h`, `omni/hydra/*.h` | documented semantics |
| Selector | `extscache/omni.kit.widget.viewport-109.2.0…/impl/texture.py` | selection logic (readable) |
| Hydra app | `kit/apps/omni.app.hydra.kit` | NVIDIA's non-RTX app config |
| Warp trace | `src/ghost_log.txt` + captured warp trace | CUDA stack proof |
| Interop bridge | void_shim.dll + ghost_cuda_interop.dll + technical report | frame handoff |
| Tools | `src/pe_exports.py`, `src/pe_imports.py` | binary analysis |
| Plans | `GHOST_HYDRA_RENDERER_PLAN.md`, `TOTAL_FAILURE_CONTINGENCY_PLAN.md`, `PXR_VIEWPORT_EXECUTION_PLAN.md`, `OPTIX_RTX_CORE_WORSTCASE_PLAN.md`, `OPTIX_OIDN_BRIDGE_PLAN.md` | full decision tree |
