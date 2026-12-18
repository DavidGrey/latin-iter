# Side-profile villager costume kits

[Design concept sheet](concept-sheet.png) · [Native preview with existing hero for scale](native-preview.png) · [Hero walking frames](puer-walk-preview.png).

These are independent original native drawings following the already-selected side-profile hero's face and costume rig. The four requested villagers were designed with distinct dress, hair and headgear:

| Villager | Native composite | Design |
| --- | --- | --- |
| *puella* | [puella.png](../../native/puella.png) | Chestnut ponytail, cream sleeve, muted teal dress |
| *agricola* | [agricola.png](../../native/agricola.png) | Straw sun hat, beard, olive tunic |
| *senex* | [senex.png](../../native/senex.png) | Receding grey hair and pale beard, muted purple robe |
| *miles* | [miles_profile.png](../../native/miles_profile.png) | Bronze helmet with red crest, gold-toned segmented armor and red tunic |

The composites are 20 × 36 fine pixels, facing left, feet on row 35. The already-existing `native/miles.png` is untouched. In `../kit/`, each of the four has these files (substitute the Latin name for `<name>`):

| Suffix | Canvas | Origin |
| --- | --- | --- |
| `_head.png` | 20 × 18 | (0, 0) |
| `_head_blink.png` | 20 × 18 | (0, 0) |
| `_torso.png` | 20 × 14 | (0, 18) |
| `_legs_idle.png` | 20 × 36 | (0, 0) |
| `_arm_idle.png` | 20 × 36 | (0, 0) |

Composite in order: legs, torso, head, near arm. The girl has an extended skirt: keep the legs behind it. Her ponytail stays in the head canvas. Hips sit near y=29–30, shoulder near (12,20). Mechanically verified alpha, colour counts and canvas sizes; runtime animation of the new villagers is still Claude's work.

## Hero walk

The already-tested boy's head and red tunic remain pixel-for-pixel unchanged. New horizontal strips of eight 20×36 frames:

- [puer_walk_8f.png](../../native/puer_walk_8f.png), complete reference animation, 160×36.
- [puer_legs_walk_8f.png](../kit/puer_legs_walk_8f.png), legs only.
- [puer_arm_walk_8f.png](../kit/puer_arm_walk_8f.png), arm only.
- Suggested interval 100–140 ms per frame. Frames start with extended contact, pass and swing, reverse, then return. The near and far limbs use the same tested material colours; feet ground on the bottom row. No changes to velocity, collision, or jump behavior are intended.

[Loop with wolf comparison](../../refinements/animation-preview.gif).
