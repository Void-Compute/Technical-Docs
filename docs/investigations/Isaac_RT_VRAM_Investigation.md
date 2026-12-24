# Isaac Sim 6.2 / Ghost / AMDVLK — VRAM, RT Stack, and Physics Investigation Notes

> **Document status:** HISTORICAL - Investigation log (2026-12-17); the root cause was resolved by the SPIR-V constant-array merge shipped in Beta v2. See [status convention](../../README.md#document-status-convention).


Last updated: 2026-12-17 (while a new Isaac run with SPIR-V dump enabled was in progress).

This document records the investigation into:
- the ~7.5–8 GiB VRAM allocation at the first ray-tracing viewport frame,
- VRAM reporting mismatches seen by Isaac Sim / Warp versus Adrenaline,
- the PhysX `719` crash on pressing Play,
- the frame-rate drop that occurs only when physics starts,
- how NVIDIA handles the same RT workload compared with AMDVLK/PAL.

---

## Tag legend

| Tag | Meaning |
|---|---|
| `[VERIFIED]` | Directly measured/reproduced with logs, standalone test programs, scripts, or exact arithmetic on measured values. |
| `[PE]` | Static evidence from Windows PE binaries (driver `.dll`/`.sys`/manifest: strings, exports, imports, disassembly). |
| `[SRC]` | Evidence from reference source trees under `research/` (AMDVLK 2025.Q2.1, PAL, LLPC, GPURT). Installed 2026 driver may differ. |
| `[INFERRED]` | Strong conclusion derived from verified evidence, source, or binary analysis; not necessarily directly instrumented end-to-end in Isaac. |
| `[ASSUMED]` | Working assumption or hypothesis that still needs confirmation. |
| `[WEB]` | Public NVIDIA/user reports, docs, or benchmark pages. |
| `[OPEN]` | Still unresolved / next work item. |

---

## 1. Current bottom line

- `[VERIFIED]` The ~7.6–8.1 GB jump is dominated by AMDVLK/PAL allocating a **compute scratch ring** sized from the ray-tracing pipeline's worst-case per-thread stack:
  `stack_bytes × 32 lanes × 1,922 wave slots`.

> **Attribution note.** The ~7.6 GB figure describes the dominant scratch reservation attributed to the main ray-tracing pipeline (`124,000 B × 32 × 1,922 = 7,626,496,000 B`). It is not a claim that every byte allocated during pipeline creation belongs to this reservation: the measured heap delta also includes other application and driver allocations that coincide with pipeline creation and the first trace submission, and those are not attributed to the scratch ring.
- `[VERIFIED]` The current main RT pipeline computes `formula = 124,000 bytes` per thread (`RTMAIN_SUMMARY`, run PID 18600).
- `[VERIFIED]` 92% of that stack is one class of shader: **20 of 178 pipeline libraries** have `maxIsec = 114,512 bytes` (procedural intersection shaders / procedural hit groups: `stages=0x1600`, `stageCount=3`, `gtype=2`). Every other intersection shader is ~992 B.
- `[VERIFIED]` Without those giant intersection stacks, the same formula drops to `10,672 bytes` → scratch ring `~656 MB` instead of `~7.6 GB`.
- `[VERIFIED]` `CpsFlags=0` did **not** fix it because the stack went into the PAL scratch ring either way (default already `CpsFlags=0`).
- `[VERIFIED]` `LlpcRaytracingMode=Legacy` reduced the stack only from ~128 KiB to 124,000 B (`~0.5 GB` VRAM saved), because the giant intersection stack still dominates.
- `[VERIFIED]` Ghost's Vulkan layer is **not** the cause: it does not alter RT create info, pipeline stack, or SPIR-V code; a standalone test without Ghost reproduces the PAL scratch-ring scaling.
- `[OPEN]` The next step is inspecting the dumped SPIR-V of those giant intersection shader modules to determine why LLPC gives them 114,512-byte stacks (explicit local array vs. spill/codegen issue), then deciding a safe mitigation.

---

## 2. Environment and key paths

- `[VERIFIED]` GPU: AMD Radeon RX 7800 XT (RDNA3 / gfx1101), 16 GiB VRAM class.
- `[VERIFIED]` Spoof profile: NVIDIA GeForce RTX 2080 Ti (vendor `0x10DE`, device `0x1E04`, SM 7.5, driver string `610.81` in Vulkan props), SER hidden intentionally.
- `[VERIFIED]` Active AMD Vulkan driver folder: `C:\Windows\System32\DriverStore\FileRepository\amdvlk.inf_amd64_09bfca2c73bb290a\amdvlk64.dll` (9.2.10.421); other versions exist in DriverStore.
- `[VERIFIED]` Isaac Sim Full (Newton Physics) 6.2.0, launched from Ghost shell via `run --no-tui isaac-sim.newton.bat`; Ghost injects `--/app/vulkan=true`.
- `[VERIFIED]` Ghost executable: `<GHOST_ROOT>\target\release\ghost_amd.exe`; portable runtime tree resolves to `<GHOST_ROOT>\target\release\.ghost` (next to exe).
- `[VERIFIED]` Primary source: `<GHOST_ROOT>\src\main.rs` (embedded C++ blocks for stub, Vulkan layer, CUDA interop, cudart).
- `[VERIFIED]` Logs: `<LOG_DIR>\`:
  - `mem_probe.log` (appended by current/future runs; local, not copied by <ADMIN_ACCOUNT> helper)
  - `ghost_trace.log`, `latest_kit.log` (refreshed by `_sync_logs.ps1` via `runas /savecred /user:<ADMIN_ACCOUNT>`)
  - `mem_probe_run1.log`, `mem_probe_run2_hang.log` (archived)
- `[VERIFIED]` NVIDIA driver package inspected offline: `<NVIDIA_DRIVER_PACKAGE>\Display.Driver`.

---

## 3. Constraints that remain in force

- `[VERIFIED]` Keep Turing spoof: NVIDIA RTX 2080 Ti name, compute capability 7.5, SER disabled intentionally.
- `[VERIFIED]` Do not add OptiScaler/OpenNRR source to Ghost; denoising stays on GPU; OIDN remains in every OptiX backend; spatial fallback remains until OIDN 3 temporal AOV.
- `[VERIFIED]` Never manually edit deployed `ghost_vulkan_layer.dll`; edit embedded source in `src/main.rs`, rebuild `target\release\ghost_amd.exe`, and let startup recompile payload.
- `[VERIFIED]` Do not set `FORCE_DISABLE_DRIVER_SHADER_CACHE_WRAPPER_WINDOWS_ONLY`.
- `[VERIFIED]` Do not hardcode new paths into environment variables (release software). Runtime-resolved paths under Ghost's `.ghost` tree are used; markers gate diagnostics.
- `[VERIFIED]` Marker-gated diagnostics remain permanent:
  - `<LOG_DIR>\nvapi_probe.on` → `nvapi_probe.log`
  - `<LOG_DIR>\ptx_probe.on` → `ptx_probe.log`
  - `<LOG_DIR>\mem_probe.on` → `<LOG_DIR>\mem_probe.log` (or local path as configured)
- `[VERIFIED]` Assistant must not launch Isaac; only user launches/runs Isaac and presses Play.
- `[VERIFIED]` <ADMIN_ACCOUNT> logs are pulled with:
  `runas /savecred /user:<ADMIN_ACCOUNT> "powershell -NoProfile -ExecutionPolicy Bypass -File <GHOST_ROOT>\_sync_logs.ps1"`
  and waiting for `<LOG_DIR>\latest_copy_done.txt` to update.
- `[VERIFIED]` Builds must stay in `<GHOST_ROOT>` (no alternate target dir).

---

## 4. Run timeline and findings

| Run | Time | Change under test | Result |
|---|---|---|---|
| 1 | 12:37–12:40 | Initial memory probe | Jump observed at 12:38:23: heap[1] usage `0.968 → 8.479 GiB` (+7.51 GiB) around `vkAllocateMemory(377600)`; PhysX 719 on Play at 12:40:16. |
| 2 | 13:42–13:43 | Cross-thread budget watchdog | Deadlock at `vkDeviceWaitIdle` during second VkDevice creation; watchdog removed permanently. |
| 3 | 13:58–13:59 | Probe + EVT logging, no watchdog | Viewport opened; jump pinpointed at first `vkCmdTraceRaysKHR` (523×295); 719 crash reproduced on Play. |
| 4 | 14:08–14:09 | Added AS build-size/geometry logging, trace rays, slow submit timing | AS builds tiny; first TraceRays 523×295 followed by slow 310 ms submit and +8 GB jump. |
| 5 | 14:30–14:32 | `CpsFlags=0` via portable `AMD_CONFIG_DIR` file | Same jump (~+8.17 GB delta); no VRAM change. |
| 6 | 14:41–14:53 | Added `LlpcRaytracingMode=1` (Legacy) | All RT pipelines recompiled; jump reduced to ~+7.68 GB (ring ~7.55 GB); empty viewport 108.5 fps; Adrenaline 12,140 MB. |
| 7 | 15:14 | Added RT stack probe (`vkGetRayTracingShaderGroupStackSizeKHR`) | `RTMAIN_SUMMARY formula=124,000 B`; 20 libraries with `isec=114,512 B`; jump +7.747 GB matches scratch ring formula. |
| 8 | 15:2x | Module hash logging + marker-gated SPIR-V dump | Pending: inspect dumped intersection SPIR-V. |

---

## 5. VRAM reporting mismatch (partially fixed)

- `[VERIFIED]` Canonical spoofed total VRAM: **16 GiB = 17,179,869,184 bytes** until final memory fixes; implemented across `cuDeviceTotalMem_v2`, `cuMemGetInfo_v2`, `cudaMemGetInfo`, `cudaGetDeviceProperties.totalGlobalMem`, NVML and `ghost_get_mem_info`.
- `[VERIFIED]` Warp previously reported 4 GiB because it resolved the older non-`_v2` symbol; fixed by making `cuGetProcAddress` version-aware: `cudaVersion >= 3020` routes `cuDeviceTotalMem`/`cuMemGetInfo` to `_v2` (matching ZLUDA process table).
- `[VERIFIED]` Removed `#pragma pack(push,1)` from `cudaDeviceProp`; restored real CUDA ABI offsets (`totalGlobalMem` at `0x120`) and added `static_assert`s.
- `[VERIFIED]` Run 6 screenshot showed Isaac overlay `NVIDIA GeForce RTX 2080 Ti: 8.4 GiB used, 6.6 GiB available` while Adrenaline showed `GPU MEM UTIL 12140 MB`.
- `[INFERRED]` This difference is accounting, not two independent allocations:
  - Adrenaline/WDDM reports all dedicated GPU allocations, including AMDVLK internal pools (the multi-GB scratch ring, descriptor pools, etc.).
  - Isaac's overlay comes through our spoofed CUDA/HIP/NVML free-memory path and does not count internal Vulkan driver allocations the same way; GiB vs MB also differs.
- `[OPEN]` Optional later polish: make the CUDA/HIP free-memory reporting align more closely with total minus real driver usage/budget if desired.

---

## 6. Probe/logging architecture in the Ghost Vulkan layer

- `[VERIFIED]` Marker-gated memory probe:
  - helpers tagged `[STUB]`, `[RUNTIME]`, `[VK]`, `[CUDART]`, `[INTEROP]`
  - logs `VKALLOC req/done`, `VKFREE`, `VKIMG`, `VKBUF`, `BUDGET memprops2.before_zero heap[n] budget=... usage=...`, `EVT ...` lines, etc.
- `[VERIFIED]` Driver budget polling comes from the app's own `vkGetPhysicalDeviceMemoryProperties2` call (~100 ms cadence) plus driver-call-free `EVT` markers.
- `[VERIFIED]` Watchdog experiment (calling real `vkGetPhysicalDeviceMemoryProperties2` from arbitrary hooks/cross-thread) deadlocked the process during second VkDevice creation; it was removed and must not be reintroduced.
- `[VERIFIED]` Forwarding-only diagnostic hooks:
  - `vkQueueBindSparse`, `vkCreateAccelerationStructureKHR`, `vkGetAccelerationStructureBuildSizesKHR`, `vkBuildAccelerationStructuresKHR`, `vkCmdBuildAccelerationStructuresKHR`, `vkCmdBuildAccelerationStructuresIndirectKHR`, `vkCmdTraceRaysKHR`, `vkCmdTraceRaysIndirectKHR`, slow `vkQueueSubmit` timing.
  - Fixed void-return logging bug in `Hook_vkCmdBuildAccelerationStructuresKHR` (previously printed garbage `rc=1224710432`).
- `[VERIFIED]` AS build-size/geometry probe:
  - logs `ASSIZES` with `maxPrim`, `as`, `upd`, `bld`, `LARGE` if >256 MiB.
  - logs `ASCMDBUILD` with range primitive count, offsets, geometry type, vertex/index addresses, etc.
- `[VERIFIED]` Trace-rays probe:
  - logs `EVT vkCmdTraceRaysKHR idx=... dims=WxHxD rays=... changed=...`
- `[VERIFIED]` Slow submit probe:
  - logs `EVT vkQueueSubmit idx=... count=... rc=... ms=...` when `ms >= 5` or first 8 submits.
- `[VERIFIED]` RT stack probe:
  - resolves `vkGetRayTracingShaderGroupStackSizeKHR` through the next device proc addr.
  - logs `RTLIBSTACK` for each RT library, `RTMAIN[n]` for each linked main-pipeline group (up to 256 group detail lines), `RTMAIN_SUMMARY` with formula, `RTPIPESTACK` for standalone RT pipelines.
  - logs `RTLIBMOD` (stage/module/size/SHA-256) for libraries with `maxIsec >= 2048`.
- `[VERIFIED]` Existing SPIR-V dumping:
  - `ghost_dump_rt_spv()` checks `GHOST_DUMP_SPV` (non-empty/non-zero) and writes to `GHOST_SPV_DIR` or fallback `<SPV_DUMP_DIR>` as `spv_<pid>_<module>_<size>_<sha>.spv`.
  - Only RT-looking modules (capability 4472/4479/5340 or execution model 5313..5318) are dumped.
- `[VERIFIED]` New marker-gated dump activation in Ghost:
  - if `paths._base.join("spv_dump.on")` exists (currently `target\release\.ghost\spv_dump.on`), Ghost sets `GHOST_DUMP_SPV=1` (if unset) and `GHOST_SPV_DIR=<.ghost>\spv_dump` (if unset), creating the directory and logging it.
  - No hardcoded path; remove marker to disable.
- `[VERIFIED]` Rebuilt `target\release\ghost_amd.exe` after stack/module logging (latest build 15:20:29, 8,731,136 bytes).

---

## 7. Locating the 7.5–8 GiB jump

### 7.1 False leads ruled out

- `[VERIFIED]` Four AS builds at startup are small:
  - `ASSIZES` for four BLAS: `prim=40/50/2/800`, `as=6828/8532/788/130572 B`, `bld=5904/7360/384/116352 B`.
  - `ASCMDBUILD` geometry verified as triangles; these are not the jump source.
- `[VERIFIED]` `ASSIZES idx=0` with `maxPrim=16,777,216`, `as=3,869,944,832`, `bld=2,572,506,544` at ~14:08:56 was only a size query; no matching allocation followed.
- `[VERIFIED]` `vkAllocateMemory(377600)` dedicated to external fmt `0x4C` 523×295 LINEAR image appears at the jump window but is only a **victim of lock contention**:
  - starts at e.g. 13:58:40.680, completes ~248 ms later;
  - concurrently another thread finishes a slow `vkQueueSubmit` (`243–310 ms`) that allocates the huge driver internal block;
  - budget poll sees the jump before the 377600 allocation completes.
- `[VERIFIED]` Descriptor pools (6,293,536 descriptors per giant pool, two pools) explain only hundreds of MB (~342 MB internal each), not 7.5 GB.
- `[VERIFIED]` Ghost layer was inspected and ruled out:
  - `Hook_vkCreateShaderModule` only logs/hashes/dumps SPIR-V; no code rewrite (only warning if SER extension remains).
  - `Hook_vkCreateRayTracingPipelinesKHR` logs create info and forwards unchanged.
  - `Hook_vkCmdTraceRaysKHR` logs and forwards.
  - Layer hides SER for the Turing spoof; does not change `maxPipelineRayRecursionDepth`, stack size, pipeline libraries, or PAL settings.
  - Standalone `vkrt_test.exe` (without Ghost layer) reproduced the scratch-ring scaling.
- `[VERIFIED]` `CpsFlags=0` config file did not change VRAM; default is already effectively scratch/non-global behavior in our standalone test, and both paths end with the same enormous stack.
- `[VERIFIED]` Lowering `maxRec` would be nearly useless here:
  - formula uses `rayGen + min(1,d)*max(hit,miss,isect+any) + d*max(hit,miss) + 2*callable`
  - with `depth=3`, hit/miss terms contribute only ~1,776–5,328 B; intersection term 114,512 B is not multiplied by recursion depth.
  - `[ASSUMED]` Lowering depth below 3 may also break recursively traced rays in miss shaders (old SPIR-V dump shows `MissKHR` modules containing `OpTraceRayKHR`).

### 7.2 Verified jump characteristics

- `[VERIFIED]` First `vkCmdTraceRaysKHR` on the main viewport is `523x295x1 = 154,285 rays` (e.g., 14:09:02.036, 14:44:48.300, 15:14:41.396).
- `[VERIFIED]` Immediately after the first TraceRays recording, a queue submit on another thread blocks for ~243–310 ms and `heap[1]` usage jumps:
  - Run 3: `+8,063,156,224 B` total delta (post usage `9,106,255,872`).
  - Run 4: `+7,994,998,784 B` total delta (post usage `9,106,255,872`).
  - Run 5 (CpsFlags=0): `+8,165,916,672 B` total delta (post usage `9,106,255,872`).
  - Run 6 (Legacy): `+7,678,328,832 B` total delta (post usage `8,694,861,824`; later polls ~9.19 GB).
  - Run 7 (stack probe): `+7,747,796,992 B` total delta at `15:14:41.497`, slow submit 276 ms.
- `[VERIFIED]` Post-jump budget usage is identical across runs when the same app allocations occurred; the driver-internal allocation is deterministic for the same stack size.
- `[VERIFIED]` Run 4/7 math confirms the slow submit is the allocation point (first trace rays records into cmd buffer, then submit triggers PAL scratch ring validation/growth).

### 7.3 Standalone reproduction (`vkrt_test`)

- `[VERIFIED]` Built standalone Vulkan RT test at `<TEMP_DIR>\vkrt_test`:
  - `compile_spv.cpp/.exe` loads `<GHOST_ROOT>\.ghost\slang\slang-glslang.dll`, calls `glslang_compile_1_3` (or `_1_2`) to compile GLSL RT stages to SPIR-V.
  - DXC at `C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\dxc.exe` failed with "SPIR-V CodeGen not available"; hence Slang glslang DLL.
  - `raygen.comp`, `miss.comp`, `closesthit.comp` compiled to `*.spv`.
  - `vkrt_test.cpp/.exe` creates RT BLAS/TLAS, descriptor set, RT pipeline (optionally many stage/group variations), SBT, records `vkCmdTraceRaysKHR`, measures `vkQueueSubmit`, and queries `VK_EXT_memory_budget`.
- `[VERIFIED]` Synthetic shader stack tests (local GLSL arrays create known per-thread stack):
  - With `float tmp[64]` (~256 B stack), `CpsFlags=1`: global CPS allocation scales with ray count up to ~65,536 threads; `CpsFlags=0`: fixed scratch ring ≈ `256 B × 32 × 1,922` (~16.25 MB measured delta including overhead).
  - With `float tmp[256]` (~1,024 B stack), `CpsFlags=0` at 128×128: ~63.4 MB delta; matches scratch-ring scaling.
  - With `float tmp[2048]` (~8,192 B stack), `CpsFlags=0` at 64×64: delta `503,840,768 B`; `8,192 × 32 × 1,922 = 503,840,768` exactly (1,922 wave slots verified).
  - `CpsFlags=1` at same 8 KB stack allocated only ~67 MB (per active ray cap), showing `CpsFlags` switches between per-wave scratch ring and per-ray global stack.
  - `LlpcRaytracingMode=1` (Legacy) on synthetic local-array shader did not reduce local-array stack (still ~503 MB).
- `[VERIFIED]` Config discovery in standalone test:
  - `AMD_CONFIG_DIR\amdVulkanSettings.cfg` works when using **hashed** setting keys (`#<fnv1a-decimal>, value`), e.g., `#1376017734, 1` (`CpsFlags=1`) changed allocation; `#2377951393, 1` (`LlpcRaytracingMode=Legacy`) compiled and ran.
  - Plain setting names (`CpsFlags, 1`, `LlpcRaytracingMode, 1`) had no effect in the 2026 driver for our test.
  - `AMD_DEBUG_DIR` + hashed `EnablePipelineDump` still worked for `.pipe` dumps; pipeline dump showed `cpsFlags = 0` default, `indirectStageMask = 0xffffffff` for many-stage synthetic pipeline, `mode = 0` (Auto).
- `[VERIFIED]` `MaxScratchRingSizeBaseline`/`MaxScratchRingSizeScalePct` hashes (`#913921073`, `#3497759531`) produced no effect in synthetic tests, in either `amdVulkanSettings.cfg` or `amdPalSettings.cfg`.

### 7.4 Reference source findings (AMDVLK/PAL/LLPC/GPURT 2025 Q2.1)

- `[SRC]` `vk_queue.cpp`: on submit, loops command buffers, calls `cmdBuf.GetCpsMemSize()`, allocates CPS global memory if `maxCpsStackSize > 0`, patches CPS requests, and computes `palSubmitInfo.stackSizeInDwords = max(...)`.
- `[SRC]` `raytrace/cps_global_memory.cpp`: allocates `InternalPoolGpuAccess` GPU memory of requested size, caches it, retires old allocation via fence.
- `[SRC]` `gpurtInternal.h` `GetCpsMemoryBytes`: `numThreads * cpsThreadStackBytes`, rounded to 8 bytes.
- `[SRC]` `vk_cmdbuffer.cpp` `GetPipelineScratchSize`:
  - CPS + stack in scratch (`CpsFlags` without global flag): `backendSize + max(frontendSize, dynamicStackSize)`
  - CPS + global stack flag: `backendSize`
  - non-CPS: `max(backendSize, dynamicStackSize)`
- `[SRC]` `raytrace/vk_ray_tracing_pipeline.cpp`:
  - library pipelines compute per-group stack sizes;
  - main linked pipeline computes maxima across all linked library groups and:
    `default = rayGenStackMax + min(1,maxDepth)*max(chitMax,missMax,isecMax+anyMax) + max(0,maxDepth)*max(chitMax,missMax) + 2*callableMax`
  - `GetRayTracingShaderGroupStackSizeKHR` (public query) returns stored per-group sizes.
- `[SRC]` `gfx9/gfx9ShaderRing.cpp` `ScratchRing::ComputeAllocationSize`:
  - ideal allocation = `m_numMaxWaves * waveSize * sizeof(uint32)`;
  - wave size = adjusted `m_itemSizeMax * minWavefrontSize` (with wave-size granularity/OR behavior);
  - clamped by `maxSize = Max(MaxScratchRingSizeBaseline, MaxScratchRingSizeScalePct * (HeapLogicalSize(Local)+HeapLogicalSize(Invisible))/100)`;
  - default `MaxScratchRingSizeBaseline = 268435456` (256 MiB), `MaxScratchRingSizeScalePct = 10`;
  - `CalculateWaves` = min(max waves, allocation / wave bytes), so capping the ring limits waves in flight (potential RT performance impact).
- `[SRC]` `gfx9/gfx9ShaderRing.cpp` `ScratchRing::m_numMaxWaves` derived from chip properties (waves/SIMD × SIMD/CU × CUs), not app-controllable.
- `[SRC]` `settings_core.json` / `settings_xgl.json` contain the PAL/Vulkan settings and descriptions; reference snapshot has `MaxScratchRingSize...`, `CpsFlags`, `LlpcRaytracingMode`, `MaxUnified...`, `RtIndirectStageMask`, etc.

---

## 8. RT stack probe results (run PID 18600, 15:14)

- `[VERIFIED]` Query entrypoint resolved: `RTSTACK query fn=00007FFF79E7CBC0`.
- `[VERIFIED]` `RTMAIN_SUMMARY`:
  `pkidx=178 libs=178 groups=178 depth=3 rayGenMax=3568 chitMax=340 missMax=1776 anyMax=592 isecMax=114512 callableMax=0 formula=124000`
- `[VERIFIED]` Formula check:
  `max(340, 1776, 114512+592=115104) = 115104`
  `3568 + 115104 + 3*1776 = 124000` exactly.
- `[VERIFIED]` Scratch ring from stack:
  `124,000 × 32 × 1,922 = 7,626,496,000 B` (~7.10 GiB) driver internal allocation; plus current app heap allocations gives the observed ~+7.75 GB heap[1] delta.
- `[VERIFIED]` Library stack distribution:
  - 178 `RTLIBSTACK` records total.
  - 20 libraries have `maxIsec = 114,512 B` (all `stages=0x1600`, `stageCount=3`, `gtype=2` = procedural hit group with intersection + closest hit + any hit stages).
  - All other intersection stacks are 992 B; any-hit max 592 B; closest-hit max 340 B; general (miss) max 1,776 B; raygen max 3,568 B; callable max 0 B.
- `[VERIFIED]` Without the 114,512 B class (i.e., using ordinary isec 992 B):
  `max(340,1776,992+592=1584)=1776`
  `3568 + 1776 + 3*1776 = 10,672 B`
  scratch ring `10,672 × 32 × 1,922 = 656,370,688 B` (~626 MiB).
- `[INFERRED]` Those 20 huge-stack libraries are linked into the main pipeline even if the empty viewport never invokes those procedural hit shaders; PAL reserves ring based on worst-case main-pipeline stack.
- `[ASSUMED]` The 20 huge intersection variants correspond to procedural-primitive shader permutations (e.g., custom geom / particles / curves / volumes); exact usage in typical Isaac scenes still to be determined from SPIR-V inspection.
- `[VERIFIED]` Module identification from run PID 2876 (SPIR-V dump):
  - All 20 `maxIsec=114,512` libraries use the **same intersection-stage SPIR-V module**:
    - size `703,284 bytes`
    - SHA-256 `f8fe46c32e452caef507125ad4499001ebc80a810c2279593c25ad9fb82c5e49`
    - stage `0x1000` (Intersection), module list entry `s=2` in the 3-stage libraries.
  - Those 20 libraries differ only in their closest-hit (`0x400`) and any-hit (`0x200`) shader modules (e.g., `any-hit` sizes 77 KB–1.85 MB), which report small stack sizes (chit 208 B, anyhit 208–592 B).
- `[VERIFIED]` Disassembly of the 703,284-byte intersection module (`OpCapability RayTracingKHR`, entry `OpEntryPoint IntersectionKHR %main "main"`, GLSL 460 source):
  - ~38,012 disassembly lines, single `%main` function, IDs up to ~320,994 (heavily inlined/generated shader).
  - 2,932 Function-scope `OpVariable`s, including **39 local arrays** of type `%_arr__Sh7914D08FAFD3B3EA_uint_28`: each element is a 28-uint struct (112 B) × 28 entries = **3,136 bytes per array**; 39 × 3,136 = **122,304 bytes** of raw local arrays alone.
  - LLPC's 114,512 B stack is consistent with these explicit local arrays (with some variables optimized/merged); this is not merely an arbitrary compiler spill anomaly.
- `[INFERRED]` The VRAM blow-up is due to this one giant procedural-intersection shader having genuine local-array storage, combined with AMDVLK/PAL reserving worst-case stack for every wave slot even if that shader is never executed in the viewport.
- `[OPEN]` Test whether SPIR-V optimization (e.g., Slang/SPIRV-Tools optimize or different LLPC compile settings) can reduce the local-array stack without semantic change; otherwise evaluate whether the procedural-intersection path can be handled specially/optionally (with compatibility risk).

---

## 9. Ghost config changes already in the build

- `[VERIFIED]` `GhostPaths` gained `amd_config: PathBuf` (`<base>\.ghost\amd_config`), created in `GhostPaths::init()`.
- `[VERIFIED]` `prepare_amd_rt_config(paths)`:
  - reads existing `AMD_CONFIG_DIR\amdVulkanSettings.cfg` if set (preserves unrelated user settings),
  - strips existing `CpsFlags` / `LlpcRaytracingMode` entries (plain or matching hashed numeric keys),
  - writes:
    ```
    #1376017734, 0
    #2377951393, 1
    ```
  - sets `AMD_CONFIG_DIR` in Ghost process env during `setup_environment`, so Ghost-spawned children inherit it. Runtime-resolved path, no hardcoded workspace path.
- `[VERIFIED]` Unit test `amd_rt_config_merges_and_forces_cps_flags_zero` passes.
- `[VERIFIED]` Startup print/log: `[GHOST] AMDVLK RT mode: Legacy stack (CpsFlags=0, LlpcRaytracingMode=Legacy).`
- `[VERIFIED]` TODO/decision: `CpsFlags=0` line is currently not helping; consider whether to keep it or simplify later. Legacy mode saves ~0.5 GB only and forces full RT pipeline recompile once on first run after config change (cache key changes).
- `[VERIFIED]` New SPIR-V dump marker logic in `setup_environment`:
  - if `<.ghost>\spv_dump.on` exists, sets `GHOST_DUMP_SPV=1` and `GHOST_SPV_DIR=<.ghost>\spv_dump` if not already set.
  - Marker currently present at `<GHOST_ROOT>\target\release\.ghost\spv_dump.on` for the pending diagnostic run; remove before release/final.
- `[OPEN]` After SPIR-V analysis, remove or keep marker/dump logic appropriately; do not ship with marker/dump enabled.

---

## 10. NVIDIA versus AMD RT pipeline/VRAM behavior

### 10.1 NVIDIA driver inspection (621.47 package)

- `[PE]` `Display.Driver\nv-vk64.json`:
  - Vulkan ICD library: `.\nvoglv64.dll`, API version `1.4.357`.
  - Layers: `VK_LAYER_NV_optimus`, `VK_LAYER_NV_present` (same DLL).
- `[PE]` File versions:
  - `nvoglv64.dll` / `nvrtum64.dll`: file version `32.0.16.2147`, NVIDIA Driver 621.47.
  - `nvvm64.dll`: NVIDIA Compiler 621.47.
- `[PE]` Module references:
  - `nvoglv64.dll` contains wide string `nvrtum64` (loads dynamically via `LoadLibrary`; no direct import).
  - `nvwgf2umx.dll` and `nvoptix.dll` also reference `nvrtum64`.
  - `nvrtum64.dll` exports only `rtcGetExportTable` and `rtcGetVersion`; imports KERNEL32/ADVAPI32.
- `[PE]` `nvrtum64.dll` strings (RTCore / ray-tracing compiler + runtime):
  - `RTCore compiler not available`
  - `Ray Tracing Traversal`, `Ray Tracing Geometry Construction`, `Ray Tracing Acceleration Structure Build`, `Ray Tracing Scheduler`
  - `rtcore::StateFunctionTransform::removeStackRedundancy`
  - LLVM passes `SFT-AfterMarkStackAllocaLoadsAndStores.ll`, `SFT-AfterMoveAllocasToStackFrame.ll`
  - intrinsic/property strings: `nv.rt.trace.*`, `nv.rt.read.launch.*`, `nv.rt.read.sbt.data.ptr`, `sbtRecordOffset`, `sbtRecordStride`, `nv.rt.hitobject.*`, `nv.rt.read.blas.ptr`, etc.
  - stack/call-frame strings: `.rt.info.callstack.`, `.stackframe.`, `stackStartLPtr`, `stackBaseLPtr`, `stackEndLPtr`, `alignedStackStartLPtr`, `nv.rt.get.product.reserved.stack.ptr`, `nv.rt.allocate.product.reserved.stack.ptr`, `rtcore.stack.size.dummy`
  - compiler warning: `Stack size for entry function '%s' cannot be statically determined`
  - `Local Memory Size`, `Size in bytes required per-thread for local memory`, `CreatePipeline: failed to validate local memory`
  - dynamic stack API name present: `CmdSetRayTracingPipelineStackSizeKHR`, `CreateRayTracingPipelinesKHR`
- `[PE]` `nvvm64.dll` contains NVVM backend strings (5,212 occurrences of `nvvm`).
- `[INFERRED]` NVIDIA compiles RT shaders/traversal via RTCore/SFT + NVVM into call-stack-based code, uses dedicated RT-core BVH traversal, and models stack as **per-thread local memory** that is validated per pipeline and allocated/managed for active threads/waves (and can be overridden dynamically via pipeline stack size API). It does not preallocate a chip-wide persistent scratch ring of `all wave slots × max stack`.
- `[INFERRED]` AMDVLK on RDNA3 compiles ray traversal largely in shaders (GPURT) and LLPC computes a worst-case per-thread stack across all linked RT pipeline libraries; PAL then multiplies it by all possible wave slots (1,922) to reserve a persistent scratch ring.

### 10.2 Public NVIDIA / Isaac Sim VRAM reports `[WEB]`

- `[WEB]` NVIDIA forum (4.2.0, RTX 4050 Laptop 6 GB): empty scene ~**1.6 GB VRAM**, typical dev scene ~**2.5 GB** — user report with screenshots:
  https://forums.developer.nvidia.com/t/2025-feedback-request-from-isaac-sim-users/322175/7
- `[WEB]` NVIDIA forum (5.1, RTX 5060 Laptop 8 GB): NVIDIA moderator says RTX renderer alone needs **up to ~7 GB**, so 8 GB is tight; simple scenes workable, 16 GB for real scenes:
  https://forums.developer.nvidia.com/t/is-8gb-vram-enough-for-basic-isaac-sim-5-1-usage/373600
- `[WEB]` RTX 5090 Laptop 24 GB guide (5.1): warehouse + robots ~**4.2 GB VRAM**, empty/light stage ~115–120 fps:
  https://www.robosmiths.com/blog/isaac-sim-rtx5090-max-performance
- `[WEB]` Isaac Sim benchmark docs (RTX 4090): example “GPU Memory Tracked” ~**1.124 GB** for Nova Carter benchmark (app-tracked metric, not full WDDM/driver overhead):
  https://docs.isaacsim.omniverse.nvidia.com/latest/reference_material/benchmarks.html
- `[WEB]` Official requirements list 16 GB VRAM minimum for current Isaac Sim:
  https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html
- `[INFERRED]` Our ~12.1 GB Adrenaline total is far above NVIDIA real-world empty/simple scene usage; the extra ~7.5 GB is AMDVLK’s scratch-ring reservation, not inherent Isaac RT need.

---

## 11. Frame rate and PhysX status

- `[VERIFIED]` User correction: empty scene is ~**100 fps** on our setup (our Legacy run screenshot showed **108.5 fps**, frame time 9.22 ms, GPU util 28%, GPU clock 2425 MHz, Adrenaline GPU MEM UTIL 12,140 MB).
- `[VERIFIED]` Simple scene loaded: ~**20 fps** (user report).
- `[VERIFIED]` Pressing Play / starting physics drops to ~**4 fps** and previously led to PhysX crash `719`; this is a physics-specific issue, not general viewport RT rendering speed.
- `[VERIFIED]` Run 3 Kit log: `Synchronizing GPU Narrowphase failed! 719` at 13:59:42Z (~1.5 s after PhysX kernels start on Play); afterward 96× CUDA interop / RTX texture creation failures / `CUDA 719`.
- `[VERIFIED]` Last successful CUDA calls around crash: `cuStreamSynchronize` returning `719` (`CUDA_ERROR_LAUNCH_FAILURE`); 4×64 MiB `cuMemAlloc_v2` succeeded; heap budget had headroom at crash.
- `[INFERRED]` PhysX `719` is a GPU kernel launch/synchronization failure under ZLUDA/PTX/AMD (or a resource/synchronization conflict), not simply OOM; needs separate root-cause work after VRAM fix.
- `[OPEN]` Re-test Play/physics behavior after VRAM scratch-ring fix; capture last kernel names/args around `cuStreamSynchronize` 719; investigate PTX/SER/launch failures and ZLUDA translation.
- `[VERIFIED]` Prior misstatement corrected: RTX viewport is RT-heavy; 28% GPU utilization at 108 fps only reflects empty scene workload; my earlier "not RT heavy" statement was wrong.

---

## 12. Diagnostic tools created (all under `<TEMP_DIR>`, not in Ghost release)

### Python analysis/probe helpers

- `extract_blocks.py` — extracts embedded C++ blocks (`cpp_code`, `vulkan_layer_code`, `cuda_interop_code`, `cudart_code`) from `src\main.rs` into `ghost_probe_compile\*.cpp` for fast MSVC compile check.
- `ghost_probe_compile\compile_check.bat` — compiles all four embedded C++ units with MSVC without full cargo build.
- `run3_analyze.py` — parses `mem_probe.log` budget deltas and EVT windows around jumps.
- `budget_timeline.py`, `budget_jumps.py`, `budget2.py`, `heap_breakdown.py`, `subset_sums.py`, `analyze_mem_probe.py`, `analyze_mem_probe2.py` — budget timeline/jump/heap analysis helpers from earlier runs.
- `cps_match.py` — tested CPS stack hypothesis arithmetic against jump bytes.
- `fnv.py`, `fnv2.py` — FNV-1a setting name hashes.
- `map_hashes.py` — extracts `#<decimal>` setting hash strings from `amdvlk64.dll` and maps to known 2025 settings JSON names; finds 1,271 unique hashes, 717 mapped, 554 unknown; confirmed `MaxScratchRingSizeBaseline` (`913921073`) and `MaxScratchRingSizeScalePct` (`3497759531`) are absent from installed driver hash table.
- `pe_xref.py`, `pe_xref2.py` — PE string RVA / RIP-relative `lea` xref scanning of `amdvlk64.dll`.
- `dis421.py`, `disasm_slangglslang.py` — Capstone disassembly helpers for driver/slang-glslang inspection.
- `scan_spv_rt.py` — parses SPIR-V files from old `<SPV_DUMP_DIR>` dump; found 13 RayGenerationKHR modules with `OpTraceRayKHR`, 2 MissKHR modules with `OpTraceRayKHR`, 8 MissKHR without TraceRay, etc.
- `test_pal_reg.ps1` / `<TEMP_DIR>\pal_reg_test.ps1` — attempted temporary HKLM PAL setting test via <ADMIN_ACCOUNT>; failed with `Requested registry access is not allowed`, key left restored/unchanged.
- `vkrt_test\` — standalone Vulkan RT harness:
  - `compile_spv.cpp/.exe` + `slang-glslang.h` to compile GLSL RT shaders through Slang's `glslang_compile_1_3`.
  - `raygen.comp`, `miss.comp`, `closesthit.comp`, `raygen.spv`, `miss.spv`, `closesthit.spv`.
  - `vkrt_test.cpp/.exe` — RT instance/device/BLAS/TLAS/pipeline/SBT/TraceRays/budget test; supports `many` mode to force non-inlined/indirect pipeline path and print budget jumps/queue submit timings.
  - `cfg_*` directories — temporary `AMD_CONFIG_DIR` test configs (`CpsFlags`, `LlpcRaytracingMode`, pipeline dump, PAL hashes).
- `_sync_logs.ps1` (project script) — run as <ADMIN_ACCOUNT> to copy newest Kit log, `ghost_trace.log`, crypt32/registry traces and latest `ghost_ai_*.log` into `<LOG_DIR>\`, writes `latest_copy_done.txt`.

---

## 13. Key source locations changed (`src/main.rs`)

- `GhostPaths`: added `amd_config` field; `init()` creates `.ghost\amd_config`.
- `amd_vk_setting_key`, `amd_vk_is_managed_key`, `prepare_amd_rt_config`: hashed AMDVLK config generation + user-file merge.
- `setup_environment`: sets `AMD_CONFIG_DIR` to portable `.ghost\amd_config`; marker-gated `GHOST_DUMP_SPV`/`GHOST_SPV_DIR` activation from `<.ghost>\spv_dump.on`.
- Vulkan layer:
  - typedefs for AS/RT query functions, `PFN_vkGetRayTracingShaderGroupStackSizeKHR`, `PFN_vkCmdBuildAccelerationStructuresKHR` void return.
  - `Hook_vkQueueSubmit` slow-submit EVT logging.
  - AS hooks (`Create`, `GetBuildSizes`, `Build`, `CmdBuild`, `CmdBuildIndirect`) with range/geometry/build-size logs.
  - `Hook_vkCmdTraceRaysKHR` / `CmdTraceRaysIndirectKHR` logging.
  - `Hook_vkCreateShaderModule` RT module detection, SHA-256, dump call, and module info registry.
  - RT stack tracking/probe (`GhostRtPipelineTrack`, `ghost_rt_stage_mask`, `ghost_rt_track_add/find`, `ghost_get_rt_stack_size_fn`, `ghost_rt_log_group_stack`), `RTLIBSTACK` / `RTMAIN` / `RTMAIN_SUMMARY` / `RTLIBMOD` logging in `Hook_vkCreateRayTracingPipelinesKHR`.
- Unit tests: updated `test_paths` with `amd_config`; added `amd_rt_config_merges_and_forces_cps_flags_zero`.

---

## 14. Open items / next steps

1. `[OPEN]` Pull next <ADMIN_ACCOUNT> logs and inspect:
   - `RTLIBMOD` entries for the 20 `maxIsec=114,512` libraries,
   - dumped SPIR-V files under `target\release\.ghost\spv_dump` matched by SHA-256.
2. `[OPEN]` Analyze intersection stage SPIR-V:
   - determine if 114,512 B comes from explicit local/alloca array or LLVM/LLPC spill/alloca behavior;
   - check whether compiler setting (e.g., spill-table/LDS/opt flags) can reduce it legitimately;
   - evaluate whether those procedural intersection shaders are unused in ordinary scenes, and whether a safe opt-in workaround exists.
3. `[OPEN]` If giant stack can be reduced to ordinary levels: expected stack `10,672 B`, ring `~656 MB`, VRAM drop ~7 GB, testing rendering correctness and fps.
4. `[OPEN]` If stack cannot be reduced: investigate alternatives:
   - any accessible 2026 driver/PAL cap for scratch ring (none found via config/registry yet),
   - layer-side workarounds (risky; would need preserve SBT/group indices),
   - other driver/backend options (not currently release-friendly).
5. `[OPEN]` Remove `target\release\.ghost\spv_dump.on` after diagnostic run and decide whether to keep marker-gated dump code (harmless when marker absent) / remove stale `.ghost\spv_dump` files.
6. `[OPEN]` PhysX `719` and 4 fps on Play: investigate separately once VRAM ring is fixed; capture kernel/PTX failure around `cuStreamSynchronize` 719.
7. `[OPEN]` Optional: align our CUDA/HIP free-memory reporting with actual driver budget so Isaac overlay and Adrenaline agree better.
8. `[OPEN]` NVAPI `NO_IMPLEMENTATION` diagnostic trim (8 calls) deferred until after memory/physics fixes.
