# Backend V — Implementation Plan (Ghost OptiX "core-v": Vulkan hardware-RT)

> **Document status:** EXPERIMENTAL - Backend V (Vulkan hardware-RT) landed as a probe/experimental backend; full validation pending. See [status convention](../../README.md#document-status-convention).


> **Status: V1–V5 landed 2026-10-12 (autonomous session); rig validation pending.**
> See `AUTONOMY_SESSION_PLAN.md` completion log for the verified evidence trail.
> Every Vulkan constant/struct in the new `ghost_optix_backend_v.h` is verified
> against `vkspec.pdf` (Vulkan 1.4.364, all registered extensions) — see
> `VKSPEC_EVIDENCE.md`, enforced by `tools/check_vk_consts.py`. Nothing is
> guessed; any unverifiable item is removed or returned as NOT_SUPPORTED + log.

## 0. Scope contract

Backend V provides a **host-side OptiX implementation backed by Vulkan KHR ray
tracing** on the AMD GPU already spoofed by ghost (`VK_LAYER_GHOST_SPOOF` shows
a 2080 Ti persona to the app; our own Vulkan instance bypasses the layer via a
direct `vulkan-1.dll` handle).

It reuses everything Backend H established where the plan allows:
- same `optix_abi.h` ground truth
- same module/PG/pipeline registry pattern (ordinals as SBT indices)
- same dispatcher-switch trick, but generated as **GLSL** instead of CUDA

Out of scope this pass (documented, NOT_SUPPORTED+logged): opacity/displacement
micromaps, motion AS (`numKeys>1` builds static poses only), OptiX denoiser
(Backend D owns it), OptiX curves/spheres (no corpus use).

## 1. Constraints driving the design

- App hands us **PTX text** (module create) and **CUDA device pointers** (accel /
  SBT / launch params). Vulkan cannot execute PTX.
- Therefore Backend V = VK device + KHR AS builds from OptiX build inputs +
  VK ray-query traversal compute. The app-shader execution problem (PTX→SPIR-V)
  is phase-gated: machinery + dispatch generation ships now; per-program
  translation lands via the nvrtc-tee `.cu` capture corpus (`slangify` step,
  P5 Path A) — `GHOST_CORE_V_TRANSLATE=1` opt-in, fail-safe to traversal-core.
- Memory polarity: attempt real zero-copy first
  (VK_KHR_external_memory_win32 export → `cuImportExternalMemory`/ZLUDA import),
  else staged bounce through the app's own loaded `nvcuda.dll`
  (`cuMemcpyDtoH/HtoD` resolved via `GetModuleHandleA`) — always device-side
  where possible, always logged.

## 2. File layout

| File | Role |
|---|---|
| `src/ghost_optix_backend_v.h` | The full Backend V (this pass rewrites it) |
| `src/tests/backend_v_host_test.cpp` | CPU-only unit tests (layouts, mappings, generators) — compiled+run by CI/rig |
| `src/tools/check_vk_consts.py` | Cross-check every VK constant in the header vs vkspec text |
| `src/VKSPEC_EVIDENCE.md` | value → PDF page citations |

## 3. Component milestones

### V1 — Foundation (verified constants)
- Full enum/struct set: VkStructureType (all sTypes used), VkFormat (R32G32B32_SFLOAT
  etc.), VkIndexType, VkBufferUsageFlags, VkMemoryPropertyFlags, external-memory
  handle types, feature-struct sTypes (BufferDeviceAddress=1000244000,
  AccelerationStructureKHR=1000150000, RayQueryKHR=1000372000), AS geometry/
  build sizes/instance/sType structs.
- Instance/device creation with REAL feature query chain
  (`VkPhysicalDeviceFeatures2` + `vkGetPhysicalDeviceQueueFamilyProperties`
  compute queue pick) — fix the skeleton's hardcoded qfam=0 and unqueried
  features.
- Unit tests: static_asserts on sizeof/offsetof of every struct we pass to the
  driver (spec-mandated layouts).

### V2 — Memory & interop
- GhVkBuf: proper memory-type selection via `vkGetPhysicalDeviceMemoryProperties`
  (DEVICE_LOCAL preferred; HOST_VISIBLE for staging), BDA query, win32 external
  handle export; import-into-CUDA attempt + staged bounce fallback; mlog lines.
- Unit tests: memory-type chooser truth table (pure fn), bounce-plan logic.

### V3 — Acceleration structures (real builds)
- BLAS from `OptixBuildInputTriangleArray` (format map FLOAT3/HALF3/SNORM16…;
  index 16/32-bit; preTransform; per-record geometry flags → VkGeometryFlagsKHR)
  and `OptixBuildInputCustomPrimitiveArray` (AABBs).
- TLAS from `OptixBuildInputInstanceArray`: OptixInstance(80B) →
  VkAccelerationStructureInstanceKHR(64B) packing (transform 3x4, id:24+mask:8,
  sbtOffset:24+flags:8, child AS BDA). Bit-exact packer + test vectors.
- Scratch sizing via vkGetAccelerationStructureBuildSizesKHR, build via cmd
  buffer + AS barriers, compacted-size property + compaction, relocation =
  copy + rebase (logged).
- Unit tests: packer golden bytes, flag/format maps, size alignment rules.

### V4 — Traversal compute + launch path
- Generated GLSL 460 + GL_EXT_ray_query kernel: `layout(binding=0)` TLAS,
  SBT sidecar SSBO (ordinals + headers), per-thread state image/buffer;
  closes-hit/miss dispatch switch generated from the pipeline registry
  (same design as H); payload words array.
- Runtime compiler: Isaac's `slang.dll` w/ `slang-glslang.dll`
  (`GHOST_SLANG_DLL` override), compile cached by source hash; if unavailable →
  launch returns NOT_SUPPORTED + log (no fake success).
- Launch reads `GhLaunchCfg`-equivalent push constants (dims, SBT bases,
  TLAS addr), dispatch (w,h,d), fence wait.
- `GHOST_CORE_V_SELFTEST=1`: build 1-triangle BLAS + TLAS, trace one center ray,
  verify hit via readback; logs PASS/FAIL with diffs (GPU-gated, skips clean
  when no RT device).

### V5 — Host integration (ghost_optix_all.cpp)
- core-v routing for: module create (store PTX + census), pg create (ordinal),
  pipeline create, accel build (→real BLAS/TLAS), SBT pack (header + ordinal,
  same as H), launch (dispatch traversal compute), context props.
- Keep core-h / stub / capture / denoiser behavior bit-identical.

### V6 — Gates & docs
- `GHOST_OPTIX_FULL_IMPLEMENTATION_PLAN.md` + `BACKEND_H_COMPLETE.md` status
  lines updated; this doc → `BACKEND_V_COMPLETE.md` when selftest passes on rig.

## 4. Risk register (V-specific)

| Risk | Mitigation |
|---|---|
| Vulkan RT ext absent on target | probe at init, return NOT_SUPPORTED loudly, keep app alive |
| slang.dll absent / version skew | compile-log dump, traversal-core-only fallback path |
| External-memory interop unsupported on Windows HIP | staged bounce fallback (host-visible staging), logged per-buffer |
| PTX-only modules (no .cu capture) | translate-gate OFF: traversal core still works with built-in hit semantics; app-specific shading unavailable (documented) |
