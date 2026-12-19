# Retro V2 — art direction calibration

David asked us to move back toward the bold, expressive clustered-pixel style of the approved `native/cupressus.png` sprite, and showed actual Latin Iter gameplay alongside an 8-bit-inspired reference. **Do not flatten all the scenery:** the pleasing softness and atmospheric depth of the existing distant mountains/aqueduct work well. The high-contrast tree and character silhouettes, strong ground edge and purposeful small pixel clusters are the key. Nearer buildings and walkable terrain in the recent backgrounds were too intricate compared with the existing people.

These are **alternate art candidates**, not replacements in the live game. Keep PR #7 and #8 art, the existing characters, props, collision geometry, and level layout intact until David chooses. All background artwork in this folder is constructed on a 1× gameplay pixel grid (384×108 for Mercatus, 320×108 for Umbrae) and doubled with nearest-neighbour to the engine's fine canvas. Flat limited palettes, binary alpha, no sub-game-pixel texture. Three approaches are shown for art-direction comparison.

## Recommended Forum / Mercatus

See [old/new side-by-side](forum/comparison.png) (old above, proposed below; left/right camera endpoints) and [vibrant scrolling preview](forum/vibrant_preview.png).

| Map these files to existing runtime art | Canvas / details |
|---|---|
| forum/vibrant_sky_city_far.png -> forum/sky_city_far.png | 768×216, broad blue sky and clouds with subdued hills and distant architecture; use the same .40 camera factor |
| forum/vibrant_facades_mid.png -> forum/facades_mid.png | 768×216, bold buildings, saturated clustered cypress-style foliage, small decorative fountain near x385, .76 camera factor |
| forum/vibrant_pavement_near.png -> forum/pavement_near.png | 768×216, big flagstone shapes, 1.0 camera factor |

The art files use authored floor row **y=172** to match the originals; current `hiForum` already shifts both facades and pavement up 4 to actual ground **fine y=168**. Keep that existing draw offset. The field, stall positions, NPCs, collision layout and puzzle states remain as in Claude's current test implementation. Preview uses the *current documented* stall x positions, field, offsets, and existing sprites; the field is a static approximation of the engine-drawn field. The static painted stall at x720 should use the existing red stocked state for visual consistency if David agrees. No new foreground merchant sprites required.

Optional `sky_only.png` and `far_landmarks.png` split the recommended far layer so Claude can reuse the existing sky renderer if helpful. The manual extra-flat alternative is `sky_city_far.png`, `facades_mid.png`, `pavement_near.png` ([preview](forum/scroll_preview.png)); I think this is **too flat** compared with the actual game screenshot. The vibrant version is the better starting point.

## Recommended Umbrae

See [old vs balanced](umbrae/comparison.png) (old above, balanced below; same camera endpoints), [balanced scrolling preview](umbrae/balanced_preview.png), and [more dramatic coarse alternative](umbrae/cluster_preview.png).

| Map these files to existing runtime art | Canvas / details |
|---|---|
| umbrae/balanced_cave_far.png -> umbrae/cave_far.png | 640×216; original atmospheric far concept redrawn into 320×108 game-pixel grid with 12 colors and no fine texture; .68 camera factor |
| umbrae/mist_mid.png -> umbrae/mist_mid.png | 640×216 hard-alpha wisps; use same .82 camera factor, current drift and alpha |
| umbrae/asphodel_bank.png -> umbrae/asphodel_bank.png | 640×216; newly drawn bold stone blocks, native clusters of pale flowers; actual walking line y172; x0–559 |
| umbrae/styx_water.png -> umbrae/styx_water.png | 640×216; starts at x560, fine surface y180 |

Keep Charon, boat, ghost recoloring and existing game positions unchanged. The clustered experiment `cluster_cave_far.png` is new source art made with the approved original cypress as a shape-language reference; it can use the same new bank, mist, and water. The even flatter fully hand-drawn `cave_far.png` + `cave_mid.png` variant ([preview](umbrae/scroll_preview.png)) needs an extra mid-layer (.78 camera). I prefer the **balanced far wall** over either of the more extreme options, because the actual game already demonstrates that distant scenery can be atmospheric without blurring gameplay readability.

## Next batches

- Keep the **background one gameplay pixel per source pixel** (nearest-neighbour scale), NPCs / objects / near trees at the existing fine-pixel scale as Claude specified.
- Use 2–4 flat tones per material, deliberate diagonals and small grouped highlights, no photo texture or gradients; no need to remove all pattern or shading.
- Use strong dark foreground silhouettes and confident color accents, but keep background value/contrast lower so the player, interactive stalls, animals and need icons dominate.
- Match the actual Latin Iter screenshots, not a copy of any specific commercial game's assets. Test proposed replacements on `test` only after David reviews.
