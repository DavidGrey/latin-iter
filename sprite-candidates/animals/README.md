# Vicus animals — native candidate strips

Original designs redrawn directly on the native fine-pixel grid, using [concept-sheet.png](concept-sheet.png) as a visual reference, not a resampling source. All frames face left, have binary alpha and baked dark outlines, and each uses 24 or fewer opaque colours. Render nearest-neighbour. Each cycle is one row of equally sized frames ordered from left to right.

| Animal | Native frame | Strip in `../native/` | Frame count | Suggested duration/frame |
| --- | --- | --- | --- | --- |
| Wolf · lupus | 36 × 20 | lupus_walk_4f.png | 4 | 150 ms |
| Wolf | 36 × 20 | lupus_growl_2f.png | 2 | 200 ms |
| Sheep · ovis | 24 × 16 | ovis_walk_2f.png | 2 | 200 ms |
| Sheep | 24 × 16 | ovis_graze_2f.png | 2 | 240 ms |
| Dog · canis | 28 × 18 | canis_walk_4f.png | 4 | 150 ms |
| Horse · equus | 48 × 36 | equus_walk_4f.png | 4 | 150 ms |
| Cat · felis | 18 × 12 | felis_idle_2f.png | 2 | 320 ms |
| Bird · avis | 14 × 10 | avis_flap_2f.png | 2 | 120 ms |

Each has a fallback single PNG (`lupus.png`, etc.). For ground animals use bottom-center anchoring; for bird, anchor at body center in flight. Horse has a clear, bare back: try rider placement near (24, 12) relative to the horse's frame and adjust visually. The walk cycles are art references, not a mandate for movement speeds or collision. Keep game logic unchanged.

[All frames at enlarged scale](frames-preview.png) · [Looping animation preview](animation-preview.gif). Preview timing is for visual inspection, not game configuration. No in-engine test has been performed.
