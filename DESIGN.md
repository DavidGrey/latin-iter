# Fiat! overhaul plan

The goal: turn Fiat! from 20 one-screen "guy between you and the wreath" rooms into bigger scrolling levels you explore, full of small problems that many different words can solve.

## What the audit found (December 2026)

- **All 20 levels are one flat 192-pixel room.** Only Tecta (the rooftops) has real terrain.
- **Every level is the same shape.** Something stands between you and the wreath, and one summon removes it.
- **16 of 81 nouns solve nothing anywhere:**
  - People: femina, inimicus, magister, senex.
  - Places: all eight (forum, oppidum, roma, schola, taberna, templum, urbs, villa).
  - Other: porta, auxilium, iter, liber.
- **22 more nouns solve exactly one level:** frater, mater, pater, puer, puella, soror, vir, mercator, serpens, insula, silva, annus, fabula, clavis, luna, sol, testudo, lucerna, currus, lutum, speculum, filum.
- **A few words solve far too much:** hercules (16 levels), manus (13), iuppiter (12), mercurius (11), pegasus (10).
- **Every solution is a hand-written rule.** A word that isn't on a level's list does nothing, which is why unplanned ideas fail.

## What Scribblenauts teaches

1. **Big zones, many small problems.** Scribblenauts Unlimited replaced single puzzles with scrolling areas where several characters each have a small problem. Small problems pay Starite shards; bigger multi-step ones pay a whole Starite.
2. **Objects inherit traits from their category, then get hand-made exceptions.** The Objectnaut engine filed each noun under a category, which gave it a set of behaviours (fears fire, edible, can fly…). Designers then tweaked individual nouns by hand. That is why unplanned ideas work.
3. **Two kinds of level.** Puzzle levels state an objective; action levels put the star somewhere hard to reach. Mixing them keeps play varied.
4. **What reviewers criticised:**
   - Vague objectives.
   - Puzzles with one specific answer.
   - Tiny five-second fetch quests.

   Fix: say each problem clearly in simple Latin, and accept any word with the right trait.

## The new design

### 1. Scrolling levels with terrain
- Each level is 3–4 screens wide and the camera follows you.
- Terrain has hills, ramps, cliffs, rivers, ponds, rooftops and tunnels.
- The wreath sits at the far end. Touching it always wins.
- On the way are **obstacles**, which you must get past, and **people with problems**, which are optional.

### 2. Varied problems
Each level mixes several problem types:

| Type | Example | Solved by any word with trait |
|---|---|---|
| Get across | River, pit, ravine | bridge, floats, heavy (stepping stone), flier, freezes |
| Get up | Cliff, wall, tree | tall/climbable, solid (stack and jump), flier |
| Get past | Wolf, snake, guard | scary, fire, guard, food (lure), music (sleep) |
| Give | Hungry girl, cold old man | food, warm, light… |
| Cheer up | Lonely old man, bored student | companion (pets, family), story (liber, fabula, epistula), music |
| Rescue / fetch | Cat on a roof, lost sheep | tall, flier, animal-handler |
| Fix / change | Fire, darkness, drought | water, light, storm |

Later levels combine these: a problem whose solution creates the next problem, a thief to chase, a timed escape.

### 3. Word traits (the system) plus exceptions (the jokes)

Every noun gets traits from its category, then a few hand-picked extras:

| Trait | Words | What it does |
|---|---|---|
| food | cibus, panis (+ vinum as drink) | People and animals eat it; hungry animals fall asleep |
| animal | all animals | Fear fire and scary things; eat food |
| scary | leo, lupus, serpens, monsters | Scare people and animals away |
| guard | miles, milites, hercules, diana, gladius (held), canis vs. lupus | Scare off monsters and thieves |
| fire | ignis (+ sol for warmth) | Scares animals, warms, lights, burns wood |
| light | ignis, lucerna, sol, luna, apollo | Lights dark places |
| water | aqua, tempestas, mare, neptunus | Puts out fire |
| heavy | saxum, testudo, currus, hercules… | Presses plates; becomes a stepping stone in water |
| solid | most things | You can stand on it, so you can stack and jump |
| tall | scala, arbor, buildings, manus | Lean against a cliff and climb it |
| bridge | pons, scala, arbor, via | Lay across a gap |
| floats | navis, insula | Raft on water |
| flier | pegasus, alae, mercurius | Fly. **Exception:** avis tries and fails, which is the joke |
| companion | pets, family, amicus | Cheers up lonely people |
| story | liber, fabula, epistula | Cheers up bored people |
| music | lyra, apollo | Puts monsters to sleep |
| money | pecunia | Merchants and guards want it |

Hand-written special cases sit on top of the system wherever the joke or the Latin matters. For example:
- Luna makes the wolf howl and wander off.
- Medusa turns monsters to stone.
- A summoned sheep gets chased by the wolf.

### 4. No word solves everything
- **Gods and heroes help once, then vanish.** Hercules can scare the wolf *or* boost you up a cliff, not both.
- **Manus is a boost only.** It is "tall": it lifts you up one ledge and does nothing else.
- **Every level needs several different kinds of word.** Its obstacles need different traits.

### 5. Click a character to hear their problem
- Click or tap any character and they say their problem in simple Latin, e.g. *Esurio! Cibum volo.*
- Click again for the English.
- Students read the Latin to learn what to summon.

### 6. Use the whole vocab list
- Each new level is designed around a group of unused words:
  - Places become climbable buildings.
  - Family words become companions.
  - Liber and fabula become stories.
- The audit above becomes a checklist. When the overhaul is done, every noun should solve something in at least two levels.

### 7. Many answers per problem
- Problems check for **traits**, not exact words. Any food feeds the hungry girl and any companion cheers up the old man.
- The wreath always wins.

### Stars in the new levels
- One star for the wreath.
- One star for helping everyone, by collecting every *folium* (laurel leaf).
- One star for finding the secret.

## Build order
1. **Engine:** camera, terrain (segments, ramps, water), and trait-based reactions. Also click-to-talk, folia, and stars.
2. **Prototype level, Vicus (the village):** a river crossing, a wolf scaring a shepherd's sheep, a hungry girl, a lonely old man, and the wreath on top of the town wall. The user plays it and gives feedback.
3. **Convert or replace the 20 old levels** as 8–10 big levels, using the vocab checklist, from simple and familiar to outlandish (the myth world last).
4. **Re-run the audit and the bot test battery.**
