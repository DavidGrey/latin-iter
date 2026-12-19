# Umbrae — The Unfinished Dead

Original painted underworld backdrop and hand-pixeled ferryman set. All four scenery layers are 640 × 216 fine pixels, native image coordinates; no change to the game collision geometry.

| File | Anchor / placement |
|---|---|
| cave_far.png | opaque full world rectangle, including distant iron gates; offset at 0.68 × camera X (suggested) |
| mist_mid.png | translucent-looking sparse, hard-edged wisps over the back wall; PNG is binary alpha; draw with globalAlpha around 0.16 and 0.82 × camera X |
| styx_water.png | begins x=560, surface y=180; full world origin, 1.0 × camera X |
| asphodel_bank.png | bank x=0–559; first floor row y=172; separate flower clusters extend above it; full world origin, 1.0 × camera X |
| charon.png | left-facing 22 × 40; bottom-centre anchor |
| charon_pole_2f.png | 44 × 40 strip; 2 left-facing 22 × 40 frames from x=0,22; use ~250 ms each for deliberately slow poling |
| charon_skiff.png | 96 × 24; bottom-centred. Suggested x=544–639, y=174–197, with left end overlapping the bank by 16 px as a landing (water region is only 80 px wide) |

Order: cave, mist, water, bank, game objects/people. Apply camera offsets in fine pixels, nearest-neighbour. The bank's top remains at y=172 (game y=86), water remains at y=180 (game y=90), and near layers are fixed relative to level geometry. If Claude keeps a code-based ground surface, do not cover the painted lip or flowers. Far gate is a purely decorative distant landmark, not a traversable doorway.

`scene_preview.png` is an enlarged composition showing the proposed skiff and ferryman placement only; game position/animation is up to Claude. `scroll_preview.png` compares leftmost and rightmost camera views using the suggested offsets. `background_preview.png` is the unscaled composited background without sprites. No ghost PNGs: use existing people as planned.
