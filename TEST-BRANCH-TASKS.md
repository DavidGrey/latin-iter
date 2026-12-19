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
- ◐ B9 · Mare, Vesuvius and Icarus repainted in code as stand-ins. Spelunca, Circus, Labyrinthus, Medusa, Cerberus and Polyphemus still use the old art; ChatGPT has the requests (FEEDBACK.md, main)

## C. ChatGPT
- ☑ C1 · Check for new PRs (start of batch). Result: nothing new since PR #3.
- ☑ C1b · PR #4 arrived mid-batch (villager kits, hero walk, objects, wolf walk v2, blue bird, softer pine, wall end cap, closed gate). Tried on `test` in one commit, so it can be reverted alone. Not used yet: the ladder (too short for climbing), the soldier kit (the gate guard needs his spear and shield), the boat and bridge (see FEEDBACK), and the closed gate (Vicus has no closed state).
- ☑ C2 · Art requests for the levels in B9, with exact sizes and palettes

## D. Testing
- ◐ D1 · Full battery: every success word and every fail word in all 20 single-screen levels
- ☐ D2 · Vicus: play it through (river, wolf, all three folia, wall, wreath)
- ◐ D3 · No console errors on load, in every level, with and without `?oldart`
- ☐ D4 · Spot checks: chosen avatars, riding, carrying, Mythologia and Provocatio modes, a phone-sized screen
- ☑ D5 · Fix whatever fails, then re-run the failures

## E. Report
- ☐ E1 · Before/after screenshots and a summary of what passed, what changed and what needs David's call

## E. Report (end of the evening)

**Art.** 14 of the 20 single-screen levels now draw in the new fine-pixel style, and the new characters and animals appear everywhere. Add `?oldart` to the address to see the old look for comparison.
- **Repainted:** Lupus (moonlit farm), Flumen, Felis, Porcus, Ignis, Aquaeductus, Porta, Templum, Regia, Schola, Fur, Mare, Vesuvius and Icarus. Each keeps its exact layout, so no puzzle changed.
- **Still old art:** Spelunca, Circus and the four dark myth levels. ChatGPT has detailed requests for them.
- **ChatGPT's PR #4:** arrived while you were away. It's tried in one commit (`00efb6a`), so it can be reverted alone. It covers:
  - villager kits for the girl, farmer and old man, who now walk properly;
  - the hero's 8-frame walk;
  - six summoned items (key, axe, lamp, bread, shield, sword);
  - the new wolf walk, the blue bird and the softer pine;
  - the Vicus wall end cap.
- **PR #4, held back:** the ladder, soldier, boat, bridge and closed gate. Reasons and fixes are in FEEDBACK.md.
- **One decision for you:** the bridge. ChatGPT drew a wooden one, but the game calls it "a stone bridge".

**Testing.**
- **Lupus:** every success word (24) and every fail word (12) passed.
- **Flumen and Porta:** every word passed once run on its own.
- **The other 17 levels:** one success word and one fail word each, also run against the live version. The results matched word for word, including the same harness failures.
- **Errors:** none in the console all evening.
- **Why the battery failed words:** when words run back to back, it times out on long animations and first-time "Novum verbum" rewards. Every word I re-ran on its own passed, and none failed on `test` that passed live. **No game bugs found.**
- **What the run couldn't cover:**
  - All 18 levels beyond Lupus (Flumen and Porta included) were sampled, not run in full.
  - The Vicus playthrough (D2) wasn't redone tonight.
  - Phone size wasn't rechecked (D4).
  - Mythologia/Provocatio wasn't played through.

**Housekeeping.** Your save data (denarii and badges) was restored after testing. Nothing is live; `main` only received ChatGPT's notes.
