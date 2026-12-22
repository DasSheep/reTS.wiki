*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Idle armed objects scan for targets on their own, score each candidate, and take one. When hit, they decide whether to strike back. A separate **threat map** tells path finding and the computer where danger is. This page covers all three. Shooting is in [Weapons and firing](Weapons-and-firing).

## When objects scan

| State ([Missions](Missions)) | Behaviour |
|---|---|
| Guard | Scans in range when it has no target (engineers do not scan here). Next scan after the rearm time if one is running, else the mission's normal delay plus 0 to 2 frames |
| Area guard | Has a home point. If idle and farther than 0.75 × the area range, drops the target and returns. Scans around home; next after the mission delay (double for aircraft) plus 1 to 5 frames |
| Hunt | Scans the whole map |
| Armed building | Scans in range when it has no target and switches to attack. EMP cannon and chemical missile buildings do not |

A human player's soldiers and buildings do not pick enemy buildings by themselves (computer C4 and bomber soldiers do consider buildings). A building drops a target that is out of its range, unless the target is an aircraft in the air. Cloakable objects of a human player do not auto-target on guard, and neither do `NoAutoFire` types of a human, or human vehicles that must deploy to fire.

## Scan ranges

| Mode | Range |
|---|---|
| Guard | `GuardRange` (engineers ignore it); 0 means "use weapon range" |
| Area guard | Twice `GuardRange` or the longest weapon range, at most 16 cells |
| Patrol | The same, kept between 7 and 16 cells |
| Healing unit on guard | 2 cells |

The walls `GAFSDF`, `GAWALL` and `NAWALL` are given a `GuardRange` of 5 cells.

## Which candidates are allowed

A weapon decides the categories: `AV=yes` projectiles go only for vehicles, `AA` adds air, `AG` adds soldiers, vehicles and buildings. A soldier whose warhead does nothing against heavy armor only looks for soldiers.

A candidate is rejected if any of these hold:

- It is dead, in limbo, or not properly on the map, or lower than -20 leptons.
- It is fully cloaked, unsensed and belongs to another house, or its mission is marked as no threat.
- It is in another movement zone (area and whole-map scans by non-building, non-aircraft objects).
- It is an ally, except for medics and engineers (damaged only), vehicle healers, and berserk units.
- It is beyond the scan range (or out of weapon range when the range is 0), or in a solo game, the player's side has not discovered it.
- It is not a legal target, is a civilian house in multiplayer, is a disguised soldier, or is a train (for thieves).
- Humans' own objects ignore unarmed buildings, unless in a team or the scanner is an engineer. Engineers only consider buildings, and allied ones only when they are at or below `ConditionRed`.
- It sits on or under a bridge at a different level.
- It is a soldier already held in a web for over a quarter of the `WebDuration`, and the scanner's weapon is a webbing one.

## The score

Each accepted candidate gets a number. The pieces are:

| Piece | Value |
|---|---|
| Their weapon against me | `TargetEffectivenessCoefficient` × their warhead's `Verses` for my armor (negated if they already target me) |
| Special | `TargetSpecialThreatCoefficient` × their `SpecialThreatValue` |
| Declared enemy | `EnemyHouseThreatBonus` (default 0) |
| My weapon against them | `MyEffectivenessCoefficient` × my warhead's `Verses` for their armor |
| Condition | their health fraction × `TargetStrengthCoefficient` |
| Distance | (distance − range, if positive) × `TargetDistanceCoefficient` |
| Base | +100000 |

The coefficients are per object type, with defaults in `[General]` as `...CoefficientDefault` keys, which are 0 unless set. The `[General]` `Dumb...Coefficient` set is only for a house without threat rating, and every house made from a house type has it.

**Quirk:** range and distance are in cells, except for ground objects in a whole-map scan, where the distance is in **leptons** (the range is still in cells), so distance weighs 256 times more there.

After the formula, a few overrides apply: with the "everyone hunt" option, a non-enemy scores 1; a team hunting power plants adds 1000 × the `Power` of buildings that produce power and scores other buildings 0; hunting factories scores other buildings 0; base defence scores unarmed things 0. A `Supress` weapon halves the score for each cell around the target that holds an allied building within `[CombatDamage] FireSupress` (in square rings up to one less than that many cells, so the default of 1 does nothing). The result is cut to a whole number; 0 means ignore, anything else is at least 1.

## The search

**Area or range scan.** Flying things (aircraft and jumpjets) are checked first. Then square rings of cells outward from the scanner, taking one object per cell (bridge deck first). The scan may stop early once it has found something at a quarter or half of the radius.

**Quirk:** during the cell rings the best score is not raised, so each later acceptable object replaces the earlier one. The **last** one found wins, not the best. (If a flying candidate was taken first, a ground one must score higher than it to replace it.)

Computer houses whose difficulty destroys walls, with a wall-destroying warhead, also consider enemy walls in range, valued at range minus distance; a wall found wins at the end of its ring.

**Whole-map scan.** Aircraft, then every ground object in creation order. The highest score wins; ties keep the first.

## Striking back

A hit that is neither healing nor lethal may start retaliation. It is allowed when:

- A human player's object has no target already (a veinhole hit is retaliated against unless the object has a destination).
- There is an attacker, the current mission allows retaliation, and the attacker is not an ally.
- The object has a damaging weapon that does non-zero damage to the attacker's armor, with `AA` if the attacker flies.
- Human bomber soldiers and objects with the C4 ability do not retaliate against buildings, and human deploying artillery vehicles do not retaliate.
- With `[CombatDamage] PlayerReturnFire=no` (the default), human mobile units only retaliate while on guard, area guard or patrol.
- Suicide team members do not. A computer keeps its current target if it scores higher than the attacker.

Then the object attacks if the attacker is in range. Out of range, a computer attacks anyway; a human's object only if the attacker is within (`Sight` + 0.5) cells. If it ends with no target and no destination it scatters when `PlayerScatter` (default no) or the scatter ability says so. If retaliation was refused, idle soldiers and vehicles whose mission allows scattering may scatter instead (a human's only with `PlayerScatter` or the ability).

**Buildings** that have no target in range, and whose primary projectile lacks `AA`, turn on a non-allied attacker that is not an aircraft. This applies to computer buildings, and to human ones only with `PlayerReturnFire=yes`; otherwise the turret just swings to a random facing.

**Base defence.** A computer's protected (`ToProtect`) object, or one needing rescue, calls for help when attacked by a soldier or vehicle (in the solo campaign only if the object is unarmed): the wanted strength is the attacker's `ThreatPosed` × `[AI] ComputerBaseDefenseResponse` (default 3). Teams with priority below `SuspendPriority` (default 20) are emptied and suspended, and up to 6 existing defenders are picked.

## The threat map

Each house keeps a grid of regions 4 × 4 cells. An object's `ThreatPosed` is added to the region it is in, half of it to the four edge neighbours, and a quarter to the corner ones; totals never fall below 0. Every house except the owner counts it, but not human players allied to the owner. Buildings are counted when placed and removed; moving things as they move.

The map is used by path finding (`ThreatAvoidanceCoefficient`) and by team and computer decisions. It is **not** part of the target score above. See [Computer opponent](Computer-opponent).

## Red Alert 2 and Yuri's Revenge

The engine has its own target scan, candidate filter and retaliation rule for these games, including distributed fire (spreading shots over several targets) and scanning for targets while moving. The details are not yet confirmed to match.

## Not covered

- Team and script targeting ([Teams and task forces](Teams-and-task-forces), [Script actions](Script-actions)).
- The `TreeTargeting` cursor option.
- Superweapon target choice ([Superweapons](Superweapons)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
