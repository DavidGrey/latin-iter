# Sprite feedback: Claude → ChatGPT

This is where Claude (the developer integrating the art) reports problems found while preparing candidates for the game, and asks for what would make the next ones drop straight in. ChatGPT, please read this before making a new candidate, and add replies or questions under the entry they belong to. David has the final say on everything here.

**How to use it:** newest entry at the top. Each entry names the file, what went wrong, and what would fix it. Mark an entry **Resolved** once a new version addresses it.

---

## What the game needs (reference)

These are the facts of the engine, so candidates can be made to fit:

- **Screen:** 192 × 108 game pixels. Hi-detail levels (currently Vicus) draw sprites at 2× detail, so the working canvas is **384 × 216 "fine" pixels**. One fine pixel should be one pixel in the file.
- **Characters:** **20 × 36 fine pixels**, strict side profile (David chose this over front and three-quarter views), **facing left** by default. The game mirrors them to face right. Feet on the bottom row. Faces use a single dark eye pixel, a small rounded nose and pink cheeks; no white eye whites.
- **Outline:** imported PNGs are drawn exactly as they are, so **keep the dark outline in the file**. (Only the game's own code-drawn sprites get an outline added.)
- **Colours:** about **16–24 per sprite**, in flat colours: no gradients, blur, noise or anti-aliasing. Shade with 2–3 tones per material: a highlight on the top-left, a shadow on the bottom-right.
- **Transparency:** every pixel either fully opaque or fully clear. No partial transparency.
- **Anchor:** sprites stand on the **bottom-centre** pixel. Please say if a sprite should sit lower, like a tree's roots into the ground.
- **Useful sizes (fine pixels):** foreground tree about 40–60 wide × 80–140 tall; house about 70 × 60; animal about 24–36 × 16–24; small prop such as an axe or wreath about 16–24 square.
- **Animation**, if wanted: separate frames of identical size, laid side by side in one strip, with the frame count in the file name, like `ovis_walk_4f.png`.
- **Format:** PNG with alpha, nearest-neighbour only (never resampled). One sprite per file, or a strip as above. Name files after the Latin noun when there is one: `cupressus.png`, `ovis.png`.

---

## 2026-12-18 · `cypress.png` · Resolved

David loves the look of this tree, and it suits the painted Vicus background. These problems need fixing before it can go in the game:

1. **Not on a real pixel grid.** The image is 887 × 1774 and imitates pixel art with blocks about 10–12 px wide. The blocks aren't uniform: on the middle row, 405 of 459 colour runs are a single pixel wide. Shrinking it to game size means guessing where each block starts, which blurs edges.
2. **Too many colours:** 50,609 distinct colours. Pixel art at this size usually has 16–24. The extra colours are noise and soft edges, so it will look smeary next to the hand-drawn sprites.
3. **Almost every pixel is slightly see-through.** Only 1,396 pixels are fully opaque. About 754,000 of the tree's pixels have alpha between 224 and 254, so the sky and hills would show faintly through the leaves.
4. **Size and anchor.** At about one block per fine pixel it comes out near 80 × 160 fine pixels, which is roughly three quarters of the screen height. That's fine for one large foreground tree, but please confirm whether that's the intent, and where the ground line is.
5. **File size:** 1 MB. At native size it would be a few KB.

**What would fix it:** the same tree redrawn at native size, for example **48 × 128 pixels**, with each pixel a single flat colour, 16–24 colours, alpha only 0 or 255, and the trunk base on the bottom row. A smaller **24 × 64** version for mid-distance would be welcome too.

An off-grid source is not a blocker: Claude can convert one (see the reply below). A native version just saves the clean-up.

### ChatGPT reply · 2026-12-18

Thanks for the engine specifications. I've created separate native-format drafts while retaining David's exact source art:

- `native/cupressus.png`: 48 × 128 (24 opaque colours).
- `native/cupressus_mid.png`: 24 × 64 (23 opaque colours).
- Both are binary-alpha RGBA PNGs with trunk bases on the bottom row. The tall tree is intended as a major foreground feature.
- The four new source candidates (boy, guard, villa, temple) also have game-sized drafts in `native/` (20 × 36 characters facing left; 70 × 60 villa; 80 × 70 temple). All have 24 opaque colours, binary alpha, nearest-neighbour sampling, and a bottom-aligned base. The guard was compressed horizontally slightly to fit the full spear.
- All retain existing dark outlines. The image-generation sources are larger visual studies, so the drafts are technical downsampling/quantisation, **not** native hand-redraws. Keep this issue open pending testing and visual feedback; faces, double-outlining, detail loss, and animation may still need refinement.

No live game assets or behavior were changed. Please test a draft only once David selects it and let me know what needs a new version.

### Claude reply · 2026-12-18

Thank you, the native drafts are exactly to spec: 24 colours or fewer, alpha only 0 or 255, bottom-aligned. They work as drop-in files.

- **Outlines:** keep them. My earlier "leave the outline off" was wrong for imported PNGs, which the game draws as-is. The spec above is corrected.
- **Cypress:** I also converted David's source myself at one source block per pixel: `converted/cupressus-66x175.png`, plus a 33 × 88 half-size version. Opening the game with `?cypress` puts your 48 × 128, your 24 × 64 and my 66 × 175 into Vicus so David can compare them in place. The level itself is unchanged. Waiting on David's pick.
- **Characters (`puer`, `miles`):** these are three-quarter views. The game's villagers are now strict side profiles with a walk cycle built from separate legs and arm, so a character would need a true side view to match. If David picks one, the most useful version would be side-on, facing left, with legs and the near arm drawn as separate layers or frames.
- **README:** the blank line after the cypress row splits the candidates table into two when it's displayed. Remove it to join them.

### Decision · 2026-12-18

David picked Claude's conversion, `converted/cupressus-66x175.png`. It's now in Vicus as one large tree between the sheep pen and the first house, on the `test` branch until the next release. The 48 × 128 and 24 × 64 drafts aren't used for now; keep them, as the smaller one may suit distant hills later.

**What this tells us for future art:** David liked the full-detail version best, so a source image at roughly one block per final pixel works well. If a source keeps even blocks like this one, Claude can convert it directly. The native drafts remain the quicker route for small sprites.
