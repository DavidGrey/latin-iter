# Fiat! level plan

The idea, from ChatGPT's Scribblenauts research: design levels around **making something happen**, not only **getting somewhere**. We borrow puzzle *types* (help someone, set up an event, solve a mystery), never specific Scribblenauts levels, characters or art.

Two engines make this cheap:

- **Res** (`TRAITS.md`): what every noun is, and how creatures react to each other. Built for Templum and Lupus.
- **Needs** (this plan, phase 2): characters with a problem, shown as an icon in a thought bubble. Any noun whose traits fit solves it, so most needs have several answers. A level is cleared when every need is met.

## 1. The 20 current levels

| # | Level | Goal now | Kind | New art? | Plan |
| --- | --- | --- | --- | --- | --- |
| 1 | Lupus (nox) | Get past the wolf | get past | yes | On Res. Later: a *starving* wolf or a *lost cub* variant using needs |
| 2 | Flumen | Cross the river | get across | yes | Keep |
| 3 | Porta | Get into the town | get past (social) | yes | Phase 3: the guard gets needs (bribe, food, an official letter, a respected person) |
| 4 | Arbor | Rescue the cat | help someone | yes | Already "make it happen". Phase 3: the girl's need uses the needs system |
| 5 | Ignis | Put out the fire | fix a situation | yes | Keep |
| 6 | Aquae | Cross the broken aqueduct | platforming | yes | Keep |
| 7 | Schola | Wake the teacher | fix a situation | yes | Keep |
| 8 | Mare | Reach the island | get across | yes (painted, calm and storm) | Keep |
| 9 | Templum | Get past the snakes | get past | yes (painted hall) | On Res |
| 10 | Rex | Cheer up the king | help someone | yes | Phase 3: the king becomes a needs character |
| 11 | Tecta | Catch the thief | chase | yes | Keep |
| 12 | Vesuvius | Escape the rocks | survive | yes (painted, calm and erupting) | Keep |
| 13 | Spelunca | Cross the dark cave | get across | yes (painted) | Keep |
| 14 | Circus | Win the chariot race | race | yes (painted Circus Maximus, shared with Ludi) | Keep. *The Day of the Games* is now its own level |
| 15 | Rus | Catch the pig | chase | yes | Keep |
| 16 | Labyrinthus | Get past the Minotaur | get past | yes (painted) | Phase 3 on Res |
| 17 | Medusa | Get past the gorgon | get past | yes (painted) | Phase 3 on Res |
| 18 | Orcus | Get past Cerberus | get past | yes (painted) | Phase 3 on Res |
| 19 | Antrum | Escape the Cyclops | get past | yes (painted) | Phase 3 on Res |
| 20 | Creta | Fly away from Crete | get across | yes (painted) | Keep |

Twelve of the twenty are "get past" or "get across". The new levels should be mostly "make it happen", and at least half of all levels should be solvable without fighting.

## 2. Phases

1. **Res: traits and reactions.** Done, on Templum and Lupus.
2. **Needs.** Characters with problems, need icons, a checklist ("2 of 4 at peace"), and several answers per need. Pilot: **Umbrae (The Unfinished Dead)**, built on `test` (after Orcus in the level list). Charon and the background are placeholders until ChatGPT's art arrives.
3. **Convert the creature levels.** Porta, Orcus, Antrum, Labyrinthus and Medusa move onto Res and Needs, with new art.
4. **New flagship levels, one per puzzle type** (below), roughly 6–8, not 50.
5. **Adjectives.** *Magnus*, *parvus* and others change a noun's stats. Fits a "mischievous god turned the world upside down" level.

## 3. New level shortlist

Listed in build order. Vocabulary marked *new* would be added to the noun list.

| Level | Puzzle type | What happens | Needs these nouns | Art needed |
| --- | --- | --- | --- | --- |
| **Umbrae** (The Unfinished Dead) | help someone | Four ghosts by the Styx can't cross until their worries are settled. Charon waits. No need icons and no English here: students read each ghost's Latin to work out what it wants. The poet asks for *charta* (new noun, paper). | all existing: mater, pater, filius, filia, epistula, pecunia, canis, felis, amicus, liber, fabula, lyra, mercurius | Styx bank, Charon and his boat, ghost look, need icons |
| **Mercatus** (The Market Crisis) — **built** | chain of needs | The farmer has no tools, the bakery has no baker, the baker has no grain, two people are hungry, and the merchant won't open until they've eaten. Fixing one helps the next. Five ways to win: a soldier keeps order; summon food; a baker plus grain; an axe or blacksmith for the farmer, then carry his grain to the baker; or (secret) *mater* takes over the oven. | existing + new *frumentum*, *pistor* | placeholder in code; a baker kit (white tunic and cap) would help |
| **Ludi** (The Day of the Games) — **built** | event preparation | The crowd is bored, the charioteer is hurt, the chariot has a broken wheel and the second horse won't be harnessed. When all four are sorted, the official drops the *mappa* and the race plays out. Answers: lyra / Apollo / Hercules / Jupiter; medicus / Apollo / aqua; faber / fabri / a new currus; food or grain / agricola. Secret: *apollo* (music and healing). | existing + new *medicus* | shares the Circus background; a charioteer kit and a mappa-waving official would help |
| **Colonia** (Founding a Colony) | construction | An empty valley and a few settlers. Houses, a farm, a road, soldiers and a market each make visible life appear. | existing places (villa, via, forum, taberna…) | valley that fills up, building pieces |
| **Villa** (The Mystery of the Villa) | deduction / reading | Short Latin sentences from the household. Spot the one that doesn't match the evidence. | needs a sentence bank matched to the class's grammar | villa interior |
| **Dei** (The Twelve Gifts) | logical associations | Each god wants a gift from their own domain (Neptune: navis; Minerva: liber; Diana: avis…). | all existing | temple with altars |
| **Lupus, again** | same sprite, new goal | The wolf is starving, or has lost her cub. Help instead of escaping. | existing | wolf cub |

## 4. How a needs character is written

```js
ghost1:ent({spr:'mercator', need:{
  want:'pecunia speculum',            // nouns, tags or classes that satisfy it (see TRAITS.md)
  icon:'coin',                        // thought-bubble icon
  say:'Pecuniam debeo!', en:'I owe money!',
  ok:'{X} pays the debt. The merchant smiles at last.',
  no:{lupus:'The wolf is not money!'}  // special refusals
}})
```

The level sets `needs:1`. When every need is met, it clears. Or it names one goal character with `ndGoal`, and the others are ways to get there.

More options: `cond:S=>…` settles a need by itself once something else is true (the merchant opens when everyone has eaten). The level's `ndDone(A,N,o)` hook runs after each need is met, so one need can unlock the next (a summoned baker gets his own need for grain).

## 5. Art requests

Posted for ChatGPT in `sprite-candidates/FEEDBACK.md`:

1. **Need icons** (small, reused everywhere): heart, coin, paw, scroll/book, bread, cup, question mark, sad face, music note.
2. **Umbrae:** a Styx riverbank background, Charon (side view, hooded, with a pole), Charon's boat, and optionally a ghost-glow style for people.
3. **New backgrounds for the six old-art levels:** Spelunca, Circus, Labyrinthus, Medusa, Orcus, Antrum.

All three arrived (ChatGPT's PRs #6–#8) and are in the game on `test`, with painted backgrounds for Mare, Vesuvius, Icarus and Templum too, and the forum art for a two-screen Mercatus. The PNGs live in `fiat/art/`. Since then ChatGPT redid everything in a coarser retro style (PRs #9 and #10), which is what the game uses now, along with the last five need icons, new Minotaur, Medusa, Cerberus and Cyclops sprites, and the Ludi race official. Still to come: the charioteers.
