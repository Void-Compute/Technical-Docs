# Technical-Docs

The complete documentation and engineering history of making NVIDIA-first software — CUDA, OptiX, RTX, Omniverse / Isaac Sim and Blender Cycles — run on AMD RDNA hardware through **Project Ghost**.

> **Sanitized for public release.** Local machine paths, usernames and personal data have been replaced with placeholders such as `<GHOST_ROOT>`, `<ISAAC_DIR>`, `<BLENDER_DIR>`, `<TEMP_DIR>` and `<LOG_DIR>`. Technical content is otherwise preserved as written during development.

- **Main repository:** [Void-Compute/AMD-Ghost-Enviroment](https://github.com/Void-Compute/AMD-Ghost-Enviroment) (AGPL-3.0)
- **Community:** [Void Compute Discord](https://discord.gg/HvUPDhJQns)
- **Dependencies & provenance:** [Void-Compute/ghost-deps](https://github.com/Void-Compute/ghost-deps)

## Documentation structure

- **[`docs/architecture/`](docs/architecture/)** — System architecture (01–04), backend documentation (`BACKEND_H`, `BACKEND_H_COMPLETE`, `BACKEND_S`, `BACKEND_V_IMPLEMENTATION_PLAN`), the full `OPTIX_STATUS` engineering log, `GHOST_OPTIX_FULL_IMPLEMENTATION_PLAN`, CUDA runtime init analysis, CUDA-Vulkan interop reports, and architecture diagrams (`ghost_stack.*`).
- **[`docs/compatibility/`](docs/compatibility/)** — Environment orchestration (05), Warp compute validation on RDNA (07), Vulkan loader and export analysis, Vulkan specification evidence table.
- **[`docs/reverse-engineering/`](docs/reverse-engineering/)** — Route A evidence dossier, Hydra renderer plan, MDL materials plan, nrend analysis, Slang compiler recon, OptiX RTX core bridge plan (future use), Ghost Sandbox plan.
- **[`docs/vendor-analysis/`](docs/vendor-analysis/)** — Vendor plugin and dependency analysis (D3D, Omniverse deps), integrity-check hunt report.
- **[`docs/troubleshooting/`](docs/troubleshooting/)** — Diagnostics & trace infrastructure (06), developer tools (08).
- **[`docs/future-work/`](docs/future-work/)** — OptiX 9.x / Isaac Sim 7 (ovrtx) research notes and draft plan, PXR mode plan, OIDN denoiser bridge plan, viewport execution plan, total-failure contingency plan.
- **[`docs/Implementation Plan history/`](docs/Implementation%20Plan%20history/)** — Historical implementation plans and reports: CUDA↔Vulkan interop, CUPTI, ZLUDA runtime, CUDA-Vulkan interop bridge report.
- **[`docs/investigations/`](docs/investigations/)** — Isaac Sim RTX VRAM investigation (the ~7.6 GB AMDVLK/PAL scratch-ring root cause and its SPIR-V constant-array merge fix).
- **[`docs/tests/`](docs/tests/)** — Backend H test-suite README and the `optix_cube` test README.
- **[`docs/misc/`](docs/misc/)** — Early AMD Ghost Environment README draft.

## Document status convention

Each document carries a one-line **Document status** banner at the top:

| Status | Meaning |
|---|---|
| **IMPLEMENTED** | Present in the released source (`AMD-Ghost-Enviroment` main, Beta v2 / v10.9.0+). |
| **EXPERIMENTAL** | Implemented but incompletely validated. |
| **PLANNED** | Design or proposal, not shipped. |
| **HISTORICAL** | Retained for engineering provenance. |

Implementation plans and design documents are tagged accordingly so that proposals, historical notes and shipped behaviour are not confused.

## Contributing

Questions, bug reports, hardware reports and improvements belong in the main repository:

- **[Contributing guidelines](https://github.com/Void-Compute/AMD-Ghost-Enviroment/blob/main/CONTRIBUTING.md)** — branches, evidence requirements, ABI/performance validation and PR process.
- **[Security policy](https://github.com/Void-Compute/AMD-Ghost-Enviroment/blob/main/SECURITY.md)** — private reporting for security issues.
- **[Code of conduct](https://github.com/Void-Compute/AMD-Ghost-Enviroment/blob/main/CODE_OF_CONDUCT.md)**
- [Issues](https://github.com/Void-Compute/AMD-Ghost-Enviroment/issues) · [Discord](https://discord.gg/HvUPDhJQns)

## Notes

- These documents include reverse-engineering notes and vendor-interface analysis written during development. They are published alongside the source code for transparency and reproducibility.
- Ghost is an independent research project and is **not affiliated with, endorsed by, or sponsored by** NVIDIA Corporation or Advanced Micro Devices, Inc. CUDA, NVIDIA, GeForce, Omniverse and Isaac Sim are trademarks of NVIDIA Corporation; ROCm, HIP, Radeon and Ryzen are trademarks of Advanced Micro Devices, Inc.
- Content is licensed under the **GNU Affero General Public License v3.0** (see [`LICENSE`](LICENSE)).
