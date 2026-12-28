# OptiX 9.x / Isaac Sim 7 (ovrtx) — Research Notes and Draft Plan

> **Document status:** PLANNED - Research notes and draft implementation plan for OptiX 9.x support in Ghost; not implemented. See [status convention](../../README.md#document-status-convention).

**Date:** 2026-12-25 · **Updated:** 2026-12-28
**Scope:** What changed between Isaac Sim 6.x and 7.0, what OptiX 9.x adds at the ABI/API level, how ovrtx differs from the former Kit layers, a review of the current OptiX backends for error-proofing, an assessment of a direct PTX → SPIR-V path, a phased plan to add OptiX 9.x support to Ghost across RDNA 2 (best-effort), RDNA 3, RDNA 3.5 and RDNA 4, and a runtime fixes backlog (Newton/Warp graph replay on Windows ROCm, `GHOST_TRACE` hot-path and correctness fixes, live monitoring dashboard).

---

## 1. Isaac Sim 6 → 7: the fundamental changes

### 1.1 Release status

- Isaac Sim 7 is **alpha only** right now: `v7.0.0a1` (2026-09-18), `v7.0.0a2` (2026-12-23). Docs mark it "for evaluation, APIs and packages can change".
- Roadmap: Alpha 1 physics foundation → Alpha 2 sensors + rendering → Alpha 3 SIL/data-gen → Alpha 4 authoring/teleoperation → Alpha 5 full UI → Alpha 6 full experience → 7.0.0 final. Kit-based Isaac Sim 6.x stays the production path until then.
- Platform change: **Windows 11 x64 only** (Windows 10 dropped), Ubuntu 24.04 / 26.04, Python **3.12**.
- Requirements now list GPU min RTX 4080 / 16 GB (ideal RTX PRO 6000 Blackwell) and an **R595-branch NVIDIA driver** (Windows and Linux). ovrtx driver table lists R570 / R580 / R595 branches; feature matrix starts at **Turing (7.5)**: DLSS-RR yes, OptiX Denoiser yes, SER no, OMM no, Motion BVH no. Ada adds SER (DX12), OMM, Motion BVH (Vulkan); Blackwell RTX Pro adds DLSS FG.

### 1.2 Kit is gone → standalone libraries

Isaac Sim 7 replaces the Kit application + extensions with **standalone Python/C/C++ libraries** ("Isaac Sim libraries"). No `.kit` app, no extension hosting.

New architecture (from the 7.0.0a2 docs):

| Area | Libraries |
|---|---|
| Host / app | `isaacsim-application`, `isaacsim-application-runtime` (Electron), `isaacsim-client`, `isaacsim-common` (arrays, **CUDA driver access**, OVStage contracts), `isaacsim-context`, `isaacsim-simulation`, `isaacsim-server-simulation`, `isaacsim-transport-grpc`, `isaacsim-viewer`, `isaacsim-viewports`, `isaacsim-performance`, `isaacsim-deprecated` |
| Physics | `isaacsim-physics` (backend-neutral), `isaacsim-physics-engines`, `isaacsim-physics-engines-physx` (OvPhysX provider), `isaacsim-physics-engines-newton` |
| Rendering | `isaacsim-rendering` (renderer participant, `ProviderConfig`), `isaacsim-rendering-full-rtx` (RTX via **ovrtx**), `isaacsim-rendering-lite-gl`, `isaacsim-rendering-lite-vk` |
| Sensors | `isaacsim-sensors-interfaces/-models/-outputs/-participant/-physics/-rendered` + schemas |
| USD / scene | `isaacsim-usd` (OpenUSD + **OVStage** adapters), `isaacsim-asset`, `isaacsim-robot-schema`, `isaacsim-robot-motion` |

Key concepts:
- **Simulation participants** (`make_physics()`, `make_renderer()`, `make_participant()`) attach to the simulation.
- **Physics engine switchable at runtime**: `PhysicsManager.switch_physics_engine()` → PhysX or Newton.
- **Renderer is a provider**: `RendererConfig.provider_config` names a library implementing the **OVRTX C ABI**:
  - `isaacsim.rendering.full.rtx` → RTX renderer from **ovrtx** (`pip install "isaacsim-rendering[full-rtx]"`; loads `libovrtx-dynamic`, overridable via `ISAACSIM_FULL_RTX_LIBRARY`). All camera outputs & annotators, RTX real-time + path tracing, lidar/radar/acoustic sensors. Frame memory: host or **CUDA**. First use compiles shaders (up to ~5 min).
  - `isaacsim.rendering.lite.gl` / `lite.vk` → lightweight rasterizers (color+depth only; GL uses 4x MSAA, VK needs Vulkan 1.3 and has MDL SDK + GI/shadow/reflection switches; "need no CUDA interop", "skip RTX's first-use shader compilation"). Windows GPU rendering for lite.vk is "not qualified".
- **ovstage** owns the runtime scene; **ovsensors** provides sensor providers.
- **Kit-only workflows not yet in alpha 2**: scene authoring & robot rigging, SDG, SIL testing. Alpha 2 supports physics + physics sensors (IMU, joint state, contact), rendered sensors, RTX + lite rendering, viewports/viewer. Migration audit tools (`audit_isaac_sim_6_0.py`, `audit_isaac_sim_7_0.py`) exist to inventory Kit-based projects.

### 1.3 ovrtx (the new RTX runtime)

- `NVIDIA-Omniverse/ovrtx` — C and Python library exposing **Omniverse RTX** ("the RTX camera renderer"); repo started Dec 2025, versions reached **0.7.0** (2026-11-12). Uses `ovstage` since 0.4 (deprecated renderer-owned scene APIs remain for compatibility).
- Render modes (`omni:rtx:rendermode`): `RealTimePathTracing` (default), `PathTracing`, `MinimalRendering`.
- Changelog mentions: **OptiX denoiser** buffers/initialization, DLSS Ray Reconstruction (also on Linux via DLSS-NR), DLSS-NGX features, CUDA frame memory, per-architecture feature table (SER/OMM/Motion BVH gated by GPU capability).
- Isaac Lab uses it Kit-less as `renderer=ovrtx` (extra `ovrtx`), and separately has `renderer=newton_optix` (hardware ray traced Newton renderer) which **explicitly requires OptiX 9.1**: on older drivers importing fails with `ImportError: Unsupported ABI version`. → strong indicator that the OptiX-using parts of the Isaac Sim 7 / Isaac Lab stack (e.g. `newton_optix`, the OptiX denoiser slots) sit on the **OptiX 9.1 ABI**; the RTX renderer's own traversal runs through Vulkan KHR RT.
- Driver floor R595 matches OptiX 9.1's "requires R590 driver or newer".

### 1.4 Implications for Ghost

- The Kit-era shimming (extension carpet-bombing, `rtx.hydra.dll`, the RTX plugin stack, `rtx.optixdenoising*.plugin.dll`) is replaced by **ovrtx + ovstage + ovsensors wheels/libraries** running in a Python 3.12 process (or C/C++ SDK). Identity/API shims still apply (CUDA driver/runtime, OptiX where used, NGX, nvml/nvapi, CUDA↔Vulkan interop), but the host process, DLL set and load order change.
- **Correction to earlier recon notes:** the RTX renderers trace rays through **Vulkan KHR ray tracing** (`VK_KHR_acceleration_structure` + ray query / ray tracing pipeline). `nrend.dll` was the historical **NuRec / NRE** renderer, not the Isaac Sim RTX renderer; the earlier `nrend → Slang → NVRTC → PTX → OptiX 8.1` description belongs to that historical path only.
- `isaacsim-common` advertises CUDA driver access → direct cu* calls remain in the stack.
- Keep Turing (SM 7.5) compatibility profile: it matches ovrtx's minimum supported feature set (DLSS-RR + OptiX Denoiser, no SER/OMM/FG). The driver string reported to apps likely needs to move to an **R595-series driver** to satisfy Isaac Sim 7's requirement text.
- `lite.vk` / `lite.gl` renderers are raster paths needing no CUDA interop — useful as a zero-Ghost fallback and as a comparison baseline.

### 1.5 ovrtx vs the former Kit layers — what exactly changed

| Aspect | Isaac Sim 6.x (Kit-based) | Isaac Sim 7.x (isaacsim libraries + ovrtx) | Ghost impact |
|---|---|---|---|
| Host process | `kit.exe` from a `.kit` app file (`isaacsim.exp.*.kit`); extensions resolved from `extscache/` (Omniverse extension registry downloads) | `python.exe` (Python 3.12) or a C/C++ SDK app; `isaacsim-application` / `-application-runtime` (Electron) for GUI | DLL deployment moves from Kit app/extension folders to Python venv / wheel directories; the process to target is Python, not Kit |
| Rendering stack | `omni.hydra.rtx` extension → `rtx.hydra.dll` (`RtxHydraEngine`) → `carb.scenerenderer-rtx.plugin.dll` (SceneRenderer provider); the RTX renderers trace through **Vulkan KHR ray tracing**. `rtx.optixdenoising*.plugin.dll` supplies denoiser slots; `legacy.hydra.dll` alternative. `nrend.dll` (Slang → CUDA → NVRTC → PTX → OptiX 8.x) was the separate historical **NuRec / NRE** renderer, not the Isaac Sim RTX renderer | `isaacsim-rendering` renderer participant + a provider library implementing the **OVRTX C ABI**: `isaacsim.rendering.full.rtx` = **ovrtx** runtime (`libovrtx-dynamic`); optional `isaacsim.rendering.lite.gl` (OpenGL) and `isaacsim.rendering.lite.vk` (Vulkan 1.3 raster) | The Hydra/extension graph is replaced by one runtime loaded through `ProviderConfig`; the RTX renderer's Vulkan KHR RT path continues; recon must find what ovrtx loads internally (vulkan-1, nvcuda, cudart, nvngx, nvml, nvoptix for OptiX-feature components, …) — not yet captured |
| Scene ownership | Hydra / Fabric scene delegate + Kit USD runtime (`omni.usd.libs`) | **ovstage** runtime scene (owned jointly with the renderer; renderer-owned scene APIs deprecated since ovrtx 0.4); `ovsensors` for sensors | USD/Hydra hooks no longer relevant; CUDA interop and Vulkan RT capability remain the primary shim surface (OptiX only for components that actually call it) |
| Config surface | `.kit` app settings: `/renderer/active`, `/app/vulkan=true`, `/omni/rtx/nre/*`; extension toml; command-line `--/…` overrides | `RendererConfig.provider_config = RtxConfig()`; per-RenderProduct `omni:rtx:rendermode` (`RealTimePathTracing`, `PathTracing`, `MinimalRendering`); `ISAACSIM_FULL_RTX_LIBRARY` override; Python API | No Kit settings to spoof or probe; render modes are the new parameters to cover in the test matrix |
| Other NVIDIA components | `omni.gpu_foundation` bundle: NVML, NVAPI, cupti, `slang.dll` in deps, `nvidia-smi`, `nvcuvid`; `omni.physx`; `carb.cudainterop.plugin.dll`; `carb.graphics-vulkan.plugin.dll` | `isaacsim-common` (CUDA driver access, shared-library loading), `isaacsim-physics-engines-physx` (OvPhysX) or `-newton`, ovrtx's own CUDA/NGX/OptiX denoiser usage, `ovsensors` | CUDA driver/runtime shims, NGX proxy, interop and identity stubs remain needed but the exact component set must be re-captured |
| Physics | `omni.physx` extension (PhysX), Newton via separate extension | `isaacsim-physics` backend-neutral API; engine chosen at runtime (`PhysicsManager.switch_physics_engine()` → PhysX/OvPhysX or Newton); physics sensors (IMU, joint state, contact) | PhysX test ladder unchanged in principle; Newton path more first-class |
| Packaging / OS | Standalone archive + `isaacsim` pip packages; Windows 10/11, Ubuntu 22.04/24.04 | PyPI wheels (Python 3.12) / C/C++ SDK; **Windows 11 x64 only**, Ubuntu 24.04/26.04 | Windows 10 support ends; Ghost's Windows stack already targets 11 |
| Alpha scope | Complete app | Alpha 2: physics, physics + rendered sensors, RTX + lite rendering, viewport; authoring/SDG/SIL arrive in later alphas | Keep Isaac Sim 6.x (ABI 87) and 7.x (expected ABI 105/118) paths alive in parallel |

### 1.6 ovrtx 0.7.0 Windows wheel — static analysis (2026-12-27)

Static-only inspection of the published Windows wheels on the Intel laptop (nothing executed): `ovrtx-0.7.0.1794596436-py3-none-win_amd64.whl` (1,463,486,066 bytes; SHA-256 `fc540749…4170b`, matches the `pypi.nvidia.com` simple index) and `ovstage-0.4.0.1794520352-py3-none-win_amd64.whl` (37,822,368 bytes; SHA-256 `c611727f…d4ab`). Extracted ovrtx contents: 4,722 entries, 2.36 GB. This resolves open question 6 and confirms the RTX renderer's Vulkan RT path is still present in 0.7.0.

**Vulkan RT renderer — present, main path (confirms §1.3 / §1.4 correction).**

- `ovrtx/bin/plugins/rtx/ovrtx.dylib.dll` (21.4 MB, "OVRTX renderer runtime", version `0.7.0+mr.0.0f2886e1.local`): strings `OVRTX_CONFIG_USE_VULKAN was removed; public OVRTX uses Vulkan on Windows`, `/app/useVulkan`, `carb.graphics-vulkan.plugin`, `Failed to start Vulkan before loading client plugins`, `vkCreateWin32SurfaceKHR`, `createRTXRenderer`, `RTX RayTracing Shader Groups`, `RTX RayTracing Pipelines`, `RTX RayTracing Shaders`, `carb::renderer::SceneRenderer`. The changelog's breaking change agrees: "Public OVRTX packages now use Vulkan exclusively on Windows" (the `RendererConfig.use_vulkan` field / `OVRTX_CONFIG_USE_VULKAN` API were removed).
- `ovrtx/bin/plugins/gpu.foundation/carb.graphics-vulkan.plugin.dll` (0.6 MB) is the Vulkan implementation of `carb::graphics` and carries the RT API surface: dynamic `vulkan-1.dll` (`vkGetInstanceProcAddr`); extension names `VK_KHR_acceleration_structure`, `VK_KHR_ray_tracing_pipeline`, `VK_KHR_ray_query`, `VK_KHR_deferred_host_operations`, `VK_KHR_pipeline_library`, `VK_KHR_external_memory_win32` / `external_semaphore_win32`, legacy `VK_NV_ray_tracing` with `VK_NV_ray_tracing_motion_blur`, `VK_NV_ray_tracing_invocation_reorder`, `VK_NV_ray_tracing_validation`; entry points `vkCreateAccelerationStructureKHR`, `vkDestroyAccelerationStructureKHR`, `vkCmdBuildAccelerationStructuresKHR`, `vkCmdBuildAccelerationStructuresIndirectKHR`, `vkGetAccelerationStructureBuildSizesKHR`, `vkGetAccelerationStructureDeviceAddressKHR`, `vkCmdCopyAccelerationStructureKHR`, `vkCmdTraceRaysKHR`, `vkCmdTraceRaysIndirectKHR`, `vkCreateRayTracingPipelinesKHR`, `vkGetRayTracingShaderGroupHandlesKHR`, `vkGetRayTracingCaptureReplayShaderGroupHandlesKHR`, plus the NV family (`vkCreateAccelerationStructureNV`, `vkBindAccelerationStructureMemoryNV`, `vkCmdBuildAccelerationStructureNV`, `vkCmdTraceRaysNV`, `vkCreateRayTracingPipelinesNV`, …). Source-path strings: `rendering/source/plugins/carb.graphics-vulkan/AccelerationStructureVulkan.cpp`; diagnostic string "Vulkan Ray Tracing currently only supports AccelStructInstanceDescLayout::eElementArray"; `vkCmdCuLaunchKernelNVX` present.
- `carb.scenerenderer-rtx.plugin.dll` (1.8 MB, `SceneRendererRTX` provider) and `rtx.raytracing.plugin.dll` (2.3 MB: `rtx/raytracing/*.rgs.hlsl`, Gbuffer/PathTracing/Caustics/AO, `RtContext.h`) are the RTX renderer plugins; they go through the `carb::graphics` abstraction and contain no direct Vulkan entry points — those live in `carb.graphics-vulkan.plugin.dll`.
- Shader cache: `ovrtx/bin/cache/shadercache/vulkan/rtx` holds 1,406 `.v` shader modules (371.5 MB) + 320 `.v.l` (114.1 MB) + `.desc` metadata (`ShaderDb Disk Cache version 1.81`, `slang-2026.5.2`); `.v` = 56-byte header + zlib-compressed SPIR-V. All 40 sampled `.v` files inflate to SPIR-V magic `03 02 23 07`; 28/40 declare `SPV_KHR_ray_tracing`, 5/40 `SPV_NV_ray_tracing_motion_blur`; the largest inflates to 69.6 MB SPIR-V. Only a `vulkan` shadercache tree exists (plus 77 small `gpu_foundation` entries). `VkLayer_khronos_validation.dll` (28.1 MB) ships for debug validation.

**OptiX components — present, but not the RTX ray-tracing path.**

- `plugins/rtx/rtx.optixdenoising.plugin.dll` (0.3 MB): OptiX Denoiser (`OptixDenoiserContext.cpp`, `nvoptix.dll`, `optixQueryFunctionTable`, `optixDenoiser*`); `carb.scenerenderer-rtx` also mentions "Force-disabling OptiX temporal denoising due to a driver bug in drivers before %3u.%02u." → denoiser slot only.
- `plugins/gpu.foundation/carb.graphics-optix.plugin.dll` (0.2 MB): "NVIDIA CUDA/OptiX graphics provider" (`nvcuda.dll`) — an alternate `carb::graphics` provider, not the default public Windows OVRTX path.
- `plugins/rtx/nrend.dll` (331.8 MB): the **NuRec / NRE neural renderer**, still shipped inside 0.7.0 as an RTX-side component — **not** the RTX scene renderer. Evidence: build paths `…\nrend\nre\libs\nrend\…` (NRE), `neural-graphics-primitives/nerf_network.h`, `NRESHGaussianModel`, `GUTRenderer` splat render mode, `tiny-cuda-nn` (~5,200 strings), `cudaRtcKernel.cpp` (NVRTC), `SlangRTC` / `nrend.slang`; exports `nrend::INRenderer` (`create`, `destroy`, `prepareScene`, `render`, `renderBackward`, `setDeviceAllocator`, `setRTCIncludeDirectory`, `setRTCCacheDirectory`, …); PE imports `nvcuda.dll` (16 funcs); dynamically loads `nvoptix.dll` and contains OptiX API/device-code symbols (`optixQueryFunctionTable`, `optixDeviceContextCreate`, `optixModuleCreate`, `optixPipelineCreate`, `optixLaunch`, `optixTrace`, …). Loaded by `rtx.hydra.dll` (`NuRecFieldAsset.cpp` → `nrend::INRenderer::create` / `render`, `nrendLogCallback`), `rtx.scenedb.plugin.dll` (`NuRecVolume.cpp`, `createNuRecRenderer`, `nrend.dll`) and `rtx.postprocessing.plugin.dll` (`NuRecDeviceMemoryAllocator`, `NRend CudaInterop`, `NRend ResourceManager`).
  - `nrend.dll` also contains `SPV_KHR_ray_tracing`, `SPV_KHR_ray_query`, `RayQuery`, `DispatchRays`, `Vulkan`, `D3D12` strings — these come from its embedded Slang compiler/headers (`SlangRTC`, ~9,500 Slang strings; Slang carries SPIR-V/DXIL/CUDA target names). `nrend.dll` imports no `vulkan-1.dll` and contains none of the `vk*` ray-tracing entry points → it does **not** implement a Vulkan KHR RT path; do not read its OptiX + SPIR-V strings as "nrend does both".
- DLSS/NGX present: `nvngx_dlss.dll` (56.2 MB), `nvngx_dlssd.dll` (46.1 MB), `nvngx_dlssg.dll` (7.2 MB), `nvngx_dlssnr.dll` (158.2 MB); `nvrtc64_120_0.dll`, `nvrtc-builtins64_128.dll`; `gpu.foundation/cudart64_12.dll` (0.6 MB) + `cupti64_2025.1.0.dll` (4.3 MB) for CUDA interop; `gpu.foundation/carb.cudainterop.plugin.dll`. Neither `nvoptix.dll` nor `nvcuda.dll` is bundled (system driver; loaded dynamically by the OptiX denoiser / nrend / carb.graphics-optix).

**Takeaway for Ghost:** the RTX renderer still needs the Vulkan RT layer translation from §3/§4 (Vulkan KHR RT + `VK_NV_*` bits) — not OptiX. OptiX 9.x work applies to the OptiX denoiser slot, the `newton_optix` renderer, and (if NuRec assets are used) the `nrend.dll` NuRec renderer.

### 1.7 newton_optix — what it actually is (Isaac Lab 3.1.0 / Newton 1.9.0, static analysis 2026-12-27)

Static inspection of the published PyPI wheels (`isaaclab==3.1.0`, `newton==1.9.0`, `warp-optix==0.3.3`, `pyoptix==9.1.2`; latest `warp-optix==0.4.0` / `pyoptix==9.1.5` also checked) — nothing installed or executed.

**It is not a separate renderer binary or wheel.** `newton_optix` is Isaac Lab's renderer type that selects Newton's own `SensorCamera(..., backend="optix")` / `RenderContext(backend="optix")`. The OptiX engine is **`warp-optix` + `pyoptix` (OptiX 9.1.0, ABI 118)**.

**Dependency chain**

- `isaaclab[optix]` → `newton[optix]` (base pin `newton==1.9.0`) → Newton's `optix` extra → `warp-optix~=0.3.2` (resolves **0.3.3**) → **`pyoptix==9.1.2`** (Python 3.12; win_amd64 / Linux x86_64 / aarch64; built against `NVIDIA/optix-dev` tag **v9.1.0**, `OPTIX_VERSION 90100`).
- `warp-optix 0.3.3` bundles OptiX 9.1.0 headers (`optix.h` `OPTIX_VERSION 90100`; `optix_function_table.h` `OPTIX_ABI_VERSION 118`) and `warp_optix_builtins.h`; ships `_ext.cp312-win_amd64.pyd` (supplemental binding: missing OptiX 9.1 enums/ops, module-compile-metadata sync) and `_dlss.cp312-win_amd64.pyd` (DLSS RR bindings, separate extension).
- `pyoptix 9.1.2` = `optix/_optix.cp312-win_amd64.pyd` (nanobind, 0.44 MB). Import runs `cudaFree(0)` + `optixInit()` → loads `nvoptix.dll` → `optixQueryFunctionTable(OPTIX_ABI_VERSION=118, 0, 0, 0, &table, sizeof table)`. Error string `Unsupported ABI version` matches the pre-R590 `ImportError: Unsupported ABI version` in Isaac Lab docs.
- Latest `warp-optix 0.4.0` requires `pyoptix==9.1.5` (same OptiX 9.1.0 / ABI 118); Isaac Lab 3.1's `warp-optix~=0.3.2` pin selects 0.3.3 + 9.1.2.

**What Isaac Lab adds on top**

- `isaaclab_newton/renderers/newton_warp_renderer_cfg.py`: `class NewtonOptixRendererCfg(NewtonWarpRendererCfg)` only sets `renderer_type = "newton_optix"`; inherits every setting (`enable_textures`, `enable_shadows`, `enable_ambient_lighting`, `enable_backface_culling`, `max_distance`, depth clipping, segmentations, tiled 8×8, `kernel_block_dim=64`, …).
- `NewtonWarpRenderer`: `is_graphable = False`; creates `SensorCamera(..., backend="optix")`; per-frame `render()` calls `backend.refit_optix(timestamp)` then launches the render kernel (the `wp.ScopedCapture`/CUDA-graph path is only used for `newton_warp`). `scene_data_provider.py` maps `"newton_optix": (False, True)` (no USD stage, needs Newton model).
- Outputs/settings match Newton Warp: RGB/RGBA/RGB_HDR, albedo, depth, distance_to_camera, distance_to_image_plane, normals, semantic/instance segmentation. No particles, deformable surfaces, Gaussian splats or shape variants; default render order `TILED`.
- Isaac Lab v3.1.0 release notes: 64×64 RGB throughput vs Newton Warp — Franka cabinet 7.3×, Unitree G1 on terrain 7.9×, Kuka-Allegro lift 10× (headline "up to 14×"); rigid-body only. Docs: "OptiX 9.1 needs an NVIDIA driver of the 590 series or newer: with an older driver, importing it fails with `ImportError: Unsupported ABI version`."

**How Newton drives OptiX**

- **Acceleration structures** (`newton/_src/geometry/optix.py`): one instance AS over all worlds (`wo.Accel([wo.instances(...)])`), worlds packed into cells (half-width `extent`, spacing `3.5 * extent`), out-of-cell shapes masked out; meshes → `wo.triangles(...)` AS (`compact=True`), boxes → unit-cube triangle AS, spheres/capsules/cylinders/cones → `wo.aabbs(...)` custom-primitive AS; planes are intersected analytically in-kernel. `bvh_build_shapes(state, backend="optix")` once, `bvh_refit_shapes(...)` per step on the host; no shape variants/Gaussians; shape count < 2^24.
- **Pipelines:** the camera kernel is the raygen program: `wo.Pipeline(kernel, sbt=wo.SbtLayout(hit_groups={"triangles": wo.HitGroup(), "primitives": wo.HitGroup(intersection=intersect)}), max_registers=80, graph_flags=ALLOW_SINGLE_LEVEL_INSTANCING)`. `intersect` is a Warp kernel compiled as an OptiX custom intersection program (`wp.optix_get_instance_id`, `wp.optix_get_object_ray_origin/direction`, `wp.optix_get_ray_tmin`, `wp.optix_report_intersection`).
- **Compile/launch** (`warp_optix/_src/pipeline.py`, `addon.py`, `context.py`): Warp compiles each slot to PTX via `wp.compile_aot_module(..., use_ptx=True)` with include dirs for `warp_optix_builtins.h` + bundled OptiX 9.1 headers → pyoptix `moduleCreate` (`optixModuleCreate`) → `builtinISModuleGet` (triangle IS) → `programGroupCreate` → `pipelineCreate` → stack sizes → SBT → `native.launch` (`optixLaunch`) on the current Warp CUDA context. Device context: `optixDeviceContextCreate` with log callback/validation options. `warp-optix` rejects any launch during CUDA graph capture.
- **Traversal:** `wo.accel_query_ray()` / `accel_query_ray_anyhit()` (`warp_optix/_src/rays.py`) call `wp.optix_traverse(...)` → OptiX 9.1 **`optixTraverse`**, then read the **hit object**: `optixHitObjectIsHit`, `optixHitObjectGetRayTmax`, `optixHitObjectGetHitKind` (+ `optixGetPrimitiveTypeFromHitKind`), `optixHitObjectGetTriangleBarycentrics`, `optixHitObjectGetAttribute`, `optixHitObjectGetInstanceId`, `optixHitObjectGetPrimitiveIndex`, `optixHitObjectGetClusterId`. Newton's `render_optix.py` closest-hit/first-hit functions are ordinary Warp `@wp.func`s run in the raygen kernel after the query — no OptiX closest-hit/any-hit/miss SBT programs are used.
- **Not used by Newton** (available in `warp-optix` only): path tracer/denoiser, DLSS RR (`_dlss`), OptiX 9.1 cluster acceleration structures (`wo.ClusterAccel`, `optixClusterAccel*`), `optixCoopVec*` builtins, motion blur, OptiX closest-hit/any-hit/miss programs.

**Implications for Ghost**

- **ABI 118 at import time is mandatory**: `import optix` / `import warp_optix` calls `optixQueryFunctionTable(118, 0, 0, 0, &table, 480)`; the current "ABI-87 layout for every abiId ≥ 87" fails/mis-dispatches immediately. Phase 1 per-ABI tables are a hard prerequisite for `newton_optix`.
- **OptiX 9.1 device intrinsics are mandatory**: `optixTraverse` + `optixHitObject*` getters (move from "optional Phase 4" to required for `newton_optix`), plus `optixGetInstanceId`, `optixGetObjectRayOrigin/Direction`, `optixGetRayTmin`, `optixReportIntersection`, `optixGetPrimitiveTypeFromHitKind`.
- **Host API**: `optixInit`/`optixQueryFunctionTable`, `optixDeviceContextCreate`, `optixModuleCreate` (PTX), `optixBuiltinISModuleGet`, `optixProgramGroupCreate`, `optixPipelineCreate`, stack sizes, SBT, `optixAccelComputeMemoryUsage`/`optixAccelBuild` (triangles/AABBs/instances, compact + refit/update), `optixLaunch`; custom intersection programs are required for the analytic primitives.
- **No CUDA graphs**: `newton_optix` does host-side refits and refuses graph capture, so the `hipGraphInstantiateFlagAutoFreeOnLaunch` issue (§10.1) does not affect it (it affects `newton_warp`/Warp graph-captured paths).
- OptiX clusters/coopvec/DLSS-RR are not exercised by `newton_optix` (they remain `warp-optix` path-tracer extras).

---

## 2. OptiX 9.x: what changed at the API/ABI level

Source: official headers from `github.com/NVIDIA/optix-dev` tags `v8.1.0`, `v9.0.0`, `v9.1.0`.

### 2.1 Versions and ABI numbers

| Release | `OPTIX_VERSION` | `OPTIX_ABI_VERSION` | Table entries |
|---|---:|---:|---:|
| 8.1.0 | 80100 | 93 | 50 |
| 9.0.0 (Feb 2025) | 90000 | 105 | 56 |
| 9.1.0 (Dec 2025, R590 driver) | 90100 | 118 | 60 (480 B) |

Ghost currently implements the **ABI 87 / 48-slot** table (the layout of the historical `nrend` / NuRec renderer; `optixQueryFunctionTable(0x57, …)`). Newer OptiX callers will ask for ABI 105 or 118. Any unknown abiId currently gets nothing; Ghost must answer per-ABI with the right layout.

### 2.2 Function table deltas

**9.0 added** (vs 8.1): `optixClusterAccelComputeMemoryUsage`, `optixClusterAccelBuild`, `optixCoopVecMatrixConvert`, `optixCoopVecMatrixComputeSize`; removed the two placeholders `optixPlaceholder001/002`.

**9.1 added** (vs 9.0): `optixModuleCancelCreation`, `optixDeviceContextCancelCreations`, `optixTaskGetSerializationKey`, `optixTaskSerializeOutput`, `optixTaskDeserializeOutput`, `optixPipelineSetStackSizeFromCallDepths`, `optixPipelineSymbolMemcpyAsync`, plus `optixStub`, `stub1`, `stub2`.
**9.1 removed**: `optixDisplacementMicromapArrayComputeMemoryUsage`, `optixDisplacementMicromapArrayBuild` (DMM deprecated in 9.0, gone in 9.1; NVIDIA steers DMM users to the Clusters API). Opacity micromaps remain.

**OptiX 9.1 table layout (60 slots), in order:**

```
 0 optixGetErrorName                 30 optixPipelineSetStackSize
 1 optixGetErrorString               31 optixPipelineSymbolMemcpyAsync
 2 optixDeviceContextCreate          32 optixAccelComputeMemoryUsage
 3 optixDeviceContextDestroy         33 optixAccelBuild
 4 optixDeviceContextGetProperty     34 optixAccelGetRelocationInfo
 5 optixDeviceContextSetLogCallback  35 optixCheckRelocationCompatibility
 6-11 deviceContext cache controls   36 optixAccelRelocate
12 optixModuleCreate                 37 optixAccelCompact
13 optixModuleCreateWithTasks        38 optixAccelEmitProperty
14 optixModuleGetCompilationState    39 optixConvertPointerToTraversableHandle
15 optixModuleCancelCreation         40 optixOpacityMicromapArrayComputeMemoryUsage
16 optixStub                         41 optixOpacityMicromapArrayBuild
17 optixDeviceContextCancelCreations 42 optixOpacityMicromapArrayGetRelocationInfo
18 optixModuleDestroy                43 optixOpacityMicromapArrayRelocate
19 optixBuiltinISModuleGet           44 stub1
20 optixTaskExecute                  45 stub2
21 optixTaskGetSerializationKey      46 optixClusterAccelComputeMemoryUsage
22 optixTaskSerializeOutput          47 optixClusterAccelBuild
23 optixTaskDeserializeOutput        48 optixSbtRecordPackHeader
24 optixProgramGroupCreate           49 optixLaunch
25 optixProgramGroupDestroy          50 optixCoopVecMatrixConvert
26 optixProgramGroupGetStackSize     51 optixCoopVecMatrixComputeSize
27 optixPipelineCreate               52-59 optixDenoiser* (same 8 functions as 8.1)
28 optixPipelineDestroy
29 optixPipelineSetStackSizeFromCallDepths
```

### 2.3 New data types and enums (clusters)

From `optix_types.h` (9.1):

- Build API: `optixClusterAccelBuild(context, stream, buildModeDesc, buildInput, argsArray, argsCount, argsStrideInBytes)` — **indirect**; args live in device memory. Modes: `OptixClusterAccelBuildModeDescGetSize`, `…ImplicitDest`, `…ExplicitDest`; build type `OptixClusterAccelBuildType` (CLUSTERS_FROM_TRIANGLES, CLUSTERS_FROM_TEMPLATES, GASES_FROM_CLUSTERS, TEMPLATES_FROM_TRIANGLES, TEMPLATES_FROM_GRIDS …).
- Inputs: `OptixClusterAccelBuildInput{Triangles,Clusters,Templates,Grids}` + `…Input…Args`; `OptixClusterAccelBuildFlags` (PREFER_FAST_TRACE, PREFER_FAST_BUILD, ALLOW_OPACITY_MICROMAPS); `OptixClusterAccelClusterFlags` (ALLOW_DISABLE_OPACITY_MICROMAPS); `OptixClusterAccelPrimitiveFlags` / `OptixClusterAccelPrimitiveInfo` (32-bit packed: DISABLE_TRIANGLE_FACE_CULLING, opacity-micromap index, SBT index offsets); `OptixClusterAccelIndicesFormat`; `OptixClusterIDValues`.
- Limits: CLAS up to **256 triangles and 256 vertices** (9.0 guide); SBT indices per CLAS or per triangle, may be non-consecutive; CLAS can only be traced via a **Cluster GAS** (like a BLAS over clusters); Cluster Templates = pre-built topology for instantiation (spatial reuse + animation reuse); optional AABB per cluster for compression/trace perf.
- Device properties: `OPTIX_DEVICE_PROPERTY_CLUSTER_ACCEL` (0x2020) returning `OptixDevicePropertyClusterAccelFlags` (NONE / STANDARD), plus limits `LIMIT_MAX_CLUSTER_VERTICES` (0x2021), `…TRIANGLES` (0x2022), `…SBT_INDEX` (0x2024), `MAX_CLUSTERS_PER_GAS` (0x2025), 0x2023 (structured cluster resolution).
- `OptixPipelineCompileOptions.allowClusteredGeometry` must be set for pipelines that trace clusters.

### 2.4 Device intrinsics added in 9.x (diff of `optix_device.h` 8.1 → 9.1)

- **Clusters**: `optixGetClusterId`, `optixHitObjectGetClusterId`.
- **Cooperative vectors**: `optixCoopVecAdd/Sub/Mul/FFMA/MatMul/Cvt/Load/Step/Tanh/Exp2/Log2/Max/Min`, `ReduceSumAccumulate`, `OuterProductAccumulate`, `GetMatrixSize`.
- **Hit-object loads/getters** (completed 8.x hit-object API): `optixHitObjectGetTriangleBarycentrics`, `…GetTriangleVertexData`, `…GetGASTraversableHandle`, `…GetWorldToObjectTransformMatrix`, `…GetObjectToWorldTransformMatrix`, `…Transform{Point,Vector,Normal}From{Object,World}…`, `…GetSbtRecordIndex` / `SetSbtRecordIndex`, `…GetRayFlags`, `…GetTraverseData`, curve/sphere/ribbon getters, `optixHitObjectGetCurveParameter`, etc.
- **Curves**: Rocaps intersectors (CatmullRom / CubicBezier / CubicBSpline / QuadraticBSpline with `…RocapsVertexData…`), `optixGetRemainingTraceDepth`.
- **Removed**: `optixGetMicroTriangleBarycentricsData`, `optixGetMicroTriangleVertexData`, `optixIsDisplacedMicromeshTriangle{Front,Back}FaceHit`, `optixHitObjectGetIsNop`, `optixMakeHitObjectWithRecord`.

---

## 3. Mapping OptiX 9.x to AMD hardware

### 3.1 What the hardware/drivers give us

- NVIDIA's cluster API in Vulkan is `VK_NV_cluster_acceleration_structure` (vendor extension + `SPV_NV_cluster_acceleration_structure`). RADV and AMDVLK do **not** expose it → no native CLAS/Cluster-GAS on RDNA.
- All RDNA generations with ray accelerators expose `VK_KHR_acceleration_structure`, `VK_KHR_ray_query` (and on RADV `VK_KHR_ray_tracing_pipeline`) → Ghost's Backend C (Vulkan Ray Query wavefront) is the traversal vehicle everywhere.
- **RDNA 3 (gfx110x)**, **RDNA 3.5 (gfx115x: Strix Halo gfx1151 / Strix Point gfx1150)**, **RDNA 4 (gfx120x)**: ray accelerators + WMMA/matrix cores (usable for cooperative-vector emulation). RDNA 4 has the strongest RT hardware.
- **RDNA 2 (gfx103x)**: hardware RT exists (RX 6000), but no matrix cores → cooperative vectors must fall back to scalar/vector code.

### 3.1a AMD-specific equivalents (what RDNA actually exposes)

AMD has two provisional Vulkan extensions that map onto OptiX 9 cluster concepts — neither is a full CLAS equivalent, and support is generation-limited in the **driver**, not in the architecture:

| Extension | What it does | OptiX 9 analogue | Driver support (as of Dec 2026) | Generations |
|---|---|---|---|---|
| **`VK_AMDX_dense_geometry_format`** (DGF1, ext #479, spec 1, Jul 2025) | Build a BLAS directly from block-compressed geometry: 128-byte blocks, max 64 triangles / 64 vertices per block, SAH-friendly spatial blocks; `VK_GEOMETRY_TYPE_DENSE_GEOMETRY_FORMAT_TRIANGLES_AMDX` + `VkAccelerationStructureDenseGeometryFormatTrianglesDataAMDX`; AMD: "DGF is CLAS-compatible" | **CLAS-like pre-clustered geometry** (small fixed-capacity spatial blocks, precompressed, faster BLAS build, smaller BLAS) | Windows Vulkan driver exposes it since 2025 (preview and later mainline releases); vendor lists **RX 9070 series (RDNA4)** and **RX 7900/7800/7700/7650/7600 series (RDNA3)**. Native HW DGF on future AMD GPUs; current drivers use a SW decode/fallback layer. RADV/Mesa: not confirmed (provisional). | RDNA 3 + RDNA 4 (listed); RDNA 3.5 / RDNA 2 unlisted → fall back |
| **`VK_AMDX_multi_level_acceleration_structure`** (RT-MLAS, ext #649, spec 1, Nov 2026) | Up to **2 extra instance levels** between TLAS and BLAS: Mid-Level Acceleration Structures (`VK_ACCELERATION_STRUCTURE_TYPE_MID_LEVEL_AMDX = 1000648000`), full transforms per level, TLAS→MDLAS→MDLAS→BLAS; pipeline/ray-query flag `VK_PIPELINE_CREATE_2_RAY_TRACING_ALLOW_MULTI_LEVEL_ACCELERATION_STRUCTURES_BIT_AMDX = 0x800000000000`; SPIR-V `HitInstanceLevelAMDX`; `VkPhysicalDeviceMultiLevelAccelerationStructureFeaturesAMDX` | **Cluster GAS / cluster reuse hierarchy** — reusable sub-assemblies instanced as a unit, partial rebuilds of only changed branches, lower memory | Windows Vulkan driver exposes it from a late-2026 preview release; the vendor's Playground sample lists **RX 9000 (RDNA4) / AI PRO R9700/R9600**; vendor demo: 10,000 animated Newton's cradles 3.62 MiB / 0.43 ms vs 47.17 MiB / 0.97 ms | RDNA 4 only (listed). RDNA 3 / 3.5 / 2: not exposed |

**Constraint:** Ghost must not depend on either extension. Plan is a **layered fallback** so every RDNA generation gets OptiX 9 cluster semantics:

1. **Baseline (all RDNA 2 / 3 / 3.5 / 4):** full software emulation on plain `VK_KHR_acceleration_structure` + ray query — flatten Cluster GAS to a triangle BLAS, host-side template cache, sidecar primitive→cluster mapping.
2. **DGF-accelerated path (RDNA 3, RDNA 4, plus RDNA 3.5 if driver exposes):** when `VK_AMDX_dense_geometry_format` is present, Ghost packs CLAS triangle data into DGF1 blocks and builds the Cluster-GAS BLAS via the DGF geometry type instead of expanding into standard triangles (faster BLAS build, smaller memory; "CLAS-compatible" block structure, 64 tri/vert per block vs OptiX CLAS 256/256).
3. **RT-MLAS path (RDNA 4 only, optional):** when `VK_AMDX_multi_level_acceleration_structure` is present, represent hierarchical instance reuse (Cluster GAS instances inside Cluster GAS / reusable assemblies) as MDLAS levels instead of flattening the instance graph.
4. **RDNA 2 (and any driver without the extension):** plain flattened BLAS + host template cache; feature-complete semantics, just without the memory/rebuild bonus. Still keeps RDNA 2 in the supported matrix.

**DGF1 limits vs OptiX CLAS (confirmed against the Vulkan specification):**

| Limit | OptiX 9 CLAS (9.0 guide) | `VK_AMDX_dense_geometry_format` DGF1 block |
|---|---:|---:|
| Max triangles per cluster / block | **256** | **64** (`num_triangles` is a 6-bit field, 1–64) |
| Max vertices per cluster / block | **256** | **64** (`num_vertices` is a 6-bit field, 1–64) |
| Block / structure size | CLAS object | 128 bytes per block (`VK_COMPRESSED_TRIANGLE_FORMAT_DGF1_BYTE_STRIDE_AMDX`) |
| Geometry index | per CLAS / per triangle SBT index | 9-bit constant mode, or palette of up to 32 × 25-bit (24-bit geomID + opaque flag) |
| Primitive index | 32-bit | 29-bit `prim_id_base` + triangle index in block |
| Opacity micromaps | OMM per CLAS | max 7 OMM descriptors per block |
| Vertex data | full-precision float3 | 24-bit signed anchor + 1–16-bit offsets per axis + power-of-2 exponent (lossy quantisation) |
| Topology | triangle list | generalised strip (RESTART / EDGE1 / EDGE2 / BACKTRACK), 3–6-bit index entries |

So DGF is **64×64, not 256×256**: an OptiX CLAS at the 256 tri / 256 vert limit has to be split into up to 4+ DGF blocks (and vertices reordered/quantised by an SAH-aware encoder). Ghost's CLAS→DGF path must therefore keep its own primitive→cluster sidecar across split blocks and accept the quantisation precision loss for large triangles (spec's own workarounds: coarser factor, subdivide triangles, or fall back to uncompressed geometry for problematic assets).

### 3.2 Feature-by-feature emulation strategy

| OptiX 9.x feature | Host side | Device / traversal side | RDNA notes |
|---|---|---|---|
| **CLAS** (`CLUSTERS_FROM_TRIANGLES`, `…FROM_TEMPLATES`, templates from triangles/grids) | Record cluster data (tris + verts + optional AABBs, sbt indices, cluster IDs). Templates stored once (topology), instantiations reference template + vertex buffer + optional AABB. `optixClusterAccelComputeMemoryUsage` returns our own sizes. | CLAS is not traced directly; used to assemble Cluster GAS. If `VK_AMDX_dense_geometry_format` is available (RDNA3/4), optionally pack triangle clusters into DGF1 blocks for the BLAS build. | pure host-side bookkeeping → every RDNA; DGF path where exposed |
| **Cluster GAS** (`GASES_FROM_CLUSTERS`) | Flatten all referenced CLAS triangles into a regular triangle BLAS (one or a few geometries) **or** build it from DGF1 compressed blocks (RDNA3/4 with DGF). Build sidecar table `primIndex → { clusterId, clusterTemplate, geometryIndex, sbtIndexOffset }`. Non-consecutive SBT indices preserved via sidecar (Vulkan only has per-geometry/instance SBT offsets, not per-primitive). | `vkCmdBuildAccelerationStructuresKHR` builds the BLAS (triangle geometry or `VK_GEOMETRY_TYPE_DENSE_GEOMETRY_FORMAT_TRIANGLES_AMDX`); Backend C traversal unchanged (ray query); commit resolves sidecar → hitgroup ordinal + cluster ID. | every RDNA (fallback); RDNA3/4 accelerated via DGF |
| **Nested instance reuse** (cluster GAS referencing other structures, instanced assemblies) | On RDNA4 with `VK_AMDX_multi_level_acceleration_structure`: map hierarchy to TLAS → MDLAS → MDLAS → BLAS; use `HitInstanceLevelAMDX` / multi-level pipeline flag for ray query. Elsewhere: flatten instance graph on the host with transform composition and caching. | Backend C: MDLAS traversal via ray query when supported; commit reads instance level. | RDNA4 native; RDNA2/3/3.5 flattened (same semantics) |
| **Cluster templates / animation reuse** | Keep template index buffers; per-frame only rebuild vertex buffers and re-run BLAS build. Optionally cache per-template BVH inputs and use `ALLOW_UPDATE` refit where topology is unchanged. On RDNA4, reusable animated sub-assemblies can be MDLAS instances. | BLAS update/rebuild via Vulkan (or MDLAS rebuild for changed branch only). | all RDNA; best on RDNA4 |
| **`optixGetClusterId` / `optixHitObjectGetClusterId`** | — | Add `clusterId` to `GhThreadState`; commit fills from sidecar; rewritten intrinsic returns it. Hit-object variant reads from hit object state. | all |
| **Device properties** (`CLUSTER_ACCEL`, limits) | Report `STANDARD` (emulated) + limits (256/256, max SBT index, max clusters/GAS, structured resolution). | — | cap limits conservatively |
| **`allowClusteredGeometry`** pipeline compile option | Accept & record; validate GAS inputs. | Traversal does not change. | — |
| **Cooperative vectors** (`optixCoopVec*` device + `optixCoopVecMatrixConvert/ComputeSize` host) | Host matrix-layout compute/convert helpers. | PTX rewrite (`_optix_coopvec_*` → `_ghost_coopvec_*`) to an emulation library: vector math intrinsics straightforward; `MatMul` = WMMA/ROCM matrix path on RDNA3/3.5/4, scalar dot-product fallback on RDNA2. Need matching saturation/activation (Tanh, Exp2, Log2) numerics. | RDNA3+ fast path; RDNA2 scalar |
| **9.1 module cancel** (`optixModuleCancelCreation`, `optixDeviceContextCancelCreations`) | Cancellable state flag in task-based compile path (currently synchronous → return success/complete). | — | all |
| **9.1 app compile cache** (`optixTaskGetSerializationKey`, `optixTaskSerializeOutput`, `optixTaskDeserializeOutput`) | Reuse Ghost's existing PTX/rewritten-module cache (FNV-1a keyed) — key = task input hash; serialize = rewritten PTX + metadata; deserialize = create module record without NVRTC. | — | all |
| **9.1 pipeline globals** (`optixPipelineSymbolMemcpyAsync`) | Per-pipeline device symbol block; copy on stream order. Rewritten device modules read from `_ghost_*` globals. | Add symbol slot to `GhHPipe` / launch cfg. | all |
| **`optixPipelineSetStackSizeFromCallDepths`** | Map call depths to legacy stack params (or store as info; Ghost uses its own state buffers). | — | all |
| **DMM removed in 9.1** | 9.x tables drop DMM slots (already absent); 8.x tables keep them. | — | — |
| **New hit-object getters** (9.1) | — | Extend `_ghost_hitobject_*` runtime with triangle/vert data, transforms, SBT index, ray flags, remaining depth. | all |
| **Rocaps curve intrinsics** | Curves remain software/unsupported unless needed by apps (same policy as before — no curve corpus in Cycles/Isaac). | — | — |

### 3.3 Performance expectations / risks for clusters on AMD

- Without hardware CLAS the baseline benefit is limited to **host-side template reuse** (cheaper buffer preparation) and, on RDNA 3/4 with DGF, pre-clustering into 128-byte blocks with smaller BLAS + faster build. For huge dynamic meshes this may stay slower than NVIDIA's hardware CLAS path, but remains semantically correct on all generations.
- RDNA 4 with RT-MLAS gets the closest to NVIDIA's cluster reuse model (nested instancing, partial rebuilds); RDNA 3/3.5/2 flatten the hierarchy.
- RDNA 4 and RADV's updated BVH builders will do best with `PREFER_FAST_BUILD`/`ALLOW_UPDATE`; RDNA 3 with `PREFER_FAST_TRACE`; RDNA 2 budget = plain BLAS.
- Measure per generation: BLAS build time (ms), memory, trace throughput from an `optix-subd`-style test vs flat rebuild; DGF vs plain triangle path on RDNA 3 and RDNA 4; RT-MLAS vs flattening on RDNA 4.

---

## 4. Phased work plan (Ghost)

### Phase 0 — Recon / capture (est. 1–2 days)

1. Install `ovrtx` (Windows wheel) + `ovstage` (if needed) in a clean Python 3.12 env on the rig; also fetch Isaac Sim 7.0.0a2 libraries when published.
2. Deploy existing `capture`/`stub` nvoptix shim and log:
   - every `optixQueryFunctionTable(abiId, …)` call (abiId expected **105 or 118**; table size requested),
   - `optixDeviceContextGetProperty` ids queried (watch for 0x2020–0x2025),
   - all module PTX + device intrinsic census (cluster/coopvec/hit-object/Rocaps names),
   - DLL load list (`ovrtx-dynamic`, `ovstage`, `nvcuda`, `cudart`, `nvngx`, `nvml`, `nvidia-smi` etc.), CUDA runtime version, interop calls.
3. Check which ovrtx features are used in the minimal example (render modes, DLSS-RR paths, OptiX denoiser, CUDA frame memory).
4. Identify whether **DMM** or **clusters** are referenced (9.0 vs 9.1 surface).

**Gate:** capture log shows exact ABI + table size + PTX corpus + dependency list; we know what breaks first with the current ABI-87 shim (`OPTIX_ERROR_UNSUPPORTED_ABI_VERSION`).

### Phase 1 — OptiX 9.x ABI tables + forward compatibility (est. 2–4 days)

1. Extend `gen_optix_abi.py` to emit structs/enums from the 9.0/9.1 headers (9.x ABI 105 / 118), keeping ABI 87 untouched for Isaac 6.2/Blender.
2. Make `optixQueryFunctionTable` **ABI-profile driven**:
   - abiId 87 → current 48-slot table
   - abiId 93 → 50-slot 8.1
   - abiId 105 → 9.0 (56 slots)
   - abiId 118 → 9.1 (60 slots, 480 B)
   - unknown → `OPTIX_ERROR_UNSUPPORTED_ABI_VERSION` (7801)
   - Also answer truncated-size requests per spec (partial copy semantics already implemented).
3. Fill new slots with safe defaults first (STUB/NOT_SUPPORTED for clusters/coopvec; cancel/caching/global-vars can be functional immediately; DMM absent for 9.x).
4. Unit tests: slot-by-slot name/offset map per ABI; `OptixClusterAccelBuildInput` struct sizes; pipeline compile option offsets.

**Gate:** ovrtx loads `nvoptix.dll`, gets a valid ABI-118 table, creates a device context with the 7800 XT profile (no crash), and logs which path it takes next.

### Phase 2 — Cluster acceleration structures (est. 1–3 weeks)

Host:
1. Parse device-resident args array (`argsArray`, `argsCount`, `argsStrideInBytes`) — indirect build. Implement `computeMemoryUsage` and build modes (GetSize, ImplicitDest, ExplicitDest).
2. Registries: `GhostClas` (triangles, vertices, optional AABBs, sbtIndexOffset per cluster/triangle, clusterId), `GhostClusterTemplate`, `GhostClusterGas`.
3. `GASES_FROM_CLUSTERS` → **three build paths behind one interface** (capability-probed once via `vkEnumerateDeviceExtensionProperties` + `vkGetPhysicalDeviceFeatures2`):
   - *fallback (all RDNA)*: flatten to standard triangle BLAS + sidecar;
   - *DGF path (`VK_AMDX_dense_geometry_format`, RDNA 3 + RDNA 4, RDNA 3.5 if exposed)*: pack the 64-tri/64-vert cluster blocks into DGF1 128-byte blocks and build via `VK_GEOMETRY_TYPE_DENSE_GEOMETRY_FORMAT_TRIANGLES_AMDX`; verify `denseGeometryFormat` feature; compare build time / memory against fallback and keep the better one per workload size;
   - sidecar primitive→cluster map is maintained for every path (BLAS primitive indexing must stay stable across DGF decode).
   Support multiple geometries if needed; handle `OPTIX_CLUSTER_ACCEL_BUILD_FLAG_PREFER_FAST_TRACE/BUILD` mapping; opacity-micromap flags accepted/ignored as before.
4. `TEMPLATES_FROM_TRIANGLES` / `TEMPLATES_FROM_GRIDS` → store topology; `CLUSTERS_FROM_TEMPLATES` → copy topology + per-instance vertex buffer/AABB; rebuild only vertices. On RDNA 4 with `VK_AMDX_multi_level_acceleration_structure`, nested reusable assemblies become MDLAS levels (ray-query pipeline flag `ALLOW_MULTI_LEVEL_ACCELERATION_STRUCTURES`, `HitInstanceLevelAMDX`); on all other RDNA flatten on the host with transform composition + dirty tracking.
   New SPIR-V/ray-query usage (`RayQueryMultiLevelAccelerationStructureAMDX`, `HitInstanceLevelAMDX`) must be handled in the generated ray-query compute shader and the rewritten app shader (hit record carries instance level) — behind a feature gate so RDNA 2/3/3.5 stay on the flat pattern.

Traversal/device:
5. Backend C: commit reads hit primitive index from ray query → sidecar lookup → `{clusterId, geometryIndex, sbtIndexOffset}` → SBT hitgroup ordinal selection; fill state fields.
6. New intrinsics in travlib rewrite: `optixGetClusterId`, `optixHitObjectGetClusterId`; `OptixClusterIDValues`.
7. Device properties 0x2020–0x2025.

**Gate:** synthetic cluster test (clustered cube / torus or `optix-subd`-style) renders identical to unclustered reference on **all** paths; cluster IDs returned; BLAS build/memory benchmark on RDNA 2 / 3 / 3.5 / 4 with fallback vs DGF (where exposed) vs RT-MLAS (RDNA4).

Deliverable check: cluster semantics (CLAS/Cluster GAS/templates/`optixGetClusterId`) work identically on RDNA 2 without any AMD extension — the AMD extensions are performance accelerators only, never a requirement.

### Phase 3 — Cooperative vectors (est. 1–2 weeks)

1. Host: `optixCoopVecMatrixConvert`, `optixCoopVecMatrixComputeSize`; matrix types/layouts (`OptixCoopVec*` enums in 9.x headers).
2. Device: rewrite the 16 `optixCoopVec*` intrinsics to `_ghost_coopvec_*`:
   - elementwise ops (Add/Sub/Mul/FFMA/Cvt/Max/Min/Step/Tanh/Exp2/Log2) → scalar/vector loops;
   - `MatMul` → WMMA/matrix path on RDNA 3/3.5/4, scalar dot product on RDNA 2;
   - `Load`, `GetMatrixSize`, `ReduceSumAccumulate`, `OuterProductAccumulate`.
3. Numeric tolerance test with a small MLP/linear layer vs CPU reference.

**Gate:** coopvec test layer output matches reference (fp16 tolerance), perf recorded.

### Phase 4 — 9.1 lifecycle & misc APIs (est. 3–5 days)

- `optixModuleCancelCreation`, `optixDeviceContextCancelCreations` → flag-based cancellation in task compile; synchronous path already complete.
- `optixTaskGetSerializationKey` / `SerializeOutput` / `DeserializeOutput` → reuse the module cache (keyed by input PTX + options + build hash); deserialize → module record without re-running NVRTC/PTX rewrite.
- `optixPipelineSymbolMemcpyAsync` → per-pipeline global symbol storage; exposed to rewritten device code.
- `optixPipelineSetStackSizeFromCallDepths` → validates/computes, maps to stack info.
- Hit-object getter additions (9.1 device intrinsics): vertex data, transforms, SBT record index, ray flags, remaining depth.
- `optixGetRemainingTraceDepth` in state.

### Phase 5 — Integration & validation matrix (ongoing)

- **ovrtx minimal example** (Python, `RtxConfig`), then `MinimalRendering` → `RealTimePathTracing` → `PathTracing`; camera outputs; lidar/radar sensors.
- **Isaac Sim 7 libraries** alpha: physics-only smoke first (no renderer), then `full.rtx` rendering; check `isaacsim-common` CUDA access path.
- **Isaac Lab**: `renderer=ovrtx` and `renderer=newton_optix` (the latter needs OptiX 9.1 / ABI 118 via `warp-optix` + `pyoptix` — see §1.7).
- **Hardware matrix:**
  - RX 7800 XT (RDNA 3, gfx1101) — primary Windows box.
  - RX 9000 / RDNA 4 (gfx120x) — primary performance target for clusters.
  - RDNA 3.5 APUs: Strix Halo gfx1151, Strix Point gfx1150 (UMA path).
  - RX 6000 (RDNA 2, gfx103x) — best effort.
  - Driver check per target: AMDVLK (Windows) vs RADV (Linux port) for `VK_KHR_ray_query` + `VK_KHR_acceleration_structure` + (for coopvec) `VK_KHR_cooperative_matrix` on gfx11+.
- **Regression:** keep ABI 87 (historical nrend/NuRec, Blender 5.2.3) and 8.1/93 working; new ABI paths strictly additive.

---

## 5. Additional Ghost work for Isaac Sim 7 (non-ABI)

- **Host/DLL model:** move from Kit app carpet-bombing to Python 3.12 venv / wheel directories (`ovrtx` wheel contains `ovrtx-dynamic` loader + runtime, `ovstage`). Update deployment lists & `clean`; check `LOAD_LIBRARY_SEARCH_SYSTEM32` patterns remain valid.
- **Identity/driver strings:** report an **R595-series** driver version (Windows/Linux) in Vulkan props/NVML to satisfy Isaac Sim 7's stated floor; verify ovrtx doesn't reject the Turing 2080 Ti profile (feature table says Turing is fine: DLSS-RR + OptiX Denoiser yes, SER/OMM/MotionBVH no).
- **NGX/DLSS-RR:** ovrtx 0.7 adds DLSS-NR on Linux, DLSS-RR retained; existing NGX proxy → OptiScaler/OpenRR-RR/FSR path needs re-validation with the newer NGX query surface.
- **CUDA interop:** ovrtx reports "Frame memory: host or CUDA" → existing CUDA↔Vulkan external-memory bridge is still exercised; re-verify import/export path with ovrtx's Vulkan usage.
- **CUDA runtime version:** determine which `cudart` and `nvcuda` ABI the ovrtx wheels expect (could be CUDA 13); adjust cudart shim / version-return values.
- **Linux port:** official Ghost Linux work (mid-January) should target RADV + the same ABI-118 table; `nekomario28/isaac-radeon-bridge` covers Hydra/Storm rendering on Linux meanwhile.
- **Registry/cleanup:** nothing new expected; verify ovrtx checks (telemetry opt-out, build-info JSON) are non-blocking.
- **Telemetry/tracing hot path:** fix `_ghost_trace_fast_internal` overhead and correctness bugs before live Isaac Sim / PhysX / Warp sessions and demos (§10.2); add the optional 10 Hz live ANSI monitoring dashboard (§10.3).

---

## 6. Backend error-proofing review (main @ 747e595)

Review of `ghost_optix_all.cpp` and `ghost_optix_backend_{h,v,s}.h` for failure modes that can silently produce wrong results. Ordered by severity for the OptiX 9 work.

### 6.1 ABI / query surface (`ghost_optix_all.cpp`)

1. **Wrong function-table layout for unknown ABIs (highest priority).** `optixQueryFunctionTable` accepts every `abiId` in `1..200` (plus OTOY's 2002 probe). Special cases exist for `abiId == 60` (43 slots, 7.5) and `< 87` (38 slots, 7.x), but **every `abiId >= 87` is served the same 48-slot ABI-87 `OptixFunctionTable`**. A caller asking for ABI 93 (8.1), 105 (9.0) or 118 (9.1) would receive the 8.x slot order instead of an error — silent mis-dispatch (e.g. 9.x denoiser calls land on the wrong slots, DMM slots vs stub/cluster slots). Fix: per-ABI table builders; anything not explicitly supported must return `OPTIX_ERROR_UNSUPPORTED_ABI_VERSION` (7801). Add a table-of-record test that asserts slot names for each ABI.
2. **`static OptixFunctionTable filled; fill_table(&filled);`** on every query: the static is rewritten on each call without synchronisation. Build the per-ABI tables once (`InitOnceExecuteOnce`) into const storage and `memcpy` from them.
3. **`FXN_ctxGetProperty` returns `OPTIX_SUCCESS` for unknown property ids and wrong sizes.** Everything not in the switch (including the new OptiX 9.0/9.1 properties `0x2020`–`0x2025`: cluster acceleration support, max cluster vertices/triangles, max SBT index, max clusters per GAS) is reported as `0` with success. A caller may take "0" as a hard limit. Validate id and size; return `OPTIX_ERROR_INVALID_VALUE` for unknown/invalid; implement the 9.x properties.
4. **Unchecked `g_new()` vs NULL.** `g_new` uses `calloc` and can return NULL; several call sites (e.g. `FXN_pipeCreate`, `FXN_accelBuild`, `FXN_modCreateT`) dereference the result without checking. Return `OPTIX_ERROR_HOST_OUT_OF_MEMORY` instead.
5. **Handle registry silently stops tracking after 4096 handles.** `g_Registry[4096]` ignores further `g_new` entries. Not a correctness bug today (handles carry their own magic), but leak/cleanup accounting silently degrades; grow dynamically or log a single truncation warning.
6. **`FXN_modCreateT` sets `*firstTask` even when `module_create_common` failed**; only set on success. Same for a NULL task handle.
7. **Pipeline group cap 1024** (`ords[1024]`, `cnt < 1024`) truncates silently for pipelines with more program groups; return `OPTIX_ERROR_INVALID_VALUE` or allocate dynamically.
8. **`optixGetErrorName/String` coverage:** confirm every error code Ghost returns exists in `kErrs`; add the 9.x ones.
9. **SEH audit for caller memory:** most entry points guard caller pointers with `__try`, but the review found unchecked `memcpy`/dereferences on caller buffers in helper paths (SBT record header read `memcpy(&pgp, hdr + 8, 8)`, build-input copies in H/V). Wrap every read/write of an application-owned pointer in `__try/__except` and return `OPTIX_ERROR_INVALID_VALUE` on faults.
10. **Backend failure surfaces must stay fail-closed:** Backend C already returns `OPTIX_ERROR_LAUNCH_FAILURE` with `no H fallback`; make sure H's internal fallbacks (e.g. "raygen fallback", handle fallback) are logged and only used where intentionally permitted, and that no success is returned when a backend call failed.

### 6.2 Backend H (`ghost_optix_backend_h.h`)

1. **Accelerator handle cap 256.** Device `_accelHandles[256]` and host upload `static unsigned long long handles[256]; if (n > 256) n = 256;` truncate silently when a launch references more than 256 acceleration structures — the same failure class as the earlier `_accelHandles[8]` bug (traversal without instance transforms → wrong hits). Log an explicit error and fail the launch, or raise and test the limit.
2. **Merged-PTX size limit (~1.1 MB → ZLUDA `cuModuleLoadData` rc=999).** The code already restricts any-hit emission to two raygens to stay under it; add a hard pre-check (`GH_MAX_MERGED_PTX`) before the load and return a clear `OPTIX_ERROR_INTERNAL_COMPILER_ERROR` with the size in the log instead of relying on the backend's 999.
3. **Fixed-size buffers** (`line[512]`, `hl[512]`, `wl[512]`, `line[640]`, etc.): verify `_snprintf_s(..., _TRUNCATE)` on each and log truncation.
4. **Function-local static buffers** (e.g. the `handles[256]` upload) are not re-entrant; fine for the single-stream launch model, but call out and guard if concurrent launches are ever allowed.
5. **Recycling regressions:** `gh_h_find_ordinal` newest-first scanning and newest-wins accel aliases fixed real multi-render bugs; add regression tests (PG handle reuse across renders, accel handle reuse across renders).
6. **Integer/size arithmetic** on `size_t`/`uint32_t` mixed values (PTX sizes, strides): check bounds before `reserve`/`memcpy`.

### 6.3 Backend V (`ghost_optix_backend_v.h`) and S (`ghost_optix_backend_s.h`)

- Backend V: check every Vulkan return code path (allocation failures, pipeline creation, submits); keep bounded fence waits and the device-lost latch; validate driver-provided data blobs before `memcpy` (`VD.gpuName` copy from a blob offset must be bounds-checked).
- Backend S: bounds-check triangle/vertex strides when loading from application memory; propagate `cuMemcpyDtoH` failures instead of continuing; cap per-launch work/time so a huge scene cannot hang the reference backend.
- Cross-cutting: expose a small `ghost_status`/diagnostics summary (ABI profile answered, caps, backend selected, active limits) so field reports contain the same facts the log has.

### 6.4 Tests to add

ABI-table unit tests per ABI (87/93/105/118) asserting slot-name order; get-property tests for known/unknown ids and sizes; > 256 accel handles; > 1024 program groups; merged-PTX exactly at/over the limit; repeated create/destroy cycles; concurrent `optixQueryFunctionTable` calls.

---

## 7. Direct PTX → SPIR-V backend — feasibility assessment

**Question:** is a backend that executes the application's PTX directly as SPIR-V (instead of through ZLUDA/HIP + the gather/commit wavefront) feasible — the original Backend V plan ("P5: Slang-as-compiler" / "PTX→SPIR-V translator")?

**Current design for comparison (Backend C):** application ray-generation/closest-hit/miss/any-hit stay as PTX executed on the GPU through ZLUDA → LLVM → AMDGCN (HIP). The only SPIR-V/Vulkan component is the ray-query traversal kernel: GLSL 460 + `GL_EXT_ray_query` generated per pipeline, compiled with the shipped Slang glslang to SPIR-V, dispatched as a compute shader; the application thread stores its ray, returns, and resumes in a commit launch with the hit record. Backend V's `GHOST_CORE_V_TRANSLATE` flag was always phase-gated (not implemented; returns NOT_SUPPORTED loudly).

**Path A — Slang-as-compiler (CUDA C++ → Slang → SPIR-V).** Only works when the CUDA source is available (the NVRTC tee captures `.cu` sources for apps that compile at runtime, e.g. the historical nrend / NuRec renderer or any ovrtx OptiX component that uses NVRTC). Cycles ships PTX (and SASS cubins), not CUDA source, so it would systematically exclude the Cycles/Blender workload unless a PTX→CUDA-C step is added first. Requires OptiX device intrinsics as Slang functions, texture/sampler/`__ldg`, warp intrinsics, atomics, local arrays, plus managing Slang version skew. Feasibility: medium. Cost: weeks to a few months + ongoing maintenance. Not general.

**Path B — true PTX → SPIR-V translator.** PTX from NVRTC/Cycles is typed virtual-register code but unstructured; SPIR-V requires structured control flow (selection/loop merge blocks). A translator must: map virtual registers to SSA values; reconstruct structured CFG from arbitrary branches; infer address spaces for generic pointers (`cvta`), handle `.param`/`.local`/`.shared`/`.global`/`.const`; linearize function calls (PTX `.func`/`.entry` with `.param` args/returns); map special registers (`%tid`, `%ctaid`, `%laneid`, `%wlaneid`); implement warp intrinsics (`shfl.sync`, `vote`, `match`), atomics, barriers; honour float rounding/saturation modes; handle `asm` blocks; and translate the OptiX intrinsics into SPIR-V ray-query constructs (`rayQueryInitializeEXT` / `rayQueryProceedEXT` loop, closest-hit dispatch switch, any-hit handling, payload state). ZLUDA's `ptx-parser` crate already parses a large PTX subset into an AST, and `rspirv` can emit SPIR-V, but the structuring and semantics work is the project. Feasibility: technically yes; cost: multi-month, high risk, large golden-test corpus needed. Not general enough to justify before OptiX 9 lands.

**What it would gain:** removes the gather/commit wavefront (double launch, per-thread state save/restore through device memory). Measured today the wavefront is under ~0.3 s of a ~2.1 s Cycles frame — most of the frame is Cycles setup/BVH/film — so the upside for this workload is bounded (best case roughly 10–20 % of frame time, likely less after regressions). It could matter more for many small interactive launches (real-time viewport), where per-launch latency dominates, and it would let app shaders use SPIR-V ray-query extensions in-shader (e.g. `SPV_AMDX_multi_level_acceleration_structure` / `HitInstanceLevelAMDX` on RDNA 4). It also removes the ZLUDA PTX constraints (call ABI, ~1.1 MB merged-module limit) for OptiX shaders.

**What it costs:** loss of the shared ZLUDA/HIP path for shading; a second compiler to maintain; driver- and SPIR-V-validator-dependent behaviour (AMDVLK vs RADV); stack/local array and barrier bugs that are hard to debug; it does not by itself make OptiX 9 features work (clusters/coopvec still need emulation).

**Verdict:** feasible in principle, **not recommended now**. Keep Backend C as the production path; complete the OptiX 9 ABI + cluster emulation first. Revisit if profiling shows wavefront overhead above ~20 % of frame time, or if a required OptiX 9 feature genuinely needs SPIR-V in the application shader. A Path A prototype on the NVRTC-captured renderer sources can be tried cheaply if curious; Path B only as a dedicated project with its own test corpus.

---

## 8. OptiX 9 features per backend — implementation map and performance

| OptiX 9 feature | Backend H (`core-h`) | Backend C (`core-c`, default) | Backend V (`core-v`) | Backend S (`soft`) | Performance notes |
|---|---|---|---|---|---|
| CLAS / templates / Cluster GAS (`optixClusterAccel*`) | Host registries (shared); H's flat GAS records contain flattened triangles; sidecar maps primIndex → clusterId / sbt offset | Vulkan BLAS via flattening (all RDNA) or DGF (RDNA 3/4 when exposed) or MDLAS hierarchy (RDNA 4 when exposed); same sidecar | Same V-side code as C; no application shaders | Flatten to CPU triangle lists | Emulated build cost on RDNA 2/3.5 = flat BLAS build; DGF/RT-MLAS improve RDNA 3/4 |
| `optixGetClusterId` / `optixHitObjectGetClusterId` | `GhThreadState.clusterId` from sidecar in H traversal | commit resolves sidecar and fills state | hit record carries cluster id | lookup in CPU map | no cost (one state field) |
| `optixCoopVec*` (16 intrinsics) | `_ghost_coopvec_*` emulation compiled with travlib via NVRTC; scalar or matrix path as available | same rewrite; runs on the HIP-shaded threads | same as H path | scalar CPU | RDNA 3/3.5/4 can use WMMA; RDNA 2 scalar → loss vs Tensor Cores expected; only matters if workloads use coopvec |
| New hit-object getters (9.1) | extend `_ghost_hitobject_*` device functions in travlib | same state/commit handling | same | same | no significant cost |
| Pipeline globals (`optixPipelineSymbolMemcpyAsync`) | per-pipeline device global block, read by rewritten code | same | same | host-side | tiny |
| Compile cache / cancel (`optixTask*`, `optixModuleCancel*`) | Host-only in `ghost_optix_all.cpp`; map to the existing PTX/rewrite cache | same | same | same | cache hits cut first-launch compile latency |
| DMM removed (9.1 ABI) | ABI table + host only | same | same | same | n/a |
| `allowClusteredGeometry` pipeline option | accept/record/validate | same | same | same | none |

---

## 9. Open questions to resolve in Phase 0

1. Exact abiId ovrtx/Isaac Sim 7 asks for (105 vs 118 vs both via fallbacks) and whether it tolerates `NOT_SUPPORTED` for cluster/coopvec entries until implemented.
2. Whether ovrtx actually *uses* clusters (RTX Mega Geometry) in default render modes or only for specific content; is DMM (9.0-era) referenced anywhere?
3. Which coopvec operations are exercised by real workloads (DLSS-RR / neural materials)?
4. Which ovrtx components still call OptiX (OptiX denoiser slots, DLSS-RR guides, neural features, `newton_optix`), what module pipeline they use, and whether they use new PTX features (sm_90 instructions? Turing-targeted PTX level?). The RTX renderer itself uses Vulkan KHR RT, not OptiX. *(Partially answered for ovrtx 0.7.0 in §1.6: `rtx.optixdenoising.plugin.dll` denoiser, `nrend.dll` NuRec renderer, `carb.graphics-optix.plugin.dll` provider; RTX scene renderer stays on Vulkan.)*
5. Which CUDA runtime version is expected (`cudart64_13`?) and whether the identity checks changed. *(ovrtx 0.7.0 ships `cudart64_12.dll` in `gpu.foundation`; runtime module still loads the system driver's `nvcuda`.)*
6. Which dynamic modules ovrtx loads (`libovrtx-dynamic`, `vulkan-1`, `nvoptix`, `nvcuda`, `cudart`, `nvngx`, …) and whether any `nrend`-style module is still shipped. *(Answered for ovrtx 0.7.0 in §1.6: `carb.graphics-vulkan.plugin.dll` + `vulkan-1.dll`; `nrend.dll` still ships as the NuRec/NRE renderer; OptiX denoiser and `carb.graphics-optix` use `nvoptix`/`nvcuda`; neither `nvoptix.dll` nor `nvcuda.dll` is bundled.)*

---

## 10. Fixes backlog — runtime workarounds

Concrete runtime fixes and workarounds needed while upstream issues are open. Add confirmed items here rather than burying them in the phases.

### 10.1 Newton / Warp graph replay on Windows ROCm: `hipGraphInstantiateFlagAutoFreeOnLaunch`

**Status:** Open upstream (Windows-only host stall; alloc-node crash/free bugs when the graph holds stream-ordered allocations). Relevant to Phase 5 (Isaac Lab / Newton workflows through Warp and `newton_warp`, directly or via Ghost). Note: `newton_optix` does not record CUDA graphs (§1.7), so it is not affected by this; the graph-captured Warp paths are.

**Field observation (current, RX 7800 XT, Windows ROCm 10.2):** the Newton Warp backend under Ghost currently runs at about **4 fps (~250 ms per frame)**. Suspected cause: this `AutoFreeOnLaunch` path — in particular the per-MemAlloc-node teardown once the captured graph contains **4-digit numbers of MemAlloc nodes** (Warp's default mempool allocator turns `wp.array` allocations inside `wp.ScopedCapture` into graph MemAlloc nodes; a four-digit node count was observed during capture, before physics playback starts). Arithmetic: 250 ms ÷ 1,000–9,000 nodes ≈ 28–250 µs per node, the same order as a blocking `VirtualMapCommand` enqueue + `awaitCompletion()` per alloc node in `ReleaseCachedMapping`, plus per-node remap and pool cleanup (details below). Not yet confirmed as the sole cause — pending: paired vs unpaired MemAlloc/MemFree node counts, host time inside `wp.capture_launch` vs GPU step time, and an eager (no-graph) A/B run.

**Why it matters here.** Newton captures simulation frames with Warp (`wp.ScopedCapture` / `wp.capture_launch`), and Warp does **not** allocate with plain `cuMemAlloc` / `cudaMalloc`: it allocates through the CUDA stream-ordered memory-pool family (`cuMemAllocAsync`, `cuMemFreeAsync`, `cuMemAllocFromPoolAsync`, `cuMemPool*`), i.e. the HIP mempool family on ROCm 10.2 / HIP 7.17. Ghost already wires that family (see `Source Code/main.rs` lines 1561, 4937, 4945-5087; the comment at 1560-1562 notes that HIP 7.17 implements these on Windows and that `hipMallocAsync()` is legal on a capturing stream — "HIP turns it into a graph memory node"). Warp 1.17 records graph mem-alloc/mem-free nodes for those pool allocations (`main.rs` lines 5088-5094, 5188-5194).

Warp instantiates **every** captured graph with `cudaGraphInstantiateFlagAutoFreeOnLaunch` (`warp/native/warp.cu`, `wp_cuda_graph_create_exec`, flag value `1` in both CUDA and HIP; APIC loaded graphs use `0` in `apic.cu`). In the HIP build that is `hipGraphInstantiateWithFlags(..., hipGraphInstantiateFlagAutoFreeOnLaunch)`. Because Warp captures mempool allocations as MemAlloc nodes whenever arrays are created inside the capture, Newton graphs can carry unfreed graph allocations — so the flag is actually exercised, not theoretical. PyTorch's `CUDAGraph` also always sets this flag (`aten/src/ATen/cuda/CUDAGraph.cpp`), so `torch.cuda.CUDAGraph.replay()` on Windows ROCm is affected too.

**What ROCm 10.2 does on Windows.** Windows defaults to the PAL backend and `AMD_DIRECT_DISPATCH` defaults to `IS_LINUX` (`flags.hpp`), kept off for PAL (`device.cpp`), so `ihipGraphInstantiate` selects `GraphExecClassic` (`hip_graph.cpp`). On every `hipGraphLaunch` of a graph with the flag set and at least one node (`projects/clr/hipamd/src/hip_graph_internal.cpp`, `GraphExecClassic::Run`), the calling thread:

1. calls `ReleaseCachedMapping` for every MemAlloc node,
2. calls `parentGraph->FreeAllMemory(launch_stream)` → `MemoryPool::FreeAllMemory` walks the **device-wide** graph memory pool's `busy_heap_` and frees every busy allocation, including allocations owned by other graph execs,
3. resets `parentGraph->memalloc_nodes_ = 0`,
4. if `!AMD_DIRECT_DISPATCH`, calls `launch_stream->finish()` → `HostQueue::finish` blocks until all previously queued work on the launch stream has drained.

The block is gated only on the flag and a non-empty graph, not on the graph actually having allocation nodes. Linux forces `AMD_DIRECT_DISPATCH = true` after successful ROCr init and skips the final `finish()`, so this is effectively Windows-only.

**Consequences (Windows ROCm 10.2; still present in 10.3/10.4 nightlies and `develop`):**

- **Performance:** every graph replay waits for the launch stream to drain before the next launch is enqueued, so Newton's step loop / RL loop becomes host-synchronous with the GPU (no launch-ahead), even for graphs with no allocation nodes. Upstream repro (`ROCm/rocm-systems#18189`): 4 launches ≈ 13 ms host with the flag vs ≈ 0.02 ms without (≈5 ms of GPU work per kernel); PyTorch `CUDAGraph` per-block replay showed 190 ms host for 195 ms GPU vs ~60 ms host eager. The kernels themselves are not slower.
- **Correctness (when the graph holds MemAlloc nodes, as Warp-mempool captures do):**
  - `FreeAllMemory` frees other graphs' allocations from the device pool → `hipErrorInvalidValue` / GPU page fault in multi-graph workloads (e.g. separate reset and step graphs, multiple solvers/envs) (`#18696`, open PR).
  - Back-to-back relaunch while the previous launch is still running races the calling thread against the runtime worker thread → access violation in `amdhip64_7.dll` or `hipErrorInvalidValue` (`#16265`, open).
  - `hipFreeAsync` of graph-allocated memory followed by an AutoFree graph launch hangs on Windows (`#18659`, open).
  - In-graph free followed by an unfreed allocation segfaults on the second launch (Linux too) (`#17802`, open).

**Cost when the graph has N MemAlloc nodes (the Warp-mempool case):** the zero-alloc stall above is not the whole story, and graphs like Newton's with 4-digit MemAlloc node counts hit a worse path on every replay:

- **Matched MemAlloc + MemFree pairs** (temporaries released while capture is open — Warp records a MemFree node for these): after the first launch each `GraphMemAllocNode` has `mapped_ = true` (`hip_graph_internal.hpp` 3615-3632). On every subsequent AutoFree launch, `ReleaseCachedMapping` (`hip_graph_internal.hpp` 3683-3710) creates a `VirtualMapCommand`, enqueues it on the launch stream, and calls `awaitCompletion()` — a **host-blocking wait per alloc node** while `!AMD_DIRECT_DISPATCH` — then clears `mapped_`; the next launch re-maps all N allocations (`relaunch = false`, `hip_graph_internal.hpp` 3552-3605). That is O(N) blocking host round trips per replay, before kernels run.
- **Unpaired MemAlloc nodes** (arrays that survive capture): `mapped_` stays false, but `FreeAllMemory` walks the device-wide `busy_heap_` and calls `FreeMemory` per allocation (pool lock, heap removal, unmap enqueue) — O(N) host work per launch — then `finish()` drains it. Plus the cross-graph free / crash bugs above.
- Order of magnitude: N in the thousands × tens of microseconds per blocking round trip = tens to hundreds of ms per replay, i.e. the dominant cost of a 250 ms / 4 fps frame. Verify with node counts and host-time measurement before attributing solely to this.

**Ghost status today (`main@747e595`).** No mitigation:

- Ghost does not define `cuGraphInstantiate*`, `cuGraphCreate` or `cuGraphLaunch`; those ZLUDA `cu*` exports are PE-forwarded to `nvcuda_zluda.dll` (and `cuGetProcAddress` falls through to ZLUDA for anything not overridden — `Source Code/main.rs` 522-556, 5904-5942, 6234). ZLUDA's `graph::instantiate_with_flags` calls `hipGraphInstantiateWithFlags(graph_exec, graph, flags)` unchanged (`zluda/src/impl/graph.rs`; same pass-through for `cuGraphInstantiateWithParams` in the local patch series), and `cuGraphLaunch` → `hipGraphLaunch`.
- Ghost's direct HIP overrides for the Warp 1.17 capture helpers (`cuGraphAddMemFreeNode`, `cuStreamUpdateCaptureDependencies`, `cuGraphNodeGetDependentNodes`, `cuGraphNodeGetType`, `cuGraphMemAllocNodeGetParams`, `cuGraphUpload`, etc. — `main.rs` 5088-5208) exist so capture reaches step one, but none filter instantiate flags. `cuGraphUpload` → `hipGraphUpload`; the stall is reached through ZLUDA's `cuGraphLaunch` forwarder.
- The generated cudart shim (`ghost_cudart.cpp`, `main.rs` 13563-14955) only stubs `cudaGraphCreate` / `cudaGraphInstantiate` / `cudaGraphLaunch` (801) and `cudaGraphDestroy` / `cudaGraphExecDestroy` (0); it does not export `cudaGraphInstantiateWithFlags`. Warp links `cudart_static` by default (`warp/CMakeLists.txt`), so its runtime calls resolve through the driver-API path above.
- Ghost sets `HSA_OVERRIDE_GFX_VERSION`, `HIP_VISIBLE_DEVICES`, `HSA_ENABLE_SDMA`, but never `AMD_DIRECT_DISPATCH` / `GPU_ENABLE_PAL` (`main.rs` 15251-15257).

**Upstream tracker (checked 2026-12-27):** `#18189` (host block per launch) open; `#16265` (relaunch crash) open; `#17802` (in-graph free segfault) open; `#18659` (hang after `hipFreeAsync` of graph memory) open; PRs `#16466` and `#18696` open — both keep `finish()` (PR `#16466`: "This change adds no new host wait"; graphs with no alloc nodes still hit `finish()` per `#18189` / `#18696` review); PR `#14563` merged (caches the MemAlloc node list, removing only the per-launch full-topology scan). `develop` still contains the `FreeAllMemory` + `finish()` block.

**Fixes / workarounds to implement:**

1. **Ghost nvcuda wrapper, tier 1 — `cuGraphInstantiateWithFlags` (plus `cuGraphInstantiateWithParams`, `cuGraphInstantiate`, `_v2`), routed in `ghost_route_proc_address`; strip the flag for alloc-free graphs.** At instantiate time enumerate the graph with `hipGraphGetNodes` + `hipGraphNodeGetType` and log the census (`MemAlloc`, `MemFree`, paired, unpaired, other nodes). If the graph has **no** `hipGraphNodeTypeMemAlloc` nodes, clear bit `0x1` (`CU_GRAPH_INSTANTIATE_FLAG_AUTO_FREE_ON_LAUNCH` / `hipGraphInstantiateFlagAutoFreeOnLaunch`) before calling `hipGraphInstantiateWithFlags`: with zero alloc nodes the repeat-launch counter (`GetMemAllocNodeCount()`) never rises above 0, so relaunch stays valid and both `FreeAllMemory` and `finish()` are bypassed. (In the cudart shim the HIP entry points are already declared, `main.rs` 1586 / 1599; `hipGraphMemAllocNodeGetParams` / `hipGraphMemFreeNodeGetParams` give the `dptr` values for pairing via `hipMemAllocNodeParams.dptr` / `hipMemFreeNodeParams.dptr`.)
2. **Ghost nvcuda wrapper, tier 2 — paired-alloc graphs (the suspected 4 fps / 4-digit-node Newton case).** If every `MemAlloc` node has a matching `MemFree` node in the same graph (no unpaired allocations), clear bit `0x1` and call `hipStreamSynchronize(launch_stream)` immediately before `hipGraphLaunch` (and `_ptsz`): the sync guarantees the previous launch's free nodes have decremented `memalloc_nodes_` back to 0 so the repeat-launch check passes, while skipping the per-node `ReleaseCachedMapping` blocking `awaitCompletion()` calls, the `FreeAllMemory` walk and the per-launch remap churn. The cached physical buffers are then reused through the normal `relaunch = true` path. This keeps the same host stream-drain wait as today's `finish()` but removes the O(N) blocking teardown — the suspected main cost of the 4 fps frame. Requirements: intercept `cuGraphLaunch` / `cuGraphLaunch_ptsz` in Ghost (currently forwarded to ZLUDA), keep per-`graph_exec` classification state, and reclassify (or fall back to the flag) on `cuGraphExecUpdate`. Never use this tier if any unpaired `MemAlloc` remains. Untested on hardware — validate before enabling by default.
3. **Prefer alloc-free captures for Newton.** Capture kernels only: pre-allocate state, contacts, solver scratch and controls before `wp.ScopedCapture`, update arrays in place, run one eager warm-up frame first (Newton's documented graph pattern, `newton/docs/guide/performance.rst`). Then tier 1 applies and replay is fully asynchronous. Because Warp enables the mempool allocator at init (`warp/_src/context.py` 6797-6824; `WARP_ENABLE_MEMPOOLS_AT_INIT=0` or `wp.set_mempool_enabled(device, False)` disables it), any `wp.array` created inside the capture becomes a MemAlloc node; disabling the mempool makes those allocations fail loudly so they can be found and hoisted out of the capture. The RX 7800 XT 4 fps case had 4-digit MemAlloc node counts, so this is likely the highest-leverage Newton-side change too.
4. **For graphs that must keep AutoFree (unpaired allocations):** serialize / avoid concurrent AutoFree graphs on Windows; synchronize after `hipFreeAsync` of graph-allocated memory before launching another AutoFree graph (Warp's ROCm workaround for `#18659`); do not destroy graphs or free graph allocations while other AutoFree graphs are launching. Track PRs `#16466` and `#18696`, but neither removes the per-launch `finish()`.
5. **Do not rely on `AMD_DIRECT_DISPATCH=1`.** It skips the `finish()` branch, but the source states PAL cannot support direct dispatch unless forced and forcing it on Windows is untested/unstable — experiment only. `hipStreamSynchronize` before launch without clearing the flag is only the `#16265` crash workaround and does not remove the O(N) `ReleaseCachedMapping` / `FreeAllMemory` work.
6. **Tests to add with the Ghost hooks:** trace/regression that an alloc-free captured graph (`wp.ScopedCapture` + `wp.capture_launch` loop) instantiates with the flag cleared and `cuGraphLaunch` returns in microseconds while GPU work is outstanding; a captured-temporaries graph (paired allocs) uses tier 2 and host time per `cuGraphLaunch` drops from O(N) blocking awaits to one sync; a graph with an unpaired mempool allocation keeps the flag; a multi-graph (reset + step) stress run on Windows ROCm 10.2 for the `#18696` cross-graph free fault; version-drift check for the `cuGraphInstantiate*` / `cuGraphLaunch*` wrappers across ROCm/ZLUDA updates.

### 10.2 `GHOST_TRACE` tracer - hot-path overhead and correctness bugs (Isaac Sim / PhysX / Warp)

**Status:** Reported from a code review of `_ghost_trace_fast_internal` (2026-12-28); verify line/symbol references against the current tracer source before patching. Relevant to Phase 5 (Isaac Sim / PhysX / Warp sessions with the tracer compiled in), long-running sessions, and live demos.

**A. Why `GHOST_TRACE=0` is still far slower than sub-microsecond**

Even with tracing disabled, every call through `_ghost_trace_fast_internal` currently executes all four of these:

1. **Formatting before the guard:** `FormatTimestamp` + indent + `_snprintf_s(line[512], ...)` run before `if (g_TraceEnabled || is_failure)`. A full timestamped 512-byte log line is formatted on every happy-path call and discarded.
2. **Loader calls per call:** `GetCallerModule(ret_addr)` calls `GetModuleHandleExA` + `GetModuleFileNameA` on every call, hitting the Windows module list / loader synchronization under the hood; brutally expensive under multithreaded PhysX/Warp. Fix: small fixed-size `ret_addr` → caller string cache, or resolve the caller only when `g_TraceEnabled || is_failure`.
3. **Global lock per call:** `RecordCallerDllCall` takes a global `CRITICAL_SECTION g_CallerLock` and performs linear `_stricmp`/`strcmp` scans over `g_CallerDlls[64]` and `funcs[128]` on every call - a global hot-path mutex inside the tracer.
4. **With `GHOST_TRACE=1`:** `setvbuf(..., _IONBF, 0)` (one unbuffered OS write syscall per line) plus `fprintf(stderr, ...)` on every call will tank FPS immediately during a live demo.

**B. Three real correctness bugs**

1. **Silent first-failure loss after call #131,072.** `g_FirstFailureIdx` stores a monotonic index via `InterlockedCompareExchange(&g_FirstFailureIdx, index, -1)`, but `WriteRunReport` and `FlushTraceBuffer` test `if (ff_idx >= 0 && ff_idx < (LONG)TRACE_BUFFER_SIZE)`. In a long Isaac Sim / PhysX session (tens or hundreds of thousands of CUDA calls), a first failure at call #131,073 or later fails that check and both functions print "NO TRACED CUDA ERROR DETECTED". Fix: use 64-bit indices and test `(g_TraceHead - ff_idx) < TRACE_BUFFER_SIZE`; or copy a dedicated `TraceEntry g_FirstFailureEntry` at the moment the `InterlockedCompareExchange` wins, so ring wrap can never overwrite it.
2. **Init and struct races in `RecordCallerDllCall` / `RecordZludaResult` / `RegisterRoute`.** `if (!g_CallerLockInit) { InitializeCriticalSection(&g_CallerLock); g_CallerLockInit = 1; }` (likewise `g_TraceLockInit` / `InitTracer`) can double-init when two PhysX threads hit it at the same time → replace with `InitOnceExecuteOnce`. `RecordZludaResult` / `RegisterRoute` / `RecordGuid` do `idx = InterlockedIncrement(&count) - 1` and write the symbol while other threads `strcmp` up to `count` → half-written strings / duplicate rows; `total_duration_us += dur` and `max_duration_us` are non-atomic.
3. **Hygiene checks.**
   - Line ~197 (`TOOLS_RUNTIME_CALLBACK_HOOKS`): `{..., 0x2E, 0x74, 0x2E, 0x74, ...}` - double-check the repeated `2E 74` byte pair against ZLUDA's `dark_api` GUID bytes.
   - `GetTimeMicroseconds()`: `(counter.QuadPart * 1000000) / g_PerfFreq.QuadPart` can overflow signed 64-bit after ~2.5 h if a CPU/system ever exposes a 1 GHz QPC frequency (harmless at Windows' standard 10 MHz, ~292 years), but `sec * 1000000 + (rem * 1000000) / freq` is cleaner.

**C. Fast patch list**

1. Guard `FormatTimestamp` + indent + `_snprintf_s` inside `if (g_TraceEnabled || is_failure)`.
2. Move `GetCallerModule` + `RecordCallerDllCall` behind `if (g_TraceEnabled || is_failure)` (or cache `ret_addr` lock-free) - instantly removes the global `g_CallerLock` and the loader-lock storm from `GHOST_TRACE=0`.
3. Copy `g_FirstFailureEntry` when the `InterlockedCompareExchange` wins so failures past call #131,072 are never dropped; replace manual `*Init` flags with `InitOnceExecuteOnce`.

### 10.3 Live monitoring dashboard: 10 Hz ANSI reader thread instead of `fprintf` per call

The separate `g_FirstFailureEntry` + `is_failure` guard from §10.2 also makes it possible to drop `fprintf(stderr, ...)` under `GHOST_TRACE=1` and instead spawn a 10 Hz reader thread displaying live (useful for long sessions, benchmarks and live demos):

- `g_StatTotal`, `g_StatSpoof`, `g_StatForward`, `g_StatError`
- `g_Histogram[]`
- the latest 6-8 entries from `g_TraceBuffer`

This gives a live ANSI dashboard without nuking a single FPS. Proposed follow-up artifact: cleaned-up drop-in `_ghost_trace_fast_internal` plus the 10 Hz dashboard thread (not implemented/integrated yet).

---

## 11. References

- Isaac Sim 7.0.0a2 docs: https://docs.isaacsim.omniverse.nvidia.com/7.0.0a2/index.html (about, libraries, installation, roadmap, migration audit)
- Isaac Sim requirements: https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html
- Isaac Sim GitHub releases v7.0.0a1 / v7.0.0a2: https://github.com/isaac-sim/IsaacSim/releases
- Isaac Lab renderers (OVRTX, newton_optix / OptiX 9.1 note): https://isaac-sim.github.io/IsaacLab/main/source/concepts/renderers.html
- ovrtx repo + docs + driver requirements: https://github.com/NVIDIA-Omniverse/ovrtx , https://nvidia-omniverse.github.io/ovrtx/driver_requirements.html
- OptiX 9.x headers: https://github.com/NVIDIA/optix-dev (tags v8.1.0, v9.0.0, v9.1.0)
- OptiX 9.0 release announcement and RTX Mega Geometry blog: https://forums.developer.nvidia.com/t/optix-9-0-release/322842 , https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry
- OptiX 9.1 release: https://forums.developer.nvidia.com/t/optix-9-1-release/354119
- Vulkan `VK_NV_cluster_acceleration_structure`: https://docs.vulkan.org/refpages/latest/refpages/source/VK_NV_cluster_acceleration_structure.html
- `VK_AMDX_dense_geometry_format`: https://docs.vulkan.org/refpages/latest/refpages/source/VK_AMDX_dense_geometry_format.html · https://gpuopen.com/learn/dense-geometry-format-amd-vulkan-extension · AMD GPUOpen DGF SDK https://gpuopen.com/dgf
- `VK_AMDX_multi_level_acceleration_structure` (RT-MLAS): https://docs.vulkan.org/refpages/latest/refpages/source/VK_AMDX_multi_level_acceleration_structure.html · proposal https://docs.vulkan.org/features/latest/features/proposals/VK_AMDX_multi_level_acceleration_structure.html · AMD Playground https://github.com/GPUOpen-LibrariesAndSDKs/AccelerationStructurePlayground
- OptiX SubD sample (clusters/dynamic subdivision): https://github.com/nvidia/optix-subd
