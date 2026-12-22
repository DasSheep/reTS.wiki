*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A projectile is created when a weapon fires, moves once per frame, and ends in a detonation. It is either **homing** (`ROT` above 0) or **ballistic** (`ROT=0`). How it is fired is in [Weapons and firing](Weapons-and-firing); what the detonation does is in [Explosions and terrain damage](Explosions-and-terrain-damage).

## Keys

| Key | Engine default | Effect |
|---|---|---|
| `ROT` | 0 | Turn rate. 0 means ballistic |
| `Arcing` | no | Lobbed path |
| `Inaccurate` | no | Scatters the aim of an arcing shot |
| `Inviso` | no | No flight: it starts on the target |
| `Arm` | 0 | Frames before the fuse is live |
| `Elasticity` | 0.75 | Speed kept on a bounce |
| `Acceleration` | 3 | Speed a homing projectile gains per frame after its launch phase |
| `AA`, `AG` | no, yes | Can hit air, can hit ground |
| `Floater` | no | Half gravity |
| `High`, `VeryHigh` | no | Passes over high overlays; higher cruise |
| `Dropping` | no | Heading follows the firer's facing; detonates on its first update (see below) |
| `Ranged` | no | Limited by the weapon's `ProjectileRange` |
| `Degenerates` | no | Loses damage in flight |
| `Bouncy` | no | Bounces before exploding |
| `Airburst`, `AirburstWeapon`, `Splits` | no, none, as `Airburst` | Splits into bomblets |
| `RetargetAccuracy` | 0 | Chance a bomblet keeps the original target |
| `Cluster` | 1 | Number of blasts |

A detail: when `Splits` is not set, it takes the value of `Airburst`.

`MissileROTVar` (`[General]`, default 0.25) makes homing turns wobble. `Incoming` (`[CombatDamage]`, default 0): when a soldier fires and the speed of the soldier's primary weapon is below this value, the target cell is told to scatter. Aircraft attacking a target give that warning whatever the value.

## Launch

A projectile that starts at or below ground level is raised to 1 lepton above it. An `Inviso` projectile is placed on the target at once; an enemy firestorm wall on the way swallows it. The fuse is armed with `Arm` frames (0 against aircraft); only homing projectiles check it. See [Weapons and firing](Weapons-and-firing) for heading, pitch and speed.

## Homing flight

Each frame:

1. **Launch phase.** While the top speed is under 40 and not yet reached, speed rises by 1 on even frames only, and the turn rate is 0.
2. **Speed up** by `Acceleration` per frame toward the weapon speed (above it, the speed drops by half that, rounded down).
3. **Turn rate** (in 256ths of a circle) is `(sin(2π × phase) × V + V + 1) × ROT`, cut to a whole number, where `V` is `MissileROTVar` and `phase` is ((frame + projectile id) mod 15) / 15. Within one cell of the target it is multiplied by 1.5.
4. **Turn toward the target.** When not chasing an aircraft, and the target is more than 3 cells away (6 if `VeryHigh`), or the projectile is `Airburst`, and the turn rate is above 1, it **cruises**: it looks six steps ahead for terrain and bridges, and tries to stay about 5 levels above the ground (10 for airburst or very high ones, less when close). To correct, it shifts its height by 18 leptons and turns its pitch toward 45 degrees up or 11.25 degrees down (level when within half a level), by at most half the turn rate. Otherwise it turns its pitch toward the target, again at a limited rate.
5. **Arrival.** The remaining distance counts height at a quarter (ignored for airburst). It arrives when that distance is at most half the speed, or it reaches the ground. If it arrives still in the air and is not airburst, it is moved onto the target.
6. **Circling guard.** Each frame after the launch phase, the guard takes how much closer the projectile came (distance before the move minus distance after). The first 60 of these are added up. From then on the value is 59/60 of the old value plus the new one. If it is then 0 or more but under 60, and the projectile is neither airburst nor very high, it detonates rather than orbit forever. A negative value (moving away) does not trigger it.

Crossing a bridge deck detonates it on the deck.

A homing projectile also has a fuse. Its impact point is where the target was at launch. Once armed, when half the horizontal distance to that point is under 32 it is a close burst (about 64 leptons in real terms). If that halved value is under 256 and starts growing, it bursts as a near miss.

## Ballistic flight

1. Gravity is taken from the vertical speed (half for `Floater`).
2. It moves.
3. It stops against a building or wall up to 150 leptons above the ground (ignoring the shooter's own building, allied ones, an inactive laser fence, and buildings that count as vehicles).
4. Hitting the ground, a bridge or an obstacle, the speed is turned into the slope of the ground, multiplied by `Elasticity`, and flipped upwards. A non-bouncy projectile explodes on the first contact. A bouncy one explodes if it lands on a non-allied object, or on the third bounce.
5. Passing within half a cell of a non-allied object in its cell detonates it there.
6. Leaving the map removes it without a blast. A speed below 10 at a height below 10 detonates it.

## Rules for both kinds

- `Ranged`: the allowance drops by the distance flown each frame; at zero it explodes.
- An active firestorm wall of another house consumes it unless it has `IgnoresFirestorm`.
- A projectile without `High` explodes on a high overlay when it is under 100 leptons up.
- An `AA` projectile within 128 leptons of a flying target explodes.
- `Degenerates`: the damage drops by 1 each frame while above 5.
- A `Trailer` animation is dropped every third frame.
- A `Dropping` projectile is counted as arrived unless it is falling, and nothing checked makes projectiles fall, so it detonates on its first update. The fuse does not hold it back.

## Impact and detonation

A projectile that is not airburst is moved to its target's centre in these cases:

- a homing projectile whose fuse gives a close burst;
- a ballistic collision where one third of the distance to the target (measured from a height halfway between the two) is at most the larger of 128 and twice the speed;
- the detonation point is under 32 leptons from the target and the projectile is not `Inaccurate`;
- the warhead is not EMP and the projectile does not split, and the target is airborne and within 128 leptons, or is on the ground and within 42.

Detonation then depends on the warhead:

| Warhead | Result |
|---|---|
| `EMEffect=yes` | An [electromagnetic pulse](Electromagnetic-pulse) with radius `Spread` cells, lasting as many frames as the projectile's damage |
| Webbing | Webs in `WebRadius` cells |
| Other | [Blast damage](Explosions-and-terrain-damage) |

An `Inviso` hit draws its animation up to 32 leptons off. Water impacts splash, and `Bright` weapons light the area.

**Cluster.** A projectile that does not split explodes `Cluster` times; the extra blasts are 256 to 512 leptons from the first in random directions.

## Airburst bomblets

A splitting projectile (`Splits`) explodes once itself, then launches `Cluster` bomblets of `AirburstWeapon`. **Each bomblet carries 10 times that weapon's `Damage`**, before the warhead's armour and distance rules and the `MaxDamage` cap. The firer's firepower bonuses are not added. Each starts where the parent burst, pointing straight down. A ballistic bomblet starts at the weapon's speed; a homing one starts at speed 1 and has a top speed of 50.

Targets are chosen like this:

1. Candidates are live objects on the map within 5 cells of the target object (of the projectile itself when the target is not an object). Allies and the firer are not excluded.
2. While there are fewer than `Cluster` candidates, random cells are added, up to 3 cells away on each axis.
3. Each bomblet keeps the original target with probability `RetargetAccuracy` (if that target still exists), else takes a random candidate, which is then removed from the list. If the pick is the firer itself, there is a 50% chance of picking again, once.

## Red Alert 2 and Yuri's Revenge

The engine creates and flies projectiles for these games and detonates them with the game's own special effects (radiation, mind control, Ivan bombs, nukes, parasites, temporal weapons, airstrikes, shrapnel). Their airburst differs: nine shots of the `AirburstWeapon`, one at each of the eight neighbouring cells and one at the burst cell, at the weapon's plain `Damage`. The original throws them straight down; the reTS engine currently throws them upward toward the south at a random slant. Other behaviour is not yet confirmed.

## Not covered

- Drawing, voxel orientation and trailers ([Animations](Animations)).
- Coordinates and facing units ([Coordinates, distances and facings](Coordinates-distances-and-facings)).
- Lasers and waves ([Lasers and sonic waves](Lasers-and-sonic-waves)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
