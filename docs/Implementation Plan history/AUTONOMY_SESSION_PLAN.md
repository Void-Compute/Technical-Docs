# Autonomous Session Plan — 2026-10-11

> Owner directive (verbatim, condensed): incorporate Backend H and all its
> dependencies (optix_abi, NVRTC capture/tee, …) so it **auto-compiles exactly
> like the other stubs in main.rs (include_str! pattern)**; then **build Backend
> V fully**. Rules: no hallucinated APIs/constants — Vulkan facts must be
> verified against `src/vkspec.pdf`; every milestone carries unit tests; write
> implementation plans and execute them; session is fully autonomous.

## Facts established during recon (evidence)

| Fact | Source |
|---|---|
| `ghost_optix_all.cpp` = 5-mode nvoptix shim; backends included via `#include "ghost_optix_backend_*.h"` | ghost_optix_all.cpp:99-100 |
| Backend H host API: `ghost_backend_h_module_create/pg_create/pg_ordinal/pipeline_create/launch/accel_register/init` | ghost_optix_backend_h.h:1051-1097 |
| Backend V header = skeleton: guessed enums (some wrong, e.g. `VK_STRUCTURE_TYPE_COMPUTE_PIPELINE_CREATE_INFO=43`), invalid 5-word SPIR-V placeholder, no host API routing | ghost_optix_backend_v.h |
| main.rs already has `generate_optix_backend`/`generate_nvrtc_tee`, but they **read sources from cwd `src/`** — fragile; other stubs use `include_str!` + temp-dir + vcvars `cl /LD` | main.rs:440-584 vs 2095-2194 |
| Deploy carpet-bomb lists already contain `nvoptix.dll` | main.rs:2210, 7799, 7881, 7901, 8372, 8600 |
| No Cargo.toml in <GHOST_ROOT> (docs say `cargo build --release`) | filesystem |
| cl.exe via vswhere exists; vulkan-1.dll present; internet reachable | environment probe |
| OptiX ABI facts (OptixInstance = 80 B, build-input type codes, vertex/index formats, SBT struct) taken from `optix_abi.h` — no guessing | optix_abi.h |

## Milestones

| # | Milestone | Deliverable | Tests |
|---|---|---|---|
| M-A | Rust auto-compile wiring | `generate_optix_backend`/`generate_nvrtc_tee` switched to `include_str!` embeds (5 files), same vcvars→cl /LD pattern as other stubs, `/I` include dir, restored `Cargo.toml` | `cargo test`: embed non-empty + markers, bat-file generator quoting, staging writes all files; `cargo build --release` passes; `cl` compile of nvoptix.dll passes |
| M-B | Vulkan spec evidence pack | vkspec.pdf text extraction (pypdf, venv in temp) → every constant used by Backend V cross-checked; `src/VKSPEC_EVIDENCE.md` (value + page) | `src/tools/check_vk_consts.py` fails loudly on any header/PDF mismatch |
| M-C | Backend V foundation rewrite | correct types/structs/sTypes, loader, instance/device with real feature queries (VkPhysicalDeviceFeatures2 chain), queue-family query, memory props | host test exe: static_asserts on every struct layout + sType values |
| M-D | Memory & interop | `GhVkBuf` w/ real memory-type selection, BDA, win32 export; import into CUDA via ZLUDA `cuImportExternalMemory` when available, staged bounce (cuMemcpyDtoH/HtoD via loaded nvcuda) fallback — all logged | host tests: pure mapping/fallback decision logic |
| M-E | Acceleration structures | BLAS (triangles/AABB) + TLAS (instances) from real `OptixBuildInput`s; build flags mapping; compaction query; relocation as logged copy; format map OptiX→VK | host tests: format-map table, instance packing bit-exact vs spec |
| M-F | Traversal + launch machinery | GLSL ray-query shader generation mirroring Backend H dispatch-switch design, slang.dll runtime compile (Isaac's own toolchain), descriptor/pipeline/launch path, env `GHOST_CORE_V_SELFTEST=1` smoke test (1-triangle BLAS/TLAS + trace) | host tests: generated GLSL contains required entry points; compile-check nvoptix.dll end-to-end |
| M-G | Integration & docs | ghost_optix_all.cpp full core-v routing; plan/status docs updated | full builds green; report ≤ summary |

Working tree note: all builds runnable on this box (cl+cargo present); GPU-gated tests
self-skip when no RT Vulkan device is found.

---

## Completion log (2026-10-12)

| # | Result | Evidence |
|---|---|---|
| M-A | **DONE.** Sources embedded via `include_str!` (optix_all.cpp, optix_abi.h, backend_h.h, backend_v.h, ghost_nvrtc_tee.cpp); shared cl helpers (`stage_optix_sources`, `ghost_cl_dll_bat`, `ghost_cl_compile_dll`); NVRTC tee now always *builds* (deploy stays `GHOST_NVRTC_TEE=1`-gated). Missing `Cargo.toml` restored (name `ghost_amd`, deps crossterm/regex/rayon/winreg/ctrlc/serde_json/chrono/reqwest/zip). | `cargo test`: 4/4 (embed markers, bat pattern, staging). `cargo build --release`: OK. cl build of nvoptix.dll via vcvars pattern: OK (same flags as stubs). |
| M-B | **DONE.** Extracted 3421 VK constants + PDF pages from `vkspec.pdf` → `tools/vkconsts.json` (`tools/extract_vkspec.py` regenerates). `tools/check_vk_consts.py` verifies header values vs PDF; **103 constants verified**, provenance in `VKSPEC_EVIDENCE.md`. Skeleton's guessed values were wrong (found: COMPUTE_PIPELINE sType 43→29, R32G32B32_SFLOAT 103→106, BDA-features sType 1000244000→1000257000, RAY_QUERY sType 1000372000→1000348013, AS-features sType 1000150000→1000150013, AS_STORAGE usage 0x80000→0x100000, EXPORT_MEMORY sType 1000077000→1000072002, ext-prop stride bug). |
| M-C | **DONE.** `ghost_optix_backend_v.h` rewritten from scratch: correct enums/structs (member order from spec text), dynamic loader, instance/device with REAL feature query chain, compute queue-family query, AS properties incl. scratch alignment, extension-presence checks. |
| M-D | **DONE.** Memory type selection via real memory props, HOST_VISIBLE+COHERENT tracking, flush when non-coherent, win32 export path, BDA, self-contained CUDA bounce bridge (`nvcuda.dll` in-proc, `cuMemcpyDtoH/HtoD`); one-shot cmd/fence helpers. Bug found by test: `vkGetDeviceQueue` used before load — fixed. |
| M-E | **DONE.** Real KHR AS builders: BLAS from TRIANGLES/AABB inputs (with format/stride/index mapping, preTransform bounce, per-record geometry flags with all-records consensus), TLAS from INSTANCES (+INSTANCE_POINTERS deref), OptixInstance→VkInstance bit-exact packer, child-handle resolution via V registry, compaction via query pool roundtrip, unsupported inputs (curves/spheres/micromaps) logged. |
| M-F | **PARTIAL (design-complete, exec gated).** Module/PG/pipeline registries with ordinality rules = H; per-pipeline GLSL dispatch generator (#version 460 + GL_EXT_ray_query) slang-link-ready; launch path routes and *fails loudly* without `GHOST_CORE_V_TRANSLATE=1` (no fake success). Embedded hand-assembled SPIR-V probe kernel: **runs on this Intel Iris iGPU, 64/64 readback correct** — full plumbing validated on real Vulkan driver. `GHOST_CORE_V_SELFTEST=1` path included (1-tri BLAS+TLAS). |
| M-G | **DONE.** `ghost_optix_all.cpp` core-v routing (ctx probe, module, pg full names, pipeline ordinals, accel build w/ SEH guard, compact, launch + one-shot selftest env). SBT header now packs full 64-bit PG pointer at bytes[8..16). nvoptix.dll builds clean; hoop test harness `tests/optix_h/harness.cpp` updated to new V API + tests added; **39 pass / 6 fail, identical envelope vs the pre-change shipped binary** (Tx fails = no nvrtc/nvcuda runtimes on this laptop, environmental). host test `tests/backend_v_host_test.cpp`: **45/45 CPU checks**, GPU probe 64/64. |

### Session follow-up (2026-10-12, second pass)

- Backend V was already embedded via `include_str!` (one of the 5 staged sources); added a
  compile-guard test asserting the V host API symbols exist in both the embedded header and
  `ghost_optix_all.cpp`.
- **New interactive launch flow for Omniverse runs** (`run_ai`): after "OMNIVERSE PROTOCOL",
  ghost now prompts per launch:
  1. Backend: `h` = HIP/ZLUDA traversal (stable) | `v` = Vulkan-RT Backend V (experimental)
  2. Run level: `d` = dry-run (no GPU work) | `c` = capture corpus | `f` = full test
  Mapping: v+dry → `core-v` (device probe, loud NOT_SUPPORTED launches); v+full → `core-v` +
  `GHOST_CORE_V_SELFTEST=1`; h+dry → `core-h` `GHOST_CORE_H_DRYRUN=1`; h+full → `core-h`
  `DRYRUN=0`; `c` → `capture` either way. Escapes: pre-set `GHOST_OPTIX_MODE` (or
  `GHOST_NO_PROMPT=1`) skips prompts for automation. Pure mapper `optix_choice_to_env`
  is unit-tested (`backend_prompt_mapping`).
- **Removed** the void_shim→carb.cudainterop swap block entirely (no prompt, no replace,
  no restore) per user request — real DLL untouched.
- Tests: cargo 6/6 green; release build green.

### What remains (for the main rig / next session)
1. RT-path hardware validation (7800 XT): run `tests/backend_v_host_test.exe` with `GHOST_V_TEST_GPU=1`, then Isaac with `GHOST_OPTIX_MODE=core-v GHOST_CORE_V_SELFTEST=1`.
2. Slang compile path (`GHOST_CORE_V_TRANSLATE=1`): link dispatch GLSL + translated entry modules via shipped `slang.dll`; currently logs NOT_SUPPORTED honestly.
3. Zero-copy interop (`GHOST_CORE_V_INTEROP=1`): VK win32 export → `cuImportExternalMemory` attempt; device-local+staging else.
4. BV fast path for opaque-only materials (PREFER_FAST_TRACE) as perf work after first real frames.
