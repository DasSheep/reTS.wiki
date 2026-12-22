*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A house builds through four production lines: infantry, vehicles, aircraft and buildings. What it may build depends on tech level, prerequisites, ownership and limits. The time and cost are spread over 54 steps. The layout of the build list is in [Sidebar routing](Sidebar-routing).

## Who may build what

A type is offered when all of these pass:

| Check | Rule |
|---|---|
| `TechLevel` | Default 255; -1 forbids. It must not exceed the house's tech level |
| `Factory` | The house needs a building whose `Factory` kind matches the type |
| `Owner` | The factory and the type must share an owner |
| `Prerequisite` | Each named building or group must be in play |
| `BuildLimit` | See below |

A computer house skips the prerequisite, construction yard and build limit checks once the tech level passes.

`Prerequisite` may name buildings, or the groups `POWER`, `FACTORY`, `BARRACKS`, `RADAR`, `TECH`, `GDIFACTORY` and `NODFACTORY`, whose members come from `[General]`. A building with one owner side also needs a working construction yard of that side; a captured yard still counts as its original side.

Quirk: an upgrade building (`PowersUpBuilding`) named as a prerequisite is checked only on the last switched-on building in the house's list, not on each building.

### BuildLimit

| Value | Meaning |
|---|---|
| default (very large) | No practical limit |
| positive | The house may own at most this many at a time |
| zero or negative | The house may build at most this many in total over the game. 0 forbids |

For vehicles, the buildings they deploy into count as owned.

## Queues

- `MaximumQueuedObjects` (default 5) limits the queue behind the current unit. Buildings cannot be queued: while one is under way, on hold or waiting to be placed, a click on another building is refused until the current one is cancelled.
- A line that is busy adds the request to its queue if there is room and the limit allows, otherwise it refuses.
- Starting needs enough money for the first step.
- With no switched-on factory, a resumed order stays on hold.

## Price

The price is `Cost` times the house's cost factor (difficulty, and in skirmish and multiplayer also the country), cut to a whole number.

## Build time

1. `T = Cost × BuildSpeed × 0.9`, cut to a whole number. `BuildSpeed` is in `[General]`, default 1.
2. Multiply by the house's build time factor: the difficulty's `BuildTime` times the game speed bias, and in skirmish and multiplayer also the country's `BuildTime`.
3. Divide by the power factor `p`:
   - start with `output / drain`, at most 1;
   - if it is between 0.75 and 1, use 0.75;
   - if it is below 0.5, use 0.5;
   - then raise it to at least `MinProductionSpeed` (default 0.5).
4. If the house has `n` factories of that kind, `n > 1` and `MultipleFactory > 0`, multiply by `1 / ((n − 1) × MultipleFactory)`.
5. Walls are multiplied by `WallBuildSpeedCoefficient` (0.5).

The frames per step are `T / 54`, held between 1 and 255, and the job takes 54 steps.

Quirk: with `MultipleFactory` at 1.0 a second factory gives a factor of 1 (no speed-up), and a third halves the time. Values below 1 make two factories slower than one.

**Example.** A unit with `Cost=1000`, `BuildSpeed=1`, all house factors at 1, one factory and full power: `T = 900`, so 900 / 54 = 16 frames per step, 864 frames in total (about 58 seconds at 15 frames per second). With power at 60 percent, `p = 0.6`, `T = 1500`, 27 frames per step, 1458 frames.

The rate is recalculated whenever the house's power changes, so a job in progress speeds up or slows down. See [Power and low power](Power-and-low-power).

## Paying

Each step takes the unpaid balance divided by the steps left. If the house cannot pay, the step is undone and tried again later. The last step pays whatever remains. Abandoning a job refunds what has been paid. Production lines are processed once per frame, after objects and before houses.

## Finishing

- Units, infantry and aircraft leave through their factory's exit. If there is no way out, the order can be cancelled and refunded; a busy exit is tried again.
- Buildings wait to be placed (see [Building placement and walls](Building-placement-and-walls)).
- With several factories, the primary building is preferred. A busy war factory lets an idle one take the unit.

If the last factory that could build an item is lost, the item is removed and refunded. If the only factories left are switched off, the job is suspended and resumes on its own.

## Red Alert 2 and Yuri's Revenge

The reTS engine has its own production code and a four-tab build list for these games (see [Sidebar routing](Sidebar-routing)). The formulas above were checked for Tiberian Sun only and should not be assumed here.

## Not covered

- Computer players' choice of what to build (see [Computer opponent](Computer-opponent) and [Computer base building](Computer-base-building)).
- Superweapon charge times (see [Superweapons](Superweapons)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
