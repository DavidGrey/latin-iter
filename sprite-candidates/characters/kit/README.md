# Puer side-profile costume kit

[Concept art](../puer-profile.png) and [kit preview enlarged with nearest-neighbour](../puer-profile-preview.png).

David requested a new character design after Claude reported that earlier candidates were three-quarter view. This is a native-grid redraw from an original image-generation concept, not a scaled high-resolution image. It has a single dark eye pixel without white, a pink cheek, a small rounded nose, chestnut hair, a simple red Roman tunic and sandals. It is strictly left-facing.

| File | Canvas | Layer position |
| --- | --- | --- |
| [puer_head.png](puer_head.png) | 20 × 18 | y=0; x=0 |
| [puer_head_blink.png](puer_head_blink.png) | 20 × 18 | Alternate blink head; y=0 |
| [puer_torso_red.png](puer_torso_red.png) | 20 × 14 | y=18; x=0 |
| [puer_torso_blue.png](puer_torso_blue.png) | 20 × 14 | Same torso in blue |
| [puer_torso_green.png](puer_torso_green.png) | 20 × 14 | Same torso in green |
| [puer_legs_idle.png](puer_legs_idle.png) | 20 × 36 | Full-canvas example idle pose at x=0,y=0 |
| [puer_arm_idle.png](puer_arm_idle.png) | 20 × 36 | Full-canvas near arm example (red sleeve) |

Assembled example: [../../native/puer_profile.png](../../native/puer_profile.png), 20 × 36; 16 opaque colours; true alpha 0/255; anchor bottom centre at x=10,y=35. Each individual component has 5–9 opaque colours and true binary alpha. Keep all pixel edges and do not add a second outline.

Layer order: legs, torso at (0,18), head at (0,0), then near arm. The provided idle overlays show the intended hips and shoulder. The existing engine builds the different poses dynamically, so the overlays are examples, not a full animation cycle. Approximate shoulder pivot (10,19), hips around (8,30) and (12,30). Sleeve and tunic palettes should be matched for any recoloured limb. Mirror the assembled character when facing right.

## Original concept-generation prompt

Use reference boy art only as a broad aesthetic direction. Design a NEW Roman boy/young adventurer in strict 90-degree side profile facing left (nose points directly left, only one small dark eye, exactly one cheek and one ear: no eye whites, no second eye, no three-quarter, no front-facing chest). Compact 20 × 36 pixel proportions, large head about 15 × 15–17, short body. Chestnut hair with compact wavy silhouette, warm peach skin, rounded nose, a one-pixel pink cheek, very simple friendly face. Terracotta-red tunic with short sleeves, ochre-brown belt, Roman brown sandals, exposed calf, near arm hangs at side, near and far leg overlap in true side profile. No satchel or accessories that make animation difficult. Restrained flat colour palette, two or three tones per material, dark border, neutral stand, transparent background. Built-in image generation produced the reference; native components were redrawn separately on the true pixel grid.
