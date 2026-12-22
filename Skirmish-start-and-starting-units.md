*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately; the setup dialog has no separate comparison). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Starting a skirmish means creating the houses, choosing starting points, giving each house a construction vehicle (if bases are on) and a random army of a set value, and doing a few last steps. This page follows that order.

Tiberian Sun and Firestorm work the same way here; Firestorm's types join the lists.

## The settings

| Setting | Range | Default |
| --- | --- | --- |
| Starting units | 1 to 10 | `[MultiplayerDefaults] UnitCount` 10 |
| Tech level | 1 to 10 | `TechLevel` 10 |
| Computer level | 0 to 2 | 1 |
| Credits | 2500 to `MaxMoney` in steps of 250 | `Money` 3000, `MaxMoney` 10000 |
| Computer players | 1 to 7 | |
| Game speed | 0 to 6 | |

Checkboxes: bases, crates, fog of war, bridge destruction, redeploy, multi engineer and short game. See [Skirmish and LAN game options](Skirmish-and-LAN-game-options).

## Creating the houses

1. Human players become houses first, ordered by colour.
2. Each computer then gets a random side (GDI or Nod) and a random colour among 8, redrawn until unused.
3. The Neutral and Special houses are added.

Every house gets the chosen credits and tech level. Computers get the highest IQ, the name "Computer" and the difficulty index `2 - level` (see [Computer opponent](Computer-opponent#difficulty)), lowered by 1 (if above 0) when more than one human plays and `[AI] CompEasyBonus` is yes.

## Starting points

The map's waypoints 0 to 7 are the places to start.

- A map marked `[Basic] Official=yes` (a random map counts as official) uses its consecutive waypoints from 0. At least as many places as there are players and computers are considered.
- Other maps consider 8.

If fewer valid waypoints are found than the number of places considered, random places are added until it is reached (so a two-player game on an unofficial map with fewer than 8 waypoints can start a house at a random place): x is `map left + rand(10, width - 10)` and y is `map top + 10 + rand(0, height - 10)`, moved to the nearest open area of 8 by 8 cells that vehicles can enter.

Houses that are not passive are served in list order:

- The first takes a random waypoint.
- Each later house takes the free waypoint with the largest sum of distances to the taken ones (whole cells). With equal sums the earlier one wins.

That waypoint is the house's centre.

## The construction vehicle

With bases on, each house gets a `BaseUnit` at its waypoint. If it cannot be placed there it is placed nearby; if that fails too, it is removed.

## The army

The army has a value limit, not a unit count.

1. Let *n* be the unit setting, minus 1 if bases are on.
2. Let *average* be the raw cost of every vehicle type and infantry type marked `AllowedToStartInMultiplayer=yes`, divided by their number. The base unit is left out. All sides and tech levels count here.
3. The limit is `n × average` (whole numbers).
4. Each house has its own lists: allowed types within its tech level whose `Owner` includes it.
5. While the value placed is below the limit, pick a random vehicle if the value is below two thirds of the limit (whole numbers), otherwise a random infantry type. Create it and add its cost only if it was placed.

**Example:** 10 units with bases on gives *n* = 9. With an average of 500 the limit is 4500, vehicles are picked while below 3000 and infantry after that.

Computer units start in area guard, human units in guard and then scatter. On maps with initial veterans, units start elite (the construction vehicle does not).

Each unit is placed on its starting cell if it is free (soldiers may share a cell with soldiers). Otherwise rings of growing distance, up to 31 cells, are tried: from a random facing, all 8 facings at that distance, then again with a random offset of up to 1 cell per axis. See [Nearest valid spot placement](Nearest-valid-spot-placement) and [Cell occupation and sub-cell spots](Cell-occupation-and-sub-cell-spots).

## Last steps

- **Crates:** if crates are on, `min(max(CrateMinimum, players), CrateMaximum)` crates are placed (defaults 1 and 255), where *players* is the game's player count, normally the human players. See [Crates](Crates).
- **Computer houses** get their enemy pick timer (`AIHateDelays`) and bonus credits (`MultiplayerAICM`).
- Passive houses may not own walls, others may. Every house is allied with Special in both directions.

The computer's construction vehicle then deploys by itself and plans its base (see [Computer base building](Computer-base-building)). See also [Victory, defeat and scores](Victory-defeat-and-scores) for how the game ends, and [Random map generator](Random-map-generator) for maps made at start.

## Red Alert 2 and Yuri's Revenge

The reTS engine implements start placement and starting forces for RA2 and YR. The army limit there is computed from allowed vehicle and infantry types usable by the players' countries within the tech level, with the average rounded to the nearest whole number before multiplying by the unit setting, which differs from Tiberian Sun's truncation. Game modes such as Unholy Alliance give different construction vehicles. Some mode-specific steps are not implemented, and other details are not yet confirmed.

## Not covered

- The network lobby and its handshake.
- Maps that define their own houses or units for skirmish.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
