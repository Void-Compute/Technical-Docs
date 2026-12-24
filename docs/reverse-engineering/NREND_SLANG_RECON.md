# nrend.dll Deep Recon — Slang Compiler + NVRTC Runtime Compilation Pipeline

> **Document status:** HISTORICAL - Reverse-engineering analysis retained for engineering provenance. See [status convention](../../README.md#document-status-convention).


> **Date:** 2026-09-16 (Ghost session, "full investigation" pass)
> **Targets:** `extscache/omni.hydra.rtx-1.0.0+69cbf6ad.wx64.r/bin/deps/nrend.dll` (283 MB)
> and `extscache/omni.kit.usd.mdl-1.1.5+69cbf6ad.wx64.r.cp311/bin/nrend.dll` (283 MB, identical string profile)
> **Tools:** manual Binary Ninja (free), `src/tools/ptx_dump.py`, ad-hoc Python scanners
> **Feeds:** `OPTIX_RTX_CORE_BRIDGE (FUTURE USE).md` — V0 recon; `OPTIX_OIDN_BRIDGE_PLAN.md`

---

## Executive summary

nrend.dll does **not** carry precompiled PTX for its OptiX programs. It carries a
**complete, runtime shader-compilation factory**:

1. an **embedded copy of the full Slang compiler (v2025.4)**, stdlib sources included,
   statically linked (no slang.dll import);
2. an **embedded virtual filesystem of source text** — every CUDA/OptiX/Slang header and
   kernel the renderer needs, plus the OptiX SDK headers themselves;
3. a **runtime template/specialization system** that strings-substitutes `{Placeholder}`
   constants into kernel wrappers;
4. **NVRTC loaded dynamically at runtime** (no static import) to turn the assembled CUDA
   source into PTX;
5. the resulting PTX fed to `optixModuleCreate(WithTasks)` on **OptiX ABI 87 (8.x)**.

Separately, a **~170 MB `.nv_fatb` section holds 45 precompiled cubins** (sm_75/80/86/89/90)
for the non-OptiX CUDA kernels — the classic CUDA path, which ZLUDA already covers.

**Consequence:** the OptiX-side corpus can only be captured at runtime — but capture is
*easy and complete* because every byte of kernel source funnels through exactly two narrow
APIs we can shim: **NVRTC** (source in, PTX out) and **nvoptix** (PTX in).

---

## Finding 1 — No embedded PTX (established method, negative result)

`src/tools/ptx_dump.py` carve (PTX `.version`/`.target`/`.entry` text heuristic):

```
PTX MODULE CARVE
blobs carved: 0
```

No printable PTX exists in either nrend.dll copy. Combined with Finding 4, this settles it:
**all OptiX PTX is produced by NVRTC at runtime.** Earlier plan docs predicted "embedded
device-program strings" — those exist (optix* device intrinsic names), but they live inside
embedded *header/source text*, not embedded PTX modules.

## Finding 2 — A whole Slang compiler is statically linked into nrend.dll

nrend.dll contains the complete Slang v**2025.4** compiler infrastructure:

| Evidence | Where / count |
|---|---|
| `slang_createGlobalSession`, `slang_createGlobalSession2`, `slang_createGlobalSessionWithoutCoreModule` (C API decl text) | 10 hits, e.g. `0x59ffc6c` |
| Slang C++ namespace/reflection code (`slang::...`, `SlangRecord::GlobalSessionRecorder::createCompileRequest`, `enum SlangProfileID`) | 288× `slang::`, 346× `CompileRequest` |
| Full `slang.h` public header text embedded (SessionDesc, TargetDesc, getTargetCode, SLANG_DXIL/SLANG_SPIRV… enums) | `0x59e379c…0x5a684fa` |
| **Stdlib sources embedded**: `core.meta.slang`, `hlsl.meta.slang`, `diff.meta.slang` with `#line` markers | 71×/28×/3× |
| **All backend target tables**: `spirv`(541×), `SPIR-V`, `dxil`, `wgsl`(145×), `metal`(269×), `glsl`(988×), `cuda`(74297×) | pervasive |
| SPIR-V instruction tables incl. **ray queries**: `OpRayQueryGetIntersectionBarycentricsKHR`, `OpRayQueryGetIntersectionInstanceIdKHR`, `OpRayQueryGetIntersectionObjectRayOriginKHR`… | `0x50b8f62`+ |
| Slang RT intrinsics stdlib: `__rayQueryInitializeEXT`, `[require(glsl_spirv, raytracing)]`, `struct RaytracingAccelerationStructure`, `GL_EXT_ray_query`, `GL_EXT_ray_tracing`, `GL_EXT_ray_tracing_position_fetch` | `0x590bb4f`, `0x59141bd`, `0x58c5ec9` |
| Slang **CUDA prelude with OptiX interop**: `packOptiXRayPayloadPointer`, `getOptiXRayPayloadPtr`, `traceOptiXRay(...)` calling `optixTrace(...)`; `SLANG_CUDA_RTC` typedefs | blob `0x59c1950` (8,362 B), `0x3f44da5` |
| Downstream-compiler registry strings: `NVRTC CUDA compiler`, `LLVM/Clang 'slang-llvm'`, `Tint compiler`, `Metal shader compiler`, `spirv-tools` | `0x5ae4f84`+ |
| CLI help text (`Usage: slangc [options...]`) | `0x599df3f` |

Version markers: embedded compiler self-reports **2025.4** (string table near `0x58d7d29`
region: `2025.4` in the version slot). Note gap vs shipped slang.dll (Finding 6, 2024.14.2).

## Finding 3 — Kernel source tree embedded as a virtual filesystem

nrend.dll embeds its entire RTC input tree as text blobs + a name/path manifest.
Manifest cluster around `0x3f44b98–0x3f613xx` (pairs of `name.ext` + `nrend/...full path...`),
followed by a 16-byte-stride content-hash table at `~0x3f61a00`. Confirmed entries:

```
nrend.slang
nrend/kernels/cuda/common/{cudaMath,nreColorUtils,nreSimpleTuple,nreStdUtils,occupancyGridMarching,random,rayPayload,rayPayloadBackward}.cuh
nrend/kernels/cuda/models/{ngpOccupancyGridMarching,nreAccelerationStructure,nreAppearanceEmbedding,nreBackground,nreDynamicShGaussianModel,
                           nreFeatureVolume,nreGaussiansCompositeModel,nreGaussiansPrimitiveModel,nreGeometry,nreInputEmbedding,
                           nreInstancesExtent,nreNeRF,nreOccupancyGridMarching,nrePPISPPostProcessing,nrePostProcessings,
                           nreShGaussianModel,nreShRadiativeGaussianParticles,nreTexture,nreTraceableComposite}.cuh
nrend/kernels/cuda/primitives/{particleASPrimitives,particleAsPrimitivesUtils}.cuh
nrend/kernels/cuda/renderers/{grtOptixRenderer,gutKBufferRenderer,gutProjector,gutRenderer,gutSplatRenderer,ngpReference,nreDefault,nreRenderer}.cuh
nrend/kernels/cuda/sensors/{sensorsProjection,sensorsRay}.cuh
nrend/kernels/optix/pipelines/grtOptixPipeline.cuh
nrend/kernels/optix/tracers/{referenceOptixTracer,referenceInstanceOptixTracer,rejectionSamplingOptixTracer}.cuh
nrend/kernels/slang/common/{cameras,sphericalHarmonics,transforms,utils}.slang
nrend/kernels/slang/models/{extendedFeatureParticles,gaussianParticles,shRadiativeParticles}.slang
nrend/renderer/{renderParameters.h,grtOptixRenderParameters.h,gutRendererParameters.h}
nrend/sensors/{sensors.h,sensorsModel.h}   nrend/utils/{nrePose.h,nreVec.h}
```

Plus full vendored SDKs as text: **OptiX headers** (`optix.h`, `optix_device.h`,
`optix_device_impl.h`, `optix_device_impl_transformations.h`, `optix_function_table_definition.h`,
`optix_micromap*.h`, `optix_stack_size.h`, `optix_stubs.h`, `optix_types.h`,
`optix_denoiser_tiling.h` — big text blobs at `0x3fdd5a0`(94 KB) `0x3ffec70`(79 KB)
`0x4017de0`(58 KB) `0x4033f50`(105 KB)), CUDA CRT headers incl `cuda_fp16.h`
(136 KB @ `0x44eee00`, second copy 96 KB) and a **5.8 MB** header bundle @ `0x4618520`,
plus the entire tiny-cuda-nn include tree + tcnn `.cu` paths (baked into cubins too).

**Runtime specialization = text templates.** Confirmed template at `0x3f496a0`
(`blob_03f496a0.txt` in `.ghost/nrend_src/`):

```cpp
struct TGRTReferenceOptixTracerParams {
    static constexpr int  KHitBufferSize    = {KHitBufferSize};
    static constexpr int  NumSamples        = {NumSamples};
    ... {OptixTraceRayFlags} {FarDistance} ...
};
#include <nrend/kernels/optix/tracers/{PipelineKernelDefinitionFile}.cuh>
using TGRTTracer = {PipelineTracerStruct}<{GRTModelClassAlias}::Particles, ...>;
```

Same pattern for Slang modules (namespace-injected `static const` params, then
`#include <nrend/kernels/slang/models/gaussianParticles.slang>` — blob `0x3f544f0`).
`nrend::`/`{Placeholder}` formatting confirms the renderer strings together a complete
translation unit per (tracer × model × feature-flags) combination — **this is why they
RTC instead of shipping PTX**.

Exports `setRTCIncludeDirectory` / `setRTCCacheDirectory` (`0x5fd48d0`, `0x5fd4914`) =
public knobs pointing at this machinery, and `cudaRtcKernel.cpp` diagnostics
(`nvrtcGetPTX(prog, ptxBuffer.data()) failed: %s`, line refs removed) confirm the host wrapper.

## Finding 4 — NVRTC: dynamically loaded, fully wired (call chain mapped by hand in Binja)

nrend.dll has **no** nvrtc import (imports: only `nvcuda.dll, ws2_32, kernel32, user32,
shell32, ole32, advapi32, cfgmgr32`). NVRTC arrives via `LoadLibrary` + GetProcAddress:

- `0x1808B0F22` — LoadLibrary("nvrtc…") → handle
- `0x1808B0FEC` — `sub_1808acf80(resolver_struct, handle)` fills a function table:
  `nvrtcGetErrorString`@+0x28, `nvrtcVersion`@0x30, `nvrtcCreateProgram`@0x38,
  `nvrtcDestroyProgram`@0x40, `nvrtcCompileProgram`@0x48, `nvrtcGetPTXSize`@0x50,
  `nvrtcGetPTX`@0x58, `nvrtcGetProgramLogSize`@0x60, `nvrtcGetProgramLog`@0x68,
  `nvrtcAddNameExpression`@0x70
- `nvrtcVersion` is invoked immediately (result stored at struct +0x1c/+0x1e)

Compile option string table @ `0x185AE3890` area:

```
--device-debug   --dopt=on   -DSLANG_CUDA_ENABLE_HALF   -DSLANG_CUDA_ENABLE_OPTIX
-std=c++17   -w   --generate-line-info   --use_fast_math   -arch=compute_<filled at runtime>
```

Runtime NVRTC DLL on disk next to nrend: `extscache/omni.hydra.rtx-1.0.0*/bin/deps/nvrtc64_112_0.dll`
(+ `nvrtc-builtins64_118.dll`). nvrtc is pure CPU codegen — **no GPU dependency, works on
this AMD box today.**

**OptiX ABI re-confirmation:** `optixQueryFunctionTable(0x57, 0, 0, 0, &table, 0x180)` —
ABI **87**, table 384 B = **48 slots**; table global `data_1861c2d00`, ~27 xrefs.
Error-string table in `sub_18095f110` confirms OptiX 8-era error enum.

## Finding 5 — `.nv_fatb`: 45 precompiled cubins for the non-RT CUDA half

Section `.nv_fatb` (raw off `0x68e5c00`, ~170 MB): magic `0xBA55ED50` ("P…"), wraps 45 ELF
cubins (`class=2`, `e_machine=0xBE` = EM_CUDA) split across `sm_75/80/86/89/90` (8 each +
wrapper). These are the GUT raster/projector/sensor compute kernels — the pure-CUDA path
that already flows through our `nvcuda.dll`/ZLUDA layer. **They contain no PTX** (consistent
with Finding 1) and never touch OptiX.

## Finding 6 — A full Slang toolchain ships inside Isaac Sim

`extscache/omni.gpu_foundation-0.0.0+.../bin/deps/`:

| File | Size | Notes |
|---|---|---|
| `slang.dll` | 16.1 MB | **258 exports** — full modern API: `slang_createGlobalSession(-WithoutStdLib)`, `slang_shutdown`, complete `sp*` compile-request + reflection surface, `spAddTargetCapability`, `spGetTargetCodeBlob`, …build tag **2024.14.2** |
| `slang-glslang.dll` | 4.6 MB | bundled glslang for the spirv path |
| `carb.shadercompiler-slang.plugin.dll` | 0.1 MB | Omniverse Carb glue |

This is the same compiler family nrend embeds (one major release behind). It is freely
loadable by **our** code — meaning we have a working, NVIDIA-written Slang→SPIR-V compiler
already staged on the machine.

---

## The complete picture

```
                    nrend.dll (single binary contains everything below)
   ┌─────────────────────────────────────────────────────────────────────┐
   │ embedded sources VFS ───────────── embedded Slang 2025.4 ─┐         │
   │   nrend/kernels/**.cuh,*.slang                            │ slang-> │
   │   optix SDK headers, cuda crt headers, tcnn tree          ▼ CUDA    │
   │        │  {template substitution}                    CUDA source    │
   │        ▼                                                 text       │
   │   assembled .cu translation units ──► NVRTC.dll (dyn, CPU-only)     │
   │                                          │ nvrtcGetPTX              │
   │                                          ▼                          │
   │                                PTX (OptiX 8 device code)            │
   │                                          │ optixModuleCreate*       │
   │   .nv_fatb: 45 cubins sm75..sm90 ──┐     ▼                          │
   │   (GUT/sensors/compute kernels)    │  nvoptix.dll (OUR SHIM)        │
   │          │  nvcuda.dll             │  → optixProgramGroup/Pipeline  │
   │          ▼ (ZLUDA today)           │  → optixAccelBuild, optixLaunch│
   └──────────┼─────────────────────────┼────────────────────────────────┘
              ▼                        ▼
         ghost nvcuda.dll        ghost nvoptix.dll (capture shim built)
```

## Interception opportunities (ranked)

### 1. NVRTC capture shim — **highest value/effort, do next**
Shim `nvrtc64_112_0.dll` in the hydra.rtx deps dir: forward ~10 exports to the real DLL
(renamed `nvrtc64_112_0.real.dll`), and at `nvrtcCreateProgram` dump source text +
`numHeaders`/name-expressions + full options array; at `nvrtcGetPTX` dump the PTX.
Yields **both** the assembled, human-readable CUDA *source* (with all `{placeholders}`
baked) **and** the exact PTX corpus per module. No ABI guessing needed — NVRTC's API is
public C, 10 functions. Complements the nvoptix capture shim (already written:
`src/ghost_optix_capture.cpp`) which sees the PTX one stage later plus the host ABI.

### 2. slang.dll as *our* compiler (the "use it fully" play)
Isaac ships slang.dll with the complete API. Immediate uses:
- **Backend V wavefront codegen**: write Ghost's ray-query traversal/SBT-dispatch kernels
  in Slang, compile to **SPIR-V with GL_EXT_ray_query** at build time or runtime via the
  shipped slang.dll(2024.14.2). Slang's stdlib already contains exactly the RT intrinsics
  layer we saw embedded (`RayQuery`, `TraceRay`, `[require(glsl_spirv, raytracing)]`).
- **Validation oracle for the PTX→SPIR-V translator**: compile equivalent kernels via
  Slang→SPIR-V and diff behavior against our translator's output on the nrend PTX corpus.
- Long shot (log, don't chase yet): extract nrend's own `kernels/slang/*.slang` bodies from
  the VFS blobs and compile *them* straight to SPIR-V — would bypass PTX entirely for the
  Slang-authored modules. Needs VFS format decode (hash-table mapping at `0x3f61a00`).

### 3. `setRTCIncludeDirectory` override
nrend exports a public include-dir override. If honored by the RTC loader without auth,
it's a *sanctioned* injection point: point nrend at a directory of our headers shimming
its embedded copies → could alter device code without binary patching. Verify experimentally.

### 4. (baseline) nvoptix capture + ABI map
`src/ghost_optix_capture.cpp` — run it, harvest `.ptx` modules + `capture.log`
(slot↔handle flow, options dumps). Target ABI: **87 / 48 slots**.

## What this changes for the OptiX bridge plan

- The corpus problem is *solved twice*: NVRTC shim gives source+PTX with zero
  reverse-engineering of formats. PTX `optixModuleCreate` interception remains the fallback.
- Backend V's compiler gets a reference implementation (Slang→SPIR-V) to sanity-check
  rayQuery lowering against, and possibly to skip writing large parts of it.
- Risk table update: "PTX rewrite too fragile" risk drops (source-level capture); new
  watch-item: NVRTC `-arch=compute_` value nrend picks for our spoofed `sm_75` persona is
  fine for capture, but the **fatbin has no sm below 75** — the spoofed identity must stay
  ≥ 7.5 or the nvcuda path breaks too.

## Appendix — key offsets (nrend.dll @ default base, hydra.rtx copy)

| Off / Addr | Artifact |
|---|---|
| `0x1808B0F22` | LoadLibrary("nvrtc…") site |
| `0x1808ACF80` | NVRTC fn-table resolver (offsets +0x28…+0x70) |
| `0x185AE3890` | NVRTC option string table (`--dopt=on`, `-DSLANG_CUDA_ENABLE_OPTIX`, …) |
| `0x57` / `0x180` args | `optixQueryFunctionTable` ABI=87, table=384B/48 slots |
| `0x1861c2d00` | OptiX function-table global (~27 xrefs) |
| `0x3f44b98`–`0x3f613xx` | VFS manifest (name/path pairs) |
| `0x3f496a0` | tracer template (`TGRTReferenceOptixTracerParams`, `{placeholders}`) |
| `0x3fdd5a0`,`0x3ffec70`,`0x4017de0`,`0x4033f50` | embedded OptiX SDK header texts (94/79/58/106 KB) |
| `0x44eee00`,`0x45102c0` | embedded `cuda_fp16.h` (136/96 KB) |
| `0x4618520` | 5.8 MB CUDA header bundle text |
| `0x59a17f0`–`0x5acebc0` | ~60 × ~16.9 KB blobs: Slang stdlib/meta sources |
| `0x59ffc6c` | embedded `slang_createGlobalSession` C-API decl text |
| `0x50b8f62`+ | SPIR-V opcode tables incl. all `OpRayQuery` |
| `0x68e5c00` | `.nv_fatb` — 45 cubins, sm_75/80/86/89/90 |
| `0x5fd48d0` / `0x5fd4914` | exports `setRTCCacheDirectory` / `setRTCIncludeDirectory` |

Extracted evidence blobs live in `.ghost/nrend_src/` (60 files, incl. the full OptiX
device headers, slang CUDA+OptiX prelude, and the codegen templates).

---

## Round 2 — corrections & hardening (same day, follow-up pass)

All findings below verified against the hydra.rtx `nrend.dll` copy. Machine context for
this pass: **recon laptop (Intel, no AMD GPU)** — everything here is static analysis, no
runtime needed. `HIP_PATH` not set on this box; runtime steps move to the main rig.

### R2-1. CORRECTION: the fatbin DOES contain PTX (my first carve was defeated by compression)

Re-scan with a raw `\.version` locator (not the printability carver from `ptx_dump.py`):

- `.nv_fatb` holds **~40 PTX payloads, ISA `.version 7.8`, targets sm_75/80/86/89/90**
  (8 payloads per arch tier) + the 45 cubins. Another ~40 PTX payload sets found beyond
  the section bounds — **~80 PTX payloads total in-file** (tcnn/cutlass CUDA kernels:
  `block_reduce`, `one_hot_batched_kernel`, `extract_positive_dimen..._kernel<__half>`,
  `kernel_grid_backward_input`, `kernel_mlp_fused<128,8,__half,...>`, `kernel_act...`).
- `magic=0xBA55ED50` is the fatbin **container** header (not the classic `0x466243B1`
  inner entry magic, which does NOT appear — this is a CUDA-12.8-style container).
- Payload bodies are **compressed after the header** (`.version`/`.target` plain, then the
  body transitions to garble — short literal runs visible). No zstd/LZ4 frame magic found
  in .rdata — decompressor lives in the CUDA runtime, not nrend; don't bother fighting
  this offline, the runtime NVRTC path gives clean PTX anyway.
- **`_optix_` refs inside fatbin: 0.** The fatbin is 100% the non-RT CUDA side
  (tcnn neural nets, cutlass GEMMs, GUT/sensor compute). All OptiX code is RTC-only —
  confirms Finding 1 again.

Impact on ZLUDA credibility: ZLUDA consumes PTX from fatbins; `.version 7.8` + `sm_75`
fallback present means the CUDA-driver side (`cuModuleLoadData` on this fatbin) has real
lowerable IR for our spoofed 2080 Ti identity. The CUDA half is in good shape.

### R2-2. CudaRTC has an ON-DISK PTX CACHE — the easiest capture vector of all

String cluster @ `0x3f43f00–0x3f44a00` (`cudaRtcKernel.cpp`, line-annotated asserts):

```
{}/{}.{}.ptx          {}.{}.cu         {:016x}              lowered_kernel_name
CudaRTC : loaded PTX from cache %s
CudaRTC : cached PTX to %s
CudaRTC : compiling kernel %s :
JIT: compiling %s failed. / JIT: compiled %s in %.2fs
--gpu-architecture=compute_{}   -DTCNN_MIN_GPU_ARCH={}   --std=c++17  --extra-device-vectorization
```

and the host-side template the source is assembled through:

```
/*  {KERNEL_NAME}  {OPTS} */
#include <tiny-cuda-nn/ministd.h>
{PREAMBLE}
{KERNEL_CODE}
```

**Read:** nrend's `CudaRTC` module (a) assembles `{KERNEL_NAME}.{hash16}.cu` source in a
cache dir, (b) NVRTC-compiles it, (c) writes `{cache}/{name}.{hash}.ptx` to disk, and
(d) **on subsequent boots loads PTX straight from cache** ("loaded PTX from cache %s").

Consequences:
- A run on the main rig with even the *current* 7001 nvoptix stub (may need S1-shape
  success stubs if context-create ordering blocks the compile — capture run will tell)
  should drop **both source .cu AND .ptx** of every kernel into the cache dir. No DLL
  shims required to harvest the corpus.
- Cache dir can be forced via the public export
  `?setRTCCacheDirectory@INRenderer@nrend@@…PEBD@Z` and include dir via
  `setRTCIncludeDirectory` — these are normalized, exported, uncauterized control knobs.
- The PTX that lands in the cache is what `optixModuleCreate*` then receives — i.e.
  cache harvest == optixModuleCreate capture, one level earlier, zero interception code.

### R2-3. Embedded OptiX headers use inline-PTX asm intrinsics (friendly to transpile)

Embedded `optix_device*.h` text contains the standard NVIDIA device intrinsics as
`asm("call (%0), _optix_..., ();"` blocks — 67 asm sites in the optix header region,
137 `call (%` markers. Important for Backend V: the NVRTC-generated PTX will contain
`call _optix_get_world_ray_origin_x` etc. as **plain PTX extern calls to well-known
symbol names** — i.e. the intrinsic surface we must remap is a small, enumerable,
textually-greppable `call _optix_*` namespace. The rewrite pass conditions on symbol
name, not on parsing NVVM. (Full list extractable from `.ghost/nrend_src/blob_03fdd5a0.txt`
— the 94 KB optix device header blob — grep `_optix_`.)

### R2-4. Consumer map (who drives nrend)

Import-walk over `omni.hydra.rtx-1.0.0/bin`:

| DLL | imports nrend? | role |
|---|---|---|
| `bin/omni.hydra.rtx.plugin.dll` (0.1 MB) | no (thin) | plugin shell |
| `bin/deps/rtx.hydra.dll` (3.4 MB) | **yes** | Hydra delegate/drive layer; holds `/rtx/hydra/*` settings + `/omni/rtx/nre/compositing/*` keys (`disableNuRecBackground`, `rendererHints`, …) |
| `bin/deps/rtx.scenedb.plugin.dll` (2.5 MB) | **yes** | scene db |
| `bin/deps/rtx.postprocessing.plugin.dll` (4.9 MB) | **yes** | post chain |
| `bin/deps/nrend.dll` | (imports only `nvcuda.dll`) | the core |
| `bin/deps/vmutil.dll` (8.3 MB) | nvcuda only | misc |

Also staged in deps (relevant later): `nvrtc64_112_0.dll` (40.6 MB) + `nvrtc-builtins64_118.dll`
(7.9 MB) — NVRTC 11.2 for the runtime chain; `NRD.dll` (10 MB), `nvflow*`, `nvngx_dlss*`,
`rtx.rtxsensor*.plugin.dll` set, `carb.scenerenderer-rtx.plugin.dll`.

**Note the NVRTC version skew:** shipped runtime NVRTC is **11.2** (max PTX ISA ~7.1,
max target sm_86 for RTC-of-the-moment) while the fatbin PTX is ISA 7.8 / sm_90-capable
(built offline with a newer toolkit). On our spoofed sm_75 persona, runtime NVRTC emits
PTX 7.1/sm_75 — *simplest possible ISA* for a parser. Good news for the rewrite pass.

### R2-5. Env surface: none found in nrend

`NREND_*` / `OMNI_*` env-var strings: **zero** hits in nrend.dll. All control flow is via
exports/settings. `/rtx/`-prefixed carb keys live in rtx.hydra.dll (50+ keys incl.
geometry-streaming budgets); nrend itself answers to `/omni/rtx/nre/...` via rtx.hydra.

## R2-6. VFS map decode pass (2026-09-16) — outcome

Structure of the nrend embedded VFS (all confirmed by byte-level walk of the hydra.rtx copy):

- **Manifest** @ `0x3f60400–0x3f6165d`: 129 strings → **69 entries**, stored as flat pairs
  `(basename)` + `(full virtual path)` starting at `nrend/kernels/cuda/common/cudaMath.cuh`
  and ending with the OptiX SDK header set. No directory records, no count header.
- **Index table** @ `0x3f61660–0x3fdd5a0`: **31,732 rows × 16 bytes** of hash-looking pairs.
  Lane histograms show ~7.2k unique values with a dominant repeated value (~5.5k×) —
  consistent with an open-addressing hash map where the dominant row = empty/TOMBSTONE
  sentinel. Hash function not identified: MD5/SHA1/SHA256/xxHash64/FNV-1a/Murmur64A over
  both path strings and content bodies all yield zero matches. Rows do not encode
  (offset,len) into the file. The tail contains a handful of relocated VA pointers back
  into the same region (table anchors). Decode of the hasher is **not a blocker** — the
  contents themselves are plain text and already extracted (see next).
- **Bodies**: all 192+ plain-text runs dumped to `.ghost/nrend_vfs/` and classified:
  the *entire embedded OptiX 8.x SDK header set* (optix.h, optix_device.h,
  optix_function_table.h, optix_function_table_definition.h, optix_stubs.h,
  optix_types.h, stack_size, micromap, denoiser_tiling, …), CUDA FP16/vector headers,
  tcnn JIT kernel templates (with `{KERNEL_NAME}`/`{OPTS}` placeholders), tcnn/cutlass
  generator snippets, and the **embedded Slang prelude pack** (~60 × ~17 KB,
  `SLANG_CUDA_RTC`, `SLANG_PRELUDE_*`, vector/matrix op macros, `slang.h` API text).
  nrend.dll imports: only `nvcuda.dll` (+core Win32). NVRTC + OptiX are LoadLibrary-time.

### ★ Decisive win — exact OptiX-8.x function-table slot map (offline, from embedded header)

`optix_function_table.h` body (`.ghost/nrend_vfs/0006_*.txt`) contains the typedef list
in canonical order; combining the 46 `OptixResult`-returning slots with the two
`const char*`-returning slots that precede them (getErrorName/getErrorString) yields the
**48-slot ABI-87 layout** — byte size 48×8 = 384 = **0x180**, exactly the size nrend
passed at runtime. Slot map (0-based):

```
 0 optixGetErrorName*            24 optixAccelGetRelocationInfo
 1 optixGetErrorString*          25 optixCheckRelocationCompatibility
 2 optixDeviceContextCreate      26 optixAccelRelocate
 3 optixDeviceContextDestroy     27 optixAccelCompact
 4 optixDeviceContextGetProperty 28 optixAccelEmitProperty
 5 optixDeviceContextSetLogCallback 29 optixConvertPointerToTraversableHandle
 6 optixDeviceContextSetCacheEnabled 30 optixOpacityMicromapArrayComputeMemoryUsage
 7 optixDeviceContextSetCacheLocation 31 optixOpacityMicromapArrayBuild
 8 optixDeviceContextSetCacheDatabaseSizes 32 optixOpacityMicromapArrayGetRelocationInfo
 9 optixDeviceContextGetCacheEnabled       33 optixOpacityMicromapArrayRelocate
10 optixDeviceContextGetCacheLocation      34 optixDisplacementMicromapArrayComputeMemoryUsage
11 optixDeviceContextGetCacheDatabaseSizes 35 optixDisplacementMicromapArrayBuild
... — full 46-entry OptixResult list extracted verbatim; see nrend_vfs/0006
```
(*0/1 adjusted: in the typedef walk, deviceContextCreate came first after regex — the two
'const char*' slots sit at 0/1; runtime capture will confirm final order. Either way every
slot is now named.)

**This kills the biggest ABI unknown: `optix_abi.h` can be written now, correctly, offline.**

## Updated interception severity ladder

```
EASIEST ───────────────────────────────────────────────────────────────► HARDEST
[A] Run once on main rig; read PTX+.cu from CudaRTC cache dir    (zero code!)
[B] nvoptix capture shim (ghost_optix_capture.cpp — ALREADY BUILT) — catches
    optixModuleCreate PTX + live ABI slot map via sentinel scribbles
[C] NVRTC shim (10 C exports) — exact source+options; only needed if [A] can't
    produce (e.g. RTC aborted early because optix context failed)
[D] Ship-slang.dll as our Slang→SPIR-V compiler (Backend V tooling + oracle)
[E] Decode VFS hash map @0x3f61a00 → extract nrend's own .slang bodies →
    feed straight to slang.dll/SPIR-V (bypasses PTX entirely — research jewel)
```

Recommended next runtime action (main rig): enable the nvoptix capture shim
(env `GHOST_OPTIX_CAPTURE_DIR` set), boot Isaac Sim once with RTX renderer, then inspect
in order: (1) CudaRTC cache dir for `.ptx`/`.cu`, (2) capture.log slot map,
(3) optix_capture dir dumps. Then we can spec `optix_abi.h` v87 precisely and start the
Slang→SPIR-V backend with the real corpus in hand.
