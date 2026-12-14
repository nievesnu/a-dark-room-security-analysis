# *A Dark Room*: a narrative technical study of light reverse engineering, state manipulation and web application analysis

> 🇪🇸 [Versión en español](../a-dark-room.md)

## Introduction

During my university years, in one of my most boring classes, I came across a game that made reading slides more bearable, and that is how I played *A Dark Room* for the first time.

It is a minimalist game that starts as an idle/clicker, evolves into survival, turns into an exploration RPG and ends up bordering on existential science fiction.
This summer, with much more knowledge, I decided to go back to it, and in that second playthrough I scored **3,990,770**, enough to unlock the message:

> *expanded story alternate ending behind the scenes commentary*

That message was the trigger. Instead of just repeating the experience, curiosity got the better of me and I wanted to understand the game from the inside: how it was built, how it managed its state, what internal dependencies it had and how far it could be manipulated.

This article is a technical narrative of that process.

---

## The pace of the game and the need to understand its architecture

*A Dark Room* is deliberately slow in its early stages. Stoking the fire, gathering wood, building huts… everything is designed so the player progresses gradually. But that slowness, combined with my technical curiosity, led me to ask how the game really worked.

The internal structure mixes logic, state and UI in a set of scripts that, although accessible, take patience to go through. It is not your code, you do not know the original developer's conventions, and many functions depend on other parts of the engine.
The initial experience is that of an explorer feeling their way forward: inspecting scripts, trying commands in the console, looking up references online and mentally reconstructing, with pen and paper, the game's architecture.

Little by little, that exploration turns into understanding.

---

## Discovering the State Manager: `$SM`

The first significant finding was the **State Manager**, accessible from the console as `$SM`. This module centralizes the game state and allows changing practically any internal variable. The first manipulation was simple:

```js
$SM.add('stores["item"]', amount);
```

With this command you can change resources without having unlocked the compass or the map yet. Wood, teeth, fur, scales, iron, steel… every item in the store can be generated instantly.

My initial setup to speed up the start of the game was:

```js
$SM.add('stores["wood"]', 100000);
$SM.add('stores["teeth"]', 1000);
$SM.add('stores["fur"]', 1000);
$SM.add('stores["scales"]', 1000);
$SM.add('stores["iron"]', 1000);
$SM.add('stores["steel"]', 1000);
$SM.add('stores["bait"]', 1000);
$SM.add('stores["cured meat"]', 1000);
$SM.add('stores["medicine"]', 100);
$SM.add('stores["alien alloy"]', 100000);
```

This set of commands removes the early game and opens the door to a deeper analysis.

---

## The source code structure: an accessible architecture

Browsing the game files reveals a surprisingly clear structure:

```
/scripts/
  ├── state-manager.js
  ├── world.js
  ├── path.js
  ├── events.js
  ├── fabricator.js
  ├── ship.js
  └── perks.js
```

Each file has a specific role: state management, world logic, paths and item weight, events, crafting of advanced items, the ship system and perk definitions. This clarity makes reverse engineering easier and helps understand how the different parts of the game relate to each other.

---

## The Fabricator: direct access to advanced items

One of the most interesting discoveries was the **fabricator**, a module that crafts advanced items without exploring the map. With unlimited `alien alloy`, any special item is within reach:

```js
Craftables: {
  'energy blade': { ... },
  'fluid recycler': { ... },
  'cargo drone': { ... },
  'kinetic armour': { ... },
  'disruptor': { ... },
  'hypo': { ... },
  'stim': { ... },
  'plasma rifle': { ... },
  'glowstone': { ... }
}
```

This finding reveals an important characteristic of the game: its internal logic is completely exposed to the client.

---

## Events, triggers and control of the narrative flow

The game includes events that affect the state of the world: storms that destroy buildings, encounters with characters, map fragments, temporary advantages. From the console they can be triggered manually:

```js
Events.useShield($('#wanderer'));
```

This makes it possible to alter the game's narrative flow and reach content that would normally require exploration.

---

## The map: exploration without restrictions

Exploring the map is the core of the game. However, it can be covered in a single trip by manipulating certain variables:

- bag capacity,
- item weight,
- available water,
- base health,
- combat and survival perks.

```js
Path.Weight['cured meat'] = 0;
Path.DEFAULT_BAG_SPACE = 10000;
World.setHp(10000);
World.BASE_WATER = 10000;
```

The most interesting perk chain is the one that turns your fists into the most powerful weapon:

```js
boxer → martial artist → unarmed master
```

This progression, normally slow, can be sped up:

```js
var perks = [...];
for (var i = 0; i < perks.length; i++) {
    $SM.addPerk(perks[i]);
}
```

---

## The ship: an idle inside the idle

The spaceship is, in essence, an idle game inside the idle game. Even though you can get unlimited materials, upgrades require repeated clicks. To avoid that:

```js
for (let i = 0; i < 1000; i++) {
  Ship.reinforceHull();
  Ship.upgradeEngine();
}
```

The interface is not ready for such abrupt changes, so it has to be refreshed manually:

```js
$('#hullRow .row_val').text($SM.get('game.spaceShip.hull'));
$('#engineRow .row_val').text($SM.get('game.spaceShip.thrusters'));
```

---

## Infinite huts: the ultimate exploit

At some point I found a configuration that generated **infinite huts**. This means:

- infinite population,
- unlimited resource production,
- exponential score growth.

The game's balance disappears and the playthrough becomes a mathematical experiment.

My scores were:

- **3,990,770**
- **186,150,207**
- **1,591,024,024**
- **1,446,451,315**
- **3,263,351,856** (final)

The total multiplication was **817×**.

---

## Security concepts applied

Although *A Dark Room* is a game, its architecture lets you practice real web application security concepts:

### **1. Client-side trust**
The game delegates all its logic to the browser. This makes it possible to manipulate any variable without restrictions.

### **2. Missing validation**
There are no validated limits, ranges or types. The user can create impossible states.

### **3. Exposed internal API**
Critical functions are reachable from the console, which amounts to an unprotected API.

### **4. Light reverse engineering**
Reading scripts and rebuilding dependencies is a real reverse engineering exercise.

### **5. DOM manipulation**
The interface depends on the DOM, not on the real state, which allows visual inconsistencies.

### **6. Logic abuse**
Creating alternative paths, skipping requirements or generating infinite resources is logic abuse in the technical sense.

---

## Lessons learned

Exploring *A Dark Room* from the inside helped me understand how a web application behaves when its architecture fully trusts the client. Missing validation, exposed internal functions and reliance on the DOM are patterns that appear in real applications and can lead to vulnerabilities.

This personal project let me practice:

- analysis of someone else's code
- architecture reconstruction
- offensive thinking
- state manipulation
- identifying weak points
- logic abuse

---

## Conclusion

What started as just another playthrough ended up being a complete technical study. *A Dark Room* became a safe environment to experiment with light reverse engineering, security analysis and state manipulation. This experience strengthened my ability to understand complex systems, identify logic vulnerabilities and analyze applications from a technical and critical perspective.

It is, in short, an example of how curiosity can turn a minimalist game into a learning lab.

---
