# Mercatus — Vicus-calibrated candidate (first of nine)

Review this before proceeding to the other eight scenes. The two character sizes are unaffected. The goal is the actual `reference/2026-12-19-redo/vicus_TARGET_STYLE.png`, rather than either the doubled-pixel Retro V2 look or an HD painting.

[West (field/bakery)](preview_west.png) · [Center (temple/fountain)](preview_center.png) · [East (basilica/merchant)](preview_east.png)

Each preview is a 384×216 **local static mock-up** using the current game's own sky/sun/cloud drawing functions and mountain asset, the current `hiForum` placement/field/stall routine, the existing props and approximate NPC placements. It is **not** a capture of the integrated game. It omits gameplay UI and samples three camera positions (0, 96, 192 game px; east view shows stocked state).

## Drop-in layers
All PNGs below are 768×216 fine and use native fine pixels, not uniform doubled 2×2 cells. Every alpha value is 0 or 255. Copy only the three named layer files (not previews) over the existing `fiat/art/forum/` equivalents in a review-only test build after David approves.

| File | Factor | Notes |
|---|---:|---|
| `sky_city_far.png` | .40 | Transparent above hazy hills; temple, basilica and hill settlements; cypresses and umbrella pines in reduced contrast. **No painted sky, cloud or sun.** |
| `facades_mid.png` | .76 | Existing -4 fine y shift. Staggered shop fronts, set-back temple, taller basilica behind a lower portico, fountain around authored x385, varied vegetation. |
| `pavement_near.png` | 1.0 | Existing clip x>=116 and -4 fine y shift. Author ground y172 -> gameplay y168. Warm Roman limestone slabs with irregular joins and fine bevels. |

Use the existing Vicus sky + cloud renderer and pale mountain layer **before** the transparent distant city layer. Do not also draw the old Vicus aqueduct/near village terrain from `hiSky` over this city. The old `hiForum` assumed the far layer was opaque, so this shared-sky backdrop is the one required integration change. The fixed 768×216 canvas and existing -4 offset leave a four-pixel strip at the bottom; extend the pavement edge (base #9e8867) for x>=116, y212–215 if needed. Mock-ups include this small extension.

The field/curb, stalls, oven, crowd, amphorae, puzzle states and all collision geometry/anchors remain unchanged. Near interactive sprites retain the strongest outlines; far buildings have muted colors and fine 1px clusters.
