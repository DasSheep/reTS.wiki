*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

When an object's strength reaches 0 it is scored, may throw debris or explode, and may release people. What each kind does differs, so this page goes through the common part first and then vehicles, soldiers, buildings and aircraft.

## Credit for the kill

The killer, if `Trainable=yes`, gains experience of (victim's cost) / (killer's cost × `VeteranRatio`), capped at `VeteranCap` (engine defaults 10 and 1). See [Veterancy and morale](Veterancy-and-morale). The owner's loss counters and the killer's points are updated, the victim's tags fire, and everything targeting it lets go.

## Common steps

Any technology object (soldier, vehicle, aircraft, building):

1. Plays its death voice, ends radio contact and stops.
2. A `TiberiumHeal` type seeds Tiberium into its cell and the four beside it.
3. **Debris** (`MaxDebris` above 0). With `DebrisTypes` listed, each type throws a random 0 to its `DebrisMaximums` value pieces until `MaxDebris` is used up. Without it, a random 0 to `MaxDebris` metal debris animations (`MetallicDebris`) appear.
4. **Collateral explosion** if the type has `Explodes=yes`, or has the veteran ability that does it.

An object that died by falling into water gets neither debris nor a collateral explosion.

| Step | Formula |
|---|---|
| Damage | strength of the type (`Strength`) × `CollateralDamageCoefficient` (default 1.0; 0.66 for soldiers, 0.33 for cyborg soldiers), cut to a whole number; buildings add stored Tiberium × its `Power` |
| Warhead | the primary weapon's |
| Radius | (damage / 100, whole) / `ExpSpread` (`[CombatDamage]`, default 0.5) cells, in leptons, kept between 1 lepton and 3 cells |
| Delivered | [wide area damage](Explosions-and-terrain-damage) with damage × whole cells of the radius (at least 1) |

An exploding vehicle that carried Tiberium scatters it over up to 9 cells, in proportion to how full it was (at least one cell, except when harvesters are immune).

## Vehicles

A vehicle with `DeathFrames` in its art first plays its death animation: it stays at strength 1, and when the counter passes `MaxDeathCounter` it explodes and vanishes. Such a vehicle releases no crew and no passengers.

Others:

1. Explosion. One animation from the type's `Explosion` list, random; an `Explodes` vehicle with ammunition (or unlimited ammunition) uses the last one. A harvester with cargo, when `TiberiumExplosive` is set, also blasts 1.5 cells with power = cargo × Tiberium `Power`. In water (falling into it) it splashes instead, and a firestorm kill gives sparks.
2. **Passengers.** Infantry aboard get out if the kill was not forced, the vehicle did not fall, and they can stand there. Everyone else aboard dies and is scored.
3. **Crew** (`Crewed=yes` and no passenger seats): with probability `CrewEscape` (default 0.5) one soldier gets out with a random strength from 5 to half of maximum. A computer's man hunts, a human's guards. A selected vehicle passes on its selection, and a tag marked to be inherited moves to him.
4. A truck with `CarriesCrate` may leave a crate, if the scenario allows it.

A vehicle captured by a thief releases the thief.

Which soldier is the crew: `[General] Technician` for houses without a side, otherwise `Crew`, except that armed types give a `Technician` 15% of the time.

## Soldiers

Lying down reduces damage by the warhead's `ProneDamage` (at least 1). A webbing hit does no damage and traps the man instead (unless he is `WebImmune`).

On death the warhead's `InfDeath` picks the look (a kill by a laser fence always uses 5):

| `InfDeath` | Result |
|---|---|
| 0 | Vanishes |
| 1 | Shot-down animation |
| 2 | Blown-up animation |
| 3 | `InfantryExplode` animation |
| 4 | Burning man (dogs play their fire death) |
| 5 | Electrocution (dogs play their fire death) |

A prone cyborg or a jumpjet soldier always uses `InfantryExplode`. A man who falls into water just splashes. With the two animated deaths (1 and 2) the body stays until the animation finishes.

## Buildings

Destruction plays `CrumbleSound`, kills whatever is inside, and puts fire and explosion animations over the foundation. A building at least 2 × 2 scorches or craters the ground (half each). Stored Tiberium is spilled one unit at a time around it, one to three cells away. An exploding one lights neighbouring barrels.

A unit standing within one cell of the building it is docked with dies with it; one farther away is told to leave.

### Survivors

```
count = cost × SurvivorRate / SurvivorDivisor      (whole, kept between 1 and 5)
```

`SurvivorRate` defaults to 0.5 and `SurvivorDivisor` to 100; a divisor of 0 gives none. It needs `Crewed=yes`, a captured building doubles the divisor, a forced destruction gives none, and a defeated house gets none. A 1000 credit building gives 5.

Then each foundation cell in turn, while survivors remain, rolls a random number from 0 to N and lets one out if it is 1:

| Situation | N | Chance per cell |
|---|---|---|
| Normal | 2 | 1 in 3 |
| Destroyed by a demolition charge | 1 | 1 in 2 |
| Captured | 8 | 1 in 9 |

So cheap or small buildings may release fewer than the count. A survivor has strength 5 to maximum and scatters. If a charge blew the building and its planter is an enemy, he attacks the planter; otherwise a human's man moves off and a computer's hunts. Uncaptured buildings that produce buildings give an `Engineer` 25% of the time. Each clear cell is then scorched or cratered.

**Quirk:** a building that explodes (`Explodes=yes`) runs this survivor step twice, once on destruction and again on its next update.

## Aircraft

An aircraft plays a random `Explosion` animation (or firestorm sparks). If it is airborne it then **crashes**: it rocks, falls, and its cargo dies with it. Otherwise it is simply removed.

## Red Alert 2 and Yuri's Revenge

The engine handles building survivors, vehicle crews with `CrewEscape` and the 5 to half strength range, and kill scoring. Kill scoring differs: victims of allies count 0, and a veteran victim is worth double (elite triple) the points, and Yuri's Revenge types can be marked as not scoring. The original games use the same survivor odds as above, including 1 in 2 after a demolition charge. The engine uses 1 in 3, or 1 in 9 when captured, and does not yet apply the demolition bonus there. Passengers, absorbed units and several special deaths are not yet confirmed.

## Not covered

- Selling and capture ([Repairing, selling and capturing](Repairing-selling-and-capturing)).
- Transports and drop pods ([Transports, carryalls and drop pods](Transports-carryalls-and-drop-pods)).
- Superweapon-specific deaths.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
