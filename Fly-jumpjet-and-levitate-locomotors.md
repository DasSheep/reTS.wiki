*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Three locomotors move things through the air. **Fly** drives aircraft, with take off, landing and level flight. **Jumpjet** drives infantry and units with rocket packs that bob at cruise height. **Levitate** drives slow floating creatures that drift on random bursts of thrust. Each frame moves a distance in leptons (256 per cell).

## Fly

### Speed and height

The speed per frame is the type's converted speed (see [Locomotors](Locomotors)) times a speed fraction, cut to an integer. The fraction moves toward its target by 0.1 per frame. Flight height is `[General] FlightLevel=` (default 500), or the type's own `FlightLevel=` when it is not -1.

| Change | Per frame |
| --- | --- |
| Climb | the gap, at most 20 (10 when carrying cargo, 16 for a dropship) |
| Descend | a twentieth of the excess, kept between 20 and 50 |
| Dropship descending | landing: a twentieth of the excess plus 10, at most 48; otherwise at most 16 (6 while it is closing on a destination) |

Quirk: a descending aircraft drops at least 20 a frame even with little excess, then climbs back.

### Heading and approach

The heading turns toward the destination. Strafing aircraft within 3 cells only turn if the target is within an eighth of a turn. The body faces the target when attacking without strafing within 1 cell.

While braking to land, the target speed is the remaining distance over `SlowdownDistance`, capped at 1. Below 0.1 it becomes 0.1 when more than 85 leptons away and 0 otherwise (current speed halves).

### Take off and landing

1. Take off: above half the flight level the aircraft turns toward its destination and moves off; above two thirds the body follows.
2. Landing needs a cell it can enter. Otherwise it takes off again and picks a nearby one; with none it is destroyed.
3. Under 300 leptons of height a landing aircraft plays its landing sound, and a dropship or carryall also its landing animation.
4. If the landing zone stops being clear, it climbs and tries again.

A move order to the same cell is ignored while landing. An order to stop looks for the nearest clear cell; if there is none the aircraft is destroyed. An aircraft that leaves the map while retreating is removed with its cargo.

### Failure

A destroyed aircraft in the air falls, gaining 1 lepton per frame of speed; on impact it explodes with 1000 damage of the C4 warhead. An unpowered one falls faster (3 per frame), takes damage equal to its strength on impact and explodes with that damage. Losing power while moving also starts a tumble that spins the heading, in a random direction, by 20 to 30 (of 256) per frame, slowing by 1 per frame. Flyers are sensitive to ion storms except hunter seekers. Crossing an active Firestorm wall triggers it, unless the type ignores it.

### Hunter seeker

The hunter seeker picks a random enemy object that is visible and not immune, and homes on it. Its behaviour is tuned by `HunterSeekerDetonateProximity`, `HunterSeekerDescendProximity`, `HunterSeekerDescentSpeed`, `HunterSeekerAscentSpeed` and `HunterSeekerEmergeSpeed` under `[General]`. In the descent range it blends toward the target's height; otherwise it looks 10 steps ahead for high ground and flies above it. On arrival it damages the target and itself and explodes.

## Jumpjet

The values are read from a `[JumpjetControls]` section, if present:

| Key | Default | Effect |
| --- | --- | --- |
| `TurnRate` | 3 | Turn rate |
| `Speed` | 30 | Top speed, leptons per frame |
| `Climb` | 5 | Climb and sink per frame |
| `CruiseHeight` | 400 | Cruise height |
| `Acceleration` | 0.25 | Speed gained per frame; braking is 1.5 times this |
| `WobblesPerSecond` | 0.25 | Bobbing frequency |
| `WobbleDeviation` | 40 | Bobbing amplitude, leptons |
| `CloakDetectionRadius` | 0 | Radius in cells within which cloaked objects shimmer (0: its own cell only) |

A jumpjet is in one of five states: grounded, ascending, hovering, cruising or descending.

1. Ascending climbs toward cruise height, and starts moving once above a quarter of it.
2. Cruising slows as it closes in: within 512 leptons it goes half speed, within 256 leptons 0.3 speed, and it also drops to three quarters cruise height if it has no target. Within 20 leptons it stops over the spot.
3. Without a target it then descends; with one it hovers.
4. Descending needs a free sub-cell spot in an enterable cell. It claims the spot and lands; if it cannot, it looks for another.

The bob adds `sin(angle) × WobbleDeviation` to the desired height, the angle advancing by `360 × WobblesPerSecond / 15` degrees per frame while hovering or cruising. In flight it measures height against buildings and bridges, looking one cell ahead. When it is well below the wanted height it also multiplies its speed by 0.9, once or twice.

A jumpjet that is off the ground when an ion storm is on dies, and none can take off.

**Walk or fly.** Infantry with `JumpJet=yes` choose when an order is given while they are not moving. They stay on foot in a storm; otherwise one already off the ground flies on. A human's soldier stays on foot near a tunnel entrance. In the same infantry movement zone they walk if the goal is the same or next cell; they fly if it is 12 or more cells away, or off the radar area, or needs a walk of more than 15 cells. In a different zone they fly.

## Levitate

Levitating creatures ignore ordinary move, stop and turn orders. They follow a target or destination, or wander.

| `[LEVITATION]` key | Default |
| --- | --- |
| `Drag` | 0.05 |
| `MaxVelocityWhenHappy` / `MaxVelocityWhenFollowing` / `MaxVelocityWhenPissedOff` | 4 / 5 / 6.5 |
| `AccelerationProbability` | 0.01 |
| `AccelerationDuration` | 20 frames |
| `Acceleration` / `InitialBoost` | 0.5 / 1.5 |
| `MaxBlockCount` | 4 |
| `IntentionalDeacceleration` / `IntentionalDriftVelocity` | 0.15 / 0.3 |
| `ProximityDistance` | 1.5 cells |
| `PropulsionSoundEffect` | list of sounds, played every fourth thrust |

An idle creature heads for its target or destination; with none, unless sticky or asleep, it may (chance `AccelerationProbability` per frame) thrust in a random direction. A thrust lasts `AccelerationDuration` frames; then it coasts under drag. With a target or destination it starts braking once it is within the proximity distance, or slower than `MaxVelocityWhenPissedOff` (target) or `MaxVelocityWhenFollowing` (destination). A wandering creature may thrust again while slower than `MaxVelocityWhenHappy`. These three values are therefore thresholds, not speed limits. Within 128 leptons of the goal it has arrived; within the proximity distance it drifts in.

Each thrust also spawns the `GasPuffSys` particle system. A blocked creature drifts back to its cell centre and sets off again along its path. `MaxBlockCount` has no visible effect. It bobs like a hover craft, using `HoverHeight`, `Gravity`, `HoverDampen` and `HoverBob`, and leaves wakes on water.

Quirk: the per-frame step is the velocity cut to a whole number on each axis, so a speed under 1 lepton per frame, such as the default drift of 0.3, does not move it.

## Red Alert 2 and Yuri's Revenge

The reTS engine has separate jumpjet and fly movement for these games, as an early preview. Jumpjet settings are read per type there (`JumpjetSpeed=`, `JumpjetTurnRate=` and so on), with their own defaults: speed 14, turn rate 4, climb 5, cruise height 500, acceleration 2, wobbles per second 0.15, deviation 40. Jumpjets are still affected by storms. Levitate is not ported. Fly values are not confirmed for these games.

## Not covered

* Aircraft attack runs and reloading.
* The floating creature's shock attack.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
