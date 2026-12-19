# Vicus fortification set

The first coordinated scenery set after the trees/architecture. Original image-generation concept art is provided for each, and the native pixel files are separate grid redrafts following Claude's specs.

| Concept | Native file | Size | Notes |
| --- | --- | --- | --- |
| [murus.png](murus.png) | [../native/murus.png](../native/murus.png) | 32 × 64 | Repeating crenels with transparent notches; staggered warm sandstone blocks. No side outlines. |
| [porta.png](porta.png) | [../native/porta.png](../native/porta.png) | 64 × 64 | Exactly two wall segments wide, same masonry bands; 36-pixel wide central opening, real transparent arch. |
| [turris.png](turris.png) | [../native/turris.png](../native/turris.png) | 48 × 88 | Corner tower with red pennant, slit window, projecting parapet. |

[**Scale and tile-seam preview**](fortifications-preview.png) — three connected wall segments, gateway, further wall and tower with the new 20 × 36 character, enlarged only with nearest-neighbour for review.

These are native-grid, not conversions: wall and gate share 9 opaque colours, tower 11, with transparent/opaque alpha only and full pixels. Ground line is on the bottom row. Wall and gate share the same periodic courses and parapet, so align their bottoms and top y position; place a tower wherever a wall end or corner should be. Tower is 24 pixels taller including the pennant. The gate's opening is transparent, so it is visual material only; an actual opening must not change collision or puzzle geometry until selected by David.

Concept prompts (built-in image generation with original villa and temple as references):
- **Murus:** narrow front orthographic Roman sandstone defensive wall 32×64 logical pixels, squared golden limestone ashlar blocks, repeating crenellation, continuous coping/mortar, no side face or outlines at seams, no doorway.
- **Porta:** 64×64 logical, Roman gateway front elevation, open semicircular transparent arch extending to the bottom, carved radial voussoirs, stone jambs, compatible crenellation and wall courses.
- **Turris:** 48×88 logical, taller square Roman defensive tower, simple front orthographic ashlar, narrow slit window, crenellated parapet, single red pennant on pole, warm sandstone.

Limit palette, crisp original retro pixel clusters and dark exposed outlines, no gradients or anti-aliasing, transparent background. No existing game assets copied.
