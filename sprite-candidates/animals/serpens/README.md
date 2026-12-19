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
