# Ghost Project — OptiX → OIDN Denoiser Bridge

> **Document status:** IMPLEMENTED - Plan landed as Backend D (OIDN denoiser bridge) in the released source. See [status convention](../../README.md#document-status-convention).


> **Status: DRAFT v2 (device-resident data path) — awaiting review, no code written yet.**
> Date: 2026-08-31
> Supersedes: draft v1 (CPU reference path).

## Goal

Replace the dead `nvoptix.dll` stub (`main.rs:1589`, currently `optixInit() → 7001`) with a real OptiX 7.x **denoiser-only** ABI implementation backed by **Intel Open Image Denoise (OIDN) 2.5.x on the HIP backend**, executing fully on-GPU.

**Hard constraint: the production path never stages pixel data through host memory (no PCIe round-trips).**

Target consumer: `rtx.optixdenoising.plugin.dll` / `rtx.optixdenoising73.plugin.dll` (in `extscache/omni.hydra.rtx-1.0.3/bin/deps/`).

OptiX ray-tracing core (accel structures, pipelines, SBT) stays stubbed at 7001 — out of scope. Iray's `optix_prime.1.dll` untouched (dead on this stack anyway).

## Why this works on this stack

- OptiX 7/8 apps don't import API functions directly: the plugin's inline `optixInit()` does `LoadLibrary("nvoptix.dll")` → `GetProcAddress` → fills a ~200-entry function table. Our one critical export is **`optixQueryFunctionTable`** — we own the whole ABI by writing our own function pointers into the caller's table.
- ZLUDA device pointers ARE HIP pointers, and `amdhip64_7.dll` is already loaded in-proc (ghost cudart shim did `hipInit(0) → 0`). OIDN's HIP backend executes on the same GPU → filter images bind directly to the invoke pointers, zero copies.
- For Vulkan-owned targets: OIDN ≥ 2.3.1 imports DX12/Vulkan buffers on Windows with recent AMD drivers (HIP LUID support); OIDN ≥ 2.5.0 adds `oidnNewSharedBufferFromWin32Handle` + `OIDN_EXTERNAL_MEMORY_TYPE_FLAG_DEDICATED` and **external Vulkan semaphore import** (Windows only for HIP) — GPU-side handoff and sync, still no host copies.
- OIDN 2.4+ is built against ROCm 7 (matches installed HIP SDK 7.1); RDNA3 (RX 7800 XT) got explicit perf work in 2.3.3.

## Phase 0 — Recon (two tracks, both cheap)

1. **ABI**: `dumpbin /imports` + `/exports` on both `rtx.optixdenoising*.dll` variants; confirm the imported nvoptix symbol(s) and each variant's OptiX version → table layout. Copy the minimal ABI subset into `src/optix_abi.h` (`OptixDeviceContextOptions`, `OptixDenoiserOptions/Params/Sizes/Layer`, `OptixImage2D`, `OptixFunctionTable`, pixel-format/model-kind enums) from the public OptiX 7.3 headers.
2. **Buffer topology**: instrument the existing 7001 stub with the ghost tracer to log every `optixDenoiserInvoke` argument (pointer values, formats, strides, stream). Empirically answers: are the buffers (A) plain ZLUDA/HIP allocations [expected, trivial zero-copy] or (B) Vulkan-owned memory needing external-memory import? Determines how much of Phase 3's import machinery is actually needed.

## Phase 1 — Proxy skeleton (`src/ghost_optix_oidn.cpp`, new file)

- Same pattern as `ghost_cupti_stub.cpp`: standalone C++ source deployed via main.rs's JIT/MSVC path.
- Export `optixQueryFunctionTable`: validates `functionTableSize`, fills the table — ~12 real implementations (context + denoiser) and the rest as tracing stubs returning `OPTIX_ERROR_UNSUPPORTED` (7001).
- `optixDeviceContextCreate` returns a wrapped context struct (OIDN HIP device handle + log bridge into the ghost tracer), not 7001.
- Common-prefix function table + size switch covers both plugin ABI variants (7.3 and current).

## Phase 2 — OIDN HIP core (all-GPU execution)

- Add `OIDN_URL` (pin v2.5.1) to `ensure_dependencies` in `main.rs`; ship `LibOpenImageDenoise.dll` + `tbb12.dll` to `.ghost/oidn`, deployed beside the app. Runtime dynamic load via LoadLibrary/GetProcAddress on the OIDN C API — no link-time dependency.
- Create the OIDN device via `oidnNewHIPDevice` from the ZLUDA-provided context (probe + trace handle identity); guard with `oidnIsHIPDeviceSupported`.
- Execute filters on the caller's stream (invoke's `CUstream` = `hipStream_t`), preserving ordering with the renderer.

## Phase 3 — Zero-copy buffer binding (the core requirement)

- **Topology A (HIP pointers, expected default)**: `oidnSetSharedFilterImage` with pointer + byte pixel/row strides taken from `OptixImage2D` — direct device-local binding. No copies, no import.
- **Topology B (Vulkan-owned memory)**: one-time import per allocation, cached in a pointer→buffer map: `oidnNewSharedBufferFromWin32Handle` (+ DEDICATED flag). Export handles via the project's existing Vulkan layer / `ghost_cuda_interop.dll` (flag allocations dedicated + exportable at `vkAllocateMemory` time if needed).
- **Sync**: OIDN 2.5 external VkSemaphore import for Vulkan-side sync; `hipStreamSynchronize` only as a debug mode.
- **No CPU fallback in production.** On any GPU-path failure: log + return the appropriate OptiX error so the renderer falls back to its own no-denoiser path.
- Env switch `GHOST_OPTIX_MODE=stub|oidn` — instant rollback to the current 7001 behavior without a rebuild.

## Phase 4 — Tracing

- New `TRACE_TYPE_OPTIX` in `ghost_tracer.h`: symbol, model kind, dimensions, pixel formats, residency path (hip-direct / vk-imported), stream, duration. Reuses the existing timing histogram + run report.

## Phase 5 — Integration & verification

- `main.rs`: add the proxy to the injector/carpet-bomber lists (`nvoptix.dll` already in `target_dlls`), OIDN deps in `GhostPaths`, new `[GHOST]` log lines, env plumbing.
- Test ladder:
  1. Standalone harness exe — synthetic noisy image through the real function-table ABI, PSNR-checked against a reference OIDN run.
  2. Isaac Sim headless frame render with denoiser forced on — no Error 103, no crash, visible delta vs. denoiser-off.
  3. **Bus-traffic proof**: GPUVIEW/HIP timing showing zero host staging — compare frame time vs. a deliberately-staged debug build to quantify the win.

## Accepted v1 limitations

- Temporal model kind degrades to per-frame RT filter (OIDN has no temporal filter) — logged.
- Blend modes approximated; `optixDenoiserSetModel` user-trained models → unsupported (guide albedo already flows through guideLayer).
- OptiX ray-tracing core remains stubbed — only the denoiser surface is bridged.

## Files to be touched (when implemented)

- `src/ghost_optix_oidn.cpp` (new) — the proxy implementation
- `src/optix_abi.h` (new) — minimal OptiX 7.3 ABI struct subset
- `src/main.rs` — LAYER 5 replacement, OIDN download/deploy, `GHOST_OPTIX_MODE` plumbing, injector lists
- `src/ghost_tracer.h` — new trace type

## Reference sources

- [OIDN releases](https://github.com/RenderKit/oidn/releases) — HIP/Vulkan interop, semaphore import, RDNA support timeline
- [OIDN documentation](https://www.openimagedenoise.org/documentation.html) — device backends, interop API
