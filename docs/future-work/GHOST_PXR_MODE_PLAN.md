# GHOST PXR MODE — Full Isaac Sim on AMD via the compatibility viewport

> **Document status:** HISTORICAL - Plan for the earlier PXR compatibility-viewport route; superseded by the OptiX translation path. See [status convention](../../README.md#document-status-convention).


> **Status: READY TO IMPLEMENT (2026-09-02).** Goal: full Isaac Sim application with a
> live viewport on AMD, using the proven self-provisioning pxr path — while keeping all
> CUDA compute (Warp/PhysX) running through the Ghost stack.
> Evidence base: `GHOST_HYDRA_RENDERER_PLAN.md` (🟢 SOLVED section) — pxr viewport
> renders at 104 FPS on Intel Iris Xe with zero Ghost code.

## THE CORE INSIGHT (the spoof paradox, resolved)

| Need | Requires | Conflicts with |
|---|---|---|
| pxr engine selection | gpu foundation sees **NO NVIDIA GPU** → compat mode | NVML/NVAPI/Vulkan-identity spoofs |
| CUDA compute (Warp/PhysX) | `nvcuda.dll` present → ZLUDA → HIP | nothing — CUDA doesn't read Vulkan identity |

**⇒ Split the stack.** pxr mode deploys ONLY the CUDA-compute layer and drops the
graphics-identity layer. The GPU renders via Storm (GL), computes via ZLUDA (HIP),
and gpu foundation happily goes compatibility mode.

## PHASE 1 — `GHOST_PXR` mode in main.rs (the code changes)

Anchors in `src/main.rs`:

1. **Mode flag**: env `GHOST_PXR=1` + TUI menu entry
   ("Launch Isaac Sim — PXR compatibility viewport").
2. **`setup_environment` (line 7094)** — in pxr mode, SKIP the identity env:
   `ENABLE_VK_LAYER_GHOST_SPOOF`, `VK_LAYER_PATH`, `DXVK_FILTER_DEVICE_NAME`,
   `VK_INSTANCE_LAYERS` (spoof layer), and the `GHOST_SPOOF_NAME` export.
   KEEP the compute env: `HSA_OVERRIDE_GFX_VERSION`, `HIP_VISIBLE_DEVICES`,
   `ROCR_VISIBLE_DEVICES`, `GHOST_ZLUDA_DLL/DIR`, PATH ordering.
3. **`run_ai` (line 7640) — split the carpet-bomb list**:
   ```rust
   let inject_dlls = if pxr_mode {
       // CUDA compute layer only — no graphics identity
       ["nvcuda.dll", "void_shim.dll", "cudart64_12.dll",
        "ghost_cuda_interop.dll", "cupti64_2025.1.0.dll", "wintrust.dll"]
   } else {
       // full identity stack (current behavior)
       ["nvapi64.dll", "nvcuda.dll", "nvml.dll", "nvoptix.dll", "void_shim.dll",
        "cudart64_12.dll", "ghost_cuda_interop.dll", "nvngx.dll", "fakenvapi.dll"]
   };
   ```
   Also skip the NVSMI `nvidia-smi.exe` copy in pxr mode (identity).
   NOTE: verify `wintrust.dll` proxy is CUDA-safe without the rest of the stack —
   if it only guards NVIDIA DLL signatures, it may be droppable too (test).
4. **Kill-switch**: `GHOST_PXR=0` restores current behavior byte-for-byte.
5. **Launch args split — `run_ai` line 7933 (single construction site, all spawn
   paths inherit)**. Discovery: current args pass `--/renderer/active=vulkan`, but
   "vulkan" is NOT in the selector's candidate list (`["rtx","iray","pxr","index"]`)
   — so the current launch has been relying on fallback resolution into rtx all
   along. PXR variant:
   ```rust
   let mut omni_args = args.to_vec();
   if pxr_mode {
       omni_args.extend(vec![
           "--/renderer/active=pxr".to_string(),
           "--/renderer/enabled=pxr".to_string(),
           "--/app/vulkan=true".to_string(),          // THE proven key (gate 8)
           "--/app/renderer/skipDeviceChecks=true".to_string(),
           "--/renderer/gpuDiagnostics/enabled=false".to_string(),
           "--/crashreporter/aftermath/enabled=false".to_string(),
           "--/renderer/aftermath/enabled=false".to_string(),
           "--/graphics/vulkan/enableAftermath=false".to_string(),
           "--/graphics/enableAftermath=false".to_string(),
           // disable-extension list: keep current 4 (ml_archive/core/sensor/
           // robot_assembler), extend during Phase 3 iteration with rtx-assuming exts
           "--disable-extension".to_string(), "omni.isaac.ml_archive".to_string(),
           "--disable-extension".to_string(), "omni.isaac.core".to_string(),
           "--disable-extension".to_string(), "omni.isaac.sensor".to_string(),
           "--disable-extension".to_string(), "omni.isaac.robot_assembler".to_string(),
       ]);
   } else {
       omni_args.extend(vec![ /* current list unchanged */ ]);
   }
   ```
   Flag decisions for the pxr variant: DROP `--/renderer/active=vulkan` (invalid
   name → fallback-reliant) and the `rtx/mode`+`rtx/raytracing` flags (no rtx engine
   in this mode). KEEP `skipDeviceChecks=true` and the aftermath-offs. PHYSICS
   (`use_gpu_dynamics=false` + `omni.physx/enabled=false`): keep disabled for v1
   (GPU PhysX via ZLUDA unproven); Phase 4 experiment = drop `omni.physx/enabled=false`
   → CPU PhysX while keeping GPU dynamics off.

## PHASE 2 — VERSION GATE (do this FIRST — 3 minutes, decides everything)

**The risk**: tonight's working pxr extensions are `+69cbf6ad` (Kit 104/105, cp311 —
the ROOT kit). Isaac Sim 6.0's kit is `6312fa25` (Kit 107, cp312). The registry may
not serve pxr extensions for that build hash.

**Test**: run the ISAAC kit's own hydra launcher on the desktop:
```
cd <ISAAC_DIR>\kit
omni.app.hydra.bat > pxr_isaac_kit_log.txt 2>&1
```
- **Outcome A** — registry serves `+6312fa25` pxr extensions → Phase 3 is
  straightforward; proceed.
- **Outcome B** — "could not find extension omni.kit.viewport.pxr" for this hash →
  version wall. Options in order:
  1. Test an Isaac Sim 4.5/5.x standalone (Kit 105-era, cp311 = the *proven* pxr
     builds) — the full-app MVP ships on that version first.
  2. Vendor the 104.0.2 pxr extensions into the Kit 107 install with compat shims
     (Python-heavy exts may load; native plugins won't — assess case by case).
  3. Last resort: Route B (own engine) — unchanged.

## PHASE 3 — the Isaac fork (`isaacsim.exp.hydra.kit`)

1. Copy `apps/isaacsim.exp.full.kit` → `apps/isaacsim.exp.hydra.kit`.
2. Edit the fork: remove/disable `omni.hydra.rtx` dependency block + rtx-only
   extensions (syntheticdata/rtx sensors — iterate by log); add
   `omni.kit.viewport.pxr` + `omni.hydra.pxr.settings` (already proven to
   auto-download); set `app.vulkan = true`, `renderer.active = 'pxr'`,
   `renderer.enabled = 'pxr'`.
3. Ghost pxr mode launches: `kit.exe apps/isaacsim.exp.hydra.kit` with the split env.
4. Iteration loop: boot → read missing-ext/crash log → disable offending rtx-assuming
   extension in the fork → relaunch (2-min loops, per the execution plan's V3).

## PHASE 4 — verification ladder (the MVP definition)

1. Full Isaac Sim UI boots on the 7800 XT, pxr viewport live
2. Create mesh → renders; dome light + HDR → scene looks like a scene
3. Load a robot USD → geometry + articulation visible (materials flat = accepted)
4. **Warp check**: run a Warp kernel → confirm `[LOG]` in ghost_trace that compute
   works IN the full app (this is the split-stack payoff — pxr viewport + CUDA compute
   simultaneously)
5. PhysX: GPU physics likely falls back to CPU via ZLUDA gaps — verify sim still runs;
   note as limitation
6. Screenshot: Isaac Sim title bar, AMD GPU name in telemetry, live robot scene

## Known limitations (v1, accepted)

- MDL materials render flat under Storm (geometry/lights/animation correct)
- No RTX-class sensors/Replicator RTX rendering
- PhysX GPU → CPU fallback probable
- Kit 107 pxr extension availability = Phase 2 gate

## Order of execution

Phase 2 test (3 min) → Phase 1 code (an evening) → Phase 3 fork (an evening) →
Phase 4 ladder (a session). Kill criterion unchanged: Phase 2 Outcome B with no
viable fallback version → Route B escalates, pxr mode parks.
