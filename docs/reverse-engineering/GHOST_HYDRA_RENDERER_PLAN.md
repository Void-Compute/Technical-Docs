# Ghost Project — Own Renderer via Kit's SceneRenderer/Hydra boundary

> **Document status:** HISTORICAL - Plan for the earlier pxr/Storm viewport route; superseded by the OptiX translation path. See [status convention](../../README.md#document-status-convention).


> **🏆 MVP ACHIEVED — 2026-09-03: FULL ISAAC SIM (NEWTON) RENDERING ON AMD RADEON.**
> The `isaacsim.exp.hydra.newton.kit` fork (Newton physics + Pixar Storm viewport +
> RTX chain disabled at four layers) ran on the main rig (RX 7800 XT) through the
> full Ghost stack: **live viewport at 92.45 FPS, articulated quadruped robot loaded
> (full joint hierarchy), Newton physics active, lights shading correctly, real AMD
> GPU name in the application telemetry.** Zero NVIDIA components in the render path.
>
> This is the mission milestone: Isaac Sim — NVIDIA's flagship robotics simulator —
> running its full application with live viewport and physics on an AMD GPU.
>
> **Remaining (upgrade tier, non-blocking):** MDL materials render flat (UsdPreviewSurface
> works; MDL translation later), PhysX replaced by Newton (by design), hdCycles delegate
> as the future ray-tracing upgrade, multiTickRate asserts suppressed via settings.

> **🟢 SOLVED — 2026-09-02: PXR VIEWPORT RENDERING ON NON-NVIDIA HARDWARE.**
> Forcing the Vulkan renderer core (`--/app/vulkan=true`-style flag) flipped gate 8
> exactly as hypothesized — the D3D12↔OGL interop wall was D3D12-presentation-specific.
> With Vulkan presentation: gates 1–9 all pass, `omni.hydra.pxr-1.2.4` creates the
> engine, **Pixar Storm renders** — confirmed on Intel Iris Xe (i5-1135G7 laptop):
> **104 FPS, 9.61 ms frame time**, mesh + transform gizmos + camera live, Renderer menu
> = "Pixar Storm", 404 MiB GPU / 1.0 GiB process memory. Zero Ghost code involved —
> pure Kit + registry self-provisioning + Vulkan presentation.
>
> **Consequence:** the viewport path for non-NVIDIA hardware exists in the shipped
> product and works when the presentation backend is Vulkan. Next: (1) replicate on
> the AMD 7800 XT desktop (spoof disabled + vulkan flag), (2) fork the Isaac app file
> (`isaacsim.exp.hydra.kit` — full Isaac deps + pxr viewport) for the MVP,
> (3) Route A/B (SceneRenderer/legacy-engine + later hdCycles) becomes the
> performance/feature upgrade path, not the gate.

> **🔴 BREAKTHROUGH — 2026-09-02: THE PXR PATH SELF-PROVISIONS AND SELF-SELECTS.**
> User launched `kit/omni.app.hydra.bat` (the shipped "Hydra Viewport Only" launcher):
> 1. Kit **auto-downloaded the entire pxr stack from the live registry** (`omni.kit.viewport.pxr-104.0.2`, `omni.hydra.pxr.settings-1.0.8`, `omni.kit.viewport.bundle-104.0.1` + deps — via `omni.kit.registry.nucleus`, NVIDIA CloudFront still serving).
> 2. **Compatibility mode triggered automatically** on non-NVIDIA hardware ("RT-capable GPU not found").
> 3. The engine manager **auto-selected the pxr engine by name** (`createHydraEngine… type: pxr`).
> 4. **`omni.hydra.pxr-1.2.4` — the "deprecated" extension — loaded and started.**
> 5. Kit's UI **registered "Pixar Storm" as the active renderer** with its full settings hierarchy; app reached `app ready` with UI alive.
>
> Verified on TWO machines: Intel Iris Xe laptop (no spoof) and AMD 7800 XT desktop
> (line-by-line identical behavior once no NVIDIA GPU is detected).
>
> **Sole remaining blocker — one check, one DLL:**
> `omni.hydra.pxr.plugin.dll` (402 KB), string at file offset **0x40C60**:
> `"D3D12<->OGL interop is not supported on non-NV GPUs in compatibility mode yet!"`
> (the "yet" is NVIDIA's own). String table maps the full init check sequence:
> Kit Renderer → deviceIndex → carb::graphics::Device → DeviceGroup → **D3D12↔OGL interop** → GL interop.
> The plugin **statically links the complete Pixar stack** (`usd_hd`, `usd_hdx`,
> `usd_usdImaging`, `usd_garch`, `usd_glf`, `usd_hgi` incl. `CreatePlatformDefaultHgi`,
> GL API wrappers) — stock Storm, fully armed, one `if`-statement short of pixels.
>
> **Next action:** Binary Ninja on `omni.hydra.pxr.plugin.dll` → xref string @0x40C60 →
> identify the gate condition → patch vendor gate / satisfy capability / CPU-copy fallback.
>
> ### GATE FULLY DECODED (Binja, constructor @0x18000c0f0, 2026-09-02)
>
> The PxrHydraEngine constructor walks a 9-gate ladder (line numbers = PxrHydraEngine.cpp):
> GpuFoundation (0x72) → ResourceManager (0x7a) → AppWindow (0x91) → IRenderer (0x8c) →
> deviceIndex (0xa0) → carb::graphics::Device (0xa8) → DeviceGroup (0xae) →
> **GATE 8 (0xbc) — THE VENDOR/INTEROP GATE** → GLInterop acquisition (0xdc).
> Gates 1–7 PASS on both test machines. The exact logic at ~0x18000ca6e:
> ```c
> if (vendorId == 0x10DE)                    // NVIDIA PCI vendor ID
>     goto success;
> else if (Graphics->vFunc_0() != 0)         // arg1[9] = acquired "carb::graphics::Graphics"
>     goto success;                          //   no-arg capability query; returns 0 on
> else                                       //   non-NV D3D12 (WGL_NV_DX_interop2 absent)
>     log "D3D12<->OGL interop ... not supported on non-NV ... yet!"
> ```
> Success path: queries device name via Graphics vFunc_13/vFunc_11 (0x100-byte props
> struct → var_1b8), parses driver version (NVIDIA bitfield format; gracefully zeroes
> when vendor != 0x10DE), stores name+version, then **GATE 9: acquires
> `carb::glinterop::GLInterop`** (arg1[0xb]) — null → "GL interop is not available" (0xdc).
> Past gate 9: enumerates HdRendererPluginRegistry names (the "Pixar Storm" list!),
> publishes `/pxr/renderers`, `/pxr/rendermode` (default from data_18003ee40),
> `/pxr/asyncsupported`, `/pxr/glContext/timeout|wait`, registers preBeginFrame handler.
>
> **Three moves, cheapest first:**
> 1. FREE: force Vulkan renderer core (`--/app/vulkan=true`-style flag; app.vulkan
>    setting exists per rtx extension.toml filter). Graphics API → Vulkan changes the
>    interop question: GL↔Vulkan via memory objects EXISTS on Intel/AMD → vFunc_0 may
>    legitimately return 1. The laptop/desktop test logs showed `Graphics API: D3D12`.
> 2. PATCH (surgical): at 0x18000ca74–0x18000ca7b — `call [rax]; test eax,eax;
>    jne success` → make the jump unconditional (`jne`→`jmp`). Gates 8 passes
>    regardless of query result; call still executes (no skipped side effects).
> 3. PATCH (identity): change the `cmp …, 0x10DE` immediate at ~0x18000ca6e to the
>    real vendor (0x8086 Intel / 0x1002 AMD). Inner version-parse check
>    (`var_b8==0 || vendor!=0x10DE → zeros`) handles non-NV gracefully — no crash.
> After gate 8 passes: watch for GATE 9's message ("GL interop is not available")
> — next target; check kit plugins for a carb.glinterop provider DLL.
>
> Root-cause hypothesis for the check: Storm renders via OpenGL (hgiGL), Kit's
> presentation runs D3D12 on the test machines, and the zero-copy bridge is
> `WGL_NV_DX_interop2` — an NVIDIA-proprietary extension absent on Intel/AMD GL
> drivers. The "yet" implies NVIDIA considered supporting it. Angles: force Vulkan
> renderer core (different interop path), patch the gate + CPU-copy fallback, or
> provide the interop entry points.

> **Status: RECON COMPLETE (2026-08-31) — idea VALIDATED, viable path identified.**
> Origin: user's idea — "make our own nrend": when Isaac loads the RTX renderer,
> redirect to an open-source renderer that fulfills Isaac's renderer contract.
> Full install sweep performed. See RECON RESULTS below.
>
> **This plan REPLACES `OPTIX_RTX_CORE_WORSTCASE_PLAN.md` as the local endgame.**
> Legally clean (no bypass — a different renderer), portfolio-grade.

## CONFIRMED ARCHITECTURE (all evidence from the install itself)

```
Kit viewport (omni.kit.viewport.window → omni.kit.widget.viewport impl/texture.py)
  reads /renderer/active, candidate list ["rtx", "iray", "pxr", "index"]
  resolves each name → extension "omni.hydra.{name}" + /renderer/enabled gate
    └─ engine extension loads → registers Hydra engine by NAME with UsdManager
        └─ engine creates/uses a Hydra render delegate (Hydra 2.0, USD 25.11)
            └─ pxr engine: stock USD delegates (hdStorm/hdCycles via plugInfo registry)
               rtx engine: carb::scenerenderer::SceneRenderer → nrend.dll (OptiX 8.1)
```

**Public evidence chain:**
1. `omni.kit.widget.viewport-109.2.0/impl/texture.py:566` — `active = self.__settings.get("/renderer/active")`; hardcoded `renderer_list = ["rtx", "iray", "pxr", "index"]`; each maps to extension `f"omni.hydra.{renderer}"`; gated by `/renderer/enabled` (comma list). **A "pxr" slot exists in the shipped selector.**
2. `kit/dev/include/omni/usd/UsdManager.h` — **public API**: `registerHydraEngineFactory(const char* name, IHydraEngineFactoryPtr factory)` ("Used by IHydraEngines at load/unload to register their factory class"), `attachAllHydraEngines()` (runs at startup, picks up ALL registered factories), `releaseAllHydraEngines()`.
3. `kit/dev/include/omni/usd/UsdContext.h` — `setDefaultHydraEngine(name)` ("for instance, 'rtx'"), `createViewport(hydraEngineName, ...)`, `addHydraSceneDelegate(name, hydraEngine, ...)`, `addHydraEngine(uid, defer)`.
4. `kit/apps/omni.app.hydra.kit` — **SHIPS INSIDE ISAAC SIM 6.0**: complete Kit app *"Kit with OpenUsd Hydra Viewport Only"* with `renderer.enabled='pxr'`, `renderer.active='pxr'`, deps `omni.kit.viewport.pxr` + `omni.hydra.pxr.settings`, **zero omni.hydra.rtx / nrend / OptiX**. NVIDIA's own proof that Kit 106 does a non-RTX viewport.
5. `omni.hydra.rtx-1.0.3/config/extension.toml` — self-describes as "exposes a SceneRenderer plugin as a Usd/Hydra RenderDelegate"; `carb.scenerenderer-rtx.plugin` = the RTX SceneRenderer impl.
6. Engine factories are exported C symbols: `rtx.hydra.dll!CreateRtxHydraEngine(WithFlags)`, `legacy.hydra.dll!CreateLegacyHydraEngine`; called by `omni.hydra.rtx.plugin.dll` (and `usdTestViewer.dylib.dll` which drives BOTH engines).
7. `legacy.hydra.dll` bridges `HdSceneDelegate*` ↔ `carb::scenerenderer::SceneRenderer*` (same signatures) — both shipped engines are SceneRenderer-bound; there is NO stock-delegate engine in Isaac's cache.
8. USD pinned: **USD 25.11** (mangled `pxrInternal_v0_25_11` in all USD-linked DLLs).
9. Kit ships the FULL open-source USD/Hydra stack in `omni.usd.libs/bin/usd/`: `hd`, `hdSt`, `hdStorm.dll`, `hdsi`, `hdx`, `hdGp`, `glf`, `hgiGL`, `sdrGlslfx`.

## VERDICT — viable, with two routes

### ROUTE 1 (shortest): pxr engine + stock delegate — config + two extensions
1. Obtain `omni.kit.viewport.pxr` + `omni.hydra.pxr.settings` from the **Kit SDK registry** (via [kit-app-template](https://github.com/NVIDIA-Omniverse/kit-app-template) tooling — extensions are not individually downloadable; confirmed absent from both local install caches).
2. Fork `apps/isaacsim.exp.full.kit` → `isaacsim.exp.hydra.kit`: same Isaac deps, viewport section swapped for the pxr pair (copy pattern from `omni.app.hydra.kit`).
3. Launch with `--/renderer/active=pxr --/renderer/enabled=pxr`. `hdStorm` (already installed) becomes the render delegate → **rasterized Isaac viewport, zero OptiX**.
4. **DEPRECATION CAVEAT (web check, 2026-08-31):** NVIDIA's Kit guide states `omni.hydra.pxr` ("allows using the Pixar Hydra delegates in the Kit viewport") is **deprecated since Kit 106.0 and no longer supported** — which is exactly why it's absent from Isaac 6.0. However: `omni.kit.viewport.pxr` ("make external HydraDelegate renderers and settings available for the Viewport") is **still listed in the Kit 110 guide**, and Isaac 6.0's own `omni.app.hydra.kit` references the viewport.pxr pair WITHOUT the deprecated omni.hydra.pxr — suggesting the engine-registration role may have been folded into the surviving extensions. Unproven either way; T1/T2 settles it. If the stock pxr engine is truly dead in 106, Route 2's hdCycles becomes the primary (it needs only an external-delegate entry path, which viewport.pxr explicitly provides in Kit 107/110).
5. GL context: **resolved down to wiring** — the complete, self-sufficient GL stack ships in `omni.usd.libs/bin/`:
   - `usd_garch.dll` imports the **full WGL lifecycle** (`wglCreateContext`, `wglMakeCurrent`, `wglGetCurrentContext/DC`, `wglDeleteContext`, `ChoosePixelFormat`, `SetPixelFormat`, `SwapBuffers`) **plus `CreateWindowExA`** — USD's platform layer can create its own hidden-window GL context from nothing (this is how usdview works on Windows with no external windowing).
   - `usd_hgiGL.dll` (HgiGL backend, 643 KB) present, registered in `usd/hgiGL/resources/plugInfo.json` as `HgiGL` base `Hgi`, `LibraryPath: ../../usd_hgiGL.dll`.
   - `hdStorm.dll` registered via the **standard `HdRendererPlugin` registry** (`HdStormRendererPlugin`, `displayName: "GL"`, priority 0) — the exact mechanism the pxr engine consumes.
   - `usd_glf.dll` contains the `GlfGLContextRegistry`/`GlfGLContextScopeHolder` context-management machinery (26 GlfGLContext refs).
   - `usd_hgiInterop.dll` present — USD's cross-Hgi frame handoff (GL output → Kit's Vulkan compositor path).
   - `kit/kernel/plugins/carb.windowing-glfw.plugin.dll` imports **opengl32.dll** directly (GLFW = second independent GL context provider).
   Only the *wiring inside the missing `omni.kit.viewport.pxr` extension* remains unverified — but every component it could possibly need is present and self-sufficient.

### ROUTE 2 (the prize): pxr engine + hdCycles — HIP RT ray tracing on the 7800 XT
- Build `blender/cycles` as a Hydra render delegate against **USD 25.11** with `WITH_HYDRA` + HIP RT (RDNA2+/Windows supported; 7800 XT = RDNA3). Drop the delegate plugin into the USD plugin path — the pxr engine consumes it via the standard registry.
- OIDN denoising ships inside Cycles → **the OIDN bridge plan becomes unnecessary**.
- MDL gap: Isaac scenes use MDL; Cycles won't read it. v1 = flat materials, correct geometry/lights/cameras/animation. Later: OmniPBR→Cycles node translation.

### ROUTE 3 (fallback, most work): custom engine
- `IHydraEngine`/`IHydraEngineFactory` are fwd-declared but **not defined** in the shipped SDK — a from-scratch engine needs vtable reversal from `omni.usd.dll`/`rtx.hydra.dll` (bounded: one class + carb-style factory; `IHydraEngineFactoryPtr = carb::ObjectPtr<...>` suggests C-struct function tables).
- `carb::scenerenderer::SceneRenderer` interface (nrend's contract) exists in binaries (`MaterialReference`, `LightLinkType`, `LightEmissionShape`) but **no headers ship** — reversal required. Not needed for Routes 1–2.

## TEST LADDER (next sessions, in order)

- [ ] T1 (5 min): launch kit headless with `--/renderer/active=pxr --/renderer/enabled=pxr` and read the log — the extension manager will name exactly what's missing.
- [ ] T2: download Kit 106 base (free), extract `omni.kit.viewport.pxr` + `omni.hydra.pxr.settings`, drop into `extscache`, retry T1.
- [ ] T3: fork the app file, boot Isaac with pxr viewport on an empty stage. GL context question answered here.
- [ ] T4: load a robot USD, confirm geometry/lights/animation render (Storm raster).
- [ ] T5: build hdCycles vs USD 25.11 + HIP RT; register as delegate; swap in.
- [ ] T6: MDL translation pass for OmniPBR-family materials.

## Risks

| Risk | Mitigation |
|---|---|
| ~~GL context unavailable → Storm dead~~ | **Resolved down to wiring**: full WGL lifecycle verified in `usd_garch.dll` (incl. own hidden window via CreateWindowExA), HgiGL + GlfGLContext registry + hgiInterop + GLFW(opengl32) all present. Only the pxr extension's internal wiring unverified. |
| Kit 106 pxr exts unavailable (Omniverse shutdown fallout) | Kit SDK downloads still public; worst case Route 3 vtable reversal |
| Cycles vs USD 25.11 ABI mismatch | Cycles main tracks recent USD; pin a Blender 5.x-era cycles tag |
| MDL materials render flat | Accepted for v1; incremental translation |
| Isaac UI assumes rtx engine (picking, sensors) | `viewport_api.hydra_engine` checks are string-based; most features degrade gracefully; Replicator AOVs later |

