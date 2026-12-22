*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A computer house does not decide its base one building at a time. When it gets a construction yard it writes a whole plan: an ordered list of buildings, defences and a wall. It then builds the first entry that is not standing, finds a spot for it, and remembers that spot. Because of this, a destroyed building is rebuilt where it stood.

Firestorm adds one rule: of the three upgrade types `GAPLUG2`, `GAPLUG3` and `GAPLUG4`, one is chosen at random and left out of the plan.

## When the plan is made

- In skirmish and multiplayer, when the computer's construction vehicle deploys and the list is empty. The yard's cell becomes the base centre, the placement centre and the first entry; production and [AI triggers](AI-triggers) turn on.
- In campaigns the map's own base list is used.
- The trigger action that starts base building turns it on and centres it on the house's first construction yard (see [Trigger actions](Trigger-actions)).

The vehicle deploys on its own: a computer's construction vehicle that is guarding, with base building on, unpacks if it turns into the first `BuildConst` building.

## Writing the plan

The side is GDI or Nod, taken from the house name. A building type is eligible when the house may own it, it has `AIBuildThis=yes`, its `TechLevel` is within the house's level, and, for a weeder, the map has veinholes.

1. The queue starts with the construction yard (first `BuildConst` entry) and the first ownable power plant (`BuildPower`).
2. The first ownable barracks and war factory are moved to the front of the order in which types are examined. Quirk: the marks for already queued entries do not move with them.
3. Repeated passes add each eligible type whose prerequisites were already in the queue at the start of the pass. The construction yard and generic power count as met. A group prerequisite (factory, barracks, radar, tech) stands for the house's first ownable entry of `BuildWeapons`, `BuildBarracks`, `BuildRadar` or `BuildTech`. A helipad type gets 1 to 3 extra copies (random). The `GAPLUG` type itself (not `GAPLUG2` to `GAPLUG4`) waits until a pass adds nothing else.
4. The pre-queued power plant is added again by the passes, so the plan has two.
5. Extra refineries: `2 - difficulty index` (0, 1 or 2), each inserted at a random position after the first refinery. See [Computer opponent](Computer-opponent#difficulty) for the index.

The first three entries are copied as they are. Before each later building, a number of defences is added. With *S* the cost of the planned buildings so far (excluding the construction yard):

```
n      = trunc((S - 2000) / 1500)
wanted = trunc(n × coefficient)
```

The coefficient is `NodBaseDefenseCoefficient` for Nod and `GDIBaseDefenseCoefficient` for any other side (both default 1). While the plan holds fewer defences than *wanted*, a defence entry is added. GDI adds a component tower entry and then the defence entry.

**Example:** with *S* = 5000, `n = trunc(3000 / 1500) = 2`, so two defences should be in the plan before the next building.

At the end:

- If the house is Nod or `AIBuildsWalls=no`, extra defence entries are added: `(3 - index) × 3` for GDI, `(3 - index) × 2` otherwise.
- A wall entry is added when `AIBuildsWalls=yes` and either the house is not Nod or `NodAIBuildsWalls=yes`.

Entries have no cell until a building is placed.

## Choosing the next building

A new choice is made only when the house has a construction yard and no pending building. The first entry that is not built is taken (a building of that type at that cell counts as built; upgrades count on their host).

- A **wall entry** is removed and the walls are planned (below).
- A **defence entry**, or a component tower entry with no cell, goes to the defence picker. If it fails, the entry is dropped. Quirk: for a component tower, the following entry is dropped too.
- Outside campaigns, if the building drains power, is not a construction yard, and the house's drain plus its drain exceeds current output minus `[AI] PowerSurplus` (default 50), a power plant is inserted first. GDI takes a turbine upgrade (`GDIPowerTurbine`) if a plant has a free slot and a roll in [0, 1] is at most `AIUseTurbineUpgradeProbability` (default 1), else `GDIPowerPlant`. Other sides take `NodAdvancedPower` if its prerequisites are met, else `NodRegularPower`.
- An upgrade entry (`PowersUpToLevel=-1`) whose target is gone, wrong or full loses its cell.

## Placing a building

When the building is finished, the plan's cell is used if it is still legal (for upgrades, always). Otherwise a new cell is searched and remembered. Before placing, friendly units in the way are asked to move and the placement is retried after `PlacementDelay`. Terrain, overlay, another building or an enemy unit blocks it, and the entry's cell is forgotten (wall and gate entries are deleted).

### Base ground

Each of a house's buildings reserves its footprint plus `[AI] AIBaseSpacing` (default 1) cells around it. The **edge list** holds reserved cells that have some but not all of their 8 neighbours reserved.

A spot is only accepted outside campaigns if some reserved cell lies within the block from `cell - spacing - 1` to `cell + size + 2 × spacing`. Quirk: the reach is larger to the right and down than to the left and up.

### The search

Each edge cell is scored `list index + 1000 × Chebyshev distance from the placement centre` (cloak generators use distance to the base centre). Lower is better. The search makes two passes over the cells in score order:

1. For each cell, find which way the reserved ground lies and face away from it (8 directions).
2. Try a few positions outward from the cell, with the spacing border and then one step closer without it.
3. Accept a position that is legal, within 3 height levels of the placement centre (difference below 3), and passes the block test. The first pass also requires that the area with its spacing is free of the house's own reserved ground and on the visible map.

If no spot is found the building cannot be placed. See [Building placement and walls](Building-placement-and-walls).

## Defences

Each base defence type gets three values from its primary weapon when the rules are read, only if it has `IsBaseDefense=yes`:

```
damage = trunc(Damage / (ROF × 0.025))
value  = min(MaximumBaseDefenseValue, damage × Verses)
```

- anti-air: only if the projectile can hit aircraft; Verses against steel.
- anti-armour: only if it can hit ground; Verses against steel.
- anti-infantry: only if it can hit ground; Verses against no armour.

`MaximumBaseDefenseValue` defaults to 60.

When the picker runs:

1. Sum the standing defences in the four quadrants around the placement centre and pick the weakest. For GDI, once walls are planned, only quadrants with wall cells count.
2. Build a coverage map: each defence adds `value / (1 + 0.1 × (d - 1))` to cells less than 6 cells away, where *d* is distance (counted as at least 1).
3. Compare the quadrant's share of each category with an expected enemy share of 0.33 each. Pick anti-air, anti-armour or anti-infantry by the largest shortfall; if nothing of that kind is available, fall back to anti-armour, ground, then anti-air.
4. Candidates are ownable base defences within tech level whose prerequisites are met (GDI also counts the component tower). Choose at random with weight `10000 ÷ cost + category value`.
5. With wall cells (GDI only), use the best wall cell of the quadrant. Otherwise search as for buildings, but score by the angle from the quadrant's direction and the coverage value.

A component tower is placed first and the next entry puts the chosen defence on the same cell.

## Walls

The wall rectangle is the base area grown by one cell. Each of its four sides is scanned for cells that are free of rock, water, ice, buildings, terrain, overlay and ramps, on the visible map, and within 2 height levels of the centre.

- A run of 5 or more gets wall entries with a 3-cell gate (`EWGates` or `NSGates`) near its middle.
- A run ended by a ramp or overlay gets wall entries whatever its length, without a gate. Quirk: the next run that ends on the same side is treated the same way.
- The wall type is the first ownable `ConcreteWalls` entry.
- For GDI, wall cells are remembered as defence sites, and `trunc(min(0.2 × wall entries, (3 - index) × GDIWallDefenseCoefficient + GDIWallDefense))` component towers with defences are added (defaults 3 and 6).

## Rebuilding

Since the next building is the first unbuilt entry, lost buildings are rebuilt at their remembered cells. When a building is lost, other entries that shared its cell lose it, and outside campaigns a lost base defence entry becomes a generic defence entry again, so the picker chooses anew.

The **base centre** is the average position of the buildings weighted by `cost ÷ 1000 + 1`. The base radius is their average distance from it, at least 2 cells. Quirk: the distances are summed once per building but divided by the weighted count.

## Defending the base

When a computer's building is hit by infantry or a vehicle (and in some other situations, such as a protected object being attacked), it sends help, unless that attacker's response timer is running. In campaigns a building that has a weapon does not call for help.

1. Its own teams with priority below `[General] SuspendPriority` (default 20) release their members and are suspended for `SuspendDelay` (default 2 minutes).
2. The wanted strength is the attacker's `ThreatPosed × [AI] ComputerBaseDefenseResponse` (default 3).
3. Armed infantry, then vehicles, that are free (or in a base defence team), whose weapon can hurt the attacker's armour and can reach its area are rated by threat over travel time. A unit already attacking this attacker lowers the wanted strength.
4. Up to 6 of the best are sent, each with a 66% chance of a direct rescue order and otherwise area guard (members of base defence teams always guard), until their combined `ThreatPosed` exceeds the wanted strength.
5. If it was exceeded, the same attacker is ignored for `BaseDefenseDelay` (default 0.25 minutes, 225 frames).

## Keys

| Section | Key | Default | Effect |
| --- | --- | --- | --- |
| building | `AIBuildThis` | no | may appear in the plan |
| building | `IsBaseDefense` | no | a defence, rated as above |
| `[AI]` | `AIBaseSpacing` | 1 | free cells around buildings |
| `[AI]` | `PowerSurplus` | 50 | spare power the plan wants before adding a building that drains |
| `[General]` | `PlacementDelay` | 0.05 min | retry wait |

## Red Alert 2 and Yuri's Revenge

The reTS engine builds RA2 and YR computer bases from a plan of the same shape, with power insertion, defence placement and walls. Some placement cases are still missing there, such as choosing upgrade spots. Differences from Tiberian Sun are not yet confirmed.

## Not covered

- Exact handling of upgrade placement and of gates that are removed.
- Campaign base lists read from maps.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
