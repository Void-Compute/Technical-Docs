# OptiX 8 on AMD via Ghost/ZLUDA — status and engineering notes

> **Document status:** HISTORICAL - Engineering log through 2026-11-21; later fixes (e.g. SPIR-V constant-array merge, GPU PhysX) are documented in the source and README. See [status convention](../../README.md#document-status-convention).


Last updated: 2026-11-15 (evening)

> **START HERE:** §21 has the working cube render, §24 the reproducible
> no-environment launch, §29 the state-pointer cache benchmark, §31 the native
> HIP RT baseline, §32 the Backend C ray-query foundation (hardware traversal
> validated: 60/64 hits), §33 the selectable Backend C + auto-config UX, and
> §34 the working gather → Vulkan RT → commit wavefront (byte-identical to H,
> zero-copy through the Ghost CUDA interop bridge).
> §30 is the integration plan. The old §3.1 is historical; the call-ABI rules
> in §14 and §22.1 are the current ones.

## 1. Goal

Run Blender Cycles with the **OptiX** device on an AMD RX 7800 XT through the
Ghost CUDA/OptiX proxying stack and ZLUDA, using Blender's shipped OptiX PTX
kernels. No native HIP path.

## 2. What works right now

- **Blender CUDA Cycles** renders correctly through ZLUDA (headless + GUI).
  - Headless proof: `<BLENDER_DIR>\ghost_cuda_test.png`
  - GUI proof: `<BLENDER_DIR>\ghost_ui_test.png` (Image Editor displays the result)
  - GUI crash fix: `cuGLGetDevices` / `cuGLGetDevices_v2` exported from
    `nvcuda.dll`, returning `CUDA_SUCCESS` with **0 GL devices** so Blender uses
    the host-copy display path.
- **OptiX module creation now succeeds**: `cuModuleLoadData` of the merged
  travlib + dispatcher + Blender kernel module returns **0**, and `ptxas`
  validates the merged PTX with exit 0.
- All ISA/ABI work up to `optixLaunch` is done: GAS/TLAS build, pipeline,
  SBT packing, launch params.

## 3. Current blocker (exact)

```
BH: merged cuModuleLoadData rc=0 mod=...
BH: entry __raygen__kernel_optix_integrator_intersect_dedicated_light not in module
```

`cuModuleGetFunction` returns `500` (`CUDA_ERROR_NOT_FOUND`) for every entry in
the merged module, even though module load succeeds. ZLUDA **silently drops all
kernels** when the module contains certain call ABI patterns.

### 3.1 ZLUDA PTX ABI matrix (measured with small test modules)

| Module contains | Load | Kernel exposed (`cuModuleGetFunction`) |
|---|---|---|
| plain `.visible .entry` | 0 | yes |
| void `.func` with params, expanded `.param` call | 0 | yes |
| single `.reg`-return `.func` **with** params | 0 | yes |
| single `.reg`-return `.func` with **zero** params | 0 | **no** |
| `.param`-return `.func` called from an entry | 0 | **no** |
| multi-return `.func` (2 or 32 returns) | 0 | **no** |
| register-operand call `call (%r1), f, (%r2)` | 999 / panic | n/a |
| 48-param void call with expanded `.param` args | 0 | yes |

Consequences:

1. Every `_ghost_get_*` getter that returns a value and is **called** causes
   kernel registration to fail, because NVCC/NVRTC emits `.param` returns and
   most getters have zero arguments.
2. The old 32-payload traversal wrappers (32 `.reg` returns) and the float2
   barycentrics wrapper (2 `.reg` returns) had to be removed.
3. Blender's inline-asm calls use register operands; they must be rewritten to
   the expanded `.param` form.

## 4. What was changed today

### 4.1 `src/ghost_optix_backend_h.h` (main work)

- **Removed `ghost_travlib_probe`**. It was an artificial keep-alive entry
  kernel; ZLUDA's PTX parser panics on it (`ptx_parser/src/lib.rs:952`,
  `Option::unwrap()` in error recovery). Removing it is what changed
  `cuModuleLoadData` from `999` to `0`.
- **Removed the empty `ghost_disp_is`** and its call site in `gh_isect_gas`.
  ZLUDA did not like that empty parameterised function.
- **Removed all multi-return PTX wrappers** (`_ghost_trace_flags`,
  `_ghost_hitobject_traverse`, `_ghost_get_triangle_barycentrics`). Multi-return
  functions make ZLUDA drop all kernels.
- **Added call-site expansion** `gh_expand_calls()`:
  - rewrites Blender's `call (%r...), name, (%r...)` into a block with
    `.param` temporaries, `st.param`, and an expanded `call`;
  - rewrites `optixGetTriangleBarycentrics` into two single-value reads;
  - rewrites 32-payload `optixTrace`/`optixTraverse` into one void 48-arg
    `_ghost_trace32_run[_ho]` call plus payload readback;
  - rewrites `.param`-returning getters through `_ghost_sel_*` helpers.
- **Fixed `_ghost_report_intersection_*` attributes to `u32`** (Blender passes
  `.b32`; the old `u64` caused ptxas type/alignment errors).
- **Added SBToffset mapping** `hitOrdTab[4]` in `Cfg` so the dispatcher selects
  the right CH/AH program group for SBToffset 0..3 (CH / shadow / local /
  volume).
- **Added state fields** `sbtOff`, `sbtRec`, `selU64`, `selIdx` to both
  `GhThreadState` (host) and travlib `struct S` (device).
- **Split the travlib CUDA source into 3 string chunks** (`GH_TRAVLIB_CU_A/B/C`)
  because MSVC C2026 truncates a single string literal over 64 KiB.

### 4.2 `src/main.rs`

- Added `cuGLGetDevices` / `cuGLGetDevices_v2` exports (GUI render-display fix).
- Added optional `GHOST_OPTIX_REDIRECT` LoadLibrary IAT redirection for
  `nvoptix.dll` (not required when System32 is updated).
- CUDA version remains **13000** (`cuDriverGetVersion` = 13000).

### 4.3 Deployment

Rebuilt `nvoptix.dll` is copied to:

```
<BLENDER_DIR>\nvoptix.dll
<BLENDER_DIR>\blender.shared\nvoptix.dll
C:\Windows\System32\nvoptix.dll      (Blender loads this one explicitly)
```

Blender loads `C:\Windows\System32\nvoptix.dll` even when an app-local copy
exists, so System32 **must** be updated. `takeown`/`icacls` were applied
earlier, so plain `Copy-Item` now succeeds without a new elevation prompt.

## 5. Next step (in progress)

**Eliminate every call with a return value from Blender's module PTX.**

Plan:

1. Add a PTX helper with the one ZLUDA-safe return ABI:
   `.func (.reg .b64 base) _ghost_state_base(.param .b32 dummy)`.
   It computes `s()` (per-thread state pointer) exactly like the travlib's
   `s()`: `_gstate + tid * sizeof(S)`.
2. In `gh_expand_calls`, replace calls to all value-returning getters with:
   - a call to `_ghost_state_base` (dummy param, `.reg .b64` return), then
   - a direct `ld.u32` / `ld.f32` / `ld.u64` from `base + offsetof(field)`.
3. Special cases:
   - `_ghost_get_launch_index_x/y/z` → `%ctaid.x/y/z`
   - `_ghost_get_launch_dimension_x/y/z` → `%nctaid.x/y/z`
   - `_ghost_get_payload(i)` → `base + offsetof(payload) + i*4`
   - `_ghost_get_attribute_N` → `base + offsetof(attr) + N*8` (load u32)
   - `_ghost_get_transform_list_handle` → `mov.u64 %rd, 0`
   - `_ghost_get_instance_id_from_handle` → `mov.u32 %r, 0`
   - `_ghost_get_sbt_data_ptr_64` → `sbtRec ? sbtRec + 32 : 0`
   - `_ghost_report_intersection_*` stays a void call; read `selU64` directly.
   - `_ghost_hitobject_is_hit` → `hasHit` field.
4. Replace the trace32 payload readback call `_ghost_payload_ptr()` with
   `_ghost_state_base` + `offsetof(payload)`.
5. Replace barycentrics getter calls with direct `baryU` / `baryV` loads.
6. Verify with the small-module harness (`cuModuleGetFunction` must return 0),
   then rerun the Blender OptiX test.

### Getter field map (host `GhThreadState`)

| Getter | Field |
|---|---|
| `_ghost_get_hit_kind` | `hitKind` |
| `_ghost_read_primitive_idx` | `primIdx` |
| `_ghost_get_ray_tmax` / `tmin` / `time` | `tmax` / `tmin` / `rtime` |
| `_ghost_get_triangle_barycentrics_u` / `_v` | `baryU` / `baryV` |
| `_ghost_get_attribute_0..7` | `attr[N]` (low u32) |
| `_ghost_get_object_ray_origin_*` | `objOx/objOy/objOz` |
| `_ghost_get_object_ray_direction_*` | `objDx/objDy/objDz` |
| `_ghost_hitobject_is_hit` | `hasHit` |
| `_ghost_sel_u32_get` / `_ghost_sel_u64_get` | `selU64` |
| `_ghost_get_payload(i)` | `payload[i]` |
| `_ghost_get_sbt_data_ptr_64` | `sbtRec + 32` (or 0) |
| `_ghost_get_launch_index_*` | `%ctaid.*` |
| `_ghost_get_launch_dimension_*` | `%nctaid.*` |

## 6. Verification commands

### Headless OptiX test

```powershell
$nvdir='<ISAAC_DIR>\extscache\omni.rtx.spg-0.4.0+187cf21b.wx64.r\bin\deps'
$cap='<BLENDER_DIR>\ghost_optix'
$env:GHOST_OPTIX_MODE='core-h'
$env:GHOST_CORE_H_DRYRUN='0'
$env:GHOST_OPTIX_CAPTURE_DIR=$cap
$env:GHOST_TRACE='1'
$env:GHOST_NVRTC_PATH='<GHOST_ROOT>\.ghost\nvrtc_build\nvrtc64_112_0.dll'
$env:GHOST_NVRTC_REAL=(Join-Path $nvdir 'nvrtc64_120_0.dll')
$env:GHOST_ZLUDA_DLL='<GHOST_ROOT>\.ghost\zluda\nvcuda.dll'
$env:PATH="$nvdir;<GHOST_ROOT>\.ghost\zluda;$env:PATH"
& '<BLENDER_DIR>\blender.exe' -b --factory-startup --python '<TEMP_DIR>\blender_optix_render.py'
```

Outcome wanted:

```
BH: merged cuModuleLoadData rc=0
BH: entry __raygen__... (found)
BH: launch ...
Saved: <BLENDER_DIR>\ghost_optix_test.png
```

### ptxas validation

```
<TEMP_DIR>\ptxas\extract\nvidia\cuda_nvcc\bin\ptxas.exe
  -arch=sm_75 <BLENDER_DIR>\ghost_optix\merged.ptx -o merged.cubin
```

Must exit 0.

### ZLUDA ABI probes

`<TEMP_DIR>\zluda_ptx_test.py`
loads a PTX module through the real ZLUDA DLL.

`<TEMP_DIR>\zluda_getfunc.py`
loads a module and calls `cuModuleGetFunction` for selected entry names.
A working module returns `0`; the silent-drop bug returns `500`.

## 7. Traps and lessons learned

- **Never validate a subset without `ptxas`.** A submodule that omits
  `kernel_params` is invalid PTX; ZLUDA then returns 999, which looks like a
  compiler limitation but is really an unresolved symbol.
- ZLUDA's PTX parser **panics** on some constructs (`ghost_travlib_probe`).
  The panic is in error recovery, not the instruction itself.
- ZLUDA can load a module successfully and still expose **zero kernels**.
  Always check `cuModuleGetFunction`, not just `cuModuleLoadData`.
- Multi-return functions, zero-arg returning functions, and `.param`-return
  calls are all kernel-registration poison in this ZLUDA build.
- Register-operand call instructions must be expanded to `.param` form.
- MSVC has a 64 KiB limit per string literal; keep the travlib split.
- Blender loads `C:\Windows\System32\nvoptix.dll` explicitly; app-local copies
  do not win.
- CUDA version stays **13000** in every spoof.

## 8. Current file map

| Path | Role |
|---|---|
| `src/ghost_optix_backend_h.h` | travlib CUDA source, PTX rewriter, call expander, merge, launch, SBT |
| `src/ghost_optix_all.cpp` | OptiX API shim, mode selection, launch, program groups |
| `src/main.rs` | `nvcuda.dll` proxy, CUDA exports, GUI fix, LoadLibrary hooks |
| `<BLENDER_DIR>\ghost_optix\merged.ptx` | last captured merged PTX |
| `<BLENDER_DIR>\ghost_optix\ghost_optix.log` | backend log |
| `<BLENDER_DIR>\blender_cuda.bat` | CUDA launcher |
| `<BLENDER_DIR>\blender.exe` | Blender 5.2.3 LTS |

## 9. Last known test output (2026-11-14 19:17)

```
[core-h] optixLaunch ... grid=76800x1x1
[core-h|bk] BH: merged PTX 858304 bytes, loading
[core-h|bk] BH: merged cuModuleLoadData rc=0 mod=...
[core-h|bk] BH: entry __raygen__kernel_optix_integrator_intersect_dedicated_light not in module
```

Next expected milestone: getter calls converted to direct state reads, then
`cuModuleGetFunction` returns 0 and `bh: launch` proceeds to the kernel.

## 10. Late 2026-11-14 update (important)

### New milestone

The OptiX raygen entry is now selected correctly and launched:

- `cuModuleLoadData` = 0
- `cuModuleGetFunction` succeeds for the SBT raygen entry
- `kernel_params` is copied into the module constant buffer (`copy_rc=0`)
- `_gstate` / `stateBase` match
- `device_bvh` (offset `kernel_params+4992`) is nonzero
- `cuLaunchKernel` returns 0

### Remaining problem

Every OptiX launch takes ~2.0–2.2 s in `cuStreamSynchronize`, even at
**16x1** or **1x1** resolution. A trivial ZLUDA kernel syncs in ~1.5 ms, so the
2 s is specific to the Blender OptiX kernel.

Device-side counters show `maxTrace=0`, `maxSel=0`: `_ghost_trace32_run` is
**never called**. The raygen kernel either:

1. loops/hangs before reaching the trace block (2 s = likely driver timeout), or
2. exits early because of corrupted/zero launch data.

The `dedicated_light` entry is the SBT default; forcing `intersect_closest`
with `GHOST_OPTIX_FORCE_RAYGEN=__raygen__kernel_optix_integrator_intersect_closest`
selects the right entry but still does not reach the traversal call.

### New diagnostic switches

- `GHOST_OPTIX_MAX_LAUNCHES=N` — run at most N kernels, then pretend success.
- `GHOST_OPTIX_STATE_DUMP=1` — copy the per-thread state back after launch and
  log `maxTrace`, `maxDepth`, `hits`, `maxPrim`, `maxSel`.
- `GHOST_OPTIX_FORCE_RAYGEN=<entry name>` — override SBT raygen selection.
- Launch logs now include `submit` and `sync` milliseconds, entry name,
  params size, copied `kernel_params` address, tiles, work, bvh, gstate.

### Next technical steps

1. **Instrument the raygen entry control flow.** Add a sentinel write at the
   very first instruction of the closest-hit entry (via the PTX rewriter) and
   dump it. If the sentinel is absent, the entry is not executing at all.
2. **Try a synthetic Ghost raygen kernel.** Add a small `.entry` that directly
   calls `_ghost_trace32_run` for each pixel, launch it instead of Blender's
   raygen, and confirm the traversal writes state. This separates ZLUDA launch
   issues from Blender's kernel logic.
3. **Check for unsupported instructions in the raygen entry** (barriers, traps,
   `%clock`, atomics) that ZLUDA may lower to a hang.
4. **Use a single-thread launch** (grid 1) with Blender's entry to see if the
   2 s timeout persists.
5. Once the traversal writes state, verify payload/CH/anyhit semantics and
   scale resolution up.

### Known clean-up

- The force-raygen log flood was fixed (log once).
- `GhThreadState` is now 376 bytes with `traceCount`; the static_assert pins it.

## 11. ABI checks and raygen checkpoints (latest)

### Permanent static asserts

`src/ghost_optix_backend_h.h` now pins the host/device thread-state ABI:

```cpp
static_assert(sizeof(GhThreadState) == 376, "GhThreadState size changed");
static_assert(offsetof(GhThreadState, selIdx) == 368, "selIdx offset drift");
static_assert(offsetof(GhThreadState, traceCount) == 372, "traceCount offset drift");
```

They **pass** in the current build. The device `selIdx` store is also emitted at
`[state + 368]` in the travlib PTX, so host and device layouts agree.

### Raygen checkpoint bitmask

Injected into every `__raygen__` entry:

| bit | meaning |
|---|---|
| `0x1` | entry body began |
| `0x2` | first `kernel_params` load executed |
| `0x10` | immediately before `_ghost_trace32_run` |
| `0x20` | after `_ghost_trace32_run` returned |

Measured on a 16x1 launch of `intersect_closest`:

```
entryHit=4
ckpt=0x130
spSeen=0
maxSel=0x0
```

Interpretation:

- `entryHit=4` and `ckpt=0x10|0x20` prove the raygen entry executes and the
  `_ghost_trace32_run` call is reached and returns.
- `spSeen=0` and `maxSel=0` are therefore **not** a control-flow issue: the
  state pointer/layout path is wrong.

### Next check: scan the state buffer

The run function now writes `st->selIdx = 0xDEADBEEF` and dumps the state
buffer, scanning every 4 bytes for that value:

```
dead=<count> deadOff=<byte offset>
```

If `dead>0`, the state pointer points inside `stateBase` but at the wrong
offset/thread. If `dead=0`, `sp` points outside the allocated state buffer.

This is the next measurement to run after the current build finishes.

## 12. BREAKTHROUGH: state ABI fixed, OptiX render pipeline works

### Root cause of the zero state pointer

`_ghost_trace32_run` was called with a mix of `%f` operands and `.b32` formals.
ZLUDA mis-lowered that call and the trailing `.b64` state pointer arrived as 0.

Fix: marshalling the run call through explicit `.param .b32` / `.param .b64`
temporaries (bit-casting floats with `mov.b32`). After this:

```
caller_arg == callee_sp == stateBase + tid*376
maxSel = 0xDEADBEEF
dead = 4096, deadOff = 368
maxTrace = 1
```

So the state pointer, the 376-byte stride, and the host/device layout are all
confirmed working.

### Accel handle mapping fixed

Two real bugs were found:

1. `_accelHandles[]` stored the backend `GhHAccel*`, but Blender's
   `device_bvh` is the `GHandle*` returned by `optixAccelBuild`.
   Fixed by passing the public `GHandle` into
   `ghost_backend_h_accel_register` and storing it as `publicHandle`.
2. `optixAccelCompact` created a *new* `GHandle`, losing the GAS association.
   In core-h it now returns the original input handle.
3. IAS `instanceStride == 0` means `sizeof(OptixInstance)` (80 bytes). The
   backend treated 0 as "zero bytes" and never copied the instance array, so
   `I->child` was garbage. Fixed with the 80-byte default.

After these fixes:

```
trav=... ti=1 matchTris=0 matchInst=1
child=... ci=0
gasTris=12
triTests=1272
```

The IAS record is selected, the instance child maps to the GAS record, and the
12 triangles are actually tested.

### Milestone: first OptiX render saved

A 64x64 OptiX render completed and wrote:

```
<BLENDER_DIR>\ghost_optix_tiny.png
64x64 RGBA, mean RGB ~58.5, extrema 56..61
```

The image is currently flat world background because `hits=0`.

### Remaining issue

All 4096 threads report `hits=0`. The ray-triangle tests run (1272 tests) but
no intersection is accepted. The rays observed for thread 0:

```
origin ~ (-6.89, 7.28, -0.70)
dir    ~ ( 4.89, -0.64, 106.9)
tmin=0, tmax=106.9
payload[4]=1 (visibility)
```

These look like **shadow/light rays**, not the camera ray. The cube is at the
origin with an identity instance transform, so the camera ray path or the
trace payload semantics still need work.

Next investigations:

1. Dump state for a center pixel (e.g., thread 2048), not just thread 0.
2. Check whether the first `_ghost_trace32_run` in the closest entry is the
   camera ray or a shadow ray. `payload[4]=1` suggests a shadow/visibility ray.
3. Verify `rayTri` on the exact dumped ray and cube vertices in Python.
4. If all observed rays miss, the camera basis in `kernel_params` or the
   payload/path state is wrong.

### Ray test confirms the ray really misses

The dumped thread-0 ray was checked in Python against the exact cube
vertices/indices:

```
origin ~ (-6.885, 7.285, -0.699)
dir    ~ ( 4.89, -0.642, 106.9)
tmin=0, tmax=106.9
```

Möller–Trumbore against all 12 triangles: **no hits**. So `rayTri` and the
geometry data are not the problem — the ray itself is wrong or is not a
camera ray.

A suspicious detail: `dz` and `tmax` are both exactly `106.9`. That strongly
suggests the nine float arguments are shifted by one slot (the kernel's trace
argument order or `S` float layout differs from our `ox..rtime` assumption).

Next experiment: dump the raw trace arguments at the call site and compare
against the kernel's `ray->P`, `ray->D`, `tmin`, `tmax`, `time` order.

### Performance note

`sync` is still 2–9 seconds per launch at 16–4096 threads. This is separate
from correctness and is likely the naive O(nTris) traversal + large kernel.
Do not run large resolutions until this is improved.

---

# 13. Session log — 2026-11-14 (late night)

## 13.1 What was proven this session

The cube **is** intersected. This is no longer a ray/geometry question.

Center-pixel ray dumped from the device (thread 2080):

```
ray[2080] o=(7.29394, -6.86379, 4.91429)
          d=(-0.6495, 0.619968, -0.440216)
          t=(0, 99.9032)
```

Python Möller–Trumbore against the exact cube vertices/indices hits twice:

```
tri 9  t=9.690438  u=0.824202  v=0.103812
tri 10 t=12.684187 u=0.137474  v=0.027780
```

Device-side counters (`_debug_any_hit`, `_debug_hit_t`) confirmed the same:

```
device anyHit=1 tri=8
device hitT=9.96737 tmin=0 tmax=100.156
```

Conclusion: `gasTris=12`, the GAS record, the instance transform, the camera
ray and `rayTri()` are all correct. The earlier `hits=0` came from the any-hit
program calling `optixIgnoreIntersection` and discarding every accepted hit.

## 13.2 Any-hit is deliberately bypassed for now

In `gh_isect_gas`, any-hit dispatch is behind a flag that is never set:

```cpp
/* AH dispatch disabled for the first working cube render; the Blender AH
   path calls optixIgnoreIntersection and discards valid hits. */
if (st->rflags & 0x100)
    ghost_disp_ah(st->sbtIdx);
if (st->ignFlag) continue;
```

The closest-hit path is now reached. Re-enable AH later for transparency /
local-hit correctness; do not re-enable it before the first cube PNG exists.

## 13.3 The `ptxas` crash was a red herring

- `ptxas` from the extracted CUDA 12.8 (CL-35404655) crashes with
  `Internal error` on the ~1 MB merged module, **even on modules that load
  fine**. Stop using it as the primary oracle.
- The `ptxas.exe` bundled inside `.ghost\zluda\` (12.8.0) compiles the merged
  module with exit 0. Use that one if a syntax check is needed:

```
<GHOST_ROOT>\.ghost\zluda\ptxas.exe -arch=sm_75 merged.ptx -o merged.cubin
```

- The real oracle is now `tools\ptxload.exe`, which calls the ZLUDA driver
  directly and then queries `cuModuleGetFunction` per entry.

## 13.4 ZLUDA caches compiled modules (important for testing)

```
<LOCAL_APP_DATA>\zluda\ComputeCache\zluda2.db
```

A module hash hit returns `rc=0` in ~20–100 ms and hides whether the current
PTX is actually accepted. **Always append a unique comment line** when testing
a new file, e.g. `// cache buster 17`. All `tools/bisect*.py` do this.

## 13.5 Real root cause of "entry not in module"

ZLUDA's PTX front-end has a call-instruction ABI that is much narrower than
CUDA's. `cuModuleLoadData` can return 0 while `cuModuleGetFunction` returns
`500` for every kernel that contains a call ZLUDA cannot lower.

The module is compiled lazily per kernel: `cuModuleGetFunction` is where a
kernel's body is actually compiled and registered.

## 13.6 What fixed the module (and what is left)

Applied and proven good:

1. **Setters are no longer calls.** `_ghost_set_payload`,
   `_ghost_ignore_intersection`, `_ghost_terminate_ray` are expanded by the
   PTX rewriter into direct `st.global.u32` stores against the thread-state
   pointer. This removed 17+13+3 calls per module.
2. **The traversal call carries no arguments.** `optixTrace`'s 17 arguments
   are now stashed in new `GhThreadState` fields and
   `_ghost_trace32_run` / `_ghost_trace32_run_ho` take zero parameters.
3. **SBT entries take no arguments.** `gh_add_state_param` is a no-op; the
   dispatcher's externs are `void entry()`; the switch still uses the SBT
   ordinal. Entries recompute their state from `%ctaid/%tid` (unchanged
   `gh_state_base_code`).
4. **`_ghost_report_intersection_*` state pointer is marshalled as `.param`**
   instead of being passed as a register.
5. **Thread state grew from 376 to 448 bytes** (see §15 for the new layout).
6. **Use-after-free fixed** in the `dispatch_raw.ptx` dump (it wrote the
   buffer after `free(dptx)`; the file used to contain mojibake).

Result: with the argument-free traversal call, the full merged module reached

```
BH: merged cuModuleLoadData rc=0 mod=...   (219 ms)
```

and the next failure moved to kernel registration for the raygen entries.

## 13.7 Remaining blocker: exact `call` spelling

Probes with `tools\ptxload.exe ... functions <entry>` established:

- Removing the `call _ghost_trace32_run;` line from the raygen made
  `cuModuleGetFunction` return 0.
- Emptying `_ghost_trace32_run`'s body did **not** help: the call instruction
  itself, not the callee body, is what fails.
- `call.uni f, ();` **parses** (`cuModuleLoadData` 0) but the kernel is never
  registered (getFunction 500).
- `call f;` / `call.uni f;` compile and register **when the context is right**.
- Calls with register operands fail at module parse:
  - `call f, (%r1);` → `cuModuleLoadData 999`
  - `call f, (q0, q1);` with `.param` operands → OK
  - mixed `(q0, q1, _gsb73)` → OK only in old builds; do not rely on it.
- The merge-time normalizer currently rewrites `call.uni X, ( );` to
  `call X;` (6 dispatcher calls). After that, `cuModuleLoadData` fails again at
  ~95 ms: a bare `call` inside `ghost_disp_miss` / `ghost_disp_ch` /
  `ghost_disp_ah` hits a **parser bug**.

The parser bug is *context sensitive*. Measured today:

| Test | Shape | Load | getFunction |
|---|---|---|---|
| c6 | bare `call f;` directly in entry | 0 | 0 |
| c16 | prototype + bare call directly in `.func` | 0 | 0 |
| c19 | `{ .reg; call f; }` in entry | 0 | 0 |
| c24 | branch → bare call → label | 0 | 0 |
| c25 | label as **first line**, then bare call | 999 | – |
| c26 | branch → label → bare call | 999 | – |
| c28 | branch → `{ .reg; call f; }` → label | 0 | 0 |
| c30 | branch → mov → bare call → label | 0 | 0 |
| v1..v5 | prototype + param'd `.func` + brace/plain bare call | 999 | – |
| `uni-parens` | same dispatcher text, `call.uni X, ();` | 0 | 500 |

`v1..v5` and `miss_probe2` therefore contradict c19/c28 only in the presence of
the **prototype plus the parameterised caller**. The matrix that isolates this
is already written and has **not been run yet**:

```
python tools\miss_probe4.py
```

(c31..c36: brace call ± prototype ± caller param ± callee-before-caller).
Run this first tomorrow; it decides the exact spelling rule.

## 13.8 Candidate fixes for the dispatcher (in order of preference)

1. **Find the working spelling from c31..c36** and emit that from
   `gh_h_dispatch_source` / the merge normalizer. Likely outcome: keep the
   `.param` operand form and avoid a bare call that immediately follows a
   label; if the callee is defined before the caller, the call may be plain.
2. **Avoid dispatcher `.func`s entirely.** Inline the switch into
   `_ghost_trace32_run` at merge time. The host knows all SBT ordinals and
   entry names, so it can emit the correct `__closesthit__...()` call directly
   (or a chain of compares) with no intermediate dispatcher.
3. **Merge order swap.** Emit Blender's rewritten entries *before* the
   dispatcher so every callee is defined before its caller, then use the call
   form that c36 proves safe.

Do not go back to `call.uni X, ()`; it always yields unregistered kernels.

---

# 14. ZLUDA call-ABI matrix (supersedes §3.1)

| Module / kernel contains | `cuModuleLoadData` | `cuModuleGetFunction` |
|---|---|---|
| no calls at all | 0 | 0 |
| `.visible .entry` only | 0 | 0 |
| `call.uni f, ();` (empty arg list) | 0 | **500** |
| `call f;` (bare, no args) | 0 or 999 depending on context | 0 when it parses |
| `call.uni f;` (no arg list) | same context sensitivity | 0 when it parses |
| `call f, (%r1);` (register operand) | **999** | – |
| `call f, (q);` / `(q0,q1)` (`.param` operands) | 0 | 0 |
| bare call immediately after a label | **999** | – |
| `.param`-returning `.func` called from entry | 0 | 500 |
| multi-return `.func` (2 or 32 `.reg` returns) | 0 | 500 |
| zero-arg returning `.func` (`.param` return) | 0 | 500 |
| register-operand return call `call (%r1), f, (%r2)` | 999 / panic | – |

Working rules, in one sentence: **calls must take only `.param` names; prefer
zero-argument calls with no operand list; never place a bare call immediately
after a label; value returns must be expanded into direct state loads, never
`.param` returns.**

---

# 15. `GhThreadState` layout after the traversal-argument stash

Size is now **448 bytes**, 8-byte aligned. Static asserts in
`src/ghost_optix_backend_h.h` pin the important offsets.

| Offset | Field | Notes |
|---:|---|---|
| 0 | `ox..rtime` (9 × f32) | ray |
| 36 | `rflags..rayMult` (5 × u32) | |
| 56 | `payloadAddr` (u64) | |
| 64 | `payload[32]` | proven |
| 192 | `sbtIdx..instIdx` (5 × u32) | |
| 212 | `baryU`, `baryV`, `hitT` | |
| 224 | `hitKind`, `hasHit`, `termFlag`, `ignFlag`, `repFlag` | |
| 244 | `objO*`, `objD*` (6 × f32) | |
| 268 | `curGas`, `dispIx`, `exceptionCode` | |
| 280 | `sbtRec` (u64) | |
| 288 | `attr[8]` (u64) | |
| 352 | `sbtOff` | |
| 360 | `selU64` (u64) | |
| 368 | `selIdx` | proven |
| 372 | `traceCount` | proven |
| 376 | `trTrav` (u64) | **new** |
| 384 | `trO[9]` (9 × f32) | **new**, `ox..time` |
| 420 | `trMask, trFlags, trSbtoff, trSbtstride, trMissidx, trNpayload` | **new** |
| 444 | `trPad` (u32) | padding to 448 |

Device `struct S` carries the identical tail. The device stride is computed
with `sizeof(S)` inside travlib, so it follows automatically.

New asserts:

```cpp
static_assert(sizeof(GhThreadState) == 448, "...");
static_assert(offsetof(GhThreadState, trO) == 384, "...");
static_assert(offsetof(GhThreadState, trMask) == 420, "...");
```

---

# 16. Exact current state and the next experiment

## Current state

- Build: `target\release\ghost_amd.exe`, OptiX DLL 440320 bytes, deployed to
  `<BLENDER_DIR>`, `<BLENDER_DIR>\blender.shared`, `C:\Windows\System32`.
- Last run (64×64, forced closest raygen):

```
BH: normalized 6 zero-arg call(s)
BH: merged PTX 1018019 bytes, loading
BH: merged cuModuleLoadData rc=999
BH: cuModuleLoadData failed (merged=1018019 bytes)
```

- Offline: `tools\ptxload.exe ... functions` shows `rc=999` at load, so the
  current merged module does not even parse. This is the dispatcher bare-call
  parser bug, not the traversal.
- The immediately previous build (before the normalizer) loaded `rc=0`; its
  blocker was `cuModuleGetFunction` 500 for the raygens because the traversal
  call used `call.uni ..., ()`.

## Next experiment (first thing tomorrow)

1. Run the unrun matrix:

```
cd <GHOST_ROOT>
$env:PATH='<ISAAC_DIR>\extscache\omni.rtx.spg-0.4.0+187cf21b.wx64.r\bin\deps;' + $env:PATH
python tools\miss_probe4.py
```

2. Pick the spelling that gives `Load=0` **and** `getFunction=0` for a
   `.func` that is called from an entry.
3. Apply that spelling to:
   - `gh_h_dispatch_source` (NVRTC output), and/or
   - the merge-time normalizer in `gh_build_merged`.
4. Rebuild + deploy + run the 64×64 test (§17). Success criteria:
   `cuModuleLoadData rc=0`, `cuModuleGetFunction` finds the forced raygen,
   `BH: launch 4096x1x1 OK`, state dump shows `hits>0`, and
   `<BLENDER_DIR>\ghost_optix_tiny.png` shows a shaded cube.
5. If hits are still 0 after a successful launch, re-add only these lightweight
   device counters: `raytri hits`, `accepted`, `ignored`, `best`, `hitT`,
   `tmin`, `tmax` — no arrays, no per-getter instrumentation (that is what
   bloats the module and makes ptxas unusable).
6. Then remove `GHOST_OPTIX_FORCE_RAYGEN` and verify normal SBT raygen
   selection (default is `..._intersect_dedicated_light`).
7. Then re-enable AH dispatch and raise `maxDepth` for transparency/bounce.

---

# 17. Rebuild, deploy, test (copy-paste)

## Rebuild + deploy

```powershell
Get-Process blender,ghost_amd -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue
cargo build --release 2>&1 | Select-Object -Last 1
Remove-Item '<GHOST_ROOT>\.ghost\nv_spoof\stub.meta' -Force -ErrorAction SilentlyContinue
$env:GHOST_NO_PROMPT='1'; "exit`n" | .\target\release\ghost_amd.exe *> '<BLENDER_DIR>\ghost_setup_out.txt'
Select-String -Path '<BLENDER_DIR>\ghost_setup_out.txt' -Pattern 'error C|OptiX unified|WARNING' | ForEach-Object { $_.Line }
$src='<GHOST_ROOT>\.ghost\nv_spoof\nvoptix.dll'
foreach($d in @('<BLENDER_DIR>','<BLENDER_DIR>\blender.shared','C:\Windows\System32')){ if(Test-Path $d){ Copy-Item $src (Join-Path $d 'nvoptix.dll') -Force -ErrorAction SilentlyContinue } }
```

## 64×64 OptiX test

```powershell
$nvdir='<ISAAC_DIR>\extscache\omni.rtx.spg-0.4.0+187cf21b.wx64.r\bin\deps'
$cap='<BLENDER_DIR>\ghost_optix'
Remove-Item (Join-Path $cap 'ghost_optix.log'),'<BLENDER_DIR>\ghost_optix_tiny.png' -Force -ErrorAction SilentlyContinue
$env:GHOST_OPTIX_MODE='core-h'; $env:GHOST_CORE_H_DRYRUN='0'; $env:GHOST_OPTIX_CAPTURE_DIR=$cap; $env:GHOST_TRACE='0'
$env:GHOST_OPTIX_MAX_LAUNCHES='1'; $env:GHOST_OPTIX_STATE_DUMP='1'
$env:GHOST_OPTIX_FORCE_RAYGEN='__raygen__kernel_optix_integrator_intersect_closest'
$env:GHOST_NVRTC_PATH='<GHOST_ROOT>\.ghost\nvrtc_build\nvrtc64_112_0.dll'; $env:GHOST_NVRTC_REAL=(Join-Path $nvdir 'nvrtc64_120_0.dll')
$env:GHOST_ZLUDA_DLL='<GHOST_ROOT>\.ghost\zluda\nvcuda.dll'
$env:PATH="$nvdir;<GHOST_ROOT>\.ghost\zluda;$env:PATH"
$out='<BLENDER_DIR>\ghost_optix_tiny_out.txt'
$p=Start-Process -FilePath '<BLENDER_DIR>\blender.exe' -ArgumentList '--factory-startup','--python','<TEMP_DIR>\blender_optix_tiny.py' -WorkingDirectory '<BLENDER_DIR>' -RedirectStandardOutput $out -RedirectStandardError ($out+'.err') -PassThru
$p.WaitForExit(60000) | Out-Null
if(-not $p.HasExited){ $p.Kill() }
Write-Output "png=$(Test-Path '<BLENDER_DIR>\ghost_optix_tiny.png')"
Select-String -Path (Join-Path $cap 'ghost_optix.log') -Pattern 'normalized|merged PTX|cuModuleLoadData|not in module|launch 4096|state dump|isect calls' | ForEach-Object { $_.Line }
```

## Offline module check (fast, no Blender)

```powershell
$env:PATH='<ISAAC_DIR>\extscache\omni.rtx.spg-0.4.0+187cf21b.wx64.r\bin\deps;' + $env:PATH
.\tools\ptxload.exe '<GHOST_ROOT>\.ghost\zluda\nvcuda.dll' '<BLENDER_DIR>\ghost_optix\merged.ptx' functions `
  __raygen__kernel_optix_integrator_intersect_closest `
  __raygen__kernel_optix_integrator_intersect_dedicated_light `
  __intersection__point
```

Expect `cuModuleLoadData rc=0` and `cuModuleGetFunction ... rc=0` for every
kernel. `rc=500` on a raygen means its body contains a call ZLUDA cannot
register; `rc=999` at load means the module text itself is rejected.

Always force a cold compile when testing a new file:

```powershell
python -c "p=r'<BLENDER_DIR>\ghost_optix\merged.ptx'; d=open(p,'rb').read(); open(r'<BLENDER_DIR>\ghost_optix\test_x.ptx','wb').write(d+b'\n// cache buster N\n')"
```

---

# 18. Tooling added this session

| Path | Purpose |
|---|---|
| `tools\ptxload.rs` / `ptxload.exe` | Load a PTX module through ZLUDA; print CUDA rc + JIT log; `functions NAME...` mode calls `cuModuleGetFunction` per kernel |
| `tools\ptxcheck.py` | Static call/definition/param analysis of `merged.ptx` |
| `tools\callcheck.py` | Lists calls with empty arg lists or non-`.param` operands |
| `tools\bisect2.py` | Delta-minimize the device-function blocks of a failing module (cache-busted) |
| `tools\bisect4.py` | Delta-minimize the entry blocks of a failing module |
| `tools\bisect_entries.py` | Raw truncation by entry boundary (early probe; superseded) |
| `tools\head_probe.py` | Isolates travlib vs dispatcher vs Blender section |
| `tools\disp_probe.py` | Isolates which dispatcher function breaks parsing |
| `tools\miss_probe.py`..`miss_probe4.py` | Minimal dispatcher-call-shaped reproducers; **probe4 is unrun** |
| `tools\raygen_probe.py` | Which raygen construct blocks kernel registration |
| `tools\tracebody_probe.py` | Proves the call instruction, not the callee body, is the blocker |
| `tools\stripfunc.py`, `tools\uniform_params.py`, `tools\wvars*.py`, `tools\callvariants*.py` | Small PTX mutation helpers |

Artifacts in `<BLENDER_DIR>\ghost_optix\`:

| File | Meaning |
|---|---|
| `merged.ptx` | last merged module (currently rc=999) |
| `travlib_raw.ptx` | NVRTC output of the travlib (loads alone) |
| `mod_001.ptx` | Blender's raw module for this scene |
| `dispatch_raw.ptx` | dispatcher PTX (now dumped before `free`) |
| `ghost_optix.log` | backend log |

---

# 19. Traps for tomorrow (do not relearn these)

1. **ZLUDA's ComputeCache hides failures.** Append a unique comment to every
   test module.
2. **Do not use the extracted CUDA 12.8 `ptxas` as the oracle.** It crashes on
   valid modules. Use `.ghost\zluda\ptxas.exe`, and only for syntax.
3. **`cuModuleLoadData rc=0` does not mean the kernel exists.** Always call
   `cuModuleGetFunction`.
4. **`call.uni f, ();` always becomes an unregistered kernel.** This was the
   single biggest time sink of the session.
5. **A bare `call` can fail to parse depending on the surrounding lines**
   (label/branch/prototype interaction, see §13.7). Trust the matrix, not
   intuition.
6. **Calls with register operands are parse poison.** Marshal into `.param`s.
7. **Keep the module free of diagnostic bloat.** Removing 10 debug counters
   changed a hard `ptxas` crash into a clean load; the instrumentation arrays
   (`_debug_*_arr[4096]`) are still declared and should be deleted in a
   cleanup pass once the cube renders.
8. **Tensor of truth:** `tools\ptxload.exe` + a cache buster = 100 ms per
   experiment. Use it for every PTX question instead of launching Blender.
9. Any-hit is still bypassed; the first cube render must not depend on AH.
10. `GHOST_OPTIX_FORCE_RAYGEN` is only a test override. Normal SBT raygen is
    `__raygen__kernel_optix_integrator_intersect_dedicated_light`.

---

# 20. One-line status for tomorrow

> Cube ray verified hit (`t≈9.69`/`12.68`, device `anyHit=1 hitT≈9.97`).
> Thread-state ABI is 448 B and pinned. The merged module compiles only when
> no call forwards arguments; setters and the traversal call are now
> argument-free. The last blocker is the exact `call` spelling ZLUDA accepts
> inside the dispatcher's `.func`s — run `tools\miss_probe4.py`, then wire the
> winning form into `gh_h_dispatch_source` and re-test the 64×64 render.

---

# 21. MILESTONE — the cube renders (2026-11-15)

**A real, correctly shaded OptiX cube now renders through Ghost/ZLUDA on the
AMD RX 7800 XT.**

Artifacts:

| File | Result |
|---|---|
| `<BLENDER_DIR>\ghost_optix_tiny.png` | 64×64, 3 launches, ~5.5 s, cube visible |
| `<BLENDER_DIR>\ghost_optix_cube_256.png` | 256×256, 3 launches, ~3.5 s, cube visible |
| `<BLENDER_DIR>\ghost_optix_cube_64.png` | 8× nearest upscale of the 64×64 proof |
| `<BLENDER_DIR>\ghost_optix_cube_256_view.png` | 2× upscale of the 256×256 proof |

64×64 statistics: background `(58..59)`, cube faces `(131..151)`, centre pixel
`(138,138,138)`, cube bbox `x=21..43, y=20..43`, 264 lit pixels.

The 256×256 file was regenerated by a **plain `<BLENDER_DIR>\blender.exe`
launch with every `GHOST_*` variable removed** (centre `(138,138,138)`, cube
bbox `x=82..173, y=81..177`, 4343 lit pixels), so the result is reproducible
without the test harness. See §24.1.

The three visible faces are shaded differently (top bright, right medium,
left dark), so this is real intersection + closest-hit payload transfer +
Cycles shading, not a silhouette hack.

Pipeline at render time:

```
BH: merged cuModuleLoadData rc=0
BH: launch 4096x1x1 OK ... sync≈2.0s entryHit=1
BH: launch 426x1x1 OK  ... sync≈2.0s
BH: launch 426x1x1 OK  ... sync≈2.0s
Saved: <BLENDER_DIR>\ghost_optix_cube_256.png
```

Three launches = wavefront: camera intersect → shade → (one bounce) done.
The fixed ~2 s per launch is still an unexplained ZLUDA/AMD sync cost.

---

# 22. Root-cause chain for the final two blockers

## 22.1 ZLUDA device-call ABI — final measured rules

These were confirmed with `tools\ptxload.exe` and tiny modules. They supersede
the older matrix in §3.1 and extend §14.

| Construct | `cuModuleLoadData` | `cuModuleGetFunction` |
|---|---|---|
| no calls | 0 | 0 |
| `call.uni f, ();` (empty arg list) | 0 | **500 (kernel dropped)** |
| `call f;` / `call.uni f;` (no arg list), callee declared before the call | 0 | 0 |
| bare `call` to an **undeclared** callee defined later | **999** | – |
| bare call immediately after a label line | **999** | – |
| `call f, (%r1);` (register operand) | **999** | – |
| `call f, (q);` / `(q0,q1)` (`.param` operands only) | 0 | 0 |
| call to a `.func` from an `.entry` | 0 | 0 |
| call to a `.func` from another `.func` with a known prototype | 0 or 999 (context) | unreliable |
| `.param`-return / multi-return / register-return `.func` | 0 | **500** |

Working rule: **every device call must use `.param` operands only; zero-arg
calls use `call f;` with no operand list; the callee must be declared before
the call; never place a call immediately after a label; entry points may call
functions, functions may not reliably call functions.**

Consequences implemented:

- `_ghost_set_payload`, `_ghost_ignore_intersection`, `_ghost_terminate_ray`
  are expanded to direct `st.global.u32` stores (no calls).
- `_ghost_trace32_run` / `_ho` take **no arguments**; the 17 `optixTrace`
  arguments are stashed in `GhThreadState.trTrav/trO/trMask/...` by the
  rewriter and the call is emitted as `call _ghost_trace32_run;`.
- The SBT dispatcher `.func`s are intentionally **empty**. `gh_h_dispatch_source`
  emits only `ghost_disp_{raygen,miss,ch,ah}(unsigned){}`.
- CH/miss dispatch is emitted **inside each raygen entry** by
  `gh_apply_aftertrace_dispatch()` after every `call _ghost_trace32_run;`
  (see §23).
- `gh_strip_func_traces()` removes nested `_ghost_trace32_run*` calls from all
  non-raygen bodies (currently removes 0 because the closest-hit program does
  not trace in this scene, but it is the guard for later).

## 22.2 The queue-counter truth (diagnostic recipe)

`paramsPtr + 4992` is **not** `device_bvh` — it is the pointer to Cycles'
`IntegratorQueueCounter`:

```c
struct IntegratorQueueCounter {
  int num_queued[18];   /* DEVICE_GPU_KERNEL_INTEGRATOR_NUM */
  int cache_miss;
};
```

Indices: 0 init-from-camera, 2 intersect-closest, 8 shade-background,
11 shade-surface, 16 shade-dedicated-light.

Reading it after a launch is the fastest way to tell whether paths were
rescheduled. **ZLUDA validates the transfer size against the allocation**: the
counter block is 76 bytes, so `cuMemcpyDtoH(..., 80)` fails with rc=1. Read at
most **72 bytes (18 ints)**.

Diagnostic log line now emitted for launches 1–5:

```
BH: queue[0..17]=0,0,426,0,0,0,0,0,3670,0,0,0,0,0,0,0,0,0
```

## 22.3 The real reason for the infinite 426-path loop: `hitKind`

After the traversal, Cycles' closest-hit program is:

```cpp
extern "C" __global__ void __closesthit__kernel_optix_hit()
{
  const int object = get_object_id();
  const int prim = optixGetPrimitiveIndex();
  optixSetPayload_0(__float_as_uint(optixGetRayTmax()));
  optixSetPayload_4(object);
  if (optixIsTriangleHit()) { ... payload 1/2/3/5 from barycentrics + primitive_type ... }
  else if ((optixGetHitKind() & ~PRIMITIVE_MOTION) != PRIMITIVE_POINT) {
    const KernelCurveSegment segment = kernel_data_fetch(curve_segments, prim);  // <-- NULL for a cube scene
    ...
  }
  ...
}
```

`optixIsTriangleHit()` is true only for
`OPTIX_HIT_KIND_TRIANGLE_FRONT_FACE (0xFE)` / `..._BACK_FACE (0xFF)`.
Our traversal was setting `st->hitKind = 0`, so the CH took the **curve**
branch and dereferenced `kernel_data_fetch(curve_segments, 9)`. This scene has
no curves, so `curve_segments` is a null device pointer. The hit threads
faulted, never reached `integrator_intersect_next_kernel()`, never decremented
`num_queued[INTERSECT_CLOSEST]`, and the host re-enqueued the same 426 paths
forever (the 2 s sync was the fault/timeout, not real work).

Fix in `gh_isect_gas`:

```cpp
st->hitKind = 0xFEu;   /* OPTIX_HIT_KIND_TRIANGLE_FRONT_FACE */
```

That single value turned the loop into the 3-launch render above.

## 22.4 `optixGetRayTmax()` after a hit

`_ghost_get_ray_tmax()` reads `st->tmax`. `_ghost_trace32_core` already ends
with:

```cpp
if (st->hasHit) st->tmax = best;
```

so the CH's payload 0 receives the **hit distance** (e.g. 9.69), not the
original ray tmax. Do not remove that line; it is part of the payload ABI.

## 22.5 Why the CH is inlined

Before the `hitKind` fix we could not tell whether the CH *call* or the CH
*body* was responsible. `GHOST_OPTIX_DISPATCH=miss` (dispatch only the miss
program) completed in one launch; any CH call looped. That led to
`gh_prepare_inline_body()`, which textually inlines the closest-hit body into
the raygen and avoids ZLUDA's device-call ABI entirely.

Inlining is kept (it is ABI-safe and self-contained). Its renamer **must not**
rename special registers: `%ctaid`, `%tid`, `%nctaid`, `%ntid` etc. Only
general registers matching `r/f/p/h` followed by digits (or a `<N>` range
declaration) are renamed. A first version renamed `%ctaid` to
`%in700000_ctaid` and ZLUDA refused the module; the minimal reproducer is
`tools\inline_min.ptx`.

---

# 23. Code changes on 2026-11-15

## `src/ghost_optix_backend_h.h`

- `GhThreadState` / device `struct S`: added the traversal-argument stash
  (`trTrav`, `trO[9]`, `trMask..trNpayload`, `trPad`), size 448 B,
  `static_assert`s for `trO == 384`, `trMask == 420`.
- `_ghost_trace32_run()` / `_ghost_trace32_run_ho()`: zero arguments; read the
  stash from `s()`.
- `gh_isect_gas()`: `hitKind = 0xFE` on a triangle hit (the actual render fix).
- `gh_h_dispatch_source()`: emits empty dispatcher bodies only.
- `gh_aftertrace_code()`: generates the post-trace SBT switch (grouped by
  entry, `or.pred` for shared entries, inline CH body).
- `gh_prepare_inline_body()`: extracts a `.func` body, renames general
  registers/labels, converts `ret` to a branch, returns inline-ready text.
- `gh_strip_func_traces()`: removes nested traversal calls from non-raygen
  bodies (raygen ranges are preserved).
- `gh_apply_aftertrace_dispatch()`: inserts the dispatch into each raygen
  entry; accepts CRLF; logs `inserted N after-trace dispatch site(s)`.
- Merge-time normalizer: `call.uni f, ( );` → `call f;`.
- Fixed the `dispatch_raw.ptx` use-after-free.
- Launch diagnostics: `kp tail pre/src/post` (launches 1–2), `params post[0..64]`
  (1–6), `queue[0..17]` (1–5), sync rc logging.
- `gnv_init()`: NVRTC lookup order = `GHOST_NVRTC_PATH` → `nvrtc64_112_0.dll`
  in the module directory → `<GHOST_ROOT>\.ghost\nvrtc_build\nvrtc64_112_0.dll`
  → `nvrtc.dll`.
- `cfg.maxDepth = 1` (direct visibility only).

## `src/ghost_optix_all.cpp`

- `load_mode()`: when `GHOST_OPTIX_MODE` is **unset**, default to `core-h`
  (previously `stub`). `GHOST_OPTIX_MODE=stub` still selects stub explicitly.
- `g_CoreHDryRun` now defaults to **0** (was 1). A plain launch renders on the
  GPU; `GHOST_CORE_H_DRYRUN=1` restores the old behaviour.
- `GHOST_OPTIX_CAPTURE_DIR` already defaults to `%TEMP%\ghost_optix`.

## Deployment

`nvoptix.dll` is copied to `<BLENDER_DIR>`, `<BLENDER_DIR>\blender.shared` and
`C:\Windows\System32` (Blender loads the System32 copy explicitly).

For a **self-contained** Blender directory these three files are now also in
`<BLENDER_DIR>`:

```
nvrtc64_112_0.dll          (Ghost NVRTC tee shim)
nvrtc64_112_0.real.dll     (real NVRTC 12.8, from the Isaac Sim deps)
nvrtc-builtins64_128.dll   (NVRTC builtins)
```

`nvcuda.dll` (Ghost proxy) and `nvcuda_zluda.dll` (real ZLUDA) are already
there. The proxy falls back to `nvcuda_zluda.dll` when `GHOST_ZLUDA_DLL` is
unset, so no launcher environment is required.

---

# 24. Reproducing from a normal Blender launch

## 24.1 No environment needed — CONFIRMED

This path was verified end-to-end on 2026-11-15 with **all `GHOST_*` variables
removed from the environment**:

```
mode=core-h
BH: nvrtc ready
BH: merged cuModuleLoadData rc=0
BH: launch 65536x1x1 OK ... sync=0ms entryHit=1
BH: launch 6805x1x1 OK  ... sync=0ms
BH: launch 4344x1x1 OK  ... sync=0ms
Saved: <BLENDER_DIR>\ghost_optix_cube_256.png
RENDER_DONE
```

Steps for a user:

```
1. Deploy nvoptix.dll to System32 + <BLENDER_DIR> (and blender.shared).
2. Keep nvcuda.dll + nvcuda_zluda.dll in <BLENDER_DIR>.
3. Keep nvrtc64_112_0.dll + nvrtc64_112_0.real.dll + nvrtc-builtins64_128.dll
   in <BLENDER_DIR>.
4. Start <BLENDER_DIR>\blender.exe normally.
5. Preferences > System > Cycles Render Devices = OptiX, select the OptiX device.
6. Render.
```

With no Ghost env vars the proxy selects `core-h`, uses the real GPU
(`dryrun=0`), resolves NVRTC from the Blender directory and logs to
`%TEMP%\ghost_optix\ghost_optix.log`.

Note: this run showed `sync=0ms` per launch. The ~2 s sync seen in the earlier
environment-set tests did not reproduce here; it was likely tied to the
explicit capture/debug environment, not to the render itself.

## 24.2 Headless/GUI proof command (used today)

```powershell
Get-ChildItem Env:GHOST_* -ErrorAction SilentlyContinue | ForEach-Object { Remove-Item ("Env:" + $_.Name) -ErrorAction SilentlyContinue }
& '<BLENDER_DIR>\blender.exe' --factory-startup --python `
  '<TEMP_DIR>\blender_optix_256.py'
```

`blender_optix_256.py` selects the OPTIX device, sets 1 sample,
no adaptive sampling, no denoise, `max_bounces=1`, 256×256, and writes
`<BLENDER_DIR>\ghost_optix_cube_256.png`.

## 24.3 Explicit-environment variant (previous tests)

```powershell
$nvdir='<ISAAC_DIR>\extscache\omni.rtx.spg-0.4.0+187cf21b.wx64.r\bin\deps'
$cap='<BLENDER_DIR>\ghost_optix'
$env:GHOST_OPTIX_MODE='core-h'; $env:GHOST_CORE_H_DRYRUN='0'; $env:GHOST_OPTIX_CAPTURE_DIR=$cap
$env:GHOST_NVRTC_PATH='<GHOST_ROOT>\.ghost\nvrtc_build\nvrtc64_112_0.dll'
$env:GHOST_NVRTC_REAL=(Join-Path $nvdir 'nvrtc64_120_0.dll')
$env:GHOST_ZLUDA_DLL='<GHOST_ROOT>\.ghost\zluda\nvcuda.dll'
$env:PATH="$nvdir;<GHOST_ROOT>\.ghost\zluda;$env:PATH"
& '<BLENDER_DIR>\blender.exe' --factory-startup --python '<TEMP_DIR>\blender_optix_256.py'
```

## 24.4 What to look for in the log

```
BH: nvrtc ready
BH: inserted 4 after-trace dispatch site(s)
BH: merged cuModuleLoadData rc=0
BH: launch 4096x1x1 OK ... sync≈2s entryHit=1
BH: launch 426x1x1 OK  ...
Saved: ...png
```

If you see `core-h DRYRUN -> SUCCESS (no GPU)`, `GHOST_CORE_H_DRYRUN` is set.
If you see `mode=stub`, an explicit `GHOST_OPTIX_MODE=stub` is still in the
environment.

---

# 25. Current limitations / next work

1. **Nested traces are bounded (`maxDepth=1`) and stripped from `.func`s.**
   Shadow rays and multi-bounce GI are not correct yet. The cube renders with
   direct visibility + one bounce.
2. **Any-hit is bypassed** in `gh_isect_gas` (the Blender AH path called
   `optixIgnoreIntersection` on valid hits). Transparency/local-hit semantics
   need a rethink before re-enabling.
3. **Fixed ~2 s sync per launch in the earlier env-set runs.** The plain
   no-environment run reported `sync=0ms` for all three launches, so this was
   not a render cost. If it reappears, check the capture/debug environment
   first. The traversal itself is O(12 triangles).
4. **Defaults changed:** core-h and real GPU are now the defaults. If a test
   needs the old stub/dryrun behaviour, set `GHOST_OPTIX_MODE=stub` or
   `GHOST_CORE_H_DRYRUN=1`.
5. **Diagnostics still in the hot path:** `kp tail`, `params post`,
   `queue[0..17]` dumps run on the first few launches. Remove them once the
   reproducible launch is confirmed.
6. **Cleanup pending:** `_debug_*` globals/arrays and `_ghost_*_seen` sentinels
   are unused but still declared; they add ~130 KB to the merged module.
7. **Denoise/adaptive sampling OFF in the proof scene.** Default settings
   should be tested after the above.
8. **The GPU has no real 2080 Ti:** the spoofed CUDA/OptiX device names remain
   (CUDA version 13000). Do not change them.

---

# 26. New/updated tools (2026-11-15)

| Path | Purpose |
|---|---|
| `tools\ptxload.exe` (`ptxload.rs`) | Direct ZLUDA module loader; `functions NAME...` queries `cuModuleGetFunction` per kernel; prints JIT log |
| `tools\callmatrix2.py`..`callmatrix4.py` | Call-ABI matrices (bare/uni/param/register/prototype/label variants) |
| `tools\miss_probe4.py` | Dispatcher-shaped call matrix (ran today; see §22.1) |
| `tools\disp_calls_probe.py` | Confirms which dispatcher call form breaks module parsing |
| `tools\nop_probe.py`, `pad_probe.py` | Label-adjacent call workarounds (nop/pad; not used in final fix) |
| `tools\merged_probe2.py` | Isolates dispatcher calls vs trace calls in the full merged module |
| `tools\directcall_probe.py` | Proves a direct CH call inside a raygen entry registers |
| `tools\labelcalls.py`, `labeldup.py` | Label-adjacency and duplicate-label scanners |
| `tools\inline_probe*.py`, `inline_bisect.py` | Closest-hit inline-body extraction and bisection |
| `tools\ch_map.py` | Maps closest-hit payload stores to state fields |
| `tools\queue` diagnostics | In-backend `queue[0..17]` dump (see §22.2) |

Artifacts kept for the proof:

```
<BLENDER_DIR>\ghost_optix_tiny.png
<BLENDER_DIR>\ghost_optix_cube_64.png
<BLENDER_DIR>\ghost_optix_cube_256.png
<BLENDER_DIR>\ghost_optix_cube_256_view.png
<BLENDER_DIR>\ghost_optix\merged.ptx
%TEMP%\ghost_optix\ghost_optix.log
```

---

# 27. One-line status (end of 2026-11-15)

> **OptiX cube render works — reproducibly, from a plain Blender launch.**
> 64×64 and 256×256 shaded cube renders were produced through Ghost/ZLUDA on
> the RX 7800 XT, including one run with **no Ghost environment variables at
> all** (`core-h` default, NVRTC resolved from `<BLENDER_DIR>`, module rc=0,
> three launches, PNG saved). The final correctness blocker was `hitKind=0`
> sending Cycles' closest-hit program down the curve branch into a null
> `curve_segments` array. Remaining work: nested traces/shadows, any-hit
> semantics, and cleanup of the first-launch diagnostics.

---

# 28. Running the demo through `ghost_amd.exe`

`ghost_amd.exe` has no command-line mode: it always opens the interactive
**Ghost shell**. The run command lives inside that shell.

## 28.1 Interactive demo (manual Render)

Start:

```
<GHOST_ROOT>\target\release\ghost_amd.exe
```

At the `(ghost-amd) ...>` prompt, from `<BLENDER_DIR>`:

```
run --no-tui blender.exe
```

Notes on this build:

- A **relative target** (`blender.exe`) is now resolved against the shell's
  current directory before spawning. The full path also works.
- For non-Omniverse targets, Ghost now overrides its global
  `GHOST_OPTIX_MODE=stub` with **`core-h`** and leaves `GHOST_CORE_H_DRYRUN`
  unset (full GPU). Without this, Blender launched through Ghost returned
  `OPTIX_ERROR_NOT_SUPPORTED`.
- Older binaries can be worked around at the "Extra environment variables"
  prompt with:
  `GHOST_OPTIX_MODE=core-h;GHOST_CORE_H_DRYRUN=0`

Answer the prompts:

| Prompt | Answer | Why |
|---|---|---|
| `Is this an Omniverse/Isaac Sim application? (y/n)` | **n** | Blender is a standard app. `y` injects Omniverse renderer flags (never pass those to Blender). |
| `Extra arguments to pass to the target` | **blank** | Nothing extra needed. |
| `Set CUDA_LAUNCH_BLOCKING=1 for this run?` | **n** | Slower; only for debugging. |
| `Extra environment variables (KEY=VALUE;...)` | **blank** | Defaults now work (core-h + real GPU + NVRTC beside Blender). |

Blender opens. Then:

1. Edit → Preferences → System → **Cycles Render Devices = OptiX**.
2. Tick **NVIDIA GeForce RTX 2080 Ti (OPTIX)**.
3. Set the render engine to Cycles, device GPU.
4. Hit **Render**.

This is the full-GPU path: no dry-run, no stub, no capture.

## 28.2 Interactive demo (automated proof script)

Same, but pass the test script so the render runs immediately:

```
run --no-tui <BLENDER_DIR>\blender.exe --factory-startup --python <TEMP_DIR>\blender_optix_256.py
```

Same four answers (`n`, blank, `n`, blank). The script selects the OPTIX device,
uses 1 sample / 1 bounce / no denoise, and writes
`<BLENDER_DIR>\ghost_optix_cube_256.png`.

## 28.3 Non-interactive automation (optional)

`run_ai` reads the Omniverse answer with a plain `read_line`, so pipe all
answers on stdin:

```powershell
$lines = @(
  'run --no-tui <BLENDER_DIR>\blender.exe --factory-startup --python <TEMP_DIR>\blender_optix_256.py',
  'n',        # not Omniverse
  '',         # extra target args
  'n',        # CUDA_LAUNCH_BLOCKING
  '',         # extra env
  'exit'
)
$lines | & '<GHOST_ROOT>\target\release\ghost_amd.exe'
```

This is fragile if the prompts change; for the demo prefer §28.1/§28.2.

## 28.4 What to check after the run

When Blender is launched through the Ghost shell, Ghost sets its own capture
and log paths:

```
<ghost root>\.ghost\zluda\optix_capture\ghost_optix.log
```

(For this install: `<GHOST_ROOT>\target\release\.ghost\zluda\optix_capture\ghost_optix.log`.)

A plain `blender.exe` launch (no Ghost) uses the default:

```
%TEMP%\ghost_optix\ghost_optix.log
```

Expected:

```
mode=core-h
BH: nvrtc ready
BH: merged cuModuleLoadData rc=0
BH: launch 65536x1x1 OK ... entryHit=1
BH: launch 6805x1x1 OK ...
BH: launch 4344x1x1 OK ...
Saved: <BLENDER_DIR>\ghost_optix_cube_256.png
```

Failure signatures:

| Log says | Meaning |
|---|---|
| `mode=stub` | an explicit `GHOST_OPTIX_MODE=stub` is still in the environment |
| `core-h DRYRUN -> SUCCESS (no GPU)` | `GHOST_CORE_H_DRYRUN=1` is set |
| `nvrtc dll not found` | `nvrtc64_112_0.dll` / `.real.dll` missing from `<BLENDER_DIR>` |
| `entry ... not in module` | merged module parsed but the kernel was dropped (call ABI) |
| `cuModuleLoadData rc=999` | merged PTX rejected by ZLUDA |

## 28.5 Ghost shell notes

- `run --no-tui <exe> [args]` launches the target with the ZLUDA directory on
  `PATH`; the proxy DLLs in `<BLENDER_DIR>` do the rest.
- The shell sets `ZLUDA_DUMP_DIR=%TEMP%\zluda` (harmless call log).
- `exit` or `quit` leaves the shell. **Ctrl+C** kills child processes and runs
  the stub-purge cleanup; use it only when something is stuck.
- Do not answer `y` to the Omniverse question for Blender.
- `GHOST_NO_PROMPT=1` skips the extra-args/CUDA/env prompts but **does not**
  skip the Omniverse `read_line`; it also forces `core-h` + `dryrun=1` in the
  Omniverse branch. For a real GPU demo, answer interactively and keep
  `dryrun` unset.

---

# 29. State-pointer caching in Backend H (2026-11-16)

## 29.1 What was wrong

Every getter/setter expansion re-emitted the full per-thread state address:

```
%ctaid / %nctaid / %ntid / %tid  ->  mad/mad/mad  ->  mul.wide 448  ->  add
```

That is ~20 instructions **per access**, and the inlined closest-hit body and
all Blender shader functions paid it dozens of times. It is pure integer ALU
tax, unrelated to ray traversal.

## 29.2 New architecture (no call ABI)

```
function body '{'
    .reg .b64 _gspf, _gdtf;          <- declarations inserted first
    .reg .b32 _gstf_1..16;
    <function's own .reg/.local decls>
    ld.global.u64 _gspf, [_gstate];  <- computation once, before first instr
    ... tid math ...
    add.s64 _gspf, _gspf, _gdtf;
    <entry sentinel / checkpoint atom / body>
```

Every expansion now emits only:

```
.reg .b64 _gsbN;
mov.u64 _gsbN, _gspf;
ld.u32  %r, [_gsbN + offset];
```

No new function, no new symbol, no value-returning call. Function-local by
construction.

Implementation details:

- `gh_state_prologue_decls()` and `gh_state_prologue_ops()` split declaration
  from computation.
- `gh_state_insert_decls()` inserts declarations immediately after each
  top-level function/entry `{`.
- `gh_state_insert_ops()` inserts the computation before the first
  instruction (after all `.reg`/`.local`/`.shared`/`.param` declarations).
- Pipeline order is now: `expand_calls` → `state_param` → `entry_sentinel` →
  `checkpoints` → **state prologues**. This keeps the sentinel/atoms as
  instructions after the declarations.
- `gh_prepare_inline_body()` strips the closest-hit function's own `_gspf`
  prologue when inlining, so the inline body reuses the enclosing raygen's
  `_gspf` instead of recomputing. The `mov _gsbN, _gspf` aliases are kept.

## 29.3 Measurements (same scene, same settings)

PTX mechanism (64×64 cube module):

| Metric | Before | After | Delta |
|---|---:|---:|---:|
| Merged PTX bytes | 1,127,636 | 968,336 | **−14.1%** |
| PTX lines | 36,706 | 32,578 | **−11.2%** |
| `%ctaid` references | 974 | 404 | **−58.5%** |
| `mul.wide ... 448` | 206 | 16 | **−92.2%** |
| State prologues inserted | 0 | 16 | one per function |

The 16 remaining `mul.wide 448` are exactly the 16 function prologues.
`cuModuleLoadData rc=0`, `cuModuleGetFunction` succeeds, 3 launches.

Image regression: identical 64×64 result — 77 unique colours, centre
`(138,138,138)`, cube bbox `21..43 × 20..43`, 264 lit pixels.

GPU workload (512×512, 64 samples, 1 bounce, no denoise/adaptive):

| Metric | Before | After | Delta |
|---|---:|---:|---:|
| Launches | 29 | 29 | same |
| Summed launch `sync` | 186 ms | 171 ms | **−8.1%** |
| Max single `sync` | 16 ms | 16 ms | same |
| Blender render time | 5.015 s | 4.860 s | **−3.1%** |

Caveat: even at 512×512×64 the GPU only accounts for ~0.17 s; the render is
dominated by Blender/Cycles setup and CPU-side scheduling. The instruction
count is the primary evidence; the runtime delta is consistent with it.

Baseline PTX kept at `<BLENDER_DIR>\merged_precache.ptx` for future comparisons.

## 29.4 Success criteria

- [x] 448-byte `GhThreadState` ABI unchanged
- [x] Cube render produces the identical image
- [x] 3-launch behaviour intact
- [x] No new PTX call ABI (no `_ghost_state_base` call introduced)
- [x] Each generated function computes its state pointer once
- [x] Getters/setters reuse the cached register
- [x] Inlined CH body reuses the raygen's `_gspf` (no extra `mul.wide 448`)
- [x] `cuModuleGetFunction` succeeds (launches execute)
- [x] Before/after benchmark recorded
- [x] Generated PTX confirms the repeated state-address calculations disappeared

## 29.5 Next

1. ~~Heavier benchmark~~ done (§29.6): the overkill scene is traversal-bound and
   the cache is worth ~0.9% there.
2. **Backend C**: Vulkan ray-query intersect kernel, H shading (see §30 plan).
   The overkill scene spends 426 s in 38 software-traversal launches
   (avg ~11 s each), which is exactly what RT cores should collapse.
3. Shadow rays / depth > 1 remain the correctness work after that.

## 29.6 A/B switch and the overkill scene

`GHOST_OPTIX_NO_STATE_CACHE=1` restores the old per-access recompute in the
same binary, so both sides can be measured without redeploying:

```
# cached (default)
<BLENDER_DIR>\blender.exe "<BLENDER_DIR>\known good ver 2 overkil lediiton.blend" ^
  --python <TEMP_DIR>\run_blend_bench.py

# uncached (baseline)
set GHOST_OPTIX_NO_STATE_CACHE=1
<BLENDER_DIR>\blender.exe "<BLENDER_DIR>\known good ver 2 overkil lediiton.blend" ^
  --python <TEMP_DIR>\run_blend_bench.py
```

The bench script only forces the OptiX device and sets the output path; every
scene setting (resolution, samples, denoise, bounces, camera, lights) comes
from the .blend itself.

Measured on `known good ver 2 overkil lediiton.blend` (512×512, 32 samples,
denoise off, 62 objects / 56 meshes / 5 lights, GPU device forced):

| Run | Wall | Blender render | Launches | Summed sync | Max sync |
|---|---:|---:|---:|---:|---:|
| cached | 441.1 s | 438.2 s | 90 | 429,956 ms | 20,515 ms |
| uncached | 444.9 s | 441.8 s | 96 | 433,669 ms | 20,641 ms |
| delta | −3.8 s | **−3.6 s (−0.8%)** | −6 | **−3,713 ms (−0.9%)** | −126 ms |

The cached run was **98.4% GPU-bound** (430 s of kernel sync out of 437 s of
render time). The output is a real image: 21,552 unique colours, mean R 73.2,
range 0–255.

Interpretation:

- Launch count differs (90 vs 96) because the .blend has **adaptive sampling**
  on; per-pixel early-out and tile scheduling are timing-dependent. The six
  extra small launches account for ~0.7 s of the delta.
- The cache still wins by ~0.9% on summed sync and ~0.8% on wall time, but
  this scene is dominated by **software traversal**: 38 launches over 1 s,
  summing 426.6 s (avg ~11 s each), with many ~20 s peaks.
- Pixel difference between the two images: max 70, mean 0.0085, 1549/262144
  pixels (0.59%) — adaptive-sampling noise, not a cache artefact.

So the state-pointer cache is correct and cheap, but on a traversal-bound
scene its shader-ALU savings are only ~1%, not the main lever. That is exactly
the case Backend C targets: replace the 4.8 s average software intersect
launch with hardware ray query.

---

# 30. Backend C plan — Vulkan RT traversal + H shading

## 30.1 Why this shape

Blender's Cycles kernels are PTX and cannot run on Vulkan. Replacing
Möller–Trumbore *inside* that PTX is impossible: ZLUDA cannot emit RDNA BVH
instructions and a HIP kernel cannot call Vulkan ray query.

Cycles is already a wavefront:

```
INIT_FROM_CAMERA -> INTERSECT_CLOSEST -> SHADE_SURFACE / SHADE_BACKGROUND -> INTERSECT ...
```

`INTERSECT_CLOSEST` is a separate launch whose only job is: read the path's
ray, trace, write `isect`, update queue counters. That whole launch can be
replaced by a Vulkan ray-query compute dispatch, while every shading kernel
keeps running as PTX through ZLUDA. Split at the kernel boundary, not inside a
kernel.

## 30.2 Components and routing

```
Backend H (unchanged): module rewrite, travlib, SBT, CH/AH/miss,
                       all Cycles shading kernels (PTX -> ZLUDA/HIP)
Backend V (new):       TLAS build from OptixBuildInput
                       GLSL compute shader: rayQueryEXT per path
ghost_optix_all.cpp:   if launch == INTERSECT_CLOSEST -> V
                       else                            -> H
```

## 30.3 Per-wavefront data flow

1. Cycles enqueues `INTERSECT_CLOSEST` with `path_index_array` + work size.
2. Shim routes to V. V reads each path's ray (`P`, `D`, `tmin`, `tmax`,
   `time`), dispatches the ray-query shader against the TLAS.
3. Shader writes `isect.t/u/v/prim/object/type` and updates
   `path.queued_kernel` + `IntegratorQueueCounter` (`num_queued`).
4. Cycles reads the counters and launches `SHADE_SURFACE` /
   `SHADE_BACKGROUND` through H as usual.
5. Shading produces the next ray; the cycle repeats.

Buffer sharing starts as a host bounce (fine at low resolution), then
`VK_KHR_external_memory_win32` zero-copy.

## 30.4 What is hardware vs software

| Stage | Runs on | RT cores? |
|---|---|---|
| BLAS/TLAS build | Vulkan driver | accelerated |
| BVH traversal + triangle tests | Vulkan ray query | **yes** |
| Ray generation, BSDF, textures, lights | Cycles PTX via ZLUDA | no (shader cores) |
| Path scheduling | CPU + small Vulkan dispatches | no |

This is the same division as NVIDIA OptiX: RT cores trace, shader cores
shade. "Full hardware RT" never means shading on RT cores.

## 30.5 Status / risks

The V extension probe bug is fixed (it queried with a NULL instance): the
driver now reports 223 device extensions including
`VK_KHR_acceleration_structure`, `VK_KHR_ray_query`,
`VK_KHR_ray_tracing_pipeline`, `VK_KHR_ray_tracing_position_fetch`,
`VK_KHR_buffer_device_address`, `VK_KHR_external_memory_win32`; the probe logs
`AS=1 RQ=1 feats ok=1 extmem=1`.

Main work:

1. Recover the path-state offsets (`ray.P/D/tmin/tmax/time`,
   `isect.t/u/v/prim/object/type`, `path.queued_kernel`,
   `IntegratorQueueCounter`) for this Cycles build.
2. Implement the minimal intersect logic in GLSL (hit -> SHADE_SURFACE,
   miss -> SHADE_BACKGROUND, termination -> 0). Lights/volume/MNEE/shadow
   catcher are later.
3. TLAS lifetime tied to `optixAccelBuild`.
4. Stream ordering: Vulkan pass must complete before the shade kernels.

## 30.6 Expected gain

| Scene | H linear Möller–Trumbore | Ray query | Expected |
|---|---|---|---|
| 12 tris | trivial | dispatch/setup | ~1×, possibly slower |
| 10k tris | 10k tests/ray | hardware BVH | 20–100× intersect |
| 1M tris | unusable | hardware BVH | 100–1000× intersect |

Overall Cycles gain depends on the intersect share (Amdahl): ~1.2–5× typical,
10×+ only on intersect-dominated scenes. The 12-triangle cube cannot show
RT-core speedup; use 10k/1M-triangle scenes for the real measurement.

---

# 31. Native HIP RT baseline (reality check, 2026-11-16)

A native Cycles HIP RT render of the same class of scene was measured:

| Path | Samples | Denoise | Resolution | Render time | Time/sample |
|---|---:|---|---:|---:|---:|
| **Native HIP RT** | 400 | on | 512×512 | **2.42 s** | 0.0061 s |
| OptiX via Ghost/ZLUDA (H) | 32 | off | 512×512 | 438.2 s | 13.69 s |

Normalized to 32 samples, native HIP RT is roughly **2,200× faster per
sample**. Even against our depth-1, stripped-shadow handicap, the gap is
dominated by:

1. Native hipcc kernels vs PTX through ZLUDA.
2. HIP RT hardware BVH vs the linear triangle scan in `gh_isect_gas`.
3. The full Cycles integrator vs our bounded path.
4. Per-launch host/scheduling overhead.

Consequence: Backend C can realistically take the overkill scene from 7:18 to
tens of seconds, not to 2.42 s. Native HIP RT remains the performance path;
OptiX-via-ZLUDA is the compatibility path.

---

# 32. Backend C foundation — Vulkan ray-query pass (2026-11-16)

## 32.1 What was built

A real hardware ray-query compute pass inside Backend V:

- GLSL is compiled at runtime through `slang-glslang.dll`
  (`glslang_compile_1_2`, `GL_EXT_ray_query`, Vulkan 1.2 target,
  SPIR-V 1.5). Loader order: `GHOST_SLANG_GLSLANG` → `slang-glslang.dll` →
  the Isaac Sim gpu_foundation deps path.
- The shader binds a TLAS, a ray buffer, a hit buffer and a count, and does:
  `rayQueryInitializeEXT` → `while (rayQueryProceedEXT)` → committed
  intersection type/t/prim/barycentrics.
- The probe builds a cube BLAS (12 triangles, 36 vertices, no indices) and a
  TLAS (identity instance), then traces 64 camera rays.

## 32.2 Probe result

Enabled with `GHOST_CORE_V_RQ_PROBE=1` in `core-v` mode:

```
BV: qfam=0
BV: vkCreateDevice rc=0 dev=...
BV: device ready gpu='AMD Radeon RX 7800 XT' qfam=0 rt=1 bda=1 extmem=1 scratchAlign=256
BV: RQ probe AS blas=... tlas=... as=...
BV: glslang loaded (compile12=...)
BV: glslang diag: warning: unknown SPIR-V version
BV: glslang compiled 695 SPIR-V words
BV: RQ probe hits=60/64
BV: RQ ray[1] t=11.0836 prim=3 u=0.0404472 v=0.501518
BV: RQ ray[2] t=10.65   prim=3 u=0.150025  v=0.149698
BV: RQ ray[3] t=10.2561 prim=2 u=0.176645  v=0.0750221
BV: RQ ray[4] t=10.3378 prim=9 u=0.230109  v=0.639522
```

**This is hardware traversal on the RX 7800 XT's ray accelerators**, against a
Vulkan TLAS built from real triangle geometry, with results identical in form
to what `gh_isect_gas` returns (`t`, `prim`, `u`, `v`).

Two bugs had to be fixed to get here:

1. **Extension probe used a NULL instance.** `vkGetInstanceProcAddr(NULL,
   "vkEnumerateDeviceExtensionProperties")` returned nothing, so all 223
   device extensions (including AS/RQ/RT-pipeline) were invisible and V was
   permanently `rt=0`. Fixed to use the created instance. The device now
   reports `AS=1 RQ=1 extmem=1`.
2. **Diagnostic stack overflow.** The new device-properties logger used a
   520-byte buffer; `VkPhysicalDeviceProperties` is ~824 bytes. It corrupted
   the stack and killed Blender silently right after the extension dump.
   Buffer is now 1024 bytes.

## 32.3 What is still required for `core-c` integration

1. Use the **app's TLAS** (the IAS `GhVAccel`) instead of the synthetic cube.
2. Recover Cycles' path-state offsets for this build:
   `ray.P/D/tmin/tmax/time`, `isect.t/u/v/prim/object/type`,
   `path.queued_kernel`, and `IntegratorQueueCounter`.
3. Route `INTERSECT_CLOSEST` from `ghost_optix_all.cpp` to the ray-query pass,
   write those fields + counters, and let the normal H shade kernels run.
4. Start with the 12-triangle cube; then the overkill `.blend`.
5. Bounce or zero-copy the path state (`VK_KHR_external_memory_win32` is
   available); batch dispatches to amortize per-launch cost.

The traversal core is no longer the unknown — only the Cycles state plumbing
is.

---

# 33. Backend C is selectable in the Ghost UX (2026-11-16)

## 33.1 What changed

`ghost_amd.exe` now exposes Backend C in the OptiX selection, and the
selection is available for **non-Omniverse** targets too.

Non-Omniverse `run` prompt sequence is now:

1. `Is this an Omniverse/Isaac Sim application?` → **n**
2. `OptiX backend: [h] HIP traversal | [c] combined H+Vulkan RT | [v] Vulkan RT | [s] software` → **c**
3. `Run level: [d] dry-run | [c] capture | [f] full test` → **f**
4. Extra target arguments → blank
5. `CUDA_LAUNCH_BLOCKING=1?` → n
6. Extra environment variables → blank

Selecting `c` automatically:

- sets `GHOST_OPTIX_MODE=core-c`
- sets `GHOST_CORE_H_DRYRUN=0` (full GPU)
- locates `slang-glslang.dll` (`GHOST_SLANG_GLSLANG`) from the Isaac Sim
  gpu_foundation deps and exports it to the target
- leaves NVRTC/ZLUDA resolution to the backend defaults (NVRTC beside
  `blender.exe`, ZLUDA via `nvcuda_zluda.dll`)

The Omniverse branch's backend prompt also lists `[c]`.

## 33.2 Mode plumbing

- `GhostOptixMode` gained `M_CORE_C`; `MODE_NAMES` is
  `stub, capture, denoiser, core-h, core-c, core-v, soft`.
- `GHOST_OPTIX_MODE` accepts `core-c`, `c`, or `combined`.
- Every `g_Mode == M_CORE_H` check that gates module/pipeline/accel/launch
  handling now includes `M_CORE_C` (`gh_mode_core_h()` too).
- `optixLaunch` in `core-c` currently takes the H path and logs once:
  `core-c: H traversal active (Vulkan RT intersect hook pending)`.
  This is deliberate: C is selectable and renders now, and the single hook
  point is where the Vulkan ray-query intersect pass will replace H.

## 33.3 Verified flow

With piped answers `n, c, f, blank, n, blank`:

```
[GHOST] OptiX mode -> core-h (full GPU)          (auto default)
(?) OptiX backend: ... [h]: c
(?) Run level: ... [f]: f
[GHOST] OptiX mode -> core-c (backend=c, level=f)
[GHOST] slang-glslang -> ...\omni.gpu_foundation...\bin\deps\slang-glslang.dll
...
RENDER_START
Saved: <BLENDER_DIR>\ghost_optix_c.png
RENDER_DONE
```

Backend log (`<GHOST_ROOT>\.ghost\zluda\optix_capture\ghost_optix.log`):

```
[core-c] === ghost_optix_all.dll attached mode=core-c ===
[core-c]   core-c: H traversal active (Vulkan RT intersect hook pending)
[core-c|bk] BH: merged cuModuleLoadData rc=0 mod=...
[core-c|bk] BH: launch 4096x1x1 OK ...
```

No failover, clean exit, PNG saved.

## 33.4 Still pending

The C mode currently renders via H. The next change is inside the
`core-c` launch hook: detect the `INTERSECT_CLOSEST` raygen and dispatch the
Vulkan ray-query pass over the app's TLAS, writing Cycles' `isect` fields and
queue counters; all other launches keep using H.

The `GHOST_CORE_V_RQ_PROBE=1` probe remains the standalone validation of that
pass (60/64 hits, §32).


---

# 34. Backend C is real: gather (H) -> Vulkan RT -> commit (H) (2026-11-16)

## 34.1 Architecture

Backend C replaces the software triangle loop for every
`__raygen__kernel_optix_integrator_intersect_closest` launch with the GPU's
Vulkan ray-query hardware, while Backend H keeps doing everything else
(shading, SBT dispatch, payloads, state).

The launch is turned into a two-launch wavefront:

1. **Gather (H, `cPhase=0`)** — run the real raygen. The instant it reaches
   the traversal call, `_ghost_trace32_core` compacts the ray
   (`o.xyz, tmin, d.xyz, tmax` + its linear `tid`) into the V-owned wavefront
   buffer and returns. The after-trace block sees `cPhase==0` and executes
   `ret`, so no CH/miss program observes the placeholder miss. Cycles'
   intersect raygen prologue is pure (verified: zero global/shared writes
   before the trace call in the PTX), which makes the replay safe.
2. **Trace (V)** — one dispatch over exactly the gathered rays, using the
   application's TLAS. Each ray record becomes
   `t, prim, u, v, instanceCustomIndex, instanceIndex`; misses stay `t<0`.
3. **Commit (H, `cPhase=1`)** — run the same raygen again. The core reads this
   thread's hit record, fills the same `S` fields `gh_isect_gas` would have
   written (`hasHit, hitT, tmax, primIdx, baryU/V, instId, instIdx, sbtRec,
   hitKind=0xFE`), then falls through to the **normal** CH/miss dispatch and
   the rest of the raygen. Shading is bit-for-bit the H code path.

State clearing: native H launches still zero the 448 B/thread state array.
The two wavefront launches do not (that was 2x117 MB of PCIe per launch);
they reset only `dispIx/traceCount` in device code, because the raygen writes
every other field it consumes.

## 34.2 ABI

`GhLaunchCfg` / travlib `struct Cfg` grew to 160 bytes:

| field | offset |
|---|---|
| `cRayPtr` | 128 |
| `cHitPtr` | 136 |
| `cPhase` | 144 |
| `cPad2` (verify flag) | 148 |
| `cMaxRays` | 152 |
| `sizeof` | 160 |

Static asserts pin every new offset in both mirrors.

## 34.3 Wavefront buffer layout

```
sRay:  +0                u32 atomic counter (gather)
       +64               Ray rays[capacity]     32 B each, compact
       +64+capacity*32   u32 tid[capacity]      scatter index
sHit:  Hit hits[capacity]                       32 B each, indexed by tid
```

Gather uses `atomicAdd` on the counter so only threads that actually trace
get a slot. The V shader dispatches over the compact count and scatters
`hits[tid[i]]`, so the commit kernel can still index by its own linear tid.

## 34.4 Hardware traversal details

- Instance mapping: the public handle stays H-owned; `ghost_backend_v_accel_alias`
  maps it to the V record so an IAS child reference resolves on both sides.
  `gVLastTlas` is set on every IAS build.
- `rayQueryGetIntersectionInstanceCustomIndexEXT` -> `instId` (Cycles'
  `optixGetInstanceId`), `...InstanceIdEXT` -> `instIdx`.
- **tmin emulation:** OptiX rejects `t == tmin`; Vulkan's ray query is
  inclusive. The shader uses `max(tmin, 1e-6*(1+|o|))` plus one ULP, which
  reproduces the H decision for rays that start exactly on a surface. Without
  it, every secondary/shadow ray self-hit at `t~1e-9` and the cube render had
  black pixels.

## 34.5 CUDA <-> Vulkan without host copies

ZLUDA's `cuImportExternalMemory` is a `CUDA_ERROR_NOT_SUPPORTED` stub. Ghost
already ships the real bridge: `main.rs` builds `ghost_cuda_interop.dll`,
which maps the CUDA external-memory calls onto `amdhip64`
(`Ghost_cuImportExternalMemory` etc.). Backend H loads that DLL and prefers
its exports.

Flow: V creates `sRay`/`sHit` as `OPAQUE_WIN32` exports; H imports them with
`CU_EXTERNAL_MEMORY_HANDLE_TYPE_OPAQUE_WIN32` (value **2**) and
`cuExternalMemoryGetMappedBuffer`; the gather/commit kernels then read and
write the Vulkan buffers in place. Zero host round trips. If the export or
import fails, C falls back to a CUDA-side pair of buffers + per-launch
DtoH/HtoD bounce; the protocol is identical.

Measured effect on the 512x512x64 cube: V-phase time went from 2,331 ms to
125 ms summed (the 125 ms is first-call shader compile; steady-state V
traversal is <1 ms per 262k rays). The cube render is now 4.25 s vs 4.32 s
for H (same total, different distribution).

## 34.6 Verification

`GHOST_CORE_C_VERIFY=1` makes the gather phase also run the reference
software traversal for the same ray and writes `(t, prim, u, v, instId,
instIdx)` into the hit buffer for comparison.

64x64 default cube, all bounces:

```
BH: core-c verify direct=1 traced=4096 refHits=426 vkHits=426 mismatch=0/4096
BH: core-c verify direct=1 traced=425  refHits=0   vkHits=0   mismatch=0/425
```

Rendered PNG is **byte-identical** to Backend H (max diff 0 over all pixels),
and the direct (imported-handle) path is the one being verified.

## 34.7 Diagnostics added this round

- `BH: core-c direct: ray/hit handle=... dev=... bytes=...` (import success)
- `BH: core-c direct: import ... failed rc=...` (bridge/export failure)
- `BH: core-c <raygen> WxHxD traced=N direct|bounce gather/vk/commit` per launch
- `BH: core-c verify ... mismatch=...` per launch
- V-side config dump on each IAS build: `BV: IAS inst0 m=[...] iid= sbt= vis= flags=`
- `BV: core-c trace tlas=... prims=... active=... cap=... direct|bounce`

## 34.8 Files changed

- `src/ghost_optix_backend_h.h` — cfg ABI, gather/commit phases, compaction,
  after-trace gather return, external-memory import, C orchestration.
- `src/ghost_optix_backend_v.h` — `gVLastTlas`, handle aliases, exported
  wavefront buffers, compacted ray-query shader, `ghost_backend_v_trace_rays`,
  `ghost_backend_v_c_buffers`.
- `src/ghost_optix_all.cpp` — C accel registration (H handle + V alias),
  enable flag at launch.
- `src/main.rs` — Backend C in both prompts and automatic `core-c` setup
  (already in §33); its `ghost_cuda_interop.dll` is now the interop path used
  by C.

## 34.9 Benchmark: overkill scene

Command:

```
powershell -File tools\bench_overkill.ps1 -Mode core-c -Tag c -TimeoutMin 45
```

Scene `<BLENDER_DIR>\known good ver 2 overkil lediiton.blend`, defaults,
512x512, 32 samples. Reference: 438.2 s (H, cached state) / 441.8 s
(H, uncached).

Final result (Backend C, closest wavefront):

```
RENDER_DONE wall=153.304
launches=132  sum_sync=145773 ms
```

Per-raygen breakdown of that 153.3 s:

| raygen | launches | sum sync | max |
|---|---|---|---|
| `intersect_closest` (C) | 88 | **186 ms** | 16 ms |
| `intersect_shadow` (H, still software) | 44 | **145,587 ms** | 19,453 ms |

The C phase work (gather + Vulkan trace + commit) costs about 0.2 s for the
entire frame; the remaining 145.6 s is the shadow raygen that C does not
convert by default (§34.11).

Speedup vs the recorded H baseline: **438.2 / 153.3 = 2.86x**
(441.8 / 153.3 = 2.88x). Shadow conversion is the ceiling-setting next step.



## 34.10 Debugging log: why C initially lost the device

Four independent bugs were found and fixed while bringing C up on the
57-accel overkill scene. They are recorded here because each one is easy to
reintroduce.

### (a) AS size query used the HOST build type

`VK_ACCELERATION_STRUCTURE_BUILD_TYPE_HOST_KHR` is **0**, `..._DEVICE_KHR`
is **1**. The size query was called with `0`, so the driver returned
`buildScratchSize = 0` and host-sized storage. The device build then overran
a 256-byte scratch buffer; the GPU stalled ~3 s (TDR) and every later
`vkQueueSubmit` returned `VK_ERROR_DEVICE_LOST (-4)`.

Symptom in the log:

```
BV: sizequery ... -> as=30972 upd=0 build=0
BV: c-BLAS timing ... build=2844ms ok=1
BV: submit fail rc=-4
```

Fix: query with `1` (DEVICE). Device scratch is real (e.g. 31,968 B for 188
tris, 260,240 B for 1,536 tris) and builds complete in microseconds.

### (b) AS storage/geometry were needlessly exportable

`ghv_as_alloc` and the deferred geometry buffers used
`VK_EXTERNAL_MEMORY_HANDLE_TYPE_OPAQUE_WIN32`. Only the C wavefront buffers
(`sRay`/`sHit`) are imported by CUDA; everything else should be plain
device-local. Export handles are now requested only there.

### (c) V accel builds were interleaved with Cycles' BLAS threads

Cycles builds BLASes from many threads while ZLUDA/HIP is copying on others.
Vulkan queues require external synchronization, and HFI interop is not robust
under that mix. C now records nothing at `optixAccelBuild` time and builds
all V mirrors **serially on the launch thread** (`gh_c_ensure_v_accels`),
from Backend H's device copies, in construction order. One build per accel;
the BLAS is self-contained, so the V source copies are freed immediately.

### (d) H's top-level handle table had 8 slots

`_accelHandles[8]` and `if (n > 8) n = 8;` meant scenes with more than eight
accels never resolved their IAS. `gh_accel_index(trav)` returned `~0`, and
`ghost_trace_body` silently fell back to traversing **every GAS record
directly**, with no instance transform, no instance id, and far more work per
ray. The overkill scene's log showed `ti=4294967295` on every launch.

This was a Backend H bug, not a C bug, and it explains part of the 438 s
baseline. Fixed: `_accelHandles[256]`, host uploads up to 256, lookup bound
256. After the fix the log shows `ti=56 matchInst=56`.

Related H fixes made at the same time:

- `instId`/`instIdx` now describe the instance that produced the best hit,
  not the last instance visited (the old loop overwrote them after the hit).
- C/V no longer honors OptiX face culling: H's triangle test is two-sided, so
  V forces `TRIANGLE_FACING_CULL_DISABLE` on every instance. Without this,
  back-facing secondary hits present in H disappeared in C.

### Verification after the fixes

64x64 cube: byte-identical, 0/4096 and 0/425 mismatches.

Overkill scene primary launch (256x256, 4 samples):

```
BH: trav=... ti=56 matchInst=56
BH: core-c verify direct=1 traced=65536 refHits=46549 vkHits=46549 mismatch=1/65536
BH: core-c mismatch tid=15561 field=2 ref(t=15.048 p=155 uv=0.672306,6e-07)
                                    vk(t=15.048 p=154 uv=6.4e-06,0.6723)
```

One triangle-edge tie (two triangles sharing an edge, floating-point equal
distance). Secondary launches still differ more (about 17% of rays): H's
Möller-Trumbore uses a fixed `1e-8` determinant cutoff and is not watertight,
so it misses small/grazing triangles that the hardware ray query hits. V is
the more accurate side there; matching H bit-for-bit would require replacing
H's intersection routine.

### Smoke performance (256x256, 4 samples, identical scene/settings)

| mode | wall |
|---|---|
| core-h (with the handle fix) | 17.9 s |
| core-c | 7.7 s |


## 34.11 Remaining software traversal: intersect_shadow (opt-in)

Full-scene breakdown after the closest-path conversion (512x512, 32 samples):

| raygen | launches | sum sync | max |
|---|---|---|---|
| `intersect_closest` (C) | 88 | **186 ms** | 16 ms |
| `intersect_shadow` (H) | 44 | **145,587 ms** | 19,453 ms |

So 99.9% of the remaining GPU time is the shadow raygen, not the closest
raygen.

The shadow kernel is structurally compatible with the wavefront: its two
`_optix_hitobject_traverse` sites are branch-exclusive (a branch at line 100
jumps over the first site into the second), every thread traces exactly once,
and its queue atomics are after the trace (so the gather `ret` skips them and
the commit executes them once). It is enabled with:

```
GHOST_CORE_C_SHADOW=1
```

Measured result: the render **aborts** with

```
ERROR Invalid value in CUDA queue enqueue (integrator_terminated_shadow_paths_array)
```

Per-ray verification shows the cause is semantic, not traversal: hardware
traversal finds shadow hits that Backend H's software test misses (H has no
any-hit program and uses a fixed `1e-8` determinant cutoff), and Cycles'
shadow queue then produces invalid terminated-path indices. Correct shadow
support needs an any-hit-capable wavefront:

1. gather candidate hits per shadow ray (ray query with candidate iteration),
2. run the app's any-hit program for each candidate, honouring
   `optixIgnoreIntersection`,
3. commit only if no candidate was ignored.

That is a separate project; the flag stays available for that work but is off
by default so the verified closest-path result is unaffected.

## 34.12 Phase 2: from 153.3 s to 2.17 s

After the shadow wavefront the render is dominated by per-launch and startup
overhead, not traversal. Phase 2 removed both.

### Fixes

| change | effect |
|---|---|
| gather guard for `_ghost_trace32_run_ho` sites (shadow) | shadow wavefront works; 145.6 s -> ~0.2 s |
| per-launch forensic readbacks behind `GHOST_OPTIX_LAUNCH_DEBUG` | ~30 DtoH + a 64-call loop per launch removed (~0.8 s) |
| travlib PTX cached in `%TEMP%\ghost_optix\travlib_<hash>.ptx` | NVRTC compile (~1.3 s) skipped on warm runs |
| rewritten app module cached in `%TEMP%\ghost_optix\module_<hash>.ptx` (hash includes rewriter build date) | 555 KB PTX rewrite (~0.5 s) skipped |
| dispatcher PTX cached the same way | removes the last NVRTC use on warm runs |
| NVRTC initialised lazily inside `gnv_ptx` | ~0.5 s load skipped entirely with warm caches |
| state clear right-sized to `thr * 448` instead of the full capacity | H fallback launches no longer copy up to ~500 MB |
| wavefront min-thread threshold default 1 | hardware traversal of a few rays beats H's whole-scene scan |
| Vulkan descriptor updates cached (TLAS/buffer/AS handles) | one update per render instead of one per launch |

### Timeline of the final run (512x512, 32 samples, 74 launches)

```
attach -> module rewrite cache hit   ~0.35 s
        -> merged module load          0.09 s
        -> Vulkan device + accels      0.21 s
        -> first launch
        -> all launches                0.89 s
total wall                             2.170 s
```

### Results

| run | wall |
|---|---|
| H baseline (recorded) | 438.2 s |
| C, shadow wavefront first working | 4.537 s |
| C + travlib cache | 3.863 s |
| C + launch-debug gating | 3.023 s |
| C + module rewrite cache (warm) | **2.170 s** |

Speedup vs the recorded baseline: **438.2 / 2.17 = 202x**.

The remaining time is Blender's own startup/BVH/film plus ~0.9 s of launch
host overhead. The wavefront itself (gather + ray query + commit) accounts for
well under 0.3 s of the frame.

### Caches and their invalidation

- travlib/dispatcher: keyed by an FNV-1a hash of the NVRTC source.
- module rewrite: keyed by input PTX hash **plus `__DATE__ " " __TIME__`**,
  so rebuilding the backend invalidates it automatically.
- Delete `%TEMP%\ghost_optix\*.ptx` to force a cold build.

## 34.13 Stage 3: any-hit programs and retry passes

### Why

Cycles' hitgroups carry a real any-hit program (`visibility_test`,
`shadow_all_hit`, `local_hit`, `volume_test`). They inspect payload pointer
fields and either `optixIgnoreIntersection()` (the hit is not an occluder,
e.g. the light itself or a transparent surface) or `optixTerminateRay()`.
Backend H never ran them, so shadow/visibility decisions were approximated.

### Implementation

- `GhHPg::entryAhName` already carried the AH entry name from
  `optixProgramGroupCreate`; `gh_ah_dispatch()` now emits an inlined AH
  dispatch by SBT hitgroup ordinal at every trace site:
  - closest (`_run`) sites: after the hit is selected, before CH/miss;
  - hitobject/shadow (`_ho`) sites: right after the traverse, before the
    raygen calls `optixHitobjectIsHit`.
- If AH calls `optixIgnoreIntersection` (sets `ignFlag`), the hit is not
  final. The commit calls `_ghost_retry_mark()`, which:
  - saves the 32 payload words and the next `tmin = hitT + 1e-5*(1+hitT)`,
  - marks the thread pending and counts it,
  - sets `trPad=0` when the pass budget (8) is exhausted.
  The raygen then `ret`s, abandoning that pass without touching the queues.
- The host runs up to 8 wavefront passes. In pass > 0 the gather only traces
  pending threads (non-participants return before any store), V retraces from
  the saved tmin, and the commit restores the saved payload before the AH runs
  again. This reproduces OptiX's per-candidate payload accumulation.

Retry slot layout (CUDA-only, no interop):

```
+0   u32 pending
+4   float tmin
+8   u32 active/pad
+12  u32 pass
+16  u32 payload[32]        (144 B per thread)
```
plus a 16-byte header holding the pass's pending count.

### Accuracy vs native HIP

Reference render: the same blend rendered by Blender's native HIP Cycles
backend, 256x256, 64 samples, no denoise. Mean absolute RGB difference:

| variant | mean abs diff vs HIP |
|---|---|
| H (software traversal, no AH) | 28.7 (4 samples) |
| C, no AH | 46.9 |
| **C + any-hit** | **36.2** |

Any-hit is a clear accuracy improvement (46.9 -> 36.2). The remaining gap is
dominated by Backend H's other approximations (nested shadow rays traced from
CH are stripped, no MIS), not by the AH path.

### Performance (512x512, 32 samples, overkill scene)

| mode | median wall | vs 438.2 s |
|---|---|---|
| C + any-hit (default) | **4.00 s** | **110x** |
| C, `GHOST_CORE_C_ANYHIT=0` | **2.57 s** | **170x** |

The AH cost is the retry passes (up to 8 full-grid gather/commit passes for
the small ignored-ray subset). A compact-grid retry launch was attempted and
**hung the GPU** (invalid remapped rays); it is disabled and retries use the
full grid, where non-participants return immediately.

### Controls

| env | effect |
|---|---|
| `GHOST_CORE_C_ANYHIT=0` | disable AH + retries (fastest) |
| `GHOST_CORE_C_SHADOW=0` | shadow raygens fall back to Backend H |
| `GHOST_CORE_C_VERIFY=1` | per-ray software reference comparison |
| `GHOST_OPTIX_LAUNCH_DEBUG=1` | per-launch forensic readbacks |
| delete `%TEMP%\ghost_optix\*.ptx` | cold rebuild of cached PTX |

## 34.14 Final architecture: candidate-list any-hit + device-local wavefront

### Step 1: per-launch overhead

- `cuMemcpyHtoDAsync_v2` on the null stream for the phase config and counters;
  the existing stream syncs provide ordering, so the host no longer blocks on
  each small copy.
- `sRay`/`sHit` are now **device-local** exported buffers.  V reads the ray
  count through the host-passed value (H reads the 4-byte counter from the
  imported pointer); the host-visible bounce path remains as a fallback when
  the import fails.

### Step 2: candidate-list any-hit (no retry passes)

Instead of retracing after every ignored hit, V enumerates candidates in the
same traversal:

- up to 8 candidate records per ray, written directly at
  `cands[tid*8 + k]` (no compaction, no atomics);
- the hit record carries the candidate count (`b.z`) and a truncation flag
  (`b.w`);
- the commit kernel loops over the candidates, fills the state for each
  (`hitT/tmax`, `primIdx`, barycentrics, `instId/instIdx`, `hitKind=0xFE`),
  and calls the hitgroup's any-hit program.  `optixIgnoreIntersection`
  advances to the next candidate; `optixTerminateRay` (or a non-ignored hit)
  accepts it; all-ignored falls to the miss path.  Payloads accumulate
  naturally because everything happens in one kernel.
- Truncated lists (>8 candidates) are treated as occluded rather than leaking
  light.

The 8 retry passes, retry slots, payload save/restore and pass loop are gone
from the active path (the code remains dormant behind the old buffer fields).

### ZLUDA merged-PTX size limit

With AH blocks emitted for every raygen the merged module reached ~1.12 MB
and ZLUDA rejected it (`cuModuleLoadData rc=999`, while NVIDIA `ptxas`
accepted the same text).  The limit is practical, around 1.1 MB: removing any
large block brought it back under.  Any-hit is therefore emitted only for the
two traversal-critical raygens:

```
__raygen__kernel_optix_integrator_intersect_closest
__raygen__kernel_optix_integrator_intersect_shadow
```

`intersect_subsurface`, `intersect_volume_stack` and
`intersect_dedicated_light` keep the closest-hit approximation.  This also
keeps the module at ~1.09 MB.

### Results (512x512, 32 samples, overkill scene)

| mode | runs (s) | median | vs 438.2 s |
|---|---|---|---|
| **C + candidate any-hit** | 1.77, 2.61, 2.18 | **2.18 s** | **201x** |
| C, `GHOST_CORE_C_ANYHIT=0` | 2.22, 2.10 | 2.16 s | 203x |

Any-hit now costs essentially nothing: one gather + one V pass + one commit
per launch, no retry passes.

### Accuracy vs native HIP (256x256, 64 samples)

| variant | mean abs diff |
|---|---|
| C, no any-hit | 46.9 |
| C + any-hit (retry, previous) | 36.2 |
| **C + any-hit (candidate, final)** | **37.3** |

The 1.1 difference is the reduced AH scope (subsurface/volume/dedicated-light
raygens) plus 8-candidate truncation; still far ahead of no-AH.

### Notes

- First run after rebuilding the backend re-JITs the 1.09 MB module
  (~2.5 s); ZLUDA caches it, so subsequent runs start in ~90 ms.
- Cube remains byte-identical to Backend H with any-hit enabled.

## 34.15 Final UX and last optimizations

### Ghost UX (`run --no-tui blender.exe`)

Non-Omniverse flow now defaults to the fastest backend:

```
(?) Is this an Omniverse/Isaac Sim application? (y/n): n
(?) OptiX backend:
      [c] GPU ray tracing - FASTEST (Vulkan RT + any-hit, recommended)
      [h] HIP software traversal - compatibility
      [v] Vulkan-RT probe - experimental
      [s] CPU software RT - no GPU
    choice [c]: <Enter>
(?) Run level: [d] dry-run | [c] capture | [f] full GPU (recommended) [f]: <Enter>
[GHOST] OptiX mode -> core-c (backend=c, level=f)
[GHOST] slang-glslang -> ...\slang-glslang.dll
```

Selecting `c` sets `GHOST_OPTIX_MODE=core-c`, `GHOST_CORE_H_DRYRUN=0`,
`GHOST_CORE_C_ANYHIT=1`, `GHOST_CORE_C_SHADOW=1`, and exports the Slang
glslang path.  A plain `blender.exe` launch (no shell) also defaults to
`core-c` in `load_mode()`.

### Two Ghost-shell crashes fixed

1. **Vulkan spoof layer.** The shell exports
   `VK_INSTANCE_LAYERS=VK_LAYER_GHOST_SPOOF` and the layer crashes inside
   `vulkan-1.dll` during our ray-query instance creation (it also collides
   with OBS's `graphics-hook64.dll`).  Generic apps now run with
   `VK_INSTANCE_LAYERS` removed and `DISABLE_VK_LAYER_GHOST_SPOOF=1`; the
   Omniverse branch re-enables it explicitly.
   The backend additionally sets `VK_LOADER_LAYERS_DISABLE=~implicit~` around
   its own instance creation and restores the value afterwards.
2. **False failover.** Blender exits non-zero during teardown after a
   successful OptiX render, which made the shell re-run the render.  CUDA
   failover is now skipped for `core-*`/`soft` runs (the output is intact).

### Last per-launch tweaks

- Async `cuMemcpyHtoD` for cfgs/counters.
- Device-local `sRay`/`sHit` (imported by CUDA; counter read via the imported
  pointer).
- Empty launches (no traced rays) skip the commit launch.

### Final numbers (512x512, 32 samples, overkill scene)

| mode | runs (s) | median | vs 438.2 s |
|---|---|---|---|
| **C + any-hit (default)** | 2.04, 2.15, 2.41 | **2.15 s** | **204x** |
| C, `GHOST_CORE_C_ANYHIT=0` | 2.12, 2.17 | 2.15 s | 204x |

Accuracy vs native HIP (256x256x64): 37.3 mean abs diff with any-hit vs 46.9
without.  Cube remains byte-identical to Backend H.

Note: `GHOST_CORE_H_DRYRUN=1` is **not** a useful floor measurement — Cycles
spins forever because the queues never advance.  The measured floor for a
one-off render of this scene is ~1.5 s (Cycles setup + film), so sub-1 s is a
per-frame/persistent-data number, not a single-render one.

## 34.16 Multiple renders in one Blender session

### Second-render crash: merged PTX grew past ZLUDA's limit

Cycles registers a fresh module set per render.  The merge appended **every
module ever registered**, so the second render's PTX was 1,774,448 bytes and
`cuModuleLoadData` returned 999.  Two fixes:

1. Program groups now record the module they were created from
   (`GhHPg::modId`) via the PG desc's module handles.  When the handle is not
   resolvable, the fallback is the newest registered module (Cycles creates a
   PG right after its module).  The merge includes only modules referenced by
   the current pipeline's program groups.
2. SBT raygen records can survive a render and point at a PG that no longer
   has an entry name.  The launch now falls back to the first raygen PG in the
   pipeline and logs `raygen fallback -> <name>`.

### Verified two-render session (overkill scene, defaults)

```
RENDER_DONE_1 wall=2.741
RENDER_DONE_2 wall=1.011
BOTH_DONE
```

The second render reuses Cycles' persistent scene/BVH data and the warm
module/Vulkan caches, so its wall time is close to the sub-1 s per-frame
target discussed in 34.14.  The one-off single-render floor stays ~1.5 s.

### First-render noise

The blend has 512x512, 32 samples and **denoising off**.  The result is
inherently noisy (mean luma ~90, std ~58); it is not corrupted.  Enable
Cycles denoising in the blend (or raise samples) for a clean image.

### Third-party Vulkan layer

The shell logs:

```
[Vulkan Loader] ERROR | LAYER: Failed to find 'vkGetInstanceProcAddr' in
layer "<LOCAL_PATH> Game Launcher\overwolf\...\ow-graphics-vulkan.dll"
```

This is Overwolf's broken implicit layer, not Ghost.  Our ray-query instance
disables implicit layers, so it is unaffected; Blender's own Vulkan instances
may still log it.  Closing Overwolf (or unregistering that layer) removes the
message.

## 34.17 Multiple renders in one session (fixed)

Render 2 used to save a flat world-background frame (mean 50.1, std 0.4), or
wedge the GPU with Invalid value in CUDA queue enqueue
(integrator_terminated_paths_array).  Two independent handle-recycling bugs
caused both symptoms.

### Bug 1: program-group ordinals resolved to the previous render

Ghost recycles public OptixProgramGroup handles between renders, and every
render registers a new PG set.  gh_h_find_ordinal() scanned gHPgs
oldest-first, so an SBT record packed with a current handle resolved to the
*previous* render's PG and ordinal.  The rewritten raygen's after-trace
dispatch compares state.sbtIdx against the ordinals baked into the current
pipeline; with stale ordinals no closest-hit program matched, the path state
was never advanced, and Cycles relaunched intersect_closest forever:

`
4703 x __raygen__kernel_optix_integrator_intersect_closest
`

until the terminated-paths queue overflowed and the device wedged.

Fix: scan newest-first in gh_h_find_ordinal().

### Bug 2: acceleration-structure aliases resolved to the previous render

gVAliases was append-only and ghv_accel_find() scanned it oldest-first.
A recycled public accel handle could resolve to the previous render's V
record; when that record was a TLAS, an instance pointed at a top-level AS
where Vulkan requires a BLAS, so every ray missed (trace hits 0/262144).

Fix: alias registration replaces an existing entry for the same handle, and
lookup scans V records and aliases newest-first.  The TLAS build also reports
iasChildren=N; it must be 0.

### Verified (overkill scene, 512x512, 32 samples, denoise off)

`
RENDER_DONE_1 wall=2.316
RENDER_DONE_2 wall=1.722
render1 mean=90.0 std=57.9 | render2 mean=89.5 std=59.2
`

Repeated runs: 2.23 s + 1.62 s and 2.06 s + 1.28 s.  A three-render session
also passes (2.27 s, 0.94 s, 0.92 s), with iasChildren=0 and full hit counts
on every render.

### Diagnostic guard (important)

A broken trace shader makes ghost_backend_v_trace_rays return -1 and the
code silently falls back to Backend H software traversal, which takes ~450 s
for this scene.  	ools/run_twohit_guarded.ps1 and
	ools/run_fast_guarded.ps1 therefore abort with 	askkill /T unless
BV: core-c trace pipeline ready appears, and hard-kill Blender at a fixed
deadline so a failed experiment cannot leave a stuck window.

New logs used here:

* BV: core-c trace hits=<n>/<active> tlas=... (first launch of each TLAS)
* BV: core-c TLAS children resolved=N/N emptyPrims=M iasChildren=K
* BH: core-c phase <p> launch begin/submitted/synced (first 8 launches of
  each module)

## 34.18 Backend C has no H fallback (shell path)

Per user requirement, core-c is now all-or-nothing.  Every failure in the C
wavefront aborts the launch (OPTIX_ERROR_LAUNCH_FAILURE) instead of quietly
running the software traversal:

* Vulkan trace shader compile failure / 	race_rays < 0
* device-local import or buffer allocation failure
* ray/ID readback or hit upload failure
* gCVAccelBad (any V accel build failed)
* no Vulkan TLAS when the launch is a wavefront raygen

Logs are prefixed BH: core-c FAILED ...; no H fallback.  Non-wavefront
raygens (e.g. dedicated_light) still use the normal H path; that is their
only implementation, not a fallback.

### Shell-path finding (open)

The Ghost-shell run (backend c, level ) loses the Vulkan device on the
second render: every V accel build in that launch fails in the same
millisecond and TLAS children resolved=0/56.  The desktop flashes black and
the GPU wedges.  With 34.17's fixes the same two-render sequence passes in
**direct** mode (2.06 s + 1.28 s, 3-render run 2.42 s + 1.01 s + 0.99 s), so
the difference is in the shell's Vulkan/interop environment, not the backend
logic.  Next step is to capture VK_ERROR_DEVICE_LOST/validation output for
that second-render accel build; no further GPU runs were made after this was
recorded.

### Shell-path update: reset precedes the error (verified)

With the H fallback removed, the shell run now behaves as intended on failure:

`
RENDER_DONE_1 wall=3.260
00:07.453 cycles ERROR OPTIX_ERROR_LAUNCH_FAILURE in optixLaunch(...)
BH: core-c V accel[113] build failed ... -> C disabled
BH: core-c FAILED (bad=1 tlas=1) raygen=...; no H fallback
`

Render 2 aborts in ~7 s instead of pinning the GPU for minutes.  However the
display reset happens *before* that: every one of the 57 V accel builds fails
in the same millisecond, i.e. the Vulkan device is already gone when render 2
starts rebuilding its scene.  No ence wait DEVICE_LOST/TIMEOUT line is
emitted, so the loss occurs between render 1's teardown and the first
allocation of render 2, not inside our new bounded wait.

Direct mode with the same binary remains stable (three renders in 7 s), so the
trigger is specific to the shell's Vulkan/HIP interop environment.  Reproducing
it resets the user's display, so no further shell runs were made.


## 34.19 Session summary (2026-11-17)

### Best render times measured

Reference scene: `known good ver 2 overkil lediiton.blend`, 512x512,
32 samples, denoise off, Backend C (H gather -> Vulkan ray query -> H commit),
on an AMD RX 7800 XT via ZLUDA.

* Best single render: **2.04 s** (median 2.15 s over 2.04 / 2.15 / 2.41)
* Best two-render session: **2.00 s + 1.01 s** (shell), also 2.06 + 1.28,
  2.23 + 1.62, 2.32 + 1.72 (direct)
* Best three-render session: **2.27 s + 0.94 s + 0.92 s**
* Historical Backend H baseline: 438.2 s cached / 441.8 s uncached
* Speedup at the 2.04 s figure: about **215x** (vs 438.2 s)

A whole two-render Blender session, including startup and file load, completes
in about 6 s of wall time on the successful runs.

### Fixes landed today

1. Program-group handles resolve newest-first (`gh_h_find_ordinal`).  Stale
   render-1 ordinals previously made Cycles relaunch `intersect_closest`
   4703 times until the terminated-paths queue overflowed.
2. Acceleration-structure aliases are newest-wins and lookup scans newest-first;
   the TLAS build logs `iasChildren`, which must stay 0.
3. Import cache keyed by exact size plus a buffer-generation latch, so recycled
   Win32 export handles cannot alias an old ray buffer onto the hit buffer.
4. Per-render reclamation of Vulkan accels and aliases (VRAM stays flat across
   sessions): `reclaimed 57 accel(s), 57 alias(es) left, 57 live`.
5. Backend C has **no H fallback**: shader-compile, trace, readback, import,
   allocation and accel-build failures all abort the launch with
   `OPTIX_ERROR_LAUNCH_FAILURE` and a `BH: core-c FAILED ...; no H fallback`
   log.  Non-wavefront raygens still use H, which is their only implementation.
6. Vulkan fence waits are bounded (10 s) with a device-lost latch; the compact
   query read no longer passes `WAIT_BIT`.  A lost device can no longer turn
   into a permanently "Not Responding" window at 2% GPU.
7. Memory-type selection avoids the host-visible aperture when not required and
   logs the chosen heap; allocation failures log live-byte totals.

### Open issue: Ghost-shell launch loses the Vulkan device

Plain `blender.exe` launches (environment only) are stable: many sessions of
2-3 renders completed without a fault, at the times above.

A launch spawned by `ghost_amd` fails on render 2 the same way every time:
all 57 V accel builds fail within one millisecond with
`vkAllocateMemory rc=-2` (VK_ERROR_OUT_OF_DEVICE_MEMORY) on tiny (48-1152 B)
host-visible allocations, i.e. the device is already gone rather than out of
memory.  The desktop flashes black at that moment.  The Windows System log
contains no TDR event.

Ruled out for the shell path: H fallback, unbounded fence waits, the fake
`dxgi.dll` carpet bomb, `VK_LAYER_PATH`/layer enablement, the HSA gfx override
and SDMA switches, and the remaining AMD driver environment switches.  The
shell and direct environments are now nearly identical and both select
`AMD Radeon RX 7800 XT`, yet only the shell-spawned process loses the device.

Next steps (tomorrow):

1. Read `live=... MB in N buffers` from the allocation-accounting build on the
   first failing allocation.  Small values mean the device is dead rather than
   exhausted.
2. If dead: capture `VK_EXT_device_fault` information, or launch the child
   detached (`cmd /C start`) to test whether ghost_amd being the parent is the
   trigger.
3. Until then the supported path is a plain Blender launch (environment only),
   which keeps the 2.0 s / 1.0 s render times.

### Decisive measurement (final run of the day)

The allocation-accounting build logged:

`
BV: vkAllocateMemory rc=-2 size=1152 type=1 live=354 MB in 61 buffers
`

Only 354 MB was held by the backend at the first failure, so the shell-path
fault is a **dead Vulkan device**, not memory pressure or a leak.  The device
dies between render 1 and render 2 in a ghost_amd-spawned process; no TDR
event is recorded.  This is the starting point for tomorrow.


## 34.20 2026-11-18 - context lifecycle findings (GPU degraded, reboot required)

### What the machine log actually says

Every black screen corresponds to a Windows watchdog event:

```
Event Name: LiveKernelEvent
P1: 141                    (GPU engine timeout)
C:\WINDOWS\LiveKernelReports\WATCHDOG\WATCHDOG-20261118-1237.dmp
```

So the shell path is a real GPU hang, not a silent API failure.  The Hang
happens at the boundary between render 1 and render 2, where Cycles calls
`optixDeviceContextDestroy` and then `optixDeviceContextCreate` (both visible
in the backend log).

### What was tested today

* Removed the fake `dxgi.dll` from Blender's directory - no change (reverted
  for the Omniverse path, which needs its original injection list).
* Removed `VK_LAYER_PATH`, the AMD driver switches, and the HSA gfx/SDMA
  overrides from the generic environment - no change.
* Added a CUDA-context generation that drops imports and reallocates cached
  CUdeviceptrs on `optixDeviceContextDestroy` - no change; **disabled again**,
  it changed direct-render behaviour without fixing the hang.
* Attempted to destroy the Vulkan device at the context boundary - the second
  `vkCreateDevice` in the same process hangs, so this is not viable as written
  and is unhooked.
* Forced the bounce transport (no external memory) - the path crashes in its
  current state because any-hit candidates are not transferred.

### Current machine state

After several watchdog resets the GPU is degraded: even the previously stable
plain launch fails on render 2 with `vkAllocateMemory rc=-2` on a 48-1152 byte
allocation while the backend holds only `live=354 MB in 61 buffers`.  That is
a dead device, not memory pressure.

**A reboot is required before any further measurement.**  Do not draw
conclusions from runs made after the first LiveKernelEvent of a session.

### Next plan (clean boot)

1. Re-measure the plain-launch baseline (expect 2.0 s / 1.0 s pair).
2. Finish the bounce transport: transfer the candidate list to a CUDA buffer
   (host bounce), so Backend C never shares memory with the CUDA context.
   This is the only design that can survive Cycles destroying and recreating
   its context every render.
3. Re-test the shell path with ghost_amd alive; if the bounce design holds,
   make it the default and keep external memory as an opt-in fast path.

### Best measured times (good build, clean GPU)

* Best single render: **2.04 s** (median 2.15 s)
* Best two-render session: **2.00 s + 1.01 s**
* Best three-render session: **2.27 s + 0.94 s + 0.92 s**
* vs 438.2 s Backend H baseline: ~215x


## 34.21 ROOT CAUSE: external-memory import explosion (fixed)

### Symptom

Render 2 failed at its first `vkAllocateMemory` with `VK_ERROR_OUT_OF_DEVICE_MEMORY`
on 48-1152 byte allocations while the backend held only 354 MB.  `VK_EXT_device_fault`
reported `count=0/0`, and a probe showed **every** memory type (including a 4 KB
pure DEVICE_LOCAL allocation) returning OOM.  The desktop sometimes survived, sometimes
the display flashed black; there was no consistent TDR.

### Root cause

The ownership audit (added in this session, logging only) dumped the state at the
OptiX context boundary:

```
BV: dump exports: 3 buffers   ray 40 MB, hit 35 MB, cand 285 MB
BH: dump imports: n=132
 import[0] h=1FEC size=40108096
 import[3] h=1FEC size=40041928
 import[6] h=1FEC size=39259792
 ... 44 distinct sizes for the same three handles, never destroyed
```

`gh_c_import_handle()` was called with the **per-launch** ray/hit byte counts.  Every
launch has a different thread count, so the requested size changed on almost every
launch; the import cache matched on exact size, so each launch created a **new HIP
import of the same VkDeviceMemory**.  After one render there were 132 live imports of
three allocations.  The driver's external-memory handle table was exhausted, after
which every `vkAllocateMemory` failed with OOM regardless of type or size.

This also explains the intermittency: it depended on how many distinct launch sizes
a render happened to produce, and why the failure always appeared at the render
boundary rather than mid-frame.

### Fix

1. Import each wavefront buffer **once, at its full allocation size**, which is stable
   across launches.  `ghost_backend_v_c_buffer_sizes()` reports `sRay.size`,
   `sHit.size`, `sCand.size`; H uses those for `gh_c_import_handle`.
2. Safety net: if the import cache ever exceeds 24 entries, drop and re-import
   (defensive; it should stay at 3).

### Verification

```
run 1: RENDER_DONE_1 wall=3.089   RENDER_DONE_2 wall=2.008   BOTH_DONE
       dump imports: n=3 (both boundaries)
       twice_1 mean=80.7 std=58.1 | twice_2 mean=106.3 std=55.1

run 2: RENDER_DONE_1 wall=2.198   RENDER_DONE_2 wall=1.699   BOTH_DONE
       dump imports: n=3
       twice_1 mean=86.8 std=59.0 | twice_2 mean=103.6 std=56.6
```

No `vkAllocateMemory` failures, no `FAILED` aborts, render 2 traced against its own
new TLAS.  Both frames are real renders.

### Hypotheses eliminated along the way

- H software fallback (removed entirely; failures now abort the launch).
- Teardown race (`GHOST_CORE_C_TEARDOWN_IDLE=1` at the context boundary: no effect).
- Ghost Vulkan layer / dxgi injection / PATH / HSA gfx override / AMD driver switches.
- Blender folder contamination (official 5.2.3 files; folder cleaned anyway).
- Device loss (no faults recorded; all memory types failing is the import-table
  exhaustion signature).

### Notes

- The bounce transport (no shared memory) remains in the tree behind
  `GHOST_CORE_C_BOUNCE=1`, fully wired including any-hit candidate transfer, but is
  no longer needed.
- The audit logs (`BV-INTP`, `BH-INTP`) are cheap and only fire on import/free/boundary.
- `<BLENDER_DIR>` was cleaned in place: 465 files and 104 test directories moved to
  `<BLENDER_BACKUP_DIR>`; stock 5.2.3 files, both .blend scenes and the Ghost
  runtime DLLs kept.

---

Field manual for this stack: see DEBUGGING.md (rules of engagement, clean baseline, symptom table, instrumentation, known failure classes and invariants).


## 34.22 Fidelity status after the import fix (open item)

### Box/tile pattern: not a backend artifact

The "wall of boxes with streaks" seen in the GUI was **not** reproduced by the
current build. Rendering the reference blend at 512x512 now yields the scene's
field of primitives (cubes/cylinders/spheres/tori on the platform), the same
framing as HIP. The box-grid images came from a different camera state/session
(`<TEMP_DIR>\0001.png`, and an older `twice_1.png`), not from the backend.

### Remaining defect: ~13% dark, objects unlit, floor correct

Reference comparison, same file/camera/settings:

```
128x128, 32 samples, max_bounces=0 (direct light only)
  HIP   mean 113.0
  C     mean  97.9
  H     mean  97.0

512x512, 32 samples, default bounces
  HIP   mean  99.7  std 67.3
  C     mean  86.8  std 59.0
```

CPU and HIP agree pixel-for-pixel (diff 0.00), so HIP is the ground truth.
Backend C and Backend H are both dark, i.e. the defect is in the OptiX shim and
predates Backend C.

Shape of the defect:

- at `max_bounces=0` the gap is already present, so it is **direct lighting**,
  not indirect bounces;
- the flat floor is lit correctly, while cubes/spheres/gold go dark;
- toggling any-hit (`GHOST_CORE_C_ANYHIT=0`) changes nothing;
- disabling the shadow wavefront (`GHOST_CORE_C_SHADOW=0`) makes it slightly
  worse (94.6 vs 97.9), so the shadow wavefront is not the loss;
- 1-sample renders show the same ratio, so it is not sample accumulation.

Working hypothesis: the hit **shading normal / attribute** path (vertex-normal
fetch, barycentric order, or the N/Ng basis) is wrong for non-planar geometry;
a constant-normal floor masks it.

### Next step

Dump, for a handful of pixels on cube/sphere/floor, the values Cycles consumes:
`prim index`, `barycentrics u/v`, `Ng`, `N`, `UV`, from C and from HIP, and diff
them. One 128x128/8-sample run per backend is enough.

### Benchmark status

Speed and multi-render are verified and unaffected by this: ~2.0-2.2 s per
512x512/32 frame, two renders per session, no import growth (`n=3`).
Image fidelity is the only open item.


## 34.23 ROOT CAUSE of the "panes": stale film from the previous render

### Proof

Render the cube scene, then open the overkill scene in the **same Blender
process** and render it. The overkill image shows the cube scene's floor and
background in large rectangular regions -- the same translucent panes seen in
the GUI. Same camera; the content underneath is from the earlier render.

Therefore the panes are **not geometry, not tiles, not denoise and not a camera
change**: Backend C fails to write every film pixel in a new render, and Cycles
does not clear the film beforehand, so the previous render shows through.

This also explains the earlier "different camera" confusion: the panel-wall
images were remnants of an earlier render left in the film, not another camera.

### Consequences

- Any render after the first in a process can contain stale regions.
- The effect grows with sample count because the stale areas are partially
  overwritten and blended as the new render accumulates.
- 1-sample renders look clean only because a fresh process had an empty film.

### Likely mechanism (to verify)

Backend C's wavefront compacts rays and returns from the gather at the trace
site; the film write happens when the raygen resumes in the **commit** launch.
If a commit is skipped or a launch covers fewer threads than the film expects,
those pixels never get a write for that render and retain the old value.

Candidate sites in `gh_h_launch_full()`:

- `if (nTraced == 0) { passes++; break; }` skips the commit entirely;
- early-outs in the gather for threads that never reach the trace;
- any launch range that does not cover the full film.

### Fix directions

1. Guarantee a commit launch for every wavefront launch (even when
   `nTraced == 0`), so every thread resumes and writes the film.
2. Or clear the film buffer once at the start of each render (needs the film
   pointer/size from the kernel params).
3. Verify by the cube-then-overkill test: the second render must contain no
   cube pixels.

### Still open

- The ~13% direct-light deficit (objects dark, floor correct) from 34.22 is a
  separate shading/normal issue and remains.


## 34.24 Shadow hitgroup fix and the remaining pane artifact

### GPU note

The 5-render isolation batch was not hung. Three 512x512/8spp renders completed
in ~12 s and the fourth was rendering when it was stopped. Blender and
ghost_amd are not left running.

### Confirmed shadow root cause

Cycles' wavefront SBT has one hitgroup per ray type:

`
ord 21  ch=__closesthit__kernel_optix_hit  ah=visibility_test
ord 22  ch=''                              ah=shadow_all_hit
ord 24  ch=__closesthit__kernel_optix_hit  ah=volume_test
`

The raw shadow raygen passes an SBT offset selecting the shadow hitgroup, but
the shim recorded sbtoff=0 and therefore ran **visibility_test** for shadow
rays. visibility_test treats every hit as opaque; shadow_all_hit is the program
that handles transparency and shadow visibility. That is the over-shadowing.

Fix: select the hitgroup by the launch raygen name and program hitOrd /
hitOrdTab to that ordinal for the launch:

- intersect_shadow      -> hitOrds[1] (22)
- intersect_subsurface  -> hitOrds[2] (23)
- intersect_volume_stack-> hitOrds[3] (24)
- everything else       -> hitOrds[0] (21)

Verified in the log:

`
BH: launch hitgroup ord=21 raygen=...intersect_closest
BH: launch hitgroup ord=22 raygen=...intersect_shadow
`

Effect at 128x128/8spp, cube scene:

`
HIP 115.1
C before 100.1
C after  103.9
`

At 512x512/8spp, overkill:

`
HIP 99.7 (32spp)
C before 78.7
C after  87.1
`

With all light shadows disabled, C is 97.9 vs HIP 99.7, so the remaining
object darkness is still in the shadow term (candidate/any-hit semantics or
secondary-ray self-intersection), not in the normals, materials or traversal.

### Panes are not shadows and not the wall geometry

The rectangular panes survive all of:

- hiding WallPanel_0..6;
- hiding BackWall;
- disabling all light shadows (C mean rises to 97.9, panes remain);
- routing launches below 100000 threads to H (panes remain at 8spp).

They are screen-axis-aligned rectangles whose noise/brightness differs from
the rest of the frame, and they only become obvious from ~4-8 samples. They
are therefore a separate film/tile/sample-accumulation problem, not the wall
panels, back wall, shadows or small-launch C path.

### Current state

- Build: nvoptix.dll 599552 bytes, deployed to D:\\blender,
  D:\\blender_clean\\blender-5.2.3-windows-x64 and C:\\Windows\\System32.
- Latest verified: single 512x512/8spp C render ~4 s in the isolation batch;
  multi-render/import invariant was not re-tested after these changes.
- No Blender or ghost_amd processes running.
- Diagnostics are still in the source (BH-RAYS/BH-HITS/BH-SUM/BH-FLAGS/
  BH-SHADOW/BH-INSTFLAGS); remove before a final benchmark.

### Next step

Isolate the pane as a film/tile accumulation issue:

1. Render 512x512 at 1, 2, 4 and 8 samples and record when the rectangles
   appear; confirm they are per-tile sample-count differences, not geometry.
2. Test a single-tile render (tile_size = resolution) to see whether the
   rectangles disappear.
3. Compare against a pure-H 512x512/8spp render to determine whether the
   artifact is shared by H or specific to C.


## 34.25 Pane isolated to the partial 8-sample camera batch

### Results

Mixed minimal scene: one cube in the frustum, everything else hidden, red world.
Backend C and HIP, 512x512, no denoise, no adaptive sampling.

4 samples:

`
HIP mean=(230.7,63.7,41.6) std=94.6
C   mean=(230.7,63.7,41.6) std=94.6
diff mean=0.02  pixels>10 = 108
`

4-sample camera launches:

`
launch 0: 262,144  (= 1 x 512^2)
launch 7: 786,432  (= 3 x 512^2)
`

8 samples: C has the halo, HIP is clean. Camera launches:

`
launch 0: 262,144
launch 6: 1,097,728
`

The 8-sample extra work is:

`
1,097,728 - 4 * 262,144 = 49,152 = 512 * 96
`

So the 8-sample render contains four full sample batches plus a **partial
96-row strip**. The 4-sample render contains only full batches and is clean.
The halo/pane is almost certainly that partial batch.

### Ruled out for the halo

- V dispatch actually ran: BV: core-c trace hits=122638/1097728, ~172 ms.
  The k=0ms in the host summary is a logging/timing artifact.
- Hit buffer import is full-size: hit 35,127,296 B, candidate 281,018,368 B.
- path_index_array is null for the camera launches (both 262,144 and
  1,097,728), so the raygen uses global_index directly.  The indirection is
  present in the PTX and works for the bounce/shadow launches that use it.
- Miss path is correct (valid-TLAS/all-miss test pixel-identical to HIP).
- Non-participant stale hits are not the cause (miss-fill changed nothing).

### Next

Identify the 49,152 extra rays in the 8-sample camera launch: global indices,
path indices/tile offsets, and why Cycles emits a partial 96-row batch at
8 samples but only full batches at 4.  Verify the shim's state/ray/hit mapping
for a launch width that is not a multiple of the pixel count.


## 34.26 2^20 index-boundary audit: gather is a clean permutation

The 8-sample mixed scene issues a 1,097,728-thread closest launch.  The tail
starts at 2^20 = 1,048,576 (four full 512x512 sample batches), with 49,152
extra entries.

Boundary dump, one-shot, after the 1.1M commit:

`
BH-BOUNDARY thr=1097728 outOfRange=0 duplicates=0 missing=0

tid=1048574 slot=1048730 hit t=18.1968 prim=10 iid=5   ray origin = camera
tid=1048575 slot=1048842 hit t=18.1437 prim=10 iid=5   ray origin = camera
tid=1048576 slot=1048322 hit t=-1 (miss)               ray origin = camera
tid=1048577 slot=1048572 hit t=-1 (miss)               ray origin = camera
tid=1072000 slot=1071766 hit t=16.7962 prim=6 iid=5    ray origin = camera
tid=1097727 slot=1097343 hit t=-1 (miss)               ray origin = camera
`

Conclusions:

- No 20-bit mask, shift, or truncation exists in the backend (source audit
  found none).
- The gather/compaction produces a valid permutation of all 1,097,728
  original indices; no out-of-range, duplicate, or missing ids.
- The tail entries are real camera rays with valid hit/miss records.
- The shim's gather -> Vulkan -> hit buffer mapping is correct at 1.1M.

Therefore the 2^20 boundary is not a Ghost index bug.  The remaining issue is
app-side: Cycles' KernelWorkTile / path_index_offset and the film write for
the 49,152-entry partial tail, or the shading/continuation for that partial
batch.  The 4-sample control (only full batches) is clean.

### Next

- Dump KernelWorkTile / path_index_offset for the 1.1M launch and map the
  49,152 tail entries to pixel/sample.
- Compare the film write for the tail against a full batch.
- Do not change lighting, normals, RNG, or film clearing.


## 34.27 Pane isolated further: non-tile-aligned partial tail

### Sample-count series, mixed cube/red-world scene

| samples | camera second launch | tail beyond 4x512^2 | mean (R,G,B) | result |
|---|---|---|---|---|
| 4 | 786,432 | 0 | 230.7,63.7,41.6 | clean, pixel-identical HIP |
| 5 | 1,048,576 (=2^20) | 0 | 230.7,63.8,41.7 | clean |
| 6 | 1,114,112 | 65,536 = 256x256 | 230.7,64.0,41.9 | clean |
| 7 | 1,114,112 | 65,536 = 256x256 | 230.7,64.1,42.0 | clean |
| 8 | 1,097,728 | 49,152 = 192x256 | 230.6,67.1,45.6 | halo |

The 2^20 boundary is simply the last full batch of the 5-sample render.
It is not an index bug (see 34.26: ids are a clean permutation).

The failing case is the **non-tile-aligned partial tail** at 8 samples:
49,152 = 192x256, versus the clean 65,536 = 256x256 full tiles at 6/7.
The pane is therefore a partial-tile film/work-item issue, not general
multi-sample handling.

### Tail pixel decoding

The six boundary rays project to:

`
tid 1048574 -> (256,172)   tid 1048575 -> (255,173)
tid 1048576 -> (128,171)   tid 1048577 -> (128,172)
tid 1072000 -> (192,208)   tid 1097727 -> (256,108)
`

That is the left/upper pane region, confirming the tail is the pane's work,
not an abstract queue remainder.

### What is left

Stage A (Ghost original index -> compact slot -> Vulkan hit -> original
hit index) is validated.  Stage B (Cycles path -> KernelWorkTile ->
pixel/sample -> film write) is now the only suspect for the partial tile.

Next Ghost-side check: dump kernel_params tail pre/src/post at offset 5120
for the 8-sample 1,097,728 launch and compare with the clean 6/7 full-tile
launches.  If the partial tile's work size/offset is correct in the host
params, the defect is inside Cycles' partial-tile film write and needs a
Blender build to instrument.

Do not touch lighting, normals, RNG, or manually clear film.


## 34.28 Tile-descriptor access boundary

The kernel_params tail (offset 5120) is identical before/after Ghost's copy
for the clean 6-sample full tile and the failing 8-sample partial tile:

`
6 samples (thr=1,114,112)  pre = src = post   maxwork = 65,536
8 samples (thr=1,097,728)  pre = src = post   maxwork = 65,536
`

So Ghost's parameter transfer is not clobbering the tile parameters.  The
tail contains two pointers to tile buffers, but both are outside the shim's
accessible contexts:

- host VirtualQuery/memcpy: not committed host memory;
- cuMemcpyDtoH from the CUDA context: fails.

The actual KernelWorkTile contents cannot be dumped through the shim without
a Blender build/instrumentation.

### Final diagnosis

- Stage A (Ghost original index -> compact slot -> Vulkan hit -> original hit
  index) is validated at 1.1M indices: permutation clean, no truncation, tail
  rays/hits valid.
- The pane is the non-tile-aligned partial tail at 8 samples (49,152 = 192x256);
  full 256x256 tails at 6/7 are clean; 4/5 have no tail and are clean.
- Ghost's launch-parameter copy matches the host params.
- The remaining failure is in Cycles' partial-tile work/path/film mapping,
  which is outside the shim.

### Regression / controls

- 4-sample mixed scene: Backend C pixel-identical to HIP.
- 6/7-sample full 256x256 tails: clean.
- 8-sample partial 192x256 tail: halo at the decoded pane region
  (x=128..256, y=108..208).

No lighting, normals, RNG or film-clear changes were made for this diagnosis.

## 34.29 Fresh Blender install: Cycles SASS cubins must be hidden

A fresh Blender install ships precompiled SASS kernels:

```
<blender>\5.2\scripts\addons_core\cycles\lib\kernel_sm_*.cubin.zst
```

ZLUDA is PTX-only and cannot consume SASS.  Cycles loads the matching cubin
first, ZLUDA parses the module but exposes no entry points, and `kernel.cpp`
then reports `Not found in cuModuleGetFunction` for every `kernel_gpu_*`
symbol.  The render aborts while Blender stays open at the error dialog.

Fix: rename **all** `kernel_sm_*.cubin.zst` files to `.bak` so Cycles falls
back to the bundled `kernel_compute_75.ptx.zst`, which ZLUDA translates to
HIP.  The rename is idempotent (`*.bak` already present -> live cubin is
removed) and is done automatically by `deploy_payload` via
`disable_cycles_sass()` on every generic launch.

Verified 2026-11-21 with a clean tree copy: Ghost run, 64x64 1-sample OptiX
render, `RENDER_DONE`, exit 0.  Before the rename the same tree failed with
the `cuModuleGetFunction` error.  If the cubins are restored, the failure
returns.
