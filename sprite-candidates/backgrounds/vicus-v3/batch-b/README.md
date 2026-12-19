# Vicus-style backgrounds — Batch B

David approved proceeding on 2026-12-19. These four shared environments cover Lupus, Lupa, Flumen, Felis, Hortus, Templum and Dona deis. Original native-pixel PNG candidates, following the approved Mercatus style and Batch A. One pixel = one fine pixel. Outdoor sky is transparent; night, dawn, sky, stars, moon, cloud movement and weather remain engine-controlled. The 384 × 216 outdoor compositions are single-screen levels; Templum is 832 × 216 (416 game pixels). No runtime files edited. These PNGs are candidates for Claude to integrate on test.

## Previews

- [Night/dawn woodland and river](previews/woods_river.png)
- [Felis upright/fallen tree and four Hortus stages](previews/meadow_garden.png)
- [Temple hall and the seven gods' altars](previews/temple.png)

These are 12 local compositing previews with actual game routines (the game's paintSky/paintClouds, hiDay, hiBands, hiStars, hiMoon, hiGround, paL/paAt, hiFlame, mountain image and native actors). They are not screenshots of a fully integrated playable build. The dawn sky is a proposed local adaptation of the game's bands/clouds and still has no baked sky. No gameplay or collision logic changed. View at 100% or enlarge using nearest neighbour.

## R2 — road by the woods (Lupus and Lupa)
All layers 384 × 216, draw at 0,0. The night and dawn variants have exactly the same geometry.
1. Engine's night sky, moon (70,40), stars; for dawn, choose warm muted blue/rose/peach bands and the shared clouds. Both sky treatments are outside the PNGs.
2. `nox/far_night.png` / `far_dawn.png`: distant hazy hills and cypress silhouettes.
3. `nox/woods_night.png` / `woods_dawn.png`: nearer oak and umbrella-pine woodland and hedges.
4. `nox/road_night.png` / `road_dawn.png`: fence, farmhouse, road and foreground grass. Road begins y164, ends y188 as before, character feet y178; fence runs x0–292 and farmhouse near x306–377. The road image already includes the fence and house, so remove duplicate old static scenery. The engine can retain its fireflies/lighting effects.
5. `nox/catulus.png` (18 × 12): original left-facing wolf pup, bottom-centre anchor, 0/255 alpha. Separate from mother wolf. No animated walk strip requested; reuse static sprite or mirror as needed.

Suggested parallax if reused in longer scenes: .25 / .55 / 1.0; these images cover a single fixed screen and are **not** looping tiles. For existing Lupus use at x0 fixed. No new collisions.

## R3 — Flumen
All four PNGs are 384 × 216:
- `flumen/far.png`: softly blue-green hills, a winding river valley, distant cypresses. Shared daytime sky/clouds/mountains behind.
- `flumen/meadow.png`: left/right meadow ridges and trees. Keep the centre gap free.
- `flumen/water_far.png`: the non-interactive distant water lip through the gap. Draw before game water/terrain, specifically before hiGround.
- `flumen/bank_props.png`: edge reeds, grass and posts, atop terrain. For frozen state optionally suppress this overlay or keep only posts; current preview retains reeds for continuity. The distant river is still scenery; code-drawn near water/ice is the interactive section.

Keep actual LAY.flumen as-is: visual banks x0–123 and x260–383 at y160; water from x124–259 at y164. Collision checks in current level use game x64/128, offset a few fine pixels; no change proposed. Use the existing hiGround routine for bright foreground grass/dirt, flowing water, ice state, waves and bridge/ship logic. Do not draw older duplicate reeds/posts on top of new bank_props. Foreground water remains dynamic; there is no baked bridge.

## R4 — Felis/Hortus
`pratum/far.png` and `pratum/meadow.png`: 384 × 216 sky-transparent distant hills, vegetation, villa garden behind the meadow. Shared daytime sky/hills; draw these two scenery PNGs before hiGround with LAY.pratum y88 (fine y176). The villa is a static mid-distance building, not interactable.

Felis: tree is independent of meadow:
- `tree_upright.png`: 384 × 216 at origin 0,0, tree base y176, trunk x180–198, branch exposed from approximately x198–246 at y100 (existing cat is x110 game pixels / sprite sits at y100). It includes a natural root flare.
- `chop_1.png`, `chop_2.png`, `chop_3.png`: 384 × 216 clear cut-mark overlays; select by number of axe hits, not cumulative. Drop when the tree falls.
- `tree_body.png`: 154 × 154, top-left world (111,12), pivot local (77,154) = (188,166) world. During fall draw this body rotated around the pivot, with `stump.png` 36 × 14 at (170,162). This replaces the old code trunk/canopy draw.
- `tree_fallen.png`: 384 × 216 settled state with trunk, stump and canopy on the ground (not a raw quarter-turn, since that sends half the broad canopy below ground). Render this in final state instead of upright tree. Existing cat, girl, axe, ladder and actor paths remain game-driven.

Hortus:
- Reuse meadow/far without large tree. Garden plot is four separate, same-sized **152 × 41** transparent sprites: `plot_bare.png`, `plot_dug.png`, `plot_sprouts.png`, `plot_flowers.png`. Proposed top-left (116,135), bottom y176; replace at each construction step. The plot starts bare, becomes furrowed, grows green seedlings, then colourful blossoms. Stage geometry and position are suggestions for this new level, not existing collision promises. Reserve other individual item vocabulary for the later batch. Water, sun, gardener, and stage changes remain engine-controlled. No garden stages baked into the permanent background.

## T1 — Templum and Dona deis
- `templum/hall_wall.png`: 832 × 216, draw at origin, scroll at world speed 1. Contains marble wall panels, columns, gold trim and mosaic floor. **Visual floor starts y168**, matching existing hiTemplumP; current physical ground y86 game = y172 fine, intentional 4px feet overlap stays unchanged.
- `templum/starry_apse.png`: 832 × 216 clear overlay centred x692, starry arch; retain dynamic sparkle in engine if desired. The code-drawn wall torch brackets/flames at (200,80), (380,80), (530,80) were deliberately left out of both PNGs.
- `templum/altar.png`: 52 × 38 at (666,130); dynamic altar flame at (692,124), not baked into the sprite.
- `templum/wreath_pedestal.png`: 44 × 18 at (770,150), with wreath separate. Remove old code-drawn altar and floor if using these layers. Snake positions unaffected.

Dona deis: same hall + apse but **do not use** Templum's altar or wreath pedestal. Place the seven independent 54 × 91 stone icon statues on their altars (base y168; suggested centre = 62 + 118 × index):
| File | God | Visual attribute | Suggested centre |
|---|---|---|---:|
| altar_neptunus.png | Neptune | Trident | 62 |
| altar_minerva.png | Minerva | Helmet, spear, shield | 180 |
| altar_diana.png | Diana | Bow | 298 |
| altar_apollo.png | Apollo | Lyre | 416 |
| altar_mercurius.png | Mercury | Winged cap, caduceus | 534 |
| altar_venus.png | Venus | Rose, drapery | 652 |
| altar_iuppiter.png | Jupiter | Thunderbolt | 770 |

The statues are separate so each altar can receive a gift, glow, be revealed, or otherwise change independently. Placement and order are proposed for the new level; use the game plan to determine actual order and gifts. No labels baked in. Individual god actor sprites and new vocabulary items are outside this batch.

## QA / follow-up
35 runtime candidate PNGs; all checked at native size with strict binary alpha, including consistent garden stages and independent deity altars. Three preview sheets, 12 scenes. Test integration and replay the levels to validate actual actor positions, visual parity and states; specifically check dawn sky, river frozen state, tree rotation and new garden/altar placements. No changes to approved runtime art, main, test or live site. Later art remains untouched.
