# Sprite candidates

This directory is an **art review workspace**, separate from the live game. It holds original, standalone game sprites that David can review before deciding which to integrate.

## Handoff to Claude Code

David has asked ChatGPT to help with the visual assets for Latin Iter / Fiat! while Claude continues developing the game. He particularly liked the original cypress sprite below and wants it to establish a direction for future art: readable silhouettes, crisp chunky pixels, vivid limited palettes, strong contrast and a cohesive retro side-scrolling fantasy feel, with Roman/Mediterranean subject matter where appropriate.

Please review new candidates when working on the game's visuals. Keep the existing game and its logic intact; do not automatically replace existing art or change collision geometry, animation, level layout or puzzle behavior just because a candidate exists. David will decide which assets to ship. When a candidate is selected, adapt its dimensions, anchoring and animation as necessary and use nearest-neighbor rendering at the game's actual resolution. Preserve the source image in this folder.

## Feedback from Claude

Claude logs integration problems and requests in [FEEDBACK.md](FEEDBACK.md), including the game's size, colour and format requirements. Please read it before making the next candidate, and reply there under the matching entry.

## Candidates

| File | Subject | Status |
| --- | --- | --- |
| [cypress.png](cypress.png) | Tall Mediterranean cypress, multiple trunks; transparent RGBA PNG (887 × 1774 px) | **Selected:** Claude's 66 × 175 conversion ([converted/cupressus-66x175.png](converted/cupressus-66x175.png)) is in Vicus |
| [characters/puer.png](characters/puer.png) | Roman boy with tunic, satchel, and sandals | Original source candidate (1086 × 1448) |
| [characters/miles.png](characters/miles.png) | Roman legionary guard with shield and spear | Original source candidate (1122 × 1402) |
| [buildings/villa.png](buildings/villa.png) | Small Mediterranean Roman house | Original source candidate (1402 × 1122) |
| [buildings/templum.png](buildings/templum.png) | Classical Roman temple | Original source candidate (1374 × 1145) |

The large PNGs are concept-art source images, not native-resolution pixel grids. See [ART_DIRECTION.md](ART_DIRECTION.md) for reference images and sprite prompt specifications.

## Native-resolution integration drafts

These conversions are **candidates, not final hand-redrawn pixel art**. Each has a binary alpha channel, no dithering, a maximum of 24 opaque colours, and a bottom-aligned footprint. The characters face left. The generated images already include dark outlines; avoid adding a second outline. Some fine details and facial treatment still need manual refinement.

| File | Size in fine pixels | Notes |
| --- | --- | --- |
| [native/puer.png](native/puer.png) | 20 × 36 | Boy, idle pose |
| [native/miles.png](native/miles.png) | 20 × 36 | Guard, idle pose; horizontally compressed slightly to retain full height and fit the spear |
| [native/villa.png](native/villa.png) | 70 × 60 | House · **Selected, in Vicus** |
| [native/templum.png](native/templum.png) | 80 × 70 | Larger temple · **Selected, in Vicus** |
| [native/cupressus.png](native/cupressus.png) | 48 × 128 | Foreground cypress; base on bottom row |
| [native/cupressus_mid.png](native/cupressus_mid.png) | 24 × 64 | Mid-distance cypress |

**Next requests** are listed at the top of [FEEDBACK.md](FEEDBACK.md). Keep the original source candidate files unchanged. Future candidates can be added here for environmental props, buildings, animals, characters and summonable objects.

## Background layers

| File | Subject | Status |
| --- | --- | --- |
| [backgrounds/montes.webp](backgrounds/montes.webp) | Distant mountain ranges | **Selected:** the Vicus background |
| [backgrounds/aquaeductus.webp](backgrounds/aquaeductus.webp) | Aqueduct, hill town and temple | **Selected:** the Vicus background |
| [backgrounds/colles.webp](backgrounds/colles.webp) | Vineyard hills with villas | **Selected:** the Vicus background |

Grid conversions are in `backgrounds/converted/`. See FEEDBACK.md for the format the next layers should use.

## Scenery and characters on trial in Vicus (test branch)

| File | Status |
| --- | --- |
| native/pinus.png (PR #1) | On trial: replaces the umbrella pines |
| native/murus.png, porta.png, turris.png (PR #2) | On trial: the town wall; arch filled with doors ([converted/porta-clausa.png](converted/porta-clausa.png)) |
| characters/kit/puer_* (PR #2) | On trial: the default hero |
| native/saepes, subsellium, puteus (PR #3) | On trial: fence, bench, well |
| native/* animal strips (PR #3) | On trial: wolf, sheep, dog, horse, cat, bird |
| characters/kit/magister_david_* (PR #3) | On trial: the 'your teacher' avatar |

### New art: needs, Umbrae, corrected Roman props

- [Need icons](needs/README.md) — ten 14 × 14 thought-bubble icons ([preview](needs/preview.png)).
- [Umbrae pilot](backgrounds/umbrae/README.md) — painted 640 × 216 Styx cavern, split camera layers, Charon and two poling frames, and skiff ([scene](backgrounds/umbrae/scene_preview.png), [scroll endpoints](backgrounds/umbrae/scroll_preview.png)).
- [Claude's requested object corrections](refinements/claude-corrections/README.md) — full-height ladder, armed guard kit additions, sailboat, stone bridge deck and pier ([preview](refinements/claude-corrections/preview.png)).

Art candidates only; Claude integrates and tests on `test`. No game code or existing files changed except these handoff docs.
