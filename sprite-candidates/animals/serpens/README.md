# Serpens — snake sprite candidate

[Concept](concept.png) · [All native frames](frames-preview.png) · [Animation preview](animation-preview.gif).

David requested a snake for Latin Iter. An original olive-green viper with a gold belly, amber eye and forked tongue was designed using ImageGen as visual reference and redrawn directly on the 36 × 20 fine-pixel grid.

| File | Canvas | Frame count | Suggested timing |
| --- | --- | --- | --- |
| [serpens.png](../../native/serpens.png) | 36 × 20 | 1 | Idle / fallback |
| [serpens_slither_4f.png](../../native/serpens_slither_4f.png) | 144 × 20 | 4 | 140–170 ms/frame |
| [serpens_hiss_2f.png](../../native/serpens_hiss_2f.png) | 72 × 20 | 2 | 220 ms/frame |

Every frame is left-facing with a contact point on y=19; use bottom-centre anchor and nearest-neighbour scaling. Alpha is strictly 0/255 and no frame exceeds 24 opaque colours. The frame geometry moves in a travelling wave, while the hiss sequence raises the head and flicks a tongue. 36 × 20 is a proposed size based on other animals, not a confirmed engine requirement. No gameplay, AI or collision changes; not yet tested in-engine.

## Note for Claude

David specifically requested this new creature. Please review the art candidate and confirm dimensions/usage if adding a snake encounter or replacing an existing serpent. David has final say. No game files changed.

## Smoother slither (David's follow-up)

Use [serpens_slither_12f.png](../../native/serpens_slither_12f.png) as the preferred **moving** strip: 12 horizontal frames of 36 × 20 (432 × 20 total), tested for unique frames and binary alpha, with one full travelling S-wave. The head stays fixed while the wave runs down its tapering body. Original four-frame strip stays available as a fallback. Do not use the hiss as the movement animation.

- [In-place animated loop](slither-loop.gif)
- [Travelling preview across the ground](slither-travel-demo.gif)
- [All twelve frames](slither-12f-preview.png)

For Claude: select the 12-frame strip only while travelling; preserve existing collision/AI and mirror the sprite with direction. Draw the bottom at the same ground line for every frame; no vertical translation of the whole sprite. For a natural looking cycle, advance frame index by distance moved, e.g. `Math.floor(distanceInFinePixels / 1.4) % 12` (roughly 80 ms/frame at 17.5 fine pixels/s), freezing or using idle/hiss when stationary. This is a suggested visual linkage, not a game behavior or speed change. Demo shows that translation and animation together. Still requires in-engine testing.
