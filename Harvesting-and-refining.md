*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A harvester drives to a Tiberium field, loads it bale by bale, returns to a refinery and unloads it. The bales become credits at once for a computer player in skirmish, and are otherwise stored in silos and refineries until spent. How fields grow is in [Tiberium growth and spread](Tiberium-growth-and-spread).

## Keys

| Key | Default | Meaning |
|---|---|---|
| `Harvester` (unit) | no | The unit harvests |
| `Dock` (unit) | | Buildings it can unload at |
| `Storage` (object) | 0 | How many bales it holds |
| `DockUnload` (building) | no | Accepts harvesters for unloading |
| `Refinery` (building) | no | Refinery handling of the dock point and animations |
| `FreeUnit` (building) | none | A unit delivered with the building |
| `HarvesterLoadRate` (`[General]`) | 2 | Frames per load step |
| `HarvesterDumpRate` (`[General]`) | 0.016 | Minutes per bale unloaded |
| `TiberiumNearScan` (`[AI]`) | 6 | Short search radius, in cells |
| `TiberiumFarScan` (`[AI]`) | 32 | Long search radius, in cells |

A search covers square rings out to one cell less than the radius: rings 1 to 5 for the near scan, 1 to 31 for the far scan.

## The cycle

1. **Look.** A full harvester goes home. Otherwise it first returns to the field it remembered, or searches far. A harvester that finds nothing marks its house as out of Tiberium, and after about 7 seconds (105 frames) stops looking and goes idle (to guard, repair or hunt).
2. **Load.** It waits about nine load steps (18 frames at the default rate) for each bale, then removes one stage from the cell and takes one bale of that kind.
3. **Move on.** When the cell is empty it looks for another in the near radius, and goes home if there is none. When full, it remembers a nearby field and goes home.
4. **Dock.** It contacts a refinery, turns to face east and unloads.
5. **Unload.** One bale at a time passes to the house, each taking `HarvesterDumpRate` minutes (15 frames at the default).
6. Then it goes back to work. A move order or other new order given while unloading stops the unload, and the rest of the load stays aboard.

Removing the last stage of a patch yields nothing, so a full 12-stage cell gives 11 bales.

Ordinary mission pauses also get 0 to 2 random extra frames (see [Missions](Missions)).

## Choosing a cell

The harvester takes its own cell if it has Tiberium. Otherwise it searches ring by ring, considering only cells inside the playable area, in the same movement zone and free to enter. In the campaign the player's harvester also ignores shrouded cells. The first ring with any hit wins, and within it the richest cell (`Value × (stage + 1)`); the first found wins a tie.

A computer-owned harvester outside the campaign, when it has no remembered field, instead samples all rings and weighs value against distance, using the number of harvesters in the calculation.

## Choosing a refinery

The harvester considers each `Dock` type in turn, and the first type with a building that qualifies is used. A building qualifies if it is its own house's, on the map, reachable and able to accept it. The nearest wins. Quirk: a primary building also wins over a nearer one that comes before it in the building list, but not over a nearer one that comes after it. If every refinery is busy it drives toward one and waits near it.

A computer's loaded harvester that is hit by an enemy while in yellow health, and does not run the attacker over instead, also heads home. A computer's idle harvester returns to work when a refinery exists and the house is not marked out of Tiberium.

## Money

When a bale is unloaded:

- The score rises by 5 points per bale.
- A **computer** house outside the campaign gets `bales × Value` credits at once. No silo space is needed.
- A **human** house, and every house in the campaign, stores the bales in its buildings that have `Storage`, in the order of its building list. Bales that do not fit are lost.

Money available is the credits plus the value of the stored bales. Spending uses credits first, then draws bales from buildings, returning any change as credits. Silo art changes by quarters of fill. The "silos needed" message plays when less than 30 space is free and capacity is above 50.

## The free harvester

When a building with `FreeUnit` is completed, the unit is placed south of it, or nearby, and starts harvesting. A captured building does not grant one, and neither does a map's starting set-up. A human player does not get one for a building bought at no more than its price without the unit. If there is no room, the unit's cost is refunded.

## Related rules

- `TiberiumExplosive` (`[CombatDamage]`) makes a destroyed unit that carries Tiberium do extra damage around it, `bales × Power` (see [Death, crews and survivors](Death-crews-and-survivors)).
- A destroyed unit that explodes (`Explodes` key or ability) while carrying a load can also scatter patches of the first kind over up to nine cells.
- The `HarvesterImmune` special flag protects harvesters from blasts and switches both effects above off.
- Weed harvesters work the same way on [veins](Veins-and-veinholes), with a load step three times as long.

## Red Alert 2 and Yuri's Revenge

The reTS engine has its own harvesting code for these games. Ore is paid into credits as soon as it is unloaded, scaled by the country's income bias, with a further bonus for ore purifiers; there are no silos to fill. Yuri's Revenge slave miners, which send out slaves instead of mining themselves, are not described here.

## Not covered

- The exact unload animations of the refinery.
- How the harvester drives onto the dock.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
