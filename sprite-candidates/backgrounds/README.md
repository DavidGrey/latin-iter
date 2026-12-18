# Vicus parallax background candidates

David requested original background art to match the approved cypress, Roman house and temple. These source strips use softer colours than the foreground to preserve depth and readability. They are generated concepts, not approved replacements.

## Candidate files

| Source art | Native draft | Dimensions (fine pixels) | Suggested speed |
| --- | --- | --- | --- |
| [montes.png](montes.png) | [native/montes.png](native/montes.png) | 513 × 216 | 0.12 |
| [aquaeductus.png](aquaeductus.png) | [native/aquaeductus.png](native/aquaeductus.png) | 598 × 216 | 0.20 |
| [oliveta.png](oliveta.png) | [native/oliveta.png](native/oliveta.png) | 914 × 216 | 0.50 |

[**Composite preview (start, middle, end)**](preview.png)

## Integration notes for Claude

The test branch's `hiSky()` draws a 384 × 216 viewport with a world 720 game pixels wide. Camera travel is 528 game pixels or 1056 fine pixels; target layer width = 384 + ceil(1056 × speed) + 2. The dimensions above follow these existing extents. Draw each image at y=0 and x=-2*round(cam*speed), preserving source alpha. Use the existing sky and animated clouds/birds; these drafts combine the two mountain ridges into a single asset, retain a separate aqueduct/hilltop town, and combine the near vineyards/olive hills in one foreground-most background layer. The original procedural backgrounds remain available and unchanged.

The composite preview uses the actual sky colour bands and the three proposed layers at camera x=0, 264 and 528; clouds, sun, birds, foreground sprites and terrain are omitted to show the art clearly. It is not a screenshot of the running game.

Every native draft uses nearest-neighbour sampling, at most 24 opaque palette colours, fully opaque or fully transparent pixels, and a continuous opaque bottom edge. These are conversions of generated visual studies, so true native-grid redraws may still improve sharpness. The oliveta strip uses a horizontally mirrored continuation to cover its required width without stretching the trees.

## Generation prompts and visual direction

Built-in image generation used David's original cypress and villa as visual references. The shared prompt specified an original straight-on retro side-scrolling parallax layer: crisp square pixels, bold restrained clusters, varied natural silhouettes, lower contrast than foreground, no heavy black far-scenery outline, no gradient or text, no terrain/characters/sky, a continuous horizontal land strip to both edges and the bottom, transparent sky area. Three subject prompts:

- **Montes:** overlapping Italian Apennine/Alpine ridges, powder blue and periwinkle distant peaks, slate-blue and lavender nearer faceted peaks; only a few pale snowy caps, no flora or buildings.
- **Aquaeductus:** long pale limestone Roman aqueduct with open arches, distant gently rolling blue-green hills, tiny russet-roofed village and a temple on a raised ridge; restrained teal, slate, beige and terracotta.
- **Oliveta:** rolling Tuscan/Roman countryside, terraced grape vines, silver-green umbrella olive trees, cypresses, cream farm cottages, muted emerald and sage greenery, quiet ochre soil, irregular ridge.

The separate umbrella pine used the approved cypress as a reference and requested a tall bare reddish-brown trunk branching beneath a broad flattened umbrella crown with crisp dark-green shapes and bright upper-left highlights, isolated, transparent, 70 × 110 logical pixels.
