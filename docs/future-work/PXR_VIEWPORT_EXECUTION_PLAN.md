# PXR Viewport Execution Plan — step-by-step with verification runs & outcome branches

> **Document status:** HISTORICAL - Operational runbook for the earlier PXR route; retained for engineering provenance. See [status convention](../../README.md#document-status-convention).


> **Status: READY TO EXECUTE (2026-08-31).** Companion to `GHOST_HYDRA_RENDERER_PLAN.md`
> (architecture + recon evidence). This file is the operational runbook: every step
> has a command, an expected log signal, and outcome branches with next actions.
>
> Ground rules: everything happens inside `<GHOST_ROOT>` — no System32 changes,
> no modification of shipped files (we only ADD files and COPY app files). The GHOST
> spoof stack stays OFF until V5 (isolate variables).

Paths (adjust if install moves):
- `ISAAC = <ISAAC_DIR>`
- `KIT = %ISAAC%\kit`
- Missing pieces: `omni.kit.viewport.pxr`, `omni.hydra.pxr.settings`, possibly `omni.hydra.pxr` (deprecated since Kit 106 but still referenced by the selector logic — see OUTCOME notes)

---

## T0 — Pin versions (5 min, local, free)

```bash
cat "$ISAAC/kit/VERSION"                       # or kit.exe --version
ls "$ISAAC/extscache" | grep viewport.pxr      # re-confirm absent
ls "$ISAAC/extscache" | grep hydra.pxr
```
Record: Kit kernel version, ext hash (`6312fa25`), platform tags (`wx64.r.cp312`).
Every extension we later obtain must match Kit version ±1 and cp312 python tag.

**Outcome:** just facts. If a pxr ext already exists (it doesn't as of recon), jump to V2.

## T1 — Baseline launch (5 min, free, local). The single most informative run.

Launch the SHIPPED hydra app headless-ish and capture the log:

```bash
cd "$ISAAC"
./kit/kit.exe ./kit/apps/omni.app.hydra.kit --no-window --/app/port=0 2>&1 | tee /c/ghost_project/src/t1_log.txt
```
(If `--no-window` unsupported, run windowed; if kit.exe path differs, `find kit -name "kit*.exe"`.)

Read `t1_log.txt` for: `[Warning] [omni.ext.plugin] Could not find extension ... omni.kit.viewport.pxr / omni.hydra.pxr(.settings)`, plus any `/renderer/active` resolution lines.

**OUTCOMES:**
- **A — "Could not find extension omni.kit.viewport.pxr"** (expected): confirms acquisition list exactly as logged. → T2. Note WHICH extensions the log demands (this settles whether deprecated `omni.hydra.pxr` is still required by Kit 106's selector — the one open ambiguity from recon: `texture.py` checks `omni.hydra.{name}` while the app file depends on `viewport.pxr` — the log resolves it definitively).
- **B — app boots, no missing-ext errors, engine 'pxr' fails at `create_hydra_engine`**: engine factory unregistered but extension present → skip to T3 (acquire the engine-registering ext specifically).
- **C — unexpected crash elsewhere (carb plugin, GL)**: capture stack, check GL-related lines → the wiring question got answered early; proceed to T2 anyway (extensions still missing).

## T2 — Extension acquisition (1–3 h, downloads, free)

Try sources **in this order**, stop at first success:

1. **kit-app-template** (`github.com/NVIDIA-Omniverse/kit-app-template`): clone, follow README to pull a Kit SDK 106.x + registry extensions. The template's tooling downloads from NVIDIA's ext registry. Search pulled cache for `viewport.pxr*`, `hydra.pxr*`. Copy into a NEW folder `<GHOST_ROOT>\pxr_exts\` (not extscache yet).
2. **Kit SDK GitHub releases** (post-Omniverse-reorg Kit distribution): download Kit 106.x SDK package, extract exts.
3. **Direct ext registry** (if still live): the registry base URLs appear in `%ISAAC%\apps\*.kit` / `kit/apps/*.kit` under `[settings] exts.*.folders` or registry config — try HTTP GET for the ext paths.
4. **Older Kit 104/105 artifacts** (Isaac Sim 4.x era installs, OV Create installers, public mirrors): version mismatch risk — acceptable because viewport exts are mostly Python; engine ext (`hydra.pxr`) binary must match Kit USD (25.11) — treat as last resort, test harder.

**OUTCOMES:**
- **A — got all three exts, version-matched** → V2.
- **B — got viewport.pxr + settings only** (no deprecated engine ext) → V2 anyway; if engine never registers, that's the proof Kit 106 expects the engine role inside viewport.pxr or that we must register it ourselves → F1.
- **C — nothing obtainable** → F1 (self-build, weeks) or SHelve (park; headless + cloud viewport remains the workflow; nrend plan in cryo).

## V2 — Verification run: pxr app with dropped extensions (30 min)

Drop acquired exts the clean way (no registry surgery):

```bash
./kit/kit.exe ./kit/apps/omni.app.hydra.kit --ext-folder <GHOST_ROOT>/pxr_exts --/renderer/active=pxr --/renderer/enabled=pxr 2>&1 | tee /c/ghost_project/src/v2_log.txt
```
(If `--ext-folder` isn't honored by this Kit, copy ext folders into `extscache/` following existing naming `name-version+hash.wx64.r.cp312` — reversible, additive only.)

Check in order: ext load OK → engine registered (`omni_hydra_pxr_in_use` setting appears / `create_hydra_engine("pxr")` succeeds) → delegate found (HdStormRendererPlugin "GL") → GL context lines (wglCreateContext/garch) → frame produced.

**OUTCOMES:**
- **A — viewport renders an empty stage (or anything!)** → SUCCESS for mechanism. → V3.
- **B — ext loads, engine fails**: log line at create_hydra_engine → F1 (register engine ourselves; the public `UsdManager::registerHydraEngineFactory` API is the hook).
- **C — engine OK, delegate not found**: USD plugin path problem → set `PXR_PLUGINPATH` (or Kit equivalent) to `%ISAAC%\extscache\omni.usd.libs-*\bin\usd\plugInfo.json` chain; verify hdStorm plugInfo visible; relaunch. (Recon proved all DLLs + plugInfos present — this is pure path config.)
- **D — GL context failure** (wgl/pixel-format errors): two probes: (1) force-enable `carb.windowing-glfw.plugin` (add to app deps) and relaunch; (2) check `usd_garch` hidden-window path got called (Process Monitor-free: garch debug strings in log at higher verbosity `--/log-level/debug`). If both dead → GL wiring can't be fixed without the ext source → hdCycles route becomes primary (no GL needed) → Route 2 in master plan; park Storm.
- **E — renders but garbage/crash on materials**: expected at this stage (MDL) → V3 anyway; material work is later (M1).

## V3 — Verification run: Isaac Sim itself with pxr viewport (1–2 h)

Fork, never edit in place:

```bash
cp "$ISAAC/apps/isaacsim.exp.full.kit" "$ISAAC/apps/isaacsim.exp.hydra.kit"
```
Edit the fork: viewport/renderer section → mirror `omni.app.hydra.kit` (deps: `omni.kit.viewport.pxr`, `omni.hydra.pxr.settings`; settings: `renderer.enabled='pxr'`, `renderer.active='pxr'`; keep everything Isaac: physics, fabric, USD, UI). Launch:

```bash
./kit/kit.exe ./apps/isaacsim.exp.hydra.kit --ext-folder <GHOST_ROOT>/pxr_exts 2>&1 | tee /c/ghost_project/src/v3_log.txt
```

**OUTCOMES:**
- **A — Isaac UI boots, pxr viewport live** → V4.
- **B — Isaac ext crashes that assumes rtx engine** (syntheticdata, rtx menubar, etc.): log names the ext → disable it in the fork (comment out of `[dependencies]`), relaunch. Iterate — each is a 2-min loop. Track which Isaac features got sacrificed.
- **C — fails inside Isaac core (fabric/physics)**: this would be genuinely new information (nothing in recon suggests physics needs a renderer) → capture, investigate separately; fallback = pxr app (V2 success) as "Isaac-lite viewer" while diagnosing.

## V4 — Scene + perf verification (1 h)

Load a shipped robot asset (Franka/any USD from `%ISAAC%\resources` or `standalone_examples`), navigate camera, watch fps + `omni.stats`. Record: fps, memory, which materials render flat (MDL gap — expected), selection/manipulators working.

**OUTCOMES:** A — usable interactive viewport (even 10 fps) → **PROJECT MILESTONE: Isaac Sim viewport on AMD without OptiX**; then M1/Route 2 (hdCycles) from master plan. B — renders but unusably slow → profile (Storm raster should not be slow on a 7800 XT; suspect CPU sync paths) → check `/renderer/pxr_*` settings. C — scene-specific crash → bisect asset (empty stage worked in V2, so it's data-driven: meshes/instancers/MDL) → log per-feature gaps.

## V5 — GHOST stack integration (1 h)

Re-run V3 command inside the ghost environment (their normal launch flow: `ghost_amd.exe` → isaac). The spoof stack (Vulkan layer, ZLUDA nvcuda, nvapi) must not matter to a GL/pxr viewport — but Error-103-era stubs injected into System32 could interfere with Kit's CUDA-adjacent plugins even when unused.

**OUTCOMES:** A — works under full stack → done, update `main.rs` deploy list so pxr exts ship with ghost. B — conflict → bisect by disabling stubs one at a time (GHOST_OPTIX_MODE=stub etc.); the pxr path itself is already proven by V3, so any regression here is stub-scoped and fixable independently.

---

## F1 — Fallback: register the pxr engine ourselves (only if T2 fails or V2-B)

The public hook: `UsdManager::registerHydraEngineFactory(name, factory)` (SDK header `omni/usd/UsdManager.h`, evidence chain in master plan). We write one small carb plugin `ghost_hydra_pxr.plugin.dll` that:
1. registers a factory under the name `"pxr"` (satisfies `texture.py` selector + `create_hydra_engine("pxr")`),
2. its engine wraps a stock `HdRenderIndex` + `HdRendererPluginRegistry`-picked delegate (hdStorm "GL" — recon-verified present),
3. implements `IHydraEngine` — vtable reverse-engineered from `omni.usd.dll`/`rtx.hydra.dll` (bounded: one interface + carb factory pattern; we have `pe_exports.py`/`pe_imports.py` from recon).
Estimate: 2–4 weeks part-time. This is ALSO the stepping stone for Route 2 (swap Storm→hdCycles) — so if V2 succeeds instead, F1's work shrinks to just the delegate swap later.

## Kill criteria (decide now)

- T2 total failure AND F1 estimated >1 month of your API budget → shelve pxr route; workflow = headless + usdview/Blender viz + cloud T4 viewport; revisit after TUM access.
- V3-C (Isaac core incompatibility) that resists 2 focused sessions → keep pxr app (V2/V3-A) as the viewer, don't fight Isaac core; re-evaluate after Kit 107 exts.
- NEVER re-open the nrend/OptiX bridge while pxr shows any forward motion — it's cryo-stored for a reason.

## Success definition (so we know when to stop)

Isaac Sim boots with a pxr viewport at interactive fps on the RX 7800 XT, robot
scenes load, camera/selection work, zero OptiX, zero nrend. Materials flat = accepted
(M1 next). That is the milestone; hdCycles ray tracing is the next project after.
