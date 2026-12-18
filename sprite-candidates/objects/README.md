# Summoned objects

[Original concept sheet](concept-sheet.png) · [Native sprites and relative scale preview](native-preview.png).

All nine requested Latin items are supplied as native, transparent PNG files. The concepts were interpreted as readable, outlined sprites at the exact fine-pixel sizes rather than resized from the illustration.

| Latin | File | Canvas | Placement recommendation |
| --- | --- | --- | --- |
| pons | [pons.png](../native/pons.png) | 32×10 | Repeated deck section; walking surface y=0, left/right edges exactly matching |
| pons (post L/R) | [left](../native/pons_post_left.png), [right](../native/pons_post_right.png) | 8×18 each | At ends of deck, bottom align with deck; post extends 8 px above surface |
| scala | [scala.png](../native/scala.png) | 16×56 | Straight ladder, bottom centered, visual rungs every 7 px |
| navis | [navis.png](../native/navis.png) | 64×28 | Side-view riverboat with raised prow and stern, fixed oar, open top; visual deck approx y=11–15; keep existing boat physics |
| clavis | [clavis.png](../native/clavis.png) | 16×16 | Bronze key, centered item |
| gladius | [gladius.png](../native/gladius.png) | 16×16 | Short diagonal Roman sword, centered item |
| ascia | [ascia.png](../native/ascia.png) | 16×16 | Bronze axe, centered item |
| lucerna | [lucerna.png](../native/lucerna.png) | 16×16 | Terracotta oil lamp with small flame, centered item |
| panis | [panis.png](../native/panis.png) | 16×16 | Round bread loaf, scored top |
| scutum | [scutum.png](../native/scutum.png) | 18×22 | Curved red shield with bronze rim and boss |

Use nearest-neighbor rendering. If an item's existing collision or placement differs, adapt the visual offset rather than changing game rules. Bridge end posts are art only; don't introduce solid collision or obstacles there without David's decision. Prompted objects are visually distinct but haven't been tested in the game.
