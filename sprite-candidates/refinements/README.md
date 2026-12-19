# Vicus refinements

| Request | New optional native asset | Preview / Notes |
| --- | --- | --- |
| Wall end cap | [murus_end.png](../native/murus_end.png), 16×64 | [Wall assembly](wall-preview.png). Place cap to left of wall; right column equals wall's left column on all 64 rows. Existing coping row 10 is untouched. |
| Closed gate | [porta_clausa.png](../native/porta_clausa.png), 64×64 | Every previously opaque masonry pixel is unchanged from `porta.png`; transparent arch filled with dark wooden doors. Keep scenery-only collision. Crenellations retain transparent sky. |
| Optional softer pine | [pinus_soft.png](../native/pinus_soft.png), 70×110 | [Before and after](pine-palette-preview.png); cypress-like greens and toned-down trunk. Silhouette/anchor unchanged. Original pine retained. |
| Stronger wolf walk | [lupus_walk_v2_4f.png](../native/lupus_walk_v2_4f.png), 144×20 | [Frames](wolf-walk-preview.png), [animation](animation-preview.gif). 4 unique 36×20 frames. Preserves head/body and tail palette; near/far legs now stretch, pass with alternating phase. Feet anchor bottom-center. Candidate, not a replacement until selected. |
| Blue bird variant | [avis2.png](../native/avis2.png), 14×10; [avis2_flap_2f.png](../native/avis2_flap_2f.png), 28×10 | [Palette comparison](bird-palette-preview.png). Exact silhouette and alpha of accepted original; muted blue wing shades, golden beak preserved. Same timing and body-center anchoring as avis. |

[Native image specifications](NATIVE_MANIFEST.json) record canvas dimensions, opaque colour counts and visible bounds for this batch. All native PNGs have binary alpha and at most 22 opaque colours. This batch builds on the reference pixels from PRs #1–3; it does not duplicate or edit their original files. No gameplay, code, or live-site changes.
