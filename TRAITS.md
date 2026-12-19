# Res: how summoned things behave

Fiat! gives every noun a set of **traits**, and creatures react to each other by those traits. So a word doesn't need a hand-written rule in every level: a soldier fights snakes because soldiers attack hostile, wild things, and a wolf eats bread because predators eat food.

The idea comes from Scribblenauts' engine (*Objectnaut*), which classifies objects, gives them properties and gives creatures reaction rules. Its designers found that categories alone weren't enough, so they hand-wrote many exceptions. Fiat! works the same way:

1. **A level's own rules come first.** They're the special moments, like the moon making the wolf howl, or Medusa leading the snakes home.
2. **Everything else falls to the engine.** It only runs in levels marked `ai:1`; for now that's **Templum** and **Lupus**.

The data lives near the top of the game's script in `fiat/index.html`, in `CLS` (classes) and `RES` (nouns).

## How a noun is described

A noun's line is its **class**, followed by any **tags**, **stats** and **reactions** of its own:

```
miles:'soldier'
milites:'soldier str:5 tough:10'
felis:'pet str:3 tough:3 brave:6 -follow:hero +attack:reptile +attack:critter'
```

It inherits everything from its class and that class's parents (soldier → human → creature → thing), then adds its own.

- **Tags** are plain words: `portable`, `edible`, `weapon`, `shiny`, `musical`, `loud`, `fire`, `hot`, `wet`, `swims`, `flies`, `rideable`, `prey`, `wild`, `hostile`, `scary`, `naps`, `family`… The class names count as tags too (`animal`, `human`, `monster`, `reptile`…).
- **Stats** (creatures):

| Stat | Meaning |
| --- | --- |
| `str` | Strength. The stronger side wins a fight. |
| `tough` | Stamina. Each fight costs the winner the loser's strength; it won't start a fight it can't afford. |
| `brave` | 0–10. At 9 or more, a creature will take on something up to 2 stronger (and may lose). Below 9 it flees anything stronger it's afraid of. |
| `sight` | How far it notices things, in game pixels (the screen is 192 wide; most creatures see 150). |
| `arm` | Weapon power, added to strength. A soldier carries a spear (`arm:1`); a sword is `arm:4`. |

- **Reactions** are `+verb:target`, with an optional `?condition`. `-verb:target` removes an inherited one.

| Verb | What happens | Example |
| --- | --- | --- |
| `sleep` | Falls asleep (animals, to music) | `+sleep:musical` |
| `flee` | Runs off the screen. Fire and loud things always scare; otherwise only something stronger does. A predator that eats the fleeing creature chases it. | `+flee:hostile` |
| `protect` | Fights anything hostile that comes near you | `+protect:hero` |
| `attack` | Walks up and fights; the loser runs away | `+attack:wild` |
| `eat` | Eats food (and may nap: `naps`), or chases prey away | `+eat:prey` |
| `want` | Goes to it. Animals curl up and doze; people take it | `+want:shiny` |
| `use` | Picks up a weapon and gets stronger | `+use:weapon` |
| `follow` | Follows you around | `+follow:hero` |

The only condition so far is `?armed` (only while holding a weapon). That's how an armed boy fights a snake but still runs from the Cyclops.

**Priority:** when several things could happen, `sleep` > `flee` > `protect` > `attack` > `eat` > `want` > `use`, and the newest summon acts first. One exception: a weapon within reach (50px) is grabbed before running away.

**You and weapons:** pick up a weapon (Space) and walk up to an enemy. If it's weaker than you (1 + the weapon's power), it runs; if not, it laughs.

**Enemies:** a level marks its own creatures `foe:1`. A summoned creature with the `hostile` tag (monsters, *inimicus*) also counts as an enemy: walking into it hurts, and the level isn't clear until it's dealt with.

## Worked examples (Templum, three snakes of strength 2)

- *miles*: strength 3 + spear 1 = 4, stamina 5. Beats a snake (stamina 3), beats a second (1), then is too tired for the third.
- *milites*: strength 5 + 1, stamina 10. Clears all three.
- *leo*: attacks animals, strength 6, stamina 8. Clears every snake it can see.
- *mus*: runs from the nearest snake, which chases it out of the temple. One snake per mouse.
- *ignis*: snakes within sight are scared of the fire and leave.
- *puer*: runs away. With a *gladius* in reach, he picks it up and fights.
- *cerberus*: beats the snakes, but is hostile itself, so he becomes the next problem. Music puts him to sleep.
- *canis*: follows you and protects you, driving off the snakes you walk up to, until it's tired (two snakes).
- *gladius*: pick it up and walk at the snakes. You're 1 + 4 = 5 against their 2, so each one flees.
- *lyra*, *apollo*: music puts the snakes within earshot to sleep. Apollo also fights.

In Lupus the wolf (strength 3) eats food and falls asleep, chases off a pig, sheep, mouse or bird, flees fire and storms, and loses to a farmer (3 + 1), a soldier or a lion.

## Classes

| Class | Parent | Gives |
| --- | --- | --- |
| thing | — | — |
| item | thing | portable |
| food | item | edible |
| drink | item | drinkable |
| weapon | item | weapon |
| tool | item | — |
| place | thing | heavy |
| nature | thing | — |
| idea | thing | — |
| vehicle | thing | rideable |
| creature | thing | alive str:2 tough:3 brave:5 sight:150 |
| human | creature | person wields +flee:monster +use:weapon +attack:hostile?armed |
| civilian | human | +flee:hostile |
| child | civilian | str:1 tough:2 brave:2 |
| worker | civilian | str:3 tough:4 brave:5 |
| soldier | human | str:3 tough:5 brave:9 arm:1 sight:170 -flee:monster +attack:hostile +attack:wild +protect:hero |
| ruler | human | str:2 tough:3 brave:6 +flee:hostile |
| villain | human | hostile str:3 tough:4 brave:6 |
| animal | creature | +flee:fire +flee:loud +sleep:musical |
| pet | animal | tame +follow:hero |
| livestock | animal | tame prey str:1 tough:3 brave:2 +flee:wild |
| critter | animal | prey str:1 tough:1 brave:1 +flee:wild |
| bird | animal | prey flies str:1 tough:1 brave:2 +flee:wild |
| predator | animal | wild scary str:3 tough:4 brave:6 +eat:prey |
| reptile | animal | wild |
| monster | creature | hostile scary str:6 tough:8 brave:9 +attack:animal |
| god | creature | divine str:9 tough:12 brave:10 sight:200 |

## Every noun

Stats are strength / stamina / courage (creatures only). Reactions include the inherited ones.

| Noun | Class | Own tags | Stats | Reactions |
| --- | --- | --- | --- | --- |
| agricola | worker | — | 3 / 4 / 5 / arm 1 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, attack:wild |
| amicus | civilian | — | 2 / 3 / 6 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, protect:hero, follow:hero |
| dominus | ruler | — | 2 / 3 / 6 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| faber | worker | — | 4 / 4 / 5 / arm 1 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| fabri | worker | — | 5 / 8 / 5 / arm 1 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, attack:wild |
| femina | civilian | family | 2 / 3 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| filia | child | family | 1 / 2 / 2 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| filius | child | family | 1 / 2 / 2 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| frater | civilian | family | 2 / 3 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| inimicus | villain | — | 3 / 4 / 6 | flee:monster, use:weapon, attack:hostile?armed |
| magister | civilian | — | 2 / 3 / 4 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| mater | civilian | family | 2 / 3 / 7 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, protect:hero |
| mercator | civilian | — | 2 / 3 / 2 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, want:shiny |
| miles | soldier | — | 3 / 5 / 9 / arm 1 | use:weapon, attack:hostile, attack:wild, protect:hero |
| milites | soldier | — | 5 / 10 / 9 / arm 1 | use:weapon, attack:hostile, attack:wild, protect:hero |
| nauta | worker | swims | 3 / 4 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| pistor | worker | baker | 3 / 4 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| medicus | civilian | healer | 2 / 3 / 6 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| pater | civilian | family | 3 / 3 / 7 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile, protect:hero |
| puer | child | — | 1 / 2 / 2 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| puella | child | — | 1 / 2 / 2 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| rex | ruler | — | 2 / 3 / 6 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| regina | ruler | — | 2 / 3 / 6 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| senex | civilian | — | 1 / 2 / 4 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| soror | civilian | family | 2 / 3 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| vir | civilian | — | 3 / 3 / 5 | flee:monster, use:weapon, attack:hostile?armed, flee:hostile |
| canis | pet | swims | 3 / 4 / 7 | flee:fire, flee:loud, sleep:musical, follow:hero, protect:hero |
| equus | livestock | rideable, swims | 3 / 5 / 3 | flee:fire, flee:loud, sleep:musical, flee:wild |
| felis | pet | — | 3 / 3 / 6 | flee:fire, flee:loud, sleep:musical, attack:reptile, attack:critter |
| leo | predator | — | 6 / 8 / 9 | flee:fire, flee:loud, sleep:musical, eat:prey, attack:animal |
| porcus | livestock | — | 1 / 3 / 2 | flee:fire, flee:loud, sleep:musical, flee:wild |
| serpens | reptile | — | 2 / 2 / 6 | flee:fire, flee:loud, sleep:musical, eat:critter, eat:bird, want:shiny |
| lupus | predator | naps | 3 / 4 / 6 | flee:fire, flee:loud, sleep:musical, eat:prey, eat:food |
| avis | bird | — | 1 / 1 / 2 | flee:fire, flee:loud, sleep:musical, flee:wild |
| mus | critter | — | 1 / 1 / 1 | flee:fire, flee:loud, sleep:musical, flee:wild |
| testudo | animal | swims | 1 / 6 / 5 | flee:fire, flee:loud, sleep:musical |
| ovis | livestock | — | 1 / 3 / 2 | flee:fire, flee:loud, sleep:musical, flee:wild |
| iuppiter | god | loud | 10 / 15 / 10 | attack:hostile |
| neptunus | god | swims | 9 / 12 / 10 | — |
| mercurius | god | flies | 9 / 12 / 10 | — |
| hercules | god | — | 9 / 14 / 10 | attack:hostile, attack:wild |
| minerva | god | — | 9 / 12 / 10 | attack:hostile |
| venus | god | — | 9 / 12 / 3 | — |
| apollo | god | musical | 9 / 12 / 10 | attack:wild |
| diana | god | — | 9 / 12 / 10 / arm 2 | attack:wild, attack:hostile |
| minotaurus | monster | — | 7 / 9 / 9 | attack:animal |
| medusa | monster | — | 6 / 6 / 9 | attack:animal |
| cerberus | monster | — | 8 / 10 / 9 | attack:animal, sleep:musical |
| cyclops | monster | — | 7 / 10 / 9 | attack:animal |
| pegasus | animal | flies, rideable | 3 / 4 / 4 | flee:fire, flee:loud, sleep:musical, flee:hostile |
| gladius | weapon | — | arm 4 | — |
| ascia | weapon | tool | arm 3 | — |
| scutum | item | — | — | — |
| saxum | item | heavy | — | — |
| clavis | item | — | — | — |
| lucerna | item | light | — | — |
| cibus | food | — | — | — |
| panis | food | — | — | — |
| frumentum | item | grain | — | — |
| vinum | drink | sleepy | — | — |
| aqua | drink | wet | — | — |
| pecunia | item | shiny | — | — |
| speculum | item | shiny | — | — |
| lyra | item | musical | — | — |
| liber | item | — | — | — |
| epistula | item | — | — | — |
| filum | item | — | — | — |
| alae | item | flies | — | — |
| scala | tool | climbable | — | — |
| fabula | idea | — | — | — |
| annus | idea | — | — | — |
| iter | idea | — | — | — |
| auxilium | idea | — | — | — |
| vox | idea | loud | — | — |
| manus | thing | — | — | — |
| ignis | nature | fire, hot | — | — |
| sol | nature | hot, light | — | — |
| luna | nature | light | — | — |
| tempestas | nature | loud, wet | — | — |
| terra | nature | heavy | — | — |
| lutum | nature | wet | — | — |
| arbor | nature | climbable, heavy | — | — |
| currus | vehicle | — | — | — |
| navis | vehicle | floats | — | — |
| forum | place | — | — | — |
| oppidum | place | — | — | — |
| roma | place | — | — | — |
| schola | place | — | — | — |
| taberna | place | — | — | — |
| templum | place | — | — | — |
| urbs | place | — | — | — |
| villa | place | — | — | — |
| insula | place | — | — | — |
| mare | place | wet | — | — |
| porta | place | — | — | — |
| silva | place | — | — | — |
| via | place | — | — | — |
| pons | place | — | — | — |

## Next phases

- **Phase 2 (built):** needs. A character with `need:{want,…}` is satisfied by any noun whose name, tag or class is in `want`. See `LEVELS.md`.
- **Phase 3:** the other creature levels: Porta (the guard), Cerberus, the Cyclops, the Minotaur and Medusa.
- **Later:** "needs" for other kinds of goal (`loud` wakes a sleeper, `floats` crosses water, `funny` cheers the king), and Latin adjectives (*magnus*, *parvus*) that change a noun's stats, which also practises agreement.
