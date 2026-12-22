*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A locomotor is the part of a moving object that decides how it physically gets from one place to another: driving, walking, hovering, flying, digging or dropping from orbit. The object decides where to go and which cells make up its path. The locomotor turns that into motion, frame by frame. This page covers what is common to them: the kinds, speed, path following, blocked moves, scattering, crushing, gates, order queues, patrols and trains.

## Kinds of locomotor

A type picks one with the `Locomotor=` key, whose value is a class identifier written as a `{...}` string.

| Kind | Identifier | Page |
| --- | --- | --- |
| Drive (wheels and tracks) | `{4A582741-9839-11D1-B709-00A024DDAFD1}` | [Drive and hover](Drive-and-hover-locomotors) |
| Hover | `{4A582742-9839-11D1-B709-00A024DDAFD1}` | [Drive and hover](Drive-and-hover-locomotors) |
| Tunnel (burrowing) | `{4A582743-9839-11D1-B709-00A024DDAFD1}` | [Subterranean movement](Subterranean-movement-and-map-tunnels) |
| Walk (infantry) | `{4A582744-9839-11D1-B709-00A024DDAFD1}` | [Walk and mech](Walk-and-mech-locomotors) |
| Drop pod | `{4A582745-9839-11D1-B709-00A024DDAFD1}` | [Transports and drop pods](Transports-carryalls-and-drop-pods) |
| Fly | `{4A582746-9839-11D1-B709-00A024DDAFD1}` | [Fly, jumpjet and levitate](Fly-jumpjet-and-levitate-locomotors) |
| Teleport | `{4A582747-9839-11D1-B709-00A024DDAFD1}` | |
| Mech | `{55D141B8-DB94-11D1-AC98-006008055BB5}` | [Walk and mech](Walk-and-mech-locomotors) |
| Jumpjet | `{92612C46-F71F-11D1-AC9F-006008055BB5}` | [Fly, jumpjet and levitate](Fly-jumpjet-and-levitate-locomotors) |
| Levitate | `{3DC0B295-6546-11D3-80B0-00902792494C}` | [Fly, jumpjet and levitate](Fly-jumpjet-and-levitate-locomotors) |

If `Locomotor=` is missing, the original game gives the type the **teleport** locomotor. It simply puts the object down at its destination on the next update. The reTS engine does not have this teleport behaviour for Tiberian Sun yet, so set `Locomotor=` explicitly.

The original accepts any locomotor on any moving type. The reTS engine currently supports these pairings: vehicles with drive, hover, mech, tunnel, fly or levitate; infantry with walk or jumpjet; aircraft with fly.

**Temporary swaps.** One locomotor can carry another and take over for a while. A jumpjet soldier making a short hop hands over to walking, a burrowing vehicle borrows the drive locomotor for short trips, and a drop pod carries the soldier's own locomotor until it lands.

**Power.** A locomotor can be switched off, for example by an EMP effect. See [Ion storm](Ion-storm) for which locomotors a storm affects.

## Speed

`Speed=` is converted when the rules are read: the value is limited to 0 to 100, multiplied by 256 and divided by 100 (integer), then capped at 255. So `Speed=4` becomes 10. The default is 0, which means immobile. For walking, mech and drive movement the converted number is the distance in leptons per frame at full speed (256 leptons make a cell).

The speed actually used each frame is:

1. converted speed, times the house ground speed bias, times the object's own speed bias, cut to an integer;
2. if the object has the veteran faster ability, times (1 + `VeteranSpeed`), cut to an integer (see [Veterancy and morale](Veterancy-and-morale));
3. times the current speed fraction (0 to 1), cut to an integer;
4. halved for a vehicle carrying a flag.

A prone soldier then moves at `speed - speed / 3` if its art sets `Crawls=yes`, or `speed + speed / 2` otherwise. The reTS engine does not apply the flag halving yet.

`SpeedType=` (Foot, Track, Wheel, Hover, Winged, Float, Amphibious) selects which column of the terrain cost table applies. A cost of 0 means the ground is impassable for that type. Which cells count as reachable at all is described in [Movement zones](Movement-zones).

## Following a path

The object asks the pathfinder for a path (see [A* pathfinding](A-star-pathfinding)) and keeps at most 24 steps. Each step is a facing from 0 to 7, and a special value 8 means "enter the map tunnel here". Before searching:

1. If the destination is not in the object's movement zone, the search fails.
2. If the destination cell is held up by a friendly unit that is in the way for now, and it is farther than `CloseEnough` (or `Stray` for team members), a nearby free cell is chosen as the new destination when it is close and easy to reach (see [Nearest valid spot placement](Nearest-valid-spot-placement)). Trains skip this.
3. If the destination is impassable because of a building, a nearby cell replaces it.

After a failed search, and after re-planning around a moving blocker, the object waits `PathDelay` (in minutes under `[AI]`, default 0.016, which truncates to 14 frames) before it searches again. When a search fails for a destination more than one cell away, or one under a bridge the object is not on, the object leaves its team and drops its destination and target. A computer house then puts it on guard area; a human's unit goes to guard.

| Key | Section | Default | Effect |
| --- | --- | --- | --- |
| `PathDelay` | `[AI]` | 0.016 minutes | Wait between path searches |
| `BlockagePathDelay` | `[AI]` | 60 frames | How long to tolerate a moving blocker before re-routing harder |
| `CloseEnough` | `[General]` | 640 leptons (2.5 cells) | Give up within this distance when the goal is taken |
| `Stray` | `[General]` | 512 leptons (2 cells) | The same, for team members |

## Blocked moves

Asking "can I enter the next cell?" gives one of these answers, from mildest to worst: clear; a cloaked enemy in the way; a unit that is still moving; a closed gate; a friendly object that may be destroyed; an enemy object that may be destroyed; a friendly unit that is stopped there; impassable.

Each locomotor reacts in its own way, but the common pattern is:

* **Moving unit:** wait, then after `BlockagePathDelay` find a path that avoids it, more strongly the longer it lasts.
* **Stopped friendly:** re-path once. If already close enough, stop. Otherwise the occupants of that cell are told to scatter.
* **Destroyable object:** re-path once, then attack it (a wall or an enemy).
* **Cloaked object:** it shimmers and the mover re-paths.
* **Impassable:** re-path once; a driving unit then abandons the move.

Separately, when a walker or driver cannot get any path at all, it has a retry counter of 10 before it gives up. A soldier or mech walker on the hunt mission that reports itself blocked drops its target and destination.

## Scattering

Scattering moves an object out of the way. A vehicle may scatter only if it is not asleep, sticky or unloading, is not a train, is not turning, and its mission allows it (the mission's `Scatter=` setting), unless the order is forced. A vehicle that already has a destination does not scatter unless the order insists. Without a threat position it simply drives to a nearby free cell. With one, it turns away from the threat (one of 8 facings, shifted by a random -1 to +1) and takes the first facing from there whose cell can be entered. A vehicle that already has a target and is not forced only does this on a one in four roll.

Infantry are similar, with a random shift of -2 to +2, but a soldier of any house steps away only if the order is forced or its type is `Fraidycat=yes`. A human player's soldiers are held back further: they ignore an ordinary request unless `[CombatDamage] PlayerScatter=yes`, they have the scatter ability, they are in a team, or the request insists.

When something is about to enter a cell and asks its occupants to move, each occupant scatters if the request insists, `PlayerScatter` is set, it has the scatter ability, or its house IQ is at least `[IQ] Scatter=` (default 3). If the request does not insist, an elite occupant also triggers it.

## Crushing

A vehicle crushes if its type has `Crusher=yes` or it has earned the veteran crusher ability. Objects are crushable if `Crushable=yes` (default no, but yes for infantry).

1. As a crusher approaches a cell with infantry in it, they are told to scatter.
2. On reaching the cell it first destroys a crushable wall there, playing `CrushSound` and rocking.
3. Then it kills each crushable occupant that is not an ally (trains also crush allies) and lies less than 128 leptons from the centre of the cell. A vehicle thief on its way to this vehicle captures it instead.

`TiltsWhenCrushes=` (default yes) controls the tilt as a vehicle starts over a sandbag wall; the jolt when a wall is destroyed happens regardless. A crusher within `[CombatDamage] Crush=` (default 384 leptons) of a crushable target that it is attacking drives over it instead, if the type has `AutoCrush=yes` or the owner is the computer.

## Gates

A building with `Gate=yes` is a gate. When a friendly unit's path reaches a closed gate, it asks the gate to open. An enemy can pass only if the gate is already open.

1. The gate opens over `DeployTime` (minutes) and plays the gate-down sound.
2. It stays open for `GateCloseDelay` (minutes, default 0). The timer restarts while anything else stands in its footprint.
3. It closes over the same travel time, plays the gate-up sound and returns to guard.

The animation frame is the fraction of travel done times the art key `GateStages`, cut to an integer.

## Order queues, patrol and trains

**Queued waypoints.** Each queued order is appended to a list. When the object has no destination it takes the first; if the player queued the object itself, the list loops.

**Patrol.** The object walks to a patrol cell and scans for threats on the way. It breaks off to attack one that is in weapon range or whose walking distance is less than the guard range in cells plus 6, then resumes toward whichever is closer, the patrol cell or the point it left.

**Trains** (`IsTrain=yes`) are a head with cars following. When the head gets a path, each car is sent one cell further back along it. Stopping the head stops the cars. Trains treat anything short of impassable as passable, and destroying a car unlinks it from the train and stops the cars behind it.

## Red Alert 2 and Yuri's Revenge

The reTS engine has its own movement code for these games, an early preview. It has walking, driving, hover, jumpjet, fly, teleport, tunnel, drop pod, rocket and ship locomotors; ship is new in these games. Types without `Locomotor=` default to walking for infantry and driving for vehicles in the engine. Mech and levitate are not ported (such a unit drives). Details have not been compared with the originals.

## Not covered

* The teleport locomotor in Tiberian Sun beyond what is said above.
* The exact speed bias values from crates and house bonuses.
* Team movement rules.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
