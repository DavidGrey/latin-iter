# Vicus-style backgrounds — Batch A
Art-only candidates for the twelve-plus levels which share these nine environments, ordered as in the 2026-12-19 FEEDBACK / LEVELS.md plan. Match approved Mercatus PR #11: original flat-colour pixel art, 1 file pixel = 1 fine pixel, 384 × 216 viewport, transparent outdoor sky, muted distance and sharper nearby scenery. No game files were changed. Use nearest-neighbour, no scaling or interpolation. All runtime PNGs have strictly binary alpha. Coordinates below are **fine pixels**, half-open ranges.

## Preview sheets

These are local assembly mockups, **not** screenshots of an integrated build. They combine the actual game’s `paintSky`, `paintClouds`, `paL`, `paAt`, existing mountain/hill assets, character sprites, and adapted local copies of `hiMareP` / `hiPompeiiP` plus `hiFlame`. For other layouts the layers are composed at the requested positions. No engine file was modified. Runtime state/collision/playability still needs Claude's test-branch integration. View the sheets at 100%, or enlarge with nearest-neighbour.

- [Mare — calm / storm](previews/mare.png)
- [Domus — home / Saturnalia / nuptiae](previews/domus.png)
- [Vesuvius and Fur — calm / erupting / rooftops / street](previews/vesuvius_tecta.png)
- [Porta and Regia — closed / open / throne hall / garden](previews/porta_regia.png)
- [Schola, Aquaeductus, Ignis — classroom / broken / repaired / normal / burning](previews/schola_aquae_ignis.png)

## 1. Mare (M1)
- `sky.png`: clear compatibility layer (384 × 216). Use shared Vicus sky and clouds in calm state; no mountain layer if a clear maritime horizon is desired. `sky_storm.png` replaces the sky for storm; keep rain and lightning dynamic.
- `far_coast.png` / `far_coast_storm.png`, `sea.png` / `sea_storm.png`: 768 × 216, origins 0,0. The sea wave pattern wraps horizontally. Suggested distances .25/.5 vs 1.0 foreground. Coastline is fixed scenery in a single viewport; if scrolling farther, mirror/repeat only after reviewing the seam.
- `island.png` / `island_storm.png`: 384 × 216, origin 0,0. Right beachfront begins x296 y130; rocky rim may extend slightly left, and is non-walkable.
- `jetty.png`: 384 × 216, walkable x0–79 at y130. Retain old ship art/logic, use its current anchor and height. **Remove old code-drawn beach/jetty art**, since the new sand is included in the island PNG; do not double it or reuse the former y124 sand strip. Storm rain is gameplay, not baked.

## 2. Domus (U4)
- `room.png`: 768 × 216, origin 0,0. Atrium x0–383, triclinium x384–767, continuous floor y176. Roof opening, recessed impluvium, lararium, Roman doorway, red-and-ochre wall panels and mosaics are permanent scenery. Furniture excluded.
- `mensa.png` 40 × 20, `lectus.png` 56 × 24, `amphora.png` / `amphora_fracta.png` 14 × 22, `fax.png` 12 × 28. Default bottom-centre anchors; set positions in game. Broken amphora replaces whole PNG at same anchor.
- `saturnalia.png` and `nuptiae.png`: separate transparent 768 × 216 overlays, exactly aligned to room. Draw over room and behind actors. Wall candles and wedding torches in decoration overlays are decorative; use separate fax sprite when a torch is interactive.

## 3. Vesuvius (M2)
All files 384 × 216, draw at 0,0. `sky.png` is clear for shared calm sky; `sky_erupting.png` is an eruption-state sky. `volcano.png` / `volcano_erupting.png` (crater x124,y44), then `harbour_water.png`, `pompeii_roofs.png` / `pompeii_roofs_erupting.png`. `ash_cloud.png` is a separate overlay, not part of the calm skyline. Keep dynamic ash, smoke and cork/ship interactions in engine. **Street/dock design uses new requested y184**; old code currently draws it at y168 in hiPompeiiP. Update draw/collision coordinates together on test before accepting. Preview locally shifts code-drawn street/dock only; this is not a physics change.

## 4. Fur / Quis est fur? (U3)
`tecta/far.png` is a hazy distant Roman hillside town (384 × 216), use shared sky, preferably dusk-tinted by game.
| PNG | size | top-left | walkable top |
|---|---:|---:|---:|
| roof_1 | 80 × 96 | 0,120 | 120 |
| roof_2 | 76 × 80 | 116,136 | 136 |
| roof_3 | 76 × 116 | 224,100 | 100 |
| roof_4 | 56 × 128 | 328,88 | 88 |
| awning_1 | 36 × 56 | 80,160 | 160 |
| awning_2 | 32 × 52 | 192,164 | 164 |
| awning_3 | 28 × 60 | 300,156 | 156 |
Flat collision-aligned tiled roof tops; no perspective roof overhang above collision surface. Low tiled roof ridges, shuttered windows, Roman plaster, dark timber doorways. Street counterpart `tecta/street.png` is 384 × 216 floor y176, same sequence of façades with ground-floor entrances; no separate awnings needed for this version.

## 5. Porta (U2)
`inside.png`: 384 × 216, town street behind opening. Draw `wall.png` next, 384 × 216 with open arch x244–299, crown y82, spring y110. `road.png` 384 × 216, basalt floor y170. Separate door leaves `door_left.png` / `door_right.png`, 28 × 70, closed top-left x244 / x272, y100. Open by hiding or sliding behind wall, clipped to opening; road remains continuous. Doors not baked into wall.

## 6. Regia (U6) + garden
`hall.png` 384 × 216, floor y184; raised dais begins x278 and top y130. `solium.png` complete throne, or draw `solium_back.png` then seated king then `solium_front.png`: all 56 × 84, top-left 288,46, seat y120, bottom y130. For king pose, adjust feet/seat anchor to actual character pose.
`garden.png` 384 × 216, floor y176, pergola, statues and fountain arranged. For Midas state use `garden_base.png` without interactive sculptures/fountain and place `garden_fountain.png` (40 × 40 at 191,136) and `garden_statue.png` (18 × 45 at 155,131 and 259,131) independently; apply golden replacement/tint in engine. Do not draw the individual pieces on top of the assembled garden.

## 7. Schola (U5)
`room.png` 384 × 216 floor y176; classroom benches and teacher chair are scenery. `mensa_magistri.png` 126 × 26 draw at 50,150 in front of seated teacher. `tabula.png` 18 × 14, `capsa.png` 16 × 18 and `abacus.png` 20 × 14 are separate tabletop props (bottom centre, e.g. y150). Preview teacher is the available avatar, not a seated animation.

## 8. Aquaeductus (U7)
`far.png` 384 × 216 transparent sky, hazy hill town. Code still draws ground and lower river. `aqueduct_broken.png` 384 × 216 with ragged ends, draw at 0,0. Original deck spans:
- x0–68 and x92–124: y128
- crumbling x124–172: y128, represented by removable blocks
- x172–260: y108
- x340–384: y128

Repair A (x68–92): `repair_a.png` 24 × 56 at (68,128).
Repair B (x260–340): **the two neighbouring deck levels differ by 20px**. To fill the gap and match both adjacent top edges, the proposed design has two flat spans and one step at x300. Use `repair_b.png` 80 × 76 at (260,108), OR its independently placeable halves `repair_b1.png` 40 × 76 at (260,108), `repair_b2.png` 40 × 56 at (300,128). Claude will need two collision spans and a water transition/short fall or choose a different repair geometry; please review before integrating.
- `block_12.png` is a generic 12 × 12 tile, variants `block_12_1.png` … `block_12_4.png` supply four distinct crumbling blocks at x124/136/148/160, y128. Draw and remove independently.
- `water_2f.png` 32 × 8: two side-by-side frames, each 16 × 8, horizontally tileable. Draw only where the channel is connected and at deck top, crop final tile to fit. For the level mismatch, use a short animated vertical fall/transition in code if desired.
- `fontana_dry.png` 40 × 40, `fontana.png` 80 × 40 two 40 × 40 frames, bottom-centre (350,128). Only draw flowing state once the repaired channel is complete.

## 9. Ignis
`villa.png` / `villa_fire.png` 384 × 216 at 0,0, width x206–353, roof y60, eave y88, floor y176. Villa rustica walls, roof, shutters, pergola; fire state has darkened plaster and glowing windows. Flames remain dynamic, placed by game's existing hiFlame; no baked flame duplicates. Use the shared Vicus sky, mountains and hills; continue drawing ground at y176. Change to normal variant when extinguished.

## Integration and follow-up
All 68 runtime/prop PNGs are candidates, including optional/assembled convenience variants. The five sheets document 18 composed views. No change to main/test runtime, level logic, live site, or existing approved art. Batch B and later requests are intentionally not included. Please review this entire batch on test, especially the long aqueduct repair, Vesuvius street height, scrolling and interactive state alignment; send feedback in FEEDBACK.md.
