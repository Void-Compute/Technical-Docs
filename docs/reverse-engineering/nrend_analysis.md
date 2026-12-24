
# Ghost Reverse-Engineering Whitepaper
## Preliminary Architectural Analysis of NVIDIA Omniverse `nrend` GPU Rendering Infrastructure

**Document status:** Preliminary engineering analysis  
**Project:** Ghost  
**Subject:** Static binary analysis of `nrend.dll` and associated embedded compiler/source metadata  
**Scope:** CUDA, OptiX, GUT projection/rendering, CUB GPU algorithms, RTTI, and related renderer architecture  
**Evidence basis:** User-provided binary strings, decompiler output, embedded source fragments, and symbol information  
**Confidence convention:**  
- **High:** Directly evidenced by supplied binary/source artifacts
- **Moderate:** Strong architectural interpretation supported by multiple observations
- **Low:** Plausible hypothesis requiring additional validation

---

## Abstract

This document records a preliminary reverse-engineering analysis of GPU rendering infrastructure contained within NVIDIA Omniverse-related `nrend.dll` binaries.

The investigation began with isolated binary strings and progressively identified evidence for multiple interconnected subsystems, including:

- NVIDIA OptiX acceleration-structure construction
- OptiX ray-generation, any-hit, and custom-intersection programs
- `GRTReferenceOptixTracer` and related generated tracer infrastructure
- Compile-time specialization of OptiX tracer implementations
- CUDA GUT projection and K-buffer rendering
- Separate camera and LiDAR GPU tiling configurations
- Particle-to-tile prefix-sum processing
- 64-bit particle/tile depth-key radix sorting
- Concrete CUB CUDA kernel instantiations
- MSVC C++ RTTI describing renderer class hierarchies
- Gaussian/particle-oriented renderer components

Taken together, the evidence indicates that `nrend` is not simply a thin wrapper around CUDA or OptiX. Rather, it contains a substantially templated GPU rendering architecture in which renderer behavior, sensor type, tiling configuration, projection behavior, and ray-tracing functionality are specialized at compile time.

A recurring characteristic is the use of **generated C++/CUDA configuration structures** to specialize GPU kernels and renderer templates. This provides a plausible explanation for the large number of apparently distinct rendering variants visible in the binary.

The analysis deliberately distinguishes directly observed evidence from architectural inference.

---

# 1. Scope and Objectives

The purpose of this investigation is to reconstruct portions of the internal architecture of the Omniverse `nrend` rendering system from compiled artifacts.

The analysis is particularly concerned with understanding the requirements imposed on the GPU backend by the renderer and determining which functionality is implemented through:

1. CUDA kernels,
2. CUB GPU primitives,
3. OptiX ray-tracing pipelines,
4. templated renderer abstractions,
5. generated compile-time configuration, and
6. renderer-level model and projection abstractions.

This information is relevant to Ghost because Ghost investigates compatibility between NVIDIA-oriented GPU software and alternative GPU backends.

The objective is therefore **architectural reconstruction**, rather than merely identifying individual API calls.

---

# 2. Methodology

Evidence was obtained through inspection of strings, symbols, embedded compiler metadata, decompiler output, and user-supplied extracted source fragments.

Particular attention was given to:

- API calls
- C++ symbol names
- CUDA kernel names
- source-file paths
- template instantiations
- compile-time configuration structures
- variable names
- renderer class names
- OptiX program-entry-point identifiers
- CUB implementation symbols
- RTTI structures

Where possible, independent observations were correlated.

For example:

> `cub::DeviceScan::InclusiveSum`

was later correlated with concrete `cub::DeviceScanKernel` and `cub::DeviceScanInitKernel` instantiations.

Similarly:

> `cub::DeviceRadixSort::SortPairs`

was correlated with concrete radix-sort kernels operating on 64-bit keys and 32-bit values.

This cross-correlation substantially increases confidence in the reconstructed architecture.

---

# 3. Embedded Build and Source-Tree Evidence

One of the most direct pieces of source-layout evidence is the embedded path:

```text
C:\builds\omniverse\nrend\nre\libs\nrend\src\optixAccelerationStructure.cpp
```

The path indicates a source organization containing at least:

```text
omniverse
└── nrend
    └── nre
        └── libs
            └── nrend
                └── src
                    └── optixAccelerationStructure.cpp
```

## 3.1 Significance

The presence of the source path in the compiled binary provides a direct association between OptiX acceleration-structure functionality and an `nrend` source component named:

```text
optixAccelerationStructure.cpp
```

This is consistent with the independently observed `optixAccelBuild()` call.

### Evidence classification

**Observed:** High confidence.

**Interpretation:** The binary contains information originating from an `nrend` source component responsible for OptiX acceleration structures.

**Not established:** The embedded path alone does not provide the original source contents.

---

# 4. OptiX Acceleration-Structure Construction

A supplied decompiler observation identified an `optixAccelBuild()` invocation:

```cpp
optixAccelBuild(*as.context, reinterpret_cast<cudaStream_t>(as.scopedBuffer.processQueueHandle()), &asOptions, &asInput, 1, reinterpret_cast<CUdeviceptr>(asBufferTmp.data()), asBufferSizes.tem
```

This demonstrates direct interaction with the OptiX acceleration-structure build API.

The call includes:

- an OptiX context,
- a CUDA stream,
- acceleration-structure build options,
- an OptiX build input,
- a single build input,
- temporary GPU storage,
- a temporary buffer-size value.

The surrounding identifiers are particularly significant:

```text
as.context
as.scopedBuffer.processQueueHandle()
asOptions
asInput
asBufferTmp
asBufferSizes
```

These indicate that acceleration-structure construction is integrated into a renderer-owned abstraction rather than being an isolated API experiment.

### Evidence classification

**Observed:** High confidence.

**Architectural interpretation:** `nrend` contains a dedicated acceleration-structure subsystem integrated with CUDA stream/resource management.

---

# 5. OptiX Program Entry Points

The binary contains the following strings:

```text
__raygen__rg
```

```text
__anyhit__ah
```

```text
__intersection__is
```

These correspond to OptiX program-entry-point naming conventions.

## 5.1 Ray-generation program

```text
__raygen__rg
```

indicates a ray-generation program.

## 5.2 Any-hit program

```text
__anyhit__ah
```

indicates an any-hit program.

## 5.3 Intersection program

```text
__intersection__is
```

indicates an intersection program associated with custom primitive intersection handling.

The simultaneous presence of these program types provides evidence for a nontrivial OptiX pipeline containing multiple program stages.

### Evidence classification

**Observed:** High confidence.

**Inference:** The renderer contains OptiX pipelines involving ray generation, any-hit processing, and custom intersection functionality.

---

# 6. GRT OptiX Tracer Architecture

A particularly informative generated source fragment contains:

```cpp
static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};
static constexpr bool InstancePrimitive      = {InstancePrimitive};
static constexpr bool InstanceIdAsOpacity    = {InstanceIdAsOpacity};
static constexpr bool DensityScaleClamping   = {DensityScaleClamping};
static constexpr uint32_t IndicesPerPrimitive= {IndicesPerPrimitive};
static constexpr uint32_t OptixTraceRayFlags = {OptixTraceRayFlags};
static constexpr float FarDistance           = {FarDistance};
```

followed by:

```cpp
#define GRTReferenceOptixTracer_KHitBufferSize {KHitBufferSize}

#include <nrend/kernels/optix/tracers/{PipelineKernelDefinitionFile}.cuh>

using TGRTTracer = {PipelineTracerStruct}<{GRTModelClassAlias}::Particles, TGRTReferenceOptixTracerParams, {Backward}>;
```

## 6.1 Compile-time specialization

The structure contains multiple `static constexpr` values.

This strongly suggests that renderer variants are generated or instantiated with their configuration embedded at compile time.

Relevant parameters include:

- extended features
- primitive representation
- instance ID interpretation
- density scaling
- primitive index count
- OptiX trace flags
- maximum ray distance
- hit-buffer size

The inclusion of:

```text
nrend/kernels/optix/tracers/{PipelineKernelDefinitionFile}.cuh
```

further indicates that the generated configuration is coupled to a pipeline-specific CUDA/OptiX kernel definition.

The final `TGRTTracer` alias indicates template-based specialization.

### Architectural interpretation

A likely model is:

```text
GRTReferenceOptixTracer
        │
        ├── generated parameters
        │
        ├── pipeline-specific kernel
        │
        └── templated tracer specialization
```

### Evidence classification

**Compile-time specialization:** High confidence.

**Exact code-generation mechanism:** Moderate confidence.

---

# 7. GUT Camera and LiDAR Tiling

A second generated structure provides:

```cpp
struct CameraTiling {
    static constexpr uint32_t BlockX    = {CameraTilingBlockX};
    static constexpr uint32_t BlockY    = {CameraTilingBlockY};
    static constexpr uint32_t BlockSize = BlockX * BlockY;
    static constexpr uint32_t NumWarps  = BlockSize / nrend::GUTParameters::WarpSize;
};

struct LidarTiling {
    static constexpr uint32_t BlockX    = {LidarTilingBlockX};
    static constexpr uint32_t BlockY    = {LidarTilingBlockY};
    static constexpr uint32_t BlockSize = BlockX * BlockY;
    static constexpr uint32_t NumWarps  = BlockSize / nrend::GUTParameters::WarpSize;
};
```

This provides direct evidence for separate GPU execution configurations for camera and LiDAR workloads.

Both structures calculate:

```text
BlockSize = BlockX × BlockY
```

and:

```text
NumWarps = BlockSize / WarpSize
```

The renderer therefore explicitly models CUDA execution geometry as part of its GUT configuration.

### Evidence classification

**Camera/LiDAR specialization:** High confidence.

**CUDA warp-aware execution:** High confidence.

---

# 8. GUT Projector Parameters

The supplied generated structure is:

```cpp
struct TGUTProjectorParams
{
    static constexpr float MinProjectedRayRadiusSq    = {MinProjectedRayRadiusSq};
    static constexpr float AlphaThreshold             = {GUTModelClassAlias}::Particles::AlphaThreshold;
    static constexpr bool TightOpacityBounding        = {TightOpacityBounding};
    static constexpr bool RectBounding                = {RectBounding};
    static constexpr bool TileCulling                 = {TileCulling};
    static constexpr bool PerRayParticleFeatures      = {PerRayParticleFeatures};
    static constexpr float NearClipDistance           = {NearClipDistance};
    static constexpr float FarClipDistance            = {FarClipDistance};
    static constexpr float MaxDepthValue              = {MaxDepthValue};
    static constexpr bool GlobalZOrder                = {GlobalZOrder};
    static constexpr bool BackwardProjection          = {BackwardProjection};
    static constexpr bool EnableLinearProjection      = {EnableLinearProjection};
};
```

The parameters expose several dimensions of the projection pipeline.

### 8.1 Visibility and bounding

```text
TightOpacityBounding
RectBounding
TileCulling
```

indicate compile-time configuration of bounding and culling behavior.

### 8.2 Particle features

```text
AlphaThreshold
PerRayParticleFeatures
MinProjectedRayRadiusSq
```

indicate that particle properties participate in projection behavior.

### 8.3 Depth and clipping

```text
NearClipDistance
FarClipDistance
MaxDepthValue
GlobalZOrder
```

provide explicit depth and ordering configuration.

### 8.4 Projection direction and model

```text
BackwardProjection
EnableLinearProjection
```

indicate selectable projection behavior.

---

# 9. GUT Projection Parameters

The supplied structure is:

```cpp
struct TGUTProjectionParams 
{
    static constexpr int NRollingShutterIterations = {NRollingShutterIterations};
    static constexpr int D                         = {D};
    static constexpr float Alpha                   = {Alpha};
    static constexpr float Beta                    = {Beta};
    static constexpr float Kappa                   = {Kappa};
    static constexpr float Delta                   = {Delta}; ///< sqrt(Alpha*Alpha*(D+Kappa))
    static constexpr float ImageMarginFactor       = {ImageMarginFactor};
    static constexpr bool RequireAllSigmaPoints    = {RequireAllSigmaPoints};
};
```

The parameters:

```text
Alpha
Beta
Kappa
D
Delta
RequireAllSigmaPoints
```

are consistent with terminology commonly associated with **sigma-point / unscented-transform formulations**.

The supplied comment:

```cpp
///< sqrt(Alpha*Alpha*(D+Kappa))
```

provides a direct mathematical relationship for `Delta`.

Additionally:

```text
NRollingShutterIterations
```

provides direct evidence that rolling-shutter iteration is represented in the projection configuration.

### Evidence classification

**Rolling-shutter configuration:** High confidence.

**Sigma-point/unscented-transform interpretation:** Moderate confidence.

**Exact mathematical algorithm:** Not yet established.

---

# 10. GUT Projector Template Instantiation

The generated source contains:

```cpp
#include <nrend/kernels/cuda/renderers/gutProjector.cuh>

using TGUTProjector = GUTProjector<{GUTModelClassAlias}::Particles, TGUTProjectorParams, TGUTProjectionParams>;
using TGUTLidarProjector = GUTProjector<{GUTModelClassAlias}::Particles, TGUTProjectorParams, TGUTProjectionParams, nrend::GUTParameters::LidarTiling>;
```

This is strong evidence for a common templated projector implementation with specialization based on execution configuration.

Conceptually:

```text
GUTProjector
    │
    ├── particle model
    ├── projector parameters
    ├── projection parameters
    │
    └── optional tiling specialization
             │
             └── LiDAR
```

The camera projector uses the default configuration while the LiDAR projector explicitly selects:

```text
nrend::GUTParameters::LidarTiling
```

This supports the interpretation that sensor-specific execution geometry is part of the compile-time design.

---

# 11. GUT K-Buffer Renderer

Another generated fragment contains:

```cpp
e};
            static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};
            static constexpr bool EnableWarpAtomicOptim  = {EnableWarpAtomicOptim};
        }};

        #include <nrend/kernels/cuda/renderers/gutKBufferRenderer.cuh>

        using TGUTRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams>;
        using TGUTBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::CameraTiling, true>;

        using TGUTLidarRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling>;

        using TGUTLidarBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling, true>;
```

The exact preceding parameter structure was only partially present in the supplied excerpt; the visible parameters are:

```cpp
static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};
static constexpr bool EnableWarpAtomicOptim  = {EnableWarpAtomicOptim};
```

## 11.1 Renderer variants

Four explicit aliases are exposed:

```text
TGUTRenderer
TGUTBackwardRenderer
TGUTLidarRenderer
TGUTLidarBackwardRenderer
```

This creates a clear specialization matrix:

| Renderer | Tiling | Backward |
|---|---|---|
| `TGUTRenderer` | Default | No |
| `TGUTBackwardRenderer` | Camera | Yes |
| `TGUTLidarRenderer` | LiDAR | No |
| `TGUTLidarBackwardRenderer` | LiDAR | Yes |

This provides strong evidence that the GUT K-buffer renderer supports both sensor-specific tiling and forward/backward variants through template parameters.

## 11.2 Warp atomic optimization

The presence of:

```text
EnableWarpAtomicOptim
```

indicates an explicit compile-time switch controlling a warp-level atomic optimization.

The exact atomic algorithm is not established by the supplied fragment alone.

---

# 12. CUB GPU Prefix-Scan Pipeline

The binary contains the following CUB call:

```cpp
cub::DeviceScan::InclusiveSum( nullptr, scanningWorkingBufferSize, static_cast<const uint32_t*>(particlesTilesCount.data()), static_cast<uint32_t*>(particlesTilesOffset.data())
```

This provides a direct relationship:

```text
particlesTilesCount
        ↓
DeviceScan::InclusiveSum
        ↓
particlesTilesOffset
```

The data are explicitly 32-bit unsigned integers.

The naming strongly suggests that a count of particles associated with tiles is converted into cumulative offsets.

For example, abstractly:

```text
Counts:
[3, 5, 2, 4]

Inclusive sum:
[3, 8, 10, 14]
```

Such a structure can be used to establish contiguous ranges for tile-local particle data.

### Evidence classification

**CUB prefix scan:** High confidence.

**Particle-tile offset interpretation:** High confidence based on direct variable names and API semantics.

**Exact downstream buffer layout:** Not yet established.

---

# 13. CUB GPU Radix Sorting

Another binary fragment contains:

```cpp
cub::DeviceRadixSort::SortPairs(nullptr, sortingWorkingBufferSize, static_cast<const uint64_t*>(unsortedTileDepthKeys.data()), static_cast<uint64_t*>(sortedTileDepthKeys.data()), static_cast<const uint32_t*>(unsortedTileParticleIdx.data()), static_cast<uint32_t*>(sortedTileParticleIdx.data()), numKeys, 0, 32 + getMSBEx
```

The directly observed data flow is:

```text
unsortedTileDepthKeys
        +
unsortedTileParticleIdx
        │
        ▼
DeviceRadixSort::SortPairs
        │
        ▼
sortedTileDepthKeys
        +
sortedTileParticleIdx
```

The key type is:

```text
uint64_t
```

while the associated value is:

```text
uint32_t
```

The radix range begins at:

```text
0
```

and the upper bound continues into an expression involving:

```text
getMSBEx...
```

The complete supplied line was truncated at that point and is therefore not interpreted beyond the available evidence.

### Important caveat

The 64-bit key should **not** automatically be assumed to contain nothing except depth. It may represent a packed or composite ordering key.

The exact encoding should be established by locating the code that writes:

```text
unsortedTileDepthKeys
```

---

# 14. Concrete CUB CUDA Kernel Instantiations

A particularly important discovery was the presence of concrete CUB CUDA kernel symbols.

## 14.1 Device scan kernel

The binary contains:

```text
183f4e070  char const data_183f4e070[0x89] = "_ZN3cub16DeviceScanKernelINS_16DeviceScanPolicyIjE9Policy600EPKjPjNS_13ScanTileStateIjLb1EEENS_3SumENS_8NullTypeEiEEvT0_T1_T2_"
183f4e070      "iT3_T4_T5_", 0
```

This represents a concrete `cub::DeviceScanKernel` instantiation involving:

- `uint32_t`
- `cub::ScanTileState<uint32_t, true>`
- `cub::Sum`
- `Policy600`

This independently validates the presence of compiled GPU scan machinery associated with the high-level `DeviceScan::InclusiveSum` call.

---

## 14.2 Scan initialization kernel

The binary also contains:

```text
183f4e100  char const data_183f4e100[0x3f] = "_ZN3cub20DeviceScanInitKernelINS_13ScanTileStateIjLb1EEEEEvT_i", 0
```

This corresponds to a concrete:

```text
cub::DeviceScanInitKernel
```

instantiation using:

```text
cub::ScanTileState<uint32_t, true>
```

This indicates that the compiled binary contains both the primary scan kernel and associated scan-state initialization machinery.

---

# 15. Concrete CUB Radix-Sort Kernels

The binary contains the following symbol:

```text
183f4e140  char const data_183f4e140[0x84] = "_ZN3cub29DeviceRadixSortOnesweepKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb0EyjiiEEvPT4_S5_PT3_PKS6_PT1_PKSA_PT2_PKSE_"
183f4e140      "S6_ii", 0
```

The specialization includes:

```text
uint64_t / unsigned long long
uint32_t
Policy800
```

and identifies a CUB radix-sort **onesweep kernel**.

Additional symbols include:

```text
183f4e1d0  char const data_183f4e1d0[0x5e] = "_ZN3cub33DeviceRadixSortExclusiveSumKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800EiEEvPT0_", 0
```

```text
183f4e230  char const data_183f4e230[0x6a] = "_ZN3cub30DeviceRadixSortHistogramKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb0EyiEEvPT2_PKT1_S4_ii", 0
```

and:

```text
183f4e2a0  char const data_183f4e2a0[0x94] = "_ZN3cub30DeviceRadixSortDownsweepKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb1ELb0EyjiEEvPKT2_PS4_PKT3_PS8_PT4_SC_iiNS_"
```

The final symbol is truncated in the supplied binary output and is preserved as supplied.

## 15.1 Significance

These symbols demonstrate that the binary does not merely contain an import or textual reference to CUB radix sorting.

It contains **concrete instantiated CUDA kernel implementations**.

Combined with the high-level:

```text
cub::DeviceRadixSort::SortPairs
```

call, this gives two independent layers of evidence:

```text
Application-level CUB invocation
             ↓
Concrete compiled CUB CUDA kernels
```

### Evidence classification

**CUB radix-sort implementation:** High confidence.

**64-bit key / 32-bit value specialization:** High confidence.

**Exact meaning of `Policy800`:** Not inferred beyond its role as a CUB policy specialization.

---

# 16. Reconstructed Tile-Processing Model

The CUB findings can be combined with the GUT findings to form a preliminary processing model.

```text
                    PARTICLE DATA
                         │
                         ▼
                Particle projection
                         │
                         ▼
                  Tile classification
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
    particlesTilesCount       depth-key generation
              │                     │
              ▼                     ▼
     DeviceScan::             unsortedTileDepthKeys
     InclusiveSum                    +
              │              unsortedTileParticleIdx
              ▼                     │
    particlesTilesOffset            ▼
                              DeviceRadixSort
                                    │
                                    ▼
                         sorted tile/particle data
                                    │
                                    ▼
                           K-buffer rendering
```

This diagram is an **architectural hypothesis**, not a complete proven data-flow graph.

The individual components are directly evidenced; their exact ordering and all intermediate stages require additional call-site analysis.

---

# 17. Relationship Between GUT and OptiX Infrastructure

The investigation has now exposed evidence for at least two significant GPU rendering pathways.

## 17.1 GUT CUDA path

```text
GUT
 │
 ├── CameraTiling
 ├── LidarTiling
 │
 ├── GUTProjector
 │
 ├── GUTKBufferRenderer
 │
 ├── particle/tile processing
 │
 ├── CUB DeviceScan
 │
 └── CUB DeviceRadixSort
```

## 17.2 OptiX path

```text
GRTReferenceOptixTracer
 │
 ├── OptiX context
 ├── Acceleration structures
 │      │
 │      └── optixAccelBuild
 │
 ├── __raygen__
 ├── __anyhit__
 └── __intersection__
```

These should not yet be assumed to be completely independent rendering systems. They may represent different renderer components, different rendering modes, different sensor paths, or different stages of a larger pipeline.

Additional call-graph evidence is required to establish their exact interaction.

---

# 18. MSVC RTTI Evidence

The binary contains:

```text
nrend::NRESHGaussianModel::`RTTI Complete Object Locator'{for `nrend::NREModel'}
```

This is MSVC C++ RTTI metadata.

The `RTTI Complete Object Locator` provides runtime type-information associated with polymorphic C++ objects.

The evidence establishes an association between:

```text
nrend::NRESHGaussianModel
```

and:

```text
nrend::NREModel
```

within the C++ RTTI hierarchy.

This is not itself a CUDA or OptiX context object.

Instead, it provides information about the **C++ object model and inheritance hierarchy**.

---

# 19. Gaussian Model Architecture

The class name:

```text
nrend::NRESHGaussianModel
```

is notable because it explicitly contains:

```text
GaussianModel
```

while other discovered renderer structures operate on:

```text
{GUTModelClassAlias}::Particles
```

and variables such as:

```text
particlesTilesCount
unsortedTileParticleIdx
sortedTileParticleIdx
```

This creates a potentially significant relationship between:

```text
Gaussian model
       ↓
particle representation
       ↓
GUT projection
       ↓
tile processing
       ↓
K-buffer / rendering
```

However, this relationship is presently an **architectural hypothesis**.

The strongest direct evidence currently establishes the existence of the individual components, not their complete end-to-end call graph.

---

# 20. Preliminary Architecture Map

Based on the currently available evidence, a provisional architecture can be represented as:

```text
                         nrend
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
          NREModel                      GRT
             │                           │
             ▼                           ▼
     NRESHGaussianModel         GRTReferenceOptixTracer
             │                           │
             │                           ├── OptiX context
             │                           ├── Acceleration structures
             │                           │      │
             │                           │      └── optixAccelBuild
             │                           │
             │                           └── OptiX programs
             │                                  ├── raygen
             │                                  ├── anyhit
             │                                  └── intersection
             │
             ▼
        GUT / Particles
             │
       ┌─────┴────────┐
       │              │
       ▼              ▼
   CameraTiling    LidarTiling
       │              │
       └──────┬───────┘
              ▼
        GUTProjector
              │
              ▼
      tile/particle data
              │
        ┌─────┴───────────┐
        │                 │
        ▼                 ▼
   DeviceScan       DeviceRadixSort
        │                 │
        ▼                 ▼
 particlesTilesOffset  sorted particles
        │                 │
        └────────┬────────┘
                 ▼
         GUTKBufferRenderer
                 │
                 ├── Forward
                 └── Backward
```

This is a **provisional architecture**, intended to guide further investigation.

---

# 21. Engineering Significance for Ghost

The discoveries have several implications for Ghost.

## 21.1 CUDA compatibility alone is insufficient

The renderer is demonstrably dependent on more than basic CUDA runtime functionality.

The observed stack includes:

```text
CUDA
 ├── CUDA streams
 ├── GPU memory
 ├── CUB
 │    ├── DeviceScan
 │    └── DeviceRadixSort
 │
 └── OptiX
      ├── acceleration structures
      ├── ray generation
      ├── any-hit
      └── custom intersection
```

Therefore, satisfying only ordinary CUDA API expectations would not reproduce the complete renderer environment.

---

## 21.2 Compile-time specialization is significant

A substantial amount of renderer behavior appears to be encoded through template parameters and generated `static constexpr` configuration.

Examples include:

```text
CameraTiling
LidarTiling
TGUTProjectorParams
TGUTProjectionParams
TGUTRendererParams
TGRTReferenceOptixTracerParams
```

and aliases such as:

```text
TGUTProjector
TGUTLidarProjector
TGUTRenderer
TGUTBackwardRenderer
TGUTLidarRenderer
TGUTLidarBackwardRenderer
TGRTTracer
```

This means a compatibility layer cannot necessarily assume a single generic execution path.

Different compiled variants may encode materially different assumptions.

---

## 21.3 Sensor-specific execution is explicit

Camera and LiDAR have distinct tiling structures:

```text
CameraTiling
LidarTiling
```

and distinct renderer aliases:

```text
TGUTRenderer
TGUTLidarRenderer
TGUTBackwardRenderer
TGUTLidarBackwardRenderer
```

Therefore, sensor-specific GPU execution behavior appears to be a first-class renderer concept.

---

## 21.4 Particle rendering is highly structured

The evidence does not suggest a trivial particle renderer.

Instead, the system appears to include:

- projected ray radius
- alpha thresholds
- opacity bounding
- rectangular bounding
- tile culling
- per-ray particle features
- near/far clipping
- depth limits
- global Z ordering
- backward projection
- linear projection
- rolling-shutter iterations
- sigma-point-related parameters
- tile prefix sums
- tile depth sorting
- K-buffer rendering

This suggests a sophisticated particle-oriented rendering pipeline.

---

# 22. Evidence Confidence Matrix

| Finding | Confidence |
|---|---|
| `nrend` contains OptiX acceleration-structure functionality | **High** |
| `optixAccelBuild()` is invoked | **High** |
| `optixAccelerationStructure.cpp` is referenced by embedded build metadata | **High** |
| OptiX raygen/any-hit/intersection entry points exist | **High** |
| `GRTReferenceOptixTracer` infrastructure exists | **High** |
| OptiX tracer configuration is compile-time specialized | **High** |
| GUT projector is CUDA/template based | **High** |
| Camera and LiDAR have distinct tiling configurations | **High** |
| GUT K-buffer renderer exists | **High** |
| Forward/backward renderer variants exist | **High** |
| Warp atomic optimization is configurable | **High** |
| Particle tile counts undergo CUB inclusive scan | **High** |
| Tile depth keys undergo CUB radix sorting | **High** |
| Radix sorting uses 64-bit keys and 32-bit values | **High** |
| Concrete CUB scan/radix CUDA kernels are compiled into the binary | **High** |
| `NRESHGaussianModel` participates in `NREModel` RTTI hierarchy | **High** |
| GUT is associated with Gaussian-particle rendering | **Moderate** |
| Alpha/Beta/Kappa/D represent an unscented/sigma-point model | **Moderate** |
| Exact 64-bit depth-key encoding | **Low / unresolved** |
| Exact relationship between GUT and GRT pipelines | **Low / unresolved** |
| Exact source-code generation mechanism | **Moderate** |

---

# 23. Open Questions

The following questions are high-value targets for continued investigation.

## 23.1 What constructs `unsortedTileDepthKeys`?

Search for writes to:

```text
unsortedTileDepthKeys
```

The objective is to determine:

- which bits encode depth,
- whether tile ID is packed into the key,
- whether ordering flags are encoded,
- why a 64-bit key is required.

---

## 23.2 Where are `particlesTilesOffset` consumed?

Tracing:

```text
particlesTilesOffset
```

forward should establish the exact tile-local buffer layout.

---

## 23.3 What is the exact GUT mathematical model?

The combination:

```text
D
Alpha
Beta
Kappa
Delta
RequireAllSigmaPoints
```

should be investigated alongside:

```text
gutProjector.cuh
```

and related symbols to establish whether the implementation actually corresponds to an unscented transform, sigma-point projection, or another mathematical formulation using similar terminology.

---

## 23.4 What does `GRT` formally stand for?

`GRTReferenceInstanceOptixTracer` strongly establishes `GRT` as an internal renderer abstraction.

However, the exact expansion of the acronym should not be asserted without direct evidence.

---

## 23.5 What is the complete OptiX program-group structure?

Search for:

```text
__closesthit__
__miss__
__callables__
__exception__
```

alongside the already identified:

```text
__raygen__
__anyhit__
__intersection__
```

This may reveal the complete OptiX program-group architecture.

---

## 23.6 What is the relationship between `NRESHGaussianModel` and GUT?

RTTI, vtables, constructors, and function references should be correlated with:

```text
Particles
GUTProjector
GUTKBufferRenderer
```

to establish the actual object/data-flow relationship.

---

# 24. Complete Evidence Excerpts

This appendix preserves the supplied evidence as-is.

## 24.1 OptiX acceleration structure

```text
optixAccelBuild(*as.context, reinterpret_cast<cudaStream_t>(as.scopedBuffer.processQueueHandle()), &asOptions, &asInput, 1, reinterpret_cast<CUdeviceptr>(asBufferTmp.data()), asBufferSizes.tem
```

## 24.2 OptiX program identifiers

```text
183f49f78  char const data_183f49f78[0xd] = "__raygen__rg", 0

183f49f88  char const data_183f49f88[0xd] = "__anyhit__ah", 0

183f49f98  char const data_183f49f98[0x13] = "__intersection__is", 0
```

## 24.3 GRT tracer configuration

```text
static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};
static constexpr bool InstancePrimitive      = {InstancePrimitive};
static constexpr bool InstanceIdAsOpacity    = {InstanceIdAsOpacity};
static constexpr bool DensityScaleClamping   = {DensityScaleClamping};
static constexpr uint32_t IndicesPerPrimitive= {IndicesPerPrimitive};
static constexpr uint32_t OptixTraceRayFlags = {OptixTraceRayFlags};
static constexpr float FarDistance           = {FarDistance};
```

```text
#define GRTReferenceOptixTracer_KHitBufferSize {KHitBufferSize}

#include <nrend/kernels/optix/tracers/{PipelineKernelDefinitionFile}.cuh>

using TGRTTracer = {PipelineTracerStruct}<{GRTModelClassAlias}::Particles, TGRTReferenceOptixTracerParams, {Backward}>;
```

## 24.4 CUB radix sort

```text
183f4b640  char const data_183f4b640[0x140] = "cub::DeviceRadixSort::SortPairs(nullptr, sortingWorkingBufferSize, static_cast<const uint64_t*>(unsortedTileDepthKeys.data())"
183f4b640      ", static_cast<uint64_t*>(sortedTileDepthKeys.data()), static_cast<const uint32_t*>(unsortedTileParticleIdx.data()), static_cast<uint32_t*>(sortedTileParticl"
183f4b640      "eIdx.data()), numKeys, 0, 32 + getMSBEx"
```

## 24.5 CUB scan

```text
183f4b8d0  char const data_183f4b8d0[0xb0] = "cub::DeviceScan::InclusiveSum( nullptr, scanningWorkingBufferSize, static_cast<const uint32_t*>(particlesTilesCount.data()), s"
183f4b8d0      "tatic_cast<uint32_t*>(particlesTilesOffset.data())"
```

## 24.6 Concrete CUB symbols

```text
183f4e070  char const data_183f4e070[0x89] = "_ZN3cub16DeviceScanKernelINS_16DeviceScanPolicyIjE9Policy600EPKjPjNS_13ScanTileStateIjLb1EEENS_3SumENS_8NullTypeEiEEvT0_T1_T2_"
183f4e070      "iT3_T4_T5_", 0
```

```text
183f4e100  char const data_183f4e100[0x3f] = "_ZN3cub20DeviceScanInitKernelINS_13ScanTileStateIjLb1EEEEEvT_i", 0
```

```text
183f4e140  char const data_183f4e140[0x84] = "_ZN3cub29DeviceRadixSortOnesweepKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb0EyjiiEEvPT4_S5_PT3_PKS6_PT1_PKSA_PT2_PKSE_"
183f4e140      "S6_ii", 0
```

```text
183f4e1d0  char const data_183f4e1d0[0x5e] = "_ZN3cub33DeviceRadixSortExclusiveSumKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800EiEEvPT0_", 0
```

```text
183f4e230  char const data_183f4e230[0x6a] = "_ZN3cub30DeviceRadixSortHistogramKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb0EyiEEvPT2_PKT1_S4_ii", 0
```

```text
183f4e2a0  char const data_183f4e2a0[0x94] = "_ZN3cub30DeviceRadixSortDownsweepKernelINS_21DeviceRadixSortPolicyIyjiE9Policy800ELb1ELb0EyjiEEvPKT2_PS4_PKT3_PS8_PT4_SC_iiNS_"
```

## 24.7 GUT tiling and projection configuration

```text
e};\n            static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};\n            static constexpr bool EnableWarpAtomicOptim  = {EnableWarpAtomicOptim};\n        }};\n\n        #include <nrend/kernels/cuda/renderers/gutKBufferRenderer.cuh>\n\n        using TGUTRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams>;\n        using TGUTBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::CameraTiling, true>;\n\n        using TGUTLidarRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling>;\n        using TGUTLidarBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling, true>;\n
```

The complete supplied GUT projector fragment is preserved as provided:

```text
e};\n            static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};\n            static constexpr bool EnableWarpAtomicOptim  = {EnableWarpAtomicOptim};\n        }};\n\n        #include <nrend/kernels/cuda/renderers/gutKBufferRenderer.cuh>\n\n        using TGUTRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams>;\n        using TGUTBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::CameraTiling, true>;\n\n        using TGUTLidarRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling>;\n        using TGUTLidarBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling, true>;\n
```

The complete supplied GUT projector evidence is:

```text
e};\n            static constexpr bool HasExtendedFeatures    = {HasExtendedFeatures};\n            static constexpr bool EnableWarpAtomicOptim  = {EnableWarpAtomicOptim};\n        }};\n\n        #include <nrend/kernels/cuda/renderers/gutKBufferRenderer.cuh>\n\n        using TGUTRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams>;\n        using TGUTBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::CameraTiling, true>;\n\n        using TGUTLidarRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling>;\n        using TGUTLidarBackwardRenderer = GUTKBufferRenderer<{GUTModelClassAlias}::Particles, TGUTRendererParams, nrend::GUTParameters::LidarTiling, true>;
```

# 25. Conclusion

The current evidence supports a substantially more sophisticated architecture than a simple CUDA-based renderer.

The strongest conclusions are:

1. **`nrend` contains genuine OptiX acceleration-structure infrastructure.**
2. **The binary contains multiple OptiX program stages, including ray generation, any-hit, and custom intersection programs.**
3. **OptiX tracer implementations are heavily template-specialized and appear to be generated/configured at compile time.**
4. **GUT provides a separate, highly parameterized CUDA rendering/projection architecture.**
5. **Camera and LiDAR execution paths have explicit, separate CUDA tiling configurations.**
6. **GUT includes a K-buffer renderer with forward/backward and sensor-specific variants.**
7. **CUB is deeply integrated into the GPU data-processing path.**
8. **Particle/tile counts are processed through CUB inclusive scans.**
9. **64-bit tile depth keys and 32-bit particle indices are processed through CUB radix sorting.**
10. **The actual compiled CUB scan and radix-sort kernels are present in the binary, independently validating the high-level API evidence.**
11. **MSVC RTTI exposes portions of the internal `nrend` C++ object hierarchy, including `NRESHGaussianModel` and `NREModel`.**
12. **The combination of Gaussian/particle model structures, tile processing, depth sorting, projection, K-buffer rendering, and OptiX infrastructure indicates a complex GPU rendering ecosystem rather than a single renderer kernel.**

The most valuable next stage is therefore **not simply finding more API names**. The investigation should transition toward reconstructing **data flow and call relationships**:

```text
model
  ↓
particle representation
  ↓
projection
  ↓
tile assignment
  ↓
prefix offsets
  ↓
depth-key generation
  ↓
radix sorting
  ↓
K-buffer / ray-tracing processing
  ↓
final sensor output
```

Establishing that chain would turn the current collection of highly interesting binary artifacts into a much more complete architectural model of the renderer.

**Current assessment:** the Ghost investigation has moved from identifying individual NVIDIA dependencies to reconstructing the **actual GPU execution architecture expected by `nrend`**.
