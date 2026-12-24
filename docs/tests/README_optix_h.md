# Ghost OptiX — Backend H Test Suite (`tests/optix_h/`)

> **Document status:** HISTORICAL - Test-harness documentation from the development tree. See [status convention](../../README.md#document-status-convention).


Runs on **any Windows box**, no GPU required (this laptop proves it). Exercises the
unified `nvoptix.dll` through the **real OptiX 8.1 ABI** — every call goes through
`optixQueryFunctionTable` + the function table pointers, exactly like nrend does.

---

## Layout

```
tests/optix_h/
├── harness.cpp        — test driver (10 phases, asserts each behavior)
├── fake_nvcuda.cpp    — nvcuda.dll stand-in for plumbing validation (DFM duv tyre lr)
├── build.bat          — MSVC bootstrap (vcvars64 via vswhere, cl /EHa /MT)
├── README.md          — this file
├── expected/          — golden strings/inventories for diffing
└── out/               — output zone (.gitignore-ish; regenerated per run)
```

## Build

```
cd src\tests\optix_h
build.bat
```

Outputs land in `tests\optix_h\out\` (`harness.exe`, fake `nvcuda.dll`).

## Run

```
:: build the unified DLL first (src\tests\optix_cube\build.bat -> out\nvoptix.dll)
out\harness.exe ..\..\tests\optix_cube\out\nvoptix.dll
```

Optional environment:

```
set GHOST_ROOT=<GHOST_ROOT>
set GHOST_NVRTC_PATH=...\nvrtc64_112_0.dll
set GHOST_TEST_PHASE=t05_dispatch
```

Expected: `RESULT: N pass, 0 fail` per phase when NVRTC is present. On a machine
without a real `nvrtc64*.dll`, **exactly three checks fail by design** — T4
(travlib compile), T5's NVRTC compile check, and T10 (nvrtc tee smoke). The
laptop baseline is `50 pass, 3 fail`; everything else, including T5's SBT
ordinal/record-lifetime checks, T6 core-h dryrun and T7 SBT layout, must pass.

Note: `src\nvrtc64_112_0.dll` in the repo is the Ghost **tee shim**, not a real
compiler. It forwards to `nvrtc64_112_0.real.dll`; without that sibling it
reports the three NVRTC failures above. Set `GHOST_NVRTC_PATH` to a real
NVRTC (or drop `nvrtc64_112_0.real.dll` next to the shim) for a full green run.

## What each test proves

| Phase | Proves |
|---|---|
| T1 abi | All 48 table slots filled, error names/descriptions correct, ABI-999 rejected, short-table copy partial semantics right |
| T2 stub | Full stub call matrix (ctx→mod→pg×3 kinds→pipe→accel sizing+build→launch) returns sane results and never crashes; launch correctly returns NOT_SUPPORTED in stub |
| T3 rewrite | PTX rewriter renames `_optix_*` → `_ghost_*` at identifier boundaries, no partial-match corruption, entry names & param lists preserved |
| T4 travlib | Backend-H device library **compiles** under NVRTC → real PTX with entry + dispatcher refs |
| T5 dispatch | Per-pipeline dispatcher source is valid CUDA (switch is well-formed), reaches CH/MISS names, never declares the raygen `.entry` as a callable `.func`, and resolves SBT public PG handles to ordinals |
| T6 dryrun | core-h merge+load+launch plumbing works in dryrun (module record, pipeline record, launch rc) |
| T7 sbt | `optixSbtRecordPackHeader` writes our exact 32-byte header (GHOSTSBT + public PG handle); travlib clears `sbtRec` per trace, populates it before AH/CH, and the data pointer skips the 32-byte header |
| T8 denoiser | Absence-proof: OIDN missing → clean NOT_SUPPORTED, zero crashes; presence: creates a real device (skipped if not installed) |
| T9 vulkan | Backend V device probe; rc=-7 means "no RT extensions here" (Intel laptop) and is *clean*; on the rig expect rc=0 |
| T10 nvrtc tee | NVRTC smoke-compiles a program via our tee path when deployed; capture-dir writes land |

## Integration into the real flow

1. Build the unified shim (done by `generate_optix_backend` in main.rs on rig startup):
   ```
   src\ghost_optix_all.cpp + optix_abi.h + ghost_optix_backend_h.h + ghost_optix_backend_v.h
                + ghost_optix_backend_s.h + ghost_soft_launch.h
                ↓ cl /EHa /LD /MT
   spoof\nvoptix.dll
   ```
2. The orchestrator's existing carpet-bomber deploys it everywhere Isaac looks.
3. Set `GHOST_OPTIX_MODE` before launching Isaac:
   - `stub` → pure function-shape + tracing (zero risk)
   - `capture` → stub + dumps of all PTX/SBT/params
   - `denoiser` → stub + OIDN-driven denoising
   - `core-h` → full Backend H (dryrun default ON)
   - `core-v` → full Backend V (Vulkan RT path)
   - `soft` → Backend S, real CPU ray tracing (aliases `s`, `software`, `core-s`)

4. On first `core-h` run with `GHOST_CORE_H_DRYRUN=0`, check `ghost_optix.log` for
   `BH: launch ... OK` lines and the `merged.ptx` dump for the merged module.

## Notes

- The MSVC × SEH dance (`__try` in C++) needs `/EHa` — that's already in both build scripts.
- The split "A/B" travlib strings exist because NVRTC prunes `__device__` symbols in `-dopt`; we keep an exported probe entry so they stay live.
- The Tehran test machine is flakey about SetDllDirectoryA timing (Win11): if you ever see
  "nvrtc-builtins64 not found" from the harness, double-check it isn't loading from
  user32's search paths before `.ghost` is mounted.
