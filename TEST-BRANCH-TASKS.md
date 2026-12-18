# Test-branch tasks — art batch (started 2026-12-18, evening)

Everything here is on `test`. Nothing goes live until David says **"Merge and go live"**.
Status marks: ☐ to do · ◐ in progress · ☑ done · ✗ skipped (reason given)

## A. Foundations
- ☑ **A1 · New characters everywhere.** Side-view animated villagers, the boy hero, Magister David and ChatGPT's animals in *every* level, not only Vicus. `?oldart` switches it off for comparison.
- ◐ **A2 · Shared toolkit.** One set of drawing helpers that any level can use: day, dusk and night skies, ChatGPT's painted hills and mountains (tinted for night), a ground strip that matches each level's walkable line, plus the pines, cypress, villa, fence, well and wall.

## B. Repaint level backgrounds in the new style (single-screen levels)
Each one keeps its exact layout (ground height, river, platforms, goal), so puzzles don't change.
- ☑ B1 · Lupus (`nox`): night farm
- ☑ B2 · Flumen: river crossing
- ☑ B3 · Felis (`pratum`): meadow and tree
- ☑ B4 · Porcus (`rus`): farm
- ☑ B5 · Ignis (`villa`): burning villa
- ☑ B6 · Aquaeductus
- ☑ B7 · Porta: city gate
- ☑ B8 · Templum, Regia, Schola, Fur (`tecta`): town and indoor scenes, if time allows
- ☐ B9 · Mare, Vesuvius, Spelunca, Circus and the five myth levels: these need new art from ChatGPT first (sea, volcano, cave, arena, underworld, labyrinth)

## C. ChatGPT
- ☑ C1 · Check for new PRs (start of batch). Result: nothing new since PR #3.
- ☑ C1b · PR #4 arrived mid-batch (villager kits, hero walk, objects, wolf walk v2, blue bird, softer pine, wall end cap, closed gate). Tried on `test` in one commit, so it can be reverted alone. Not used yet: the ladder (too short for climbing), the soldier kit (the gate guard needs his spear and shield), the boat and bridge (see FEEDBACK), and the closed gate (Vicus has no closed state).
- ☑ C2 · Art requests for the levels in B9, with exact sizes and palettes

## D. Testing
- ☐ D1 · Full battery: every success word and every fail word in all 20 single-screen levels
- ☐ D2 · Vicus: play it through (river, wolf, all three folia, wall, wreath)
- ☐ D3 · No console errors on load, in every level, with and without `?oldart`
- ☐ D4 · Spot checks: chosen avatars, riding, carrying, Mythologia and Provocatio modes, a phone-sized screen
- ☐ D5 · Fix whatever fails, then re-run the failures

## E. Report
- ☐ E1 · Before/after screenshots and a summary of what passed, what changed and what needs David's call
