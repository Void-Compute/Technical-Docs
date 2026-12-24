# Ghost Project — Backend S ("soft"): real CPU ray tracing

> **Document status:** IMPLEMENTED - Backend S (soft) is present in the released source. See [status convention](../../README.md#document-status-convention).


> Status: implemented end-to-end and verified on the Intel laptop (640x480, 4 spp,
> 33/33 checks, ~0.4 s). No GPU or CUDA driver required.

## What Backend S is

Backend S is a **host-side OptiX backend**. It consumes the same host ABI as
Backend H and Backend V — module / program group / pipeline / acceleration
structure / SBT / `optixLaunch` — but performs ray generation, traversal and
shading on the CPU instead of executing app PTX on a GPU.

It is a real software ray tracer, not the inert shape shim. The `stub` mode is
still the inert shape shim; `soft` and its aliases (`s`, `software`, `core-s`)
select Backend S.

## Data flow

| OptiX host call | Backend S action |
|---|---|
| `optixAccelBuild` | Snapshots the real `OptixBuildInput` triangle arrays into host vertex/index storage; records bounds per accelerator |
| `optixLaunch` | Reads a `GhostSoftLaunchParams` block from the start of launch params; traces primary + shadow rays on the CPU; writes float4 RGBA and optional float depth |
| everything else | Shared registry plumbing (handles, SBT headers, logging) exactly as the other backends |

App PTX is **not** interpreted or executed. A renderer that wants the software
fallback places the protocol block described below at the beginning of its
launch parameters. This keeps Backend S usable from any OptiX app without a
PTX translator, while still driving real geometry captured through
`OptixBuildInput`.

## Launch-params protocol (`ghost_soft_launch.h`)

```c
typedef struct GhostSoftLaunchParams {
    unsigned magic;       /* 'GSRT' = 0x54525347 */
    unsigned version;     /* 1 */
    unsigned width, height;   /* 0 -> optixLaunch dimensions */
    unsigned samples;         /* 1..8, 0 -> 1 */
    unsigned flags;           /* SHADOWS | DEPTH */
    unsigned long long traversable;  /* OptixTraversableHandle */
    unsigned long long colorBuffer;  /* float4 RGBA, row-major */
    unsigned long long depthBuffer;  /* float, optional */
    /* camera basis (normalised by Backend S), fov, exposure, sky, light */
    ...
} GhostSoftLaunchParams;
```

If the magic is absent, `optixLaunch` returns `OPTIX_ERROR_LAUNCH_FAILURE` and
logs `BS: no GhostSoftLaunchParams magic at params start`.

## Supported geometry

- Triangle BLAS only (indexed or triangle soup; FLOAT3, HALF3, SNORM16_3
  vertices; UNSIGNED_INT3 / UNSIGNED_SHORT3 indices).
- One GAS per launch; the handle passed in `traversable` selects it. A single
  built accelerator is tolerated if the handle was relocated.
- IAS and custom-primitive inputs log `not supported by Backend S v1`; build and
  pass the child triangle BLAS directly instead.

## Shading

- Möller–Trumbore closest-hit and any-hit traversal.
- Face colour selected by the dominant geometric normal axis.
- Blinn–Phong diffuse + specular, optional shadow ray, vertical sky gradient,
  gamma 2.2, exposure.
- Deterministic 4x/8x sub-pixel jitter for `samples > 1`.

This is deliberately a fixed-function diagnostic model: it proves the geometry
and camera path without needing app shaders.

## Ground plane and cast shadows

`GhostSoftLaunchParams` carries an optional ground plane (`groundEnabled`,
`groundY`, `groundColor`, `groundChecker`, `groundScale`). It is a **shading
feature, not geometry**: the plane is never added to the acceleration structure,
so primitive indices and the BLAS stay exactly as the app built them.

When enabled, Backend S intersects the primary ray with `y = groundY` and shades
the hit with a neutral albedo (optionally checkerboarded). The ground receives
cast shadows: a shadow ray is traced from the hit point toward `lightDir`, and
any geometry hit darkens the diffuse term. This is what makes the cube's shadow
visible in `tests/optix_cube`.

The same fields are mirrored in the cube test's CUDA raygen, so Backend H draws
the same ground and shadow analytically when it runs on the rig.

## Device vs host buffers

`ghost_soft_launch.h` buffers are read/written with a direct `memcpy` when they
are host-accessible, otherwise through the process' `nvcuda.dll`
(`cuMemcpyDtoH_v2` / `cuMemcpyHtoD_v2`). On a laptop with no CUDA driver the
test uses host memory; on the AMD rig through ZLUDA the same code reads real
device allocations.

## Enabling

```
set GHOST_OPTIX_MODE=soft
```

Aliases accepted by `load_mode`: `soft`, `s`, `software`, `core-s`.

## Verification

`tests/optix_cube` renders a shaded cube through the full ABI:

```
out\cube.exe s            # PASS on a machine with no GPU
out\cube.exe s --selftest # also runs ghost_backend_s_selftest()
out\cube.exe s --width 320 --height 240 --spp 2
```

Expected log lines:

```
[soft|bk] BS: triangle input +12 tris ...
[soft|bk] BS: accel ... tris=12 bounds=(-1.00 ...)-(1.00 ...)
[soft|bk] BS: rendered 640x480 4spp tris=12 in ...ms (hit=...)
```

## Limits / next steps

- No IAS, curves, spheres, motion blur, or custom intersection programs.
- No app-shader interpretation: the fixed shading model is the contract.
- No BVH yet — linear triangle walk, adequate for tests, not for production
  scene sizes.
- Per-primitive material lookup could be added by consuming SBT records the
  same way Backend H resolves ordinals.
