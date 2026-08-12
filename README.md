# Conqueror

Conqueror is a real-time strategy game built in Godot and C++. The player builds a base, develops an economy, and fields an army against a full AI opponent. Single-player skirmish against the AI is playable end to end.

The game centres on a procedural terrain system, fourteen built-in battlefields, a full-featured World Builder, and an AI that manages its own economy and conducts attacks. The single-player game is complete; the only significant omission is shared multiplayer play, which is covered below.

## Current state

One-versus-one play against the AI is complete from start to finish. Multiplayer is currently limited to a lobby: players can host or join a room and see which peers are present, but each player runs their own battle. There is no game-state synchronisation between peers, and that limitation is the first item on the roadmap.

For players evaluating the game, this distinction matters. The single-player experience is a finished product: a full battle against a thinking opponent, from the opening build order to the closing engagement. The multiplayer offering, by contrast, is a lobby and a menu — it demonstrates the session layer but does not yet share a battlefield.

## Procedural terrain

Maps are generated procedurally from a seed. The same seed produces the same map every time, so any given battlefield can be reproduced exactly — for testing, or simply to play a favourite map again.

Landforms build up at multiple scales — broad ridges first, then smaller bumps — producing rounded summits that vary from one region to the next. Water appears as seas, lakes, and rivers. The surface is shaded and ripples, and the waterline carries a sandy shoreline that follows the actual geometry rather than a clean, tool-generated ring.

The generator also shapes maps toward playability. Each side starts on a relatively flat plateau, and a passable corridor runs east-west so the two factions can reach each other.

Material blending is per-pixel: grass, dirt, rock, sand, and snow transition into one another with soft edges instead of hard seams. The result is ground that reads as continuous natural surface rather than as painted regions meeting at visible borders.

Several rules govern how terrain is dressed. They are applied automatically — a generated map is fully finished the moment it is produced:

- Steep slopes form rock cliffs instead of grass, with bedding-plane strata visible through them. The cliffs follow the terrain contours, and the border between grass and rock wanders rather than running in a straight line.
- High ground carries snow caps. Steep faces stay bare — snow does not hold on a cliff. The snow line scales with the map's height range, so a flat map is not blanketed and a tall one does not lose its peaks.
- Meadows scatter across the land like lakes. Grass tufts appear only inside them, and only on flat, dry ground. Distant meadows keep their colour instead of fading out, so far hills stay green rather than going grey with distance.
- Trees and boulders stay off slopes, out of water, and clear of the starting base area, so nothing blocks a spawn or sits somewhere it clearly could not grow.
- The whole terrain sits in a horizon basin, included purely for visual depth. It is scenery only.

### Terrain and gameplay

Terrain is not decorative. Buildings require flat ground, and construction sites are levelled when work begins, so a base can be placed only where the land allows. Elevation and water shape how units move — a unit paths around a lake and climbs a ridge rather than clipping through it. Ground that looks difficult generally is.

This has consequences for strategy: a defensible ridge offers genuine protection, and a water crossing is a natural chokepoint. The terrain that appears in the preview is the terrain the battle is fought on, and it rewards players who read it before committing.

## The maps

Fourteen built-in battlefields ship with the game, each rated for size and difficulty. Map selection shows a preview that is a real generated minimap — the same generator output the battle will use — and the player chooses a starting side from that preview, so the terrain can be examined before committing.

- **Open Plains** — mirrored, even ground with sandy inlets, a couple of central ponds, and one contested hill.
- **Mountain Pass** — narrow chokepoints threading through large ranges.
- **River Valley** — territory split by water and ravines.
- **Canyon Warfare** — dense rock, canyon passages, and tight quarters.
- **Desert Dunes** — rolling sand, scarce water, and no grass.
- **Arctic Tundra** — a frozen wasteland of icy peaks.
- **Island Hopping** — a chain of islands separated by deep water.
- **Craggy Peaks** — severe verticality and impassable ridges.
- **Emerald Hills** — lush green hills on balanced ground.
- **Deadlands** — barren rock cluttered with debris.
- **Shattered Coast** — a fractured coastline with constantly varying elevation.
- **Great Basin** — low central plains ringed by high ground.
- **High Plateau** — an elevated battleground in the clouds.
- **The Labyrinth** — twisting paths and dead ends.

The list spans a wide range of play styles. Some maps are open and forgiving, suited to a straight fight; others reward scouting, position, and patience. The difficulty rating is assigned with that range in mind, and the preview makes it possible to see why a map earned its rating before the battle begins.

## World Builder

The World Builder allows players to create custom maps from scratch. It opens on a dead-flat green plain, and everything is carved by hand — no procedural generation is involved. The terrain on screen is a blank slate.

Land can be raised to a target height or lowered into water. Material brushes paint grass, sand, dirt, rock, and snow, and they override the slope-based defaults: a grassy shelf can be painted onto a cliff, or a rock scar across a meadow. The same rules that dress procedural terrain apply here, but the player controls where they apply. Objects include trees, boulders, and oil markers, along with an erase tool.

A live battlefield preview shows the finished terrain while it is being painted, so the map can be evaluated as it takes shape rather than only after it is finished. Undo and redo cover up to sixteen steps — enough to walk back a mistake without losing the work around it. Brush size and target height are adjustable, suiting either fine detail or broad shaping.

Saves are named locally and stored with a generated thumbnail. Custom maps appear in map selection alongside the built-ins and can be deleted from there. Overwriting a map created by another player requires confirmation, and leaving unsaved work prompts a warning on exit. Saved maps reload exactly as drawn, so a map built by hand plays the same way every time it is loaded.

## Economy

Money accrues continuously — there are no harvesting trips and no resource convoys to manage. Income arrives steadily and requires no upkeep to collect, so attention stays on spending and positioning rather than on logistics. Power plants provide a steady baseline income, and oil drills roughly double that output, making their placement a strategic decision in its own right.

Power is tracked as its own resource, separate from cash, and it has to be budgeted alongside money as the base grows.

Oil is worth contesting. Control of wells can tip an economy, and competing for them is a routine source of conflict.

## Base building

Bulldozers construct buildings. They need flat-enough ground, and the site is levelled when construction begins. Buildings then assemble from the ground up, with a crane visibly at work while they rise, so construction reads as an ongoing process rather than a building snapping into place.

### Buildings

| Building | Role |
|---|---|
| Command Center | Headquarters |
| Power Plant | Steady income |
| Oil Drill | Major income |
| Barracks | Trains infantry |
| Tank Factory | Builds armour |
| Drone Factory | Builds attack drones |
| Airport | Builds fighter aircraft |
| Air Defense | Long-range anti-air missile battery |
| AD Radar | Extends air-defense reach |
| Artillery Platform | Long-range bombardment |
| Nuclear Silo | Superweapon |

Factories queue production, charge on order, and spawn finished units at the gate.

## Forces

The unit roster is compact, and each unit has a clear role:

- **Soldiers** — cheap infantry.
- **Tanks** — the armoured backbone of an attack.
- **Drones** — fast flying attackers.
- **Bulldozers** — construction vehicles.
- **Aircraft** — multiple aircrafts.

Units move as coordinated groups. They spread out, follow the terrain, and route around obstacles instead of pathing into a wall and stalling. Composition matters when an attack is assembled — a force of tanks alone moves and fights differently from one screened by aircraft.

## Combat

Combat covers direct fire, guided tracking munitions, artillery bombardment, and area-damage explosions. A typical engagement mixes all four, with direct-fire units holding the line and support weapons working the flanks.

The nuclear silo launches a missile that leaves a lasting radiation zone where it lands — ground that is hazardous to move through for both sides. A well-placed strike can reshape where either player is willing to fight, and the zone persists well after the initial blast.

## The AI

The AI opponent runs its own economy, follows a build order, expands its base, decides what to produce, picks targets, and attacks. It is an opponent in its own right, not a script that idles until the player arrives. It is capable of winning, which keeps a skirmish competitive from the opening move to the final engagement.

## Commanding

- **Camera.** A free RTS camera uses WASD and screen-edge scrolling for movement, the mouse wheel for zoom, and middle-mouse drag for rotation.
- **Selection.** Standard RTS selection applies: left-click selects, dragging a box selects a group, and left-click issues orders, including attack-move. Right-click drag pans and clears the current selection.
- **Minimap.** Shows terrain, the player's forces, and discovered areas, so the state of the map is available at a glance.
- **Fog of war.** The map begins unknown. Exploration reveals it, and explored ground is remembered, but it goes dark again when no friendly unit can see it. Scouting is therefore a real requirement rather than a formality.
- **Pause menu.** Offers continue, restart, exit to menu, and quit.

## Roadmap

The known gaps, in rough order of priority:

1. **Multiplayer game-state sync.** The lobby is in place, but battles are not yet shared between players.
2. **Audio.** The game currently has no music and no sound effects.
3. **Campaign.** There is no story mode; skirmish against the AI is the only mode available.
4. **Save and load.** Battles in progress cannot be saved.

## Licensing

The repository is the public face of the project. The game itself is closed source, and this README is the only part published here.
