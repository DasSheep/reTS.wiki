*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine with its own file formats, which are **not compatible** with the original files (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented (saving, again in the engine's own format).*

A **saved game** is a snapshot of a running game. A **recording** is a starting point plus the orders of every frame, which can be replayed because the game is deterministic. This page describes what the original puts in each, and what the reTS engine does instead.

## Original saved games

Files end in `.SAV`; a new one is named `SAVE` plus four hexadecimal digits. The file is a structured storage container holding:

1. A **version record**: description, internal version number, player house, campaign and scenario numbers, program name, game type and time stamps. The load list reads this without loading the game.
2. A **contents stream**, compressed with LZO in blocks of up to 64 KiB.

The contents are memory images of the game's objects, written in a fixed order, with pointers repaired on load. Broadly:

1. The scenario (including the random number generator state), the environment and the rules.
2. Animation types, the map, tunnels, and miscellaneous values.
3. The logic list and the tactical view (see [Object life cycle](Object-life-cycle-and-logic-order)).
4. Then each list of types and objects: houses, units, infantry, buildings, aircraft, animations, teams and scripts, tags and triggers, factories, weapons and warheads, particles, projectiles, waypoint paths, light sources, sides, Tiberium, pulses, superweapons, terrain and more.

Because rules and types travel inside the save, a loaded game keeps the rules it was saved with. After loading, growth and spread queues are rebuilt and the radar is refreshed.

The load list shows saves of the current expected version. When Firestorm is expected it also accepts base Tiberian Sun saves and marks them with a `*` before the description.

## Original recordings

Recording is a debugging feature: the command line switches that start recording and playback exist only in debugging builds. The released game keeps **attract mode**: started with `-ATTRACT`, it plays `RECORD.BIN` after the main menu has sat idle for one minute.

A recording holds:

- A header: build, random seed, scenario number and name, player house, special flags and options.
- For each frame: the view position, the selected objects, team selection and formation events, then the orders that execute on that frame.

Because only inputs are stored, playback works only if the game behaves exactly the same, including every random draw (see [Game loop and determinism](Game-loop-and-determinism)).

## What this means for modders

- Changing RULES.INI or a map after saving does not change the original's saved game, because the rules, types and map are stored in it. In the reTS engine the scenario is read again from your installed files, and only the saved state listed below is laid over it. Changing those files between saving and loading can therefore give different results from the original.
- Save files and recordings from the original and from the engine cannot be exchanged.
- Adding randomness that bypasses the scenario generator breaks recordings and multiplayer alike, because playback expects the same draws in the same order.

## Saved games in the reTS engine

The engine writes its own format:

| Part | Content |
|---|---|
| Magic and layout number | a number derived from the shape of all saved data, so a save from a build with a different layout is refused |
| Header | description, house, mission or skirmish, scenario number |
| Checksum | over the body |
| Body (compressed) | the world state, a few rules values a game can change (ambient light steps, ally reveal, wall owners, upgrade animation names) and extra data from the front end |

Loading re-reads the scenario from your installed game files and lays the saved state over it, so the original game data is still required and no game assets are stored. The unpacked body is limited to 256 MiB.

## Recordings in the reTS engine

Start the game with `--record FILE` to record, or `--play FILE` to watch.

A recording **begins with a complete save**, so loaded games and carried-over campaign missions can be recorded. Then each frame stores:

- a checksum of the world,
- the orders issued, and the objects they changed (such as waypoint paths and group numbers),
- only when changed: game speed and detail level, view centre, selection and waypoint paths.

Playback reports the first frame whose checksum differs from the recorded one, which makes recordings useful for finding non-determinism. A partly written last frame is ignored, and a file with another format version is refused. The checksum is described on [Multiplayer sync checksum](Multiplayer-sync-checksum) and orders on [Lockstep orders](Lockstep-orders-and-network-play).

## Red Alert 2 and Yuri's Revenge

The original writes object memory images with pointer repair, as in Tiberian Sun. The reTS engine saves these games in its own format (identifier, layout number, header, checksum, compressed body), rebuilding the scenario from installed files. It cannot read original save files. Recording support for these games is not yet confirmed.

## Not covered

- The byte layout of either format.
- Campaign carry-over between missions, on [Campaign progression](Campaign-progression).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
