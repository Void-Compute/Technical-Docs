# Future Work

Future improvements, research notes and planned work.

- **[OptiX9_IsaacSim7_Plan.md](OptiX9_IsaacSim7_Plan.md)** — Research notes and draft plan for OptiX 9.x / Isaac Sim 7 (ovrtx): what changed from the Kit-based Isaac Sim 6 stack, the OptiX 9.0/9.1 ABI surface, AMD's `VK_AMDX_dense_geometry_format` and `VK_AMDX_multi_level_acceleration_structure` as optional accelerators (emulation remains the baseline on all RDNA generations), a static analysis of the ovrtx 0.7.0 Windows wheel (Vulkan RT renderer vs OptiX/NuRec components) and of `newton_optix` (Warp-OptiX / pyoptix 9.1, ABI 118), a backend error-proofing review, a runtime fixes backlog (Newton/Warp graph-replay stalls on Windows ROCm), a PTX → SPIR-V feasibility assessment, and the phased implementation plan.
- **[GHOST_PXR_MODE_PLAN.md](GHOST_PXR_MODE_PLAN.md)** — Earlier PXR compatibility-viewport route plan.
- **[OPTIX_OIDN_BRIDGE_PLAN.md](OPTIX_OIDN_BRIDGE_PLAN.md)** — OptiX denoiser → OIDN bridge plan (landed as Backend D).
- **[PXR_VIEWPORT_EXECUTION_PLAN.md](PXR_VIEWPORT_EXECUTION_PLAN.md)** — Operational runbook for the earlier PXR route.
- **[TOTAL_FAILURE_CONTINGENCY_PLAN.md](TOTAL_FAILURE_CONTINGENCY_PLAN.md)** — Contingency planning document from the earlier viewport investigation.
