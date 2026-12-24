# Tests

Documentation for the Ghost test suites.

- **[README_optix_h.md](README_optix_h.md)** — Backend H test suite (`tests/optix_h/`): runs on any Windows box without a GPU, exercises the unified `nvoptix.dll` through the real OptiX 8.1 ABI (10 phases: ABI, stub matrix, PTX rewrite, travlib compile, dispatch, dryrun, SBT, denoiser, Vulkan probe, NVRTC tee).
- **[README_optix_cube.md](README_optix_cube.md)** — `optix_cube` test: renders a shaded cube through the full OptiX ABI (Backend S CPU reference, Backend H/V on GPU) and serves as the correctness baseline.
