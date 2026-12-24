# OptiX cube test (Backends S / H / V)

> **Document status:** HISTORICAL - Test-harness documentation from the development tree. See [status convention](../../README.md#document-status-convention).


Renders a flat-shaded cube through the real OptiX 8.1 host ABI:

```
optixQueryFunctionTable -> optixDeviceContextCreate -> optixModuleCreate
  -> optixProgramGroupCreate -> optixPipelineCreate
  -> optixAccelBuild -> optixSbtRecordPackHeader -> optixLaunch
```

The same program drives all three device backends. It auto-selects host or CUDA
device buffers: if `nvcuda.dll` is present and allocates, buffers live in device
memory (required by H/V on the AMD rig); otherwise host memory is used (Backend
S on a laptop).

## Build

```
build.bat
```

Outputs:

```
out\nvoptix.dll   unified Ghost OptiX backend (all modes)
out\cube.exe      test driver
```

The DLL is built from `src\ghost_optix_all.cpp` and includes Backend H, V and S.
No CUDA toolkit is required to build.

## Run

```
out\cube.exe s        # Backend S: CPU software RT (always available)
out\cube.exe h        # Backend H: PTX rewrite + ZLUDA / HIP
out\cube.exe v        # Backend V: Vulkan KHR ray tracing
out\cube.exe stub     # ABI smoke test only (launch returns NOT_SUPPORTED)
```

Useful flags:

```
--width N --height N --spp N     image size / samples per pixel
--out FILE.ppm                  output path (default out\cube_<backend>.ppm)
--dll PATH                      alternate nvoptix.dll
--log PATH                      alternate Ghost log
--no-shadow                     disable shadow rays (Backend S)
--host                          force host buffers even if nvcuda exists
--dryrun                        GHOST_CORE_H_DRYRUN=1 (Backend H plumbing only)
--require                       fail (exit 1) instead of SKIP (exit 2)
--selftest                      also run ghost_backend_s_selftest()
```

Exit codes: `0` PASS, `1` FAIL, `2` SKIP (backend unavailable but ABI worked).

## Expected results on this Intel laptop

| Backend | Result | Why |
|---|---|---|
| `s` | **PASS**, writes `cube_s.ppm` | CPU traversal, no GPU needed |
| `h` | **SKIP** (exit 2), launch `7050` | no `nvcuda.dll` / ZLUDA / NVRTC |
| `v` | **SKIP** (exit 2), launch `7800` | Vulkan present but no `VK_KHR_acceleration_structure` |

Sample Backend S tail:

```
[PASS] optixLaunch(640x480) -> 0 in 594ms
[PASS] at least 10% of pixels are lit
[PASS] cube shows at least 2 distinct face colours (3 found)
[PASS] shadows darken 22122 pixels (7.20% of frame)
result: PASS (34 pass, 0 fail)
```

The image shows three visible faces (yellow +Z, green +Y, dark red +X) sitting on
a grey ground plane, with the cube's shadow cast to the right and a blue-to-white
sky gradient above the horizon.

### Ground and shadows

The scene uses the optional ground plane from `GhostSoftLaunchParams`
(`groundEnabled`, `groundY`, `groundColor`). It is a shading feature, not
geometry: the BLAS stays at 12 triangles and primitive indices are unchanged.
Backend S intersects the primary ray with the plane and traces a shadow ray
toward the light, so the cube casts a real shadow.

The test proves this rather than assuming it: it renders the frame a second time
with `GHOST_SOFT_FLAG_SHADOWS` cleared and counts the pixels that got darker.
`--no-shadow` skips both the shadow rays and that check.

The same ground/shadow math is mirrored in the CUDA raygen, so Backend H draws
the same image on the rig.

## AMD rig notes

### Backend H

- Put ZLUDA's `nvcuda.dll` where the process can load it (or set
  `GHOST_ZLUDA_DLL` to its full path).
- Set `GHOST_CORE_H_DRYRUN=0`; the default is `1` (plumbing only).
- The cube raygen is compiled from the embedded `kCubeCuda` source with NVRTC at
  runtime. Install `nvrtc64_*.dll` next to the executable or point
  `GHOST_NVRTC_PATH` at it. Without NVRTC the test still runs the ABI, but
  Backend H receives placeholder PTX and will not produce an image.
- `__miss__cube` / `__closesthit__cube` are marked `__noinline__` and referenced
  from a never-taken keepalive kernel: NVRTC prunes unreferenced device
  functions, and Backend H's merged dispatcher resolves them by name later.
- Backend H launches the raygen as a normal kernel and resolves the miss /
  closest-hit program groups from the packed SBT record header. The test's
  hitgroup has CH only (`ah=""`), so the generated dispatcher emits no AH case.

### Backend V

- Requires a Vulkan device exposing `VK_KHR_acceleration_structure` and
  `VK_KHR_ray_query` (plus deferred host operations, buffer device address).
- The launch path is still gated on `GHOST_CORE_V_TRANSLATE` upstream and has no
  shader linking, so `v` currently reports `NOT_SUPPORTED` even when the RT
  device probe succeeds. That is expected until the V translation phase lands.

### Quick checks

```
out\cube.exe v --require     # fail loudly if V cannot render
out\cube.exe h --dryrun      # merge/load plumbing only
set GHOST_OPTIX_LOG=...      # per-backend log location
```

## Files

```
cube.cpp      test driver + NVRTC CUDA raygen + host layout static_asserts
build.bat     builds out\nvoptix.dll and out\cube.exe
out\          generated binaries, logs, PPM/PNG images
```

The DLL's `ghost_optix_all.cpp` lives two levels up; all backend headers are
embedded by `src\main.rs` as well, so the shipped `spoof\nvoptix.dll` carries the
same code.
