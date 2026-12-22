*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Every armed object carries up to two weapons. Each time it wants to shoot, the game picks one, asks whether it can fire right now, launches a [projectile](Projectiles), and starts a rearm timer. This page covers those steps. What happens at the other end is in [Damage pipeline](Damage-pipeline); how a target is chosen is in [Targeting and threat](Targeting-and-threat).

## Weapon keys

A weapon is a section named by `Primary=`, `Secondary=` or `Elite=` on an [object type](Object-type-keys). The full key list is in [Weapon, projectile and warhead keys](Weapon-projectile-and-warhead-keys). The ones that matter for firing:

| Key | Type | Engine default | Effect |
|---|---|---|---|
| `Damage` | integer | 0 | Base damage |
| `ROF` | frames | 0 | Rearm time after a shot or a burst |
| `Range`, `MinimumRange` | cells | 0 | Converted to leptons (256 per cell) |
| `ProjectileRange` | cells | 100000 leptons | Flight distance for projectiles with `Ranged=yes` |
| `Speed` | 0 to 100 | 0 | Projectile speed (scaled to at most 255 leptons per frame) |
| `Burst` | integer | 1 | Shots fired in quick succession before `ROF` applies |
| `BurstDelay0` to `BurstDelay3` | frames | -1 (none) | Pause between burst shots |
| `Projectile`, `Warhead` | names | | What is fired and what it does |

**Speed is overridden for lobbed shots.** After the rules are loaded, every weapon whose projectile has `ROT=0` gets its speed replaced by the square root of (range in leptons × gravity × 1.2), cut to a whole number. Gravity is `[AudioVisual] Gravity` (default 3), halved for a `Floater` projectile. So `Speed=` only matters for projectiles that turn (`ROT` not 0).

In multiplayer and skirmish, the weapon named `155mm` is also forced to `ROF=150` and `Damage=115`.

## Choosing between primary and secondary

Both weapons get a score against the target:

1. The warhead's `Verses` value for the target's armor, times 1000, cut to a whole number. A bare cell counts as armor `none`.
2. Doubled if the target is in range of that weapon.
3. Zero if the can-fire test says the weapon cannot, may not, or is rearming. Being out of range does not zero it.

The secondary is used only when its score is strictly higher. A secondary or primary with a webbing warhead is decided differently: the webbing weapon is used for soldiers who are neither webbed nor web-immune (and for most bare cells), and the other weapon otherwise.

## Can it fire?

The checks run in this order. The first one that fails decides the answer.

1. There is a target.
2. The target is not cloaked and unsensed (if it belongs to another house, and the weapon does damage or the target is not an ally).
3. The shooter is not falling and not immobilized by an [electromagnetic pulse](Electromagnetic-pulse) (visceroids are not held back by this). Soldiers struggling in a web cannot fire either.
4. It has a weapon in the slot, and the weapon is not `IonSensitive` during an [ion storm](Ion-storm).
5. No stream or beam from the other weapon (fire, spark, railgun or sonic) is still running.
6. A target in the air needs a projectile with `AA=yes`; a ground target or cell needs `AG=yes`.
7. Animated vehicle weapons may have to wait for their firing frame (see below). Otherwise the rearm timer must be zero.
8. No own stream is running.
9. The target is in range.
10. Ammunition is not zero (-1 means unlimited).
11. A cloaked shooter must first uncloak (an aircraft only counts as cloaked here when fully cloaked). Hunter-seeker types are treated as never in range.

Each kind of object adds its own conditions on top.

| Kind | Extra conditions |
|---|---|
| Vehicle | `DeployToFire` on ground it cannot deploy on asks to move and deploy; `NoMovingFire` and particle weapons refuse while there is a destination; a healing weapon needs a damaged vehicle-like target; the turret (or body) must be within 11.25 degrees for `ROT=0` projectiles (and have stopped turning, unless already firing) or 22.5 degrees for turning ones (visceroids and jellyfish skip this) |
| Soldier | A healing weapon needs a damaged soldier; moving soldiers cannot fire; a fire particle weapon refuses with a destination |
| Building | EMP cannons never fire this way; no power, no fire; the turret must face the target within 11.25 degrees (exactly, for voxel turrets); a powered, power-using building stays silent when the house is short of power; a charging weapon must be charged |
| Aircraft | Not in an ion storm; a passenger aircraft with nothing aboard counts as out of ammunition; must face within 11.25 degrees |

An aircraft carrying cargo drops it by parachute instead of firing.

## Range

Range is measured from the centre of the shooter. An airborne shooter uses the target's height.

- The effective range is `Range` minus 85 leptons (a third of a cell).
- Closer than `MinimumRange` (in three dimensions) is out of range.
- For direct fire (not arcing): a building target adds (width + height in cells) × 64 leptons. Aircraft shooters measure flat distance, others measure in three dimensions. A projectile without `AA` cannot reach a target whose height above the shooter is at least the flat distance. A shooter below a bridge deck cannot hit at or above it.
- For both kinds of fire, a shooter standing on the ground that is above the target by at least the flat distance cannot fire.
- **For arcing projectiles `Range` is not checked at all.** The only test is whether a ballistic path at the launch speed reaches the point (and, for a target cell under a bridge, that the target is not 3 or more levels higher). Because the speed is set from range times 1.2, level-ground reach is about **1.2 times `Range`**.

Example: `Range=10` is 2560 leptons. With the default gravity 3 the speed is the square root of 9216, which is 96, and the reach on flat ground is 96 × 96 / 3 = 3072 leptons, or 12 cells.

## Rate of fire

After a shot the burst counter goes up by one. Then:

- A building with `Ammo` above 1 rearms in 1 frame.
- Sonic weapons, and shots that leave a stream running, take `ROF`.
- If more shots remain in the burst: the weapon's `BurstDelay` for that gap, or, when there is none, a random 3 to 5 frames.
- Otherwise: `ROF` × the house's rate-of-fire bias, cut to a whole number, plus a random 0 to 2 frames.
- A unit with the rate-of-fire veteran ability then multiplies by 1 / (`VeteranROF` + 1), cut to a whole number (`VeteranROF` default 1.0).

Random numbers come from the [scenario generator](Random-number-generator). The counter wraps at `Burst`, and clearing the target resets it. The house bias is the difficulty value in solo campaign, and the house's own value times the difficulty value elsewhere.

## Animated firing

- **Vehicles with `FiringFrames`** start a counter of 2 × `FiringFrames` − 1 that falls by one each frame. If `FiringSyncFrame1` or `FiringSyncFrame2` is set for the current barrel (primary weapon only), the shot leaves when the counter equals it; when no counter is running, the shot leaves at once.
- **Soldiers** start a firing action and release the shot on the `FireUp` frame, or `FireProne` when lying down. The can-fire test is made again at that moment.
- **Buildings** with a charging weapon charge first, which needs full power.
- **Vehicles with `Ammo`** above 0 and without `ManualReload` start a 450 frame (30 second) reload timer after firing, if one is not already running.

## The shot itself

1. A limpet weapon is handled on its own: it attaches to the target, slows it, and removes the shooter.
2. Damage is computed (see [Damage pipeline](Damage-pipeline)).
3. An arcing, `Inaccurate` projectile aims at a point moved by a random distance between half and all of `BallisticScatter` (`[CombatDamage]`, default 256 leptons) in a random direction.
4. Only a **moving vehicle** target is led. The lead is the distance to it divided by (primary weapon speed × 0.9), times the target's speed, cut to a whole number, along its heading. Soldiers and aircraft are not led.
5. The projectile starts at the weapon's mounting point, not at the barrel tip. A homing projectile sets off the way the turret faces. An arcing shot with no ballistic solution is dropped. `Lobber` weapons, and targets higher than the flat distance, use the high arc.
6. The launch speed is the smaller of the weapon speed and half the distance. A homing projectile starts slowly and speeds up.
7. The rearm timer and burst counter update, then animation, sound, muzzle flash, sonic wave, laser and ammunition are handled. A weapon with a list of 8 animations picks by facing. A visible projectile from a weapon with a barrel length (lasers apart) is moved two flight steps at once.

**Quirk:** muzzle flash and laser are placed after the burst counter has advanced, so on burst weapons they can come from the opposite side to the projectile.

A shot from the dark at an object of the player reveals 2 cells around the shooter.

## Muzzle positions

`PrimaryFireFLH` and `SecondaryFireFLH` (art) give forward, sideways and height offsets in leptons. The offset is rotated to the turret facing and moved by `TurretOffset`. The sideways part flips on every second shot of a burst. For the muzzle (flashes and beams), `PBarrelLength` and `SBarrelLength` also move the point along the barrel pitch, and `PBarrelThickness` and `SBarrelThickness` add height. The projectile's starting point uses neither, but on mobile objects it tilts with the ground. Buildings can override with `PrimaryFirePixelOffset`, and a building with a voxel barrel uses `VoxelBarrelOffsetToBarrelEnd` from the rules. Elite objects use the `Elite` weapon as primary when it is set, and a building upgrade that supplies a weapon overrides the slot.

## Red Alert 2 and Yuri's Revenge

The engine implements its own can-fire, weapon choice, range and rearm rules for these games. It adds checks that the two earlier games do not have, such as warping or deactivated shooters and targets, mind control, parasite and bomb weapons, a warhead with a 0 modifier against the armor, and gattling, gunner and deployed weapon selection. Burst pauses (3 to 5 frames, or the vehicle's own) and the `ROF` bias plus 0 to 2 frames work the same way, with an extra bunker multiplier. Whether every detail matches is not yet confirmed.

## Not covered

- Railgun damage along the line and particle weapons (see [Particle systems](Particle-systems)).
- Laser and sonic drawing ([Lasers and sonic waves](Lasers-and-sonic-waves)).
- Weapon sounds, and Red Alert 2 weapon variants.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
