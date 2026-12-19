# Myth, needs, and Ludi — native sprite candidates

[Contact sheet](preview.png). All assets are native fine pixels, left-facing by default, with transparent background and fully opaque/clear alpha. Imported sprite outlines are included; no procedural outline or interpolation needed. No engine changes.

## Monsters
| File | Fine pixels |
|---|---:|
| `monsters/minotaurus.png` | 24×40 |
| `monsters/medusa.png` | 24×36 |
| `monsters/cerberus.png` | 52×26 |
| `monsters/cyclops.png` | 56×80 |

Bottom-centre anchor, feet on bottom row. Each has an optional matching `_idle_2f.png` strip, same frame size, **idle first, blink second**. Use idle most of the time; second frame only for brief blink (e.g. 100–150 ms once every few seconds). No attack or walk cycle claimed. Cerberus has three separate staggered heads; Cyclops has one large visible eye.

## Need icons
`needs/need_tool.png`, `need_baker.png`, `need_padlock.png`, `need_hurt.png`, `need_mappa.png` are 14×14 and include dark outlines. `need_shut.png` aliases the padlock if the game uses that key. Use the existing thought bubble renderer.

## Ludi
- `ludi/auriga_ruber.png` and `auriga_viridis.png`: red and green charioteer tunics, leather straps, racing headband.
- `ludi/praeco.png`: a cream toga with purple trim, holding the white mappa. The separate `praeco_arm_mappa.png` is the flag-holding arm pose.

Each kit follows the existing avatar slot geometry: 20×36 assembled, head and head_blink 20×18 drawn at y0, torso 20×14 placed at y17, full-canvas 20×36 legs_idle and arm_idle. Stack legs, torso, head, arm (use arm_mappa on the official to display the signal). The race official's release/drop action can be driven by the engine; no animated cloth trajectory is supplied. Existing modular faces/legs are retained where appropriate for visual continuity and new costume elements are drawn specifically for these characters.
