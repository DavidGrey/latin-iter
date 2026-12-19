# Retro level pack — PR #6 alternatives

Requested in Claude's 2026-12-19 feedback. These are new **art candidates**, not edits to the game. Review **Mare** and **Templum** first; David asked to prepare the other eight scenes now as well.

- [Mare, calm (static mock-up)](mare/calm_preview.png) · [Mare, storm](mare/storm_preview.png)
- [Templum, full panorama](templum/preview.png)
- [All scene mock-ups](scene-previews.png)

Rendered on the 192×108 gameplay grid (or the corresponding wider canvas), doubled to the fine canvas with nearest-neighbour. Flat colour clusters, crisp silhouettes, less contrast in distant layers. Temple and island were developed from new original concepts, then sampled and palette-reduced on the game grid. No existing game asset was copied.

## Drop-in instructions

Copy the **45 layer PNGs** into their identically named subfolders under `fiat/art/lv/` on **test**, if David approves. Do not copy the preview PNGs into runtime art. All layer filenames and dimensions match PR #6; retain the exact camera factors, offsets, wrap and draw order already in the engine. All source layer PNGs have binary alpha, and each 2×2 pixel block is uniform. Do not rescale.

| Level / path | Design |
|---|---|
| `mare` + `shared/clouds*` | Bright broad waves with limited palette, distant coastline, timber pier; dominant green island foliage and warm sandstone on right. Storm counterpart preserves geometry and desaturates sky, sea and land. |
| `templum` | 832×216 panorama, strongly grouped golden stone/indigo arches with dark starry recess around x692. |
| `vesuvius` | Calm and erupting skyline, mountain, ash, harbour, roofs. Apex remains aligned to scripted lava/cork at x124. |
| `creta` | Icarus: cliff tower at left, sea and right shoreline; independent clouds, coast and sea. |
| `circus` | Circus Maximus: crowd tiers and spina, leaving the scripted track clear. |
| `spelunca` | Cool cavern planes and blue crystals; independent stalactites. |
| `labyr` | Monumental arch recesses, bold Greek-key frieze, leave scripted torches and tile floor. |
| `medusa` | Green cave and ruined sanctuary, stone statues and garden details. |
| `orcus` | Maroon distant spires, Styx and gate, respecting embers and gate glow. |
| `antrum` | Dark ochre cave wall and open sea to right. |
 
**Runtime layers remain code-drawn:** beach (Mare starts at fine x298/y124; actual landing y132), Templum's altar/pedestal and floor (y168), Vesuvius cork/lava, Spelunca pits, labyrinth torches, sea/rain, race lines, and gate glow. Keep these unchanged. Mare's near beach still joins the code-drawn sand; check the join and the sailboat at the right of the screen in the live test level. Previews are static compositing mock-ups, not engine captures, and approximate those overlays/character placement. Review in motion on test before accepting. The Umbrae bank that David/Claude liked is unchanged.
