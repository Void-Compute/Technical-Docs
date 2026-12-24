# Ghost MDL Materials Plan — MDL on the pxr/Storm path

> **Document status:** PLANNED - Design proposal for MDL material conversion; not shipped as the primary path. See [status convention](../../README.md#document-status-convention).


> **Status: READY TO IMPLEMENT (2026-09-03).** Goal: make Isaac Sim's MDL materials
> (OmniPBR family) render correctly on the pxr/Storm compatibility viewport — closing
> the last visual-fidelity gap of the MVP.
> Evidence base: recon sweep 2026-09-03 (this machine, full Isaac 6.0 install).

## RECON FINDINGS

1. **MaterialX ships complete** in `omni.usd.libs/bin/`: `MaterialXCore/Format/
   GenGlsl/GenMdl/GenMsl/GenOsl/GenShader/Render` — the full MaterialX SDK family,
   including both directions of MDL↔MaterialX code generation.
2. **`usd_hdSt.dll` contains 393 MaterialX references** — Storm's renderer has
   MaterialX support compiled in. `usd_hdMtlx.dll` (Hydra MaterialX bridge, 358 KB)
   also ships.
3. **The pxr engine plugin (1.2.7) has only 1 MaterialX touchpoint** — its own
   material routing is shallow; material evaluation rides on the underlying hdSt/
   Storm machinery.
4. **The MDL runtime ships and loads**: `omni.mdl-57.0.3`, `omni.mdl.neuraylib-0.2.20`,
   `omni.kit.usd.mdl-1.1.9`. MDL *files* ship across the install (OmniPBR-family
   base materials are inside the kit material resources; asset MDLs ship with
   importer/validator test data).
5. **Robot-load behavior confirms the gap**: the loaded quadruped rendered with
   geometry shading only — MDL bindings present on prims, no material execution by
   Storm. No fatal errors: the failure is silent fallback to the default shader.
6. Legacy engine intel: `legacy.hydra.dll` references the settings
   `/renderer/mdl/searchPaths/custom|templates|required` and
   `/renderer/skipMaterialLoading` — the material-loading path is configurable at
   the engine level.

## THE THREE TIERS

### Tier 1 — MDL→UsdPreviewSurface conversion tool (THE quick win, ~150 lines Python)

**Detector — robust, metadata-based (user-corrected design):**
Do NOT match shader IDs against `*.mdl`. MDL materials advertise themselves through
UsdShade implementation metadata, which varies by authoring tool:

```
for each UsdShade.Material on the stage:
    for each UsdShade.Shader in the material network:
        impl = shader.GetImplementationSource()      # id | sourceAsset | sourceCode
        if impl == sourceAsset:
            asset = shader.GetSourceAsset('mdl')          # .mdl module path
            subid = shader.GetSourceAssetSubIdentifier('mdl')  # e.g. 'OmniPBR'
            family = classify(subid)   # OmniPBR / OmniGlass / OmniSurface / unknown
        elif universal surface output exists (UsdPreviewSurface bound):
            SKIP — dual-authored material, Storm can evaluate the universal output
                   directly (no conversion needed; possibly just output selection)
```

- `implementationSource` may be `id`, `sourceAsset`, or `sourceCode` — only
  `sourceAsset` carries the MDL module reference.
- `sourceAssetSubIdentifier` names the material *inside* the MDL module
  (OmniPBR, OmniGlass, OmniSurface, …) — this is the family classifier.
- **Dual-authored branch (free win):** materials that ship both an `mdl` source AND a
  universal UsdPreviewSurface output need no conversion at all — the converter only
  ensures Storm binds the universal output. Log these as "native, skipped".
- Match failures (unknown subidentifier) → convert nothing on that material, log
  `unmapped MDL family: <subid>` (feeds the mapping table).

**Conversion + color-space rules (user-corrected):**

| MDL argument | UsdPreviewSurface input | Color space |
|---|---|---|
| `diffuse_texture` / `diffuse_color` | `diffuseColor` | **sRGB / color data** (UsdUVTexture: `sourceColorSpace = sRGB`) |
| `roughness_texture` / `roughness` | `roughness` | **linear / data** (`sourceColorSpace = raw`) |
| `metallic_texture` / `metallic` | `metallic` | **linear / data** (`raw`) |
| `normal_map_texture` | `normal` via UsdUVTexture | **linear / vector data** (`raw`) |
| `emissive_texture` / `emissive_color` | `emissiveColor` | **sRGB / color** |
| `enable_opacity` / `opacity_texture` | `opacity` (+ threshold) | **linear / data** |
| `reflection_color` / `clearcoat*` | approximated into specular | v1: skip, log |
| MDL-only params (flakes, iridescence…) | — | flat, logged as unsupported |

Color-space mistakes are silent: a roughness texture read as sRGB produces
gamma-shifted highlights that look *plausible but wrong* — the classic material
converter bug. Every `UsdUVTexture` node gets its `sourceColorSpace` set explicitly
per slot; never rely on defaults. Scalar attribute values (metallic/roughness floats)
are linear by definition.

- Runs authoring-side → Storm renders the result natively. No runtime bridge needed.
- Deliverable: a `.py` in the fork (or standalone script run via Window → Script
  Editor), auto-triggered on stage open.

### Tier 2 — Wire the shipped MaterialX path (medium, only if Tier 1 quality insufficient)
Recon question: does the pxr engine evaluate **MaterialX networks** on prims?
Test: author a plain MaterialX material (UsdMtlx → standard_surface) in the fork's
stage and see if Storm renders it.

- If yes: upgrade Tier 1 to emit MaterialX (standard_surface graph) instead of
  UsdPreviewSurface — more faithful mapping (clearcoat, thin-film, dispersions).
- `usd_hdMtlx.dll` + MaterialXGenGlsl being shipped strongly suggests this path
  works in the underlying USD; the unknown is the Kit 107 pxr engine's willingness
  to evaluate it.

### Tier 3 — Runtime MDL→GLSL via neuraylib (deep, likely skip)
`omni.mdl.neuraylib` can compile MDL to GLSL targets in principle. Wiring that into
hdSt's shader pipeline is research-grade and unnecessary if Tier 1/2 deliver.
Documented for completeness; do not start.

## OMNIPBR → UsdPreviewSurface MAPPING (v1 table)

| OmniPBR (MDL argument) | UsdPreviewSurface input | Color space | Note |
|---|---|---|---|
| `diffuse_texture` / `diffuse_color` | `diffuseColor` (+ UsdUVTexture) | sRGB / color | direct |
| `metallic_texture` / `metallic` | `metallic` | linear / data | direct |
| `roughness_texture` / `roughness` | `roughness` | linear / data | direct |
| `normal_map_texture` | `normal` via UsdUVTexture | linear / vector | flip logic per MDL convention |
| `emissive_texture` / `emissive_color` | `emissiveColor` | sRGB / color | direct |
| `enable_opacity` / `opacity_texture` | `opacity` (+ threshold) | linear / data | v1: alpha only |
| `reflection_color` / `clearcoat*` | approximated into specular | — | v1: skip, log |
| MDL-only params (flakes, iridescence…) | — | — | flat, logged as unsupported |

Rule: **color** textures carry `sourceColorSpace = sRGB` on their UsdUVTexture;
**data** textures (roughness/metallic/normal/opacity) carry `raw`. Mismatches here
are silent and make materials look plausibly-but-wrong — the #1 material-converter
bug class.

## VERIFICATION LADDER

1. Fork boots → robot loads → run converter → robot renders with mapped colors/textures
2. Cube + metallic=1 + roughness=0.3 → chrome test under storm sky
3. Texture-mapped material (checker or shipped texture) renders on the plane
4. Reload persistence: converted materials survive stage save/reload
5. Multi-material robot: per-part materials map individually (joint/hip/shank prims)

## KNOWN LIMITATIONS

- Procedural MDL graphs (noise, complex branching) can't map → flat fallback, logged.
- OmniPBR "flakes"/clearcoat-family params approximated or dropped in v1.
- MDL argument names vary slightly across material versions — the converter matches
  by known-name sets + logged misses (feeds the mapping table).
- Materials referencing Nucleus paths (`omniverse://…`) need local-texture fallback —
  the standalone install ships the common ones; log the misses.

## FILE TARGETS

- `isaacsim.exp.hydra.newton.kit` — add a small `ghost.mdlconvert` companion section
  or load the script at startup (flag: `GHOST_MDL_CONVERT=1`, default on)
- Standalone version: `scripts/mdl_convert.py` runnable from the Script Editor
- Output log: every converted material + every unmapped MDL argument (feeds Tier 2)
