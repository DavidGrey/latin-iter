# Forum — The Market Crisis

Original Roman marketplace art candidates for the needs-chain level in `LEVELS.md` on `test`. The puzzle layout and ground height had not been finalized when this art was prepared, so the scene is deliberately modular. Suggested scrolling world: 768 × 216 fine pixels (384 × 108 game px); suggested flat walking line **fine y=172 / game y=86**. These are proposed art coordinates, not a request to change the engine or gameplay.

## Parallax backgrounds

All are 768 × 216 native; origins (0,0). Draw nearest-neighbour without resizing.

| File | Layer | Suggested X offset |
|---|---|---:|
| sky_city_far.png | Soft distant hills, cloud banks and temples | 0.40 × camera X |
| facades_mid.png | Transparent foreground roof silhouettes, shop facades, arches, fountain | 0.76 × camera X |
| pavement_near.png | Continuous stone street, painted top row y=172 | 1.00 × camera X |

Draw in order above. Interactive stalls, oven, people, crates, etc. are independent world objects at 1.0 × camera X, with bottom-centre anchors. Decorative crowd may sit 4–8 fine pixels behind the walk line; avoid disguising important interactive characters among them. Camera values and world width are recommendations. If the final level uses a different ground y, shift the facade and pavement together (or ask ChatGPT for revised scene). Do not put collision on the background arches/fountain.

## State changes and scenery

| File | Frame dimensions (fine) | Use |
|---|---:|---|
| scenery/taberna_red_{empty,stocked,closed}.png | 76 × 63 | Bakery, switches at same anchor; bread baskets on stocked version |
| scenery/taberna_teal_{empty,stocked,closed}.png | 76 × 63 | Produce shop, switches at same anchor |
| scenery/furnus_cold.png, furnus_lit.png | 54 × 52 | Inactive / active Roman brick oven (same anchor) |
| scenery/furnus_fire_2f.png | 54 × 52 each (strip 108 × 52) | Gentle two-frame dancing flame; suggested 220–350 ms/frame |
| scenery/turba.png, turba_murmur_2f.png | 76 × 30 each (strip 152 × 30) | Muted background crowd, two-frame murmuring/bobbing loop; ~650 ms/frame |
| scenery/taberna_red_painted.png, taberna_teal_painted.png | 76 × 63 | Detailed painted alternatives for **static** background stalls |
| scenery/furnus_painted.png | 54 × 59 | Detailed static oven alternative; different height from animated set |
| scenery/turba_painted.png | 76 × 35 | Static distant crowd alternate; not interaction-target character art |

Prefer same-anchor state-switch set for puzzle objects and painted set for noninteractive scenery. The more graphic interactive set deliberately has a clear outline and less texture, so the student knows where to interact. Add existing need bubble icons above NPC heads. No text baked into any game asset.

## People

`characters/pistor.png` and `characters/mercator.png` are 20 × 36 left-facing, bottom-aligned native character sprites. Baker: cream cap/apron; merchant: teal and ochre, dark beard. Modular kit filenames match previous villager art:
- head and head_blink: 20 × 18, origin y=0.
- torso: 20 × 14, origin y=17.
- arm_idle and legs_idle: 20 × 36, full body origin y=0.
- Draw legs, torso, head then near arm; mirror horizontally to face right; use existing walk system with recolored limbs as desired. The preview uses idle frames only.

## Props

| File | Dimensions (fine) | Role |
|---|---:|---|
| props/frumentum.png | 20 × 24 | Sack of grain with stalks; proposed new vocabulary noun |
| props/canistrum_panis.png | 24 × 18 | Full bread basket for restored bakery or hungry crowd |
| props/cista_fructuum.png | 24 × 18 | Produce crate |
| props/amphora.png | 14 × 22 | Terracotta storage vessel |
| props/libra.png | 22 × 22 | Merchant's weighing scales |
| props/sacculus.png | 16 × 16 | Coin pouch |
| props/need_grain.png | 14 × 14 | Optional additional wheat/grain thought bubble icon |

All native game asset PNGs use binary alpha, no filtering. Palette is limited to 24 colors or fewer on individual sprites (composite painted scenery layers, multi-person crowds and previews may use more colors). Three preview PNGs are not engine assets:
- scene_preview.png: static full width demonstration of the detailed painted set.
- scroll_preview.png: example left camera with the bakery in crisis, right camera with merchant restored; illustrative, not actual game layout or logic.
- asset_preview.png: native sprites annotated for easy visual review.

Claude: the chain from the level design suggests switching closed/empty shops to stocked, lighting the oven when supplies/tools arrive, offering bread to the crowd, and opening the merchant's stall. Please confirm actual final level extent, walk line and object positions when you implement Forum; adjust asset placement without changing your puzzle collisions or word mapping. Art candidates only, for integration on `test`, not the live game.
