*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A weapon in the game is three linked things: the **weapon** (how much damage, how often, how far), its **projectile** (how the shot travels) and its **warhead** (what it does on impact). Each has its own section in the rules file. This page lists the keys, their built-in defaults and short meanings. The stock rules files often set other values, which are not listed here.

A weapon is found by name through `Primary`, `Secondary` or `Elite` on an object. Its `Projectile` and `Warhead` keys name the other two sections. A type that has no section keeps its built-in defaults. See [Rules and art loading order](Rules-and-art-loading-order) for when types are created, and [INI files](INI-files) for value formats.

## Weapon keys

See [Weapons and firing](Weapons-and-firing).

### Damage, timing and range

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Damage` | number | 0 | Damage per shot. A negative value heals. |
| `AmbientDamage` | number | 0 | Extra damage along a beam or wave. |
| `ROF` | frames | 0 | Delay between shots. |
| `Burst` | number | 1 | Shots per volley. |
| `BurstDelay0` to `BurstDelay3` | frames | -1 | Delay after burst shot 1 to 4. -1 picks a random 3 to 5 frames. |
| `Range` | cells | 0 | Attack range. |
| `MinimumRange` | cells | 0 | No firing closer than this. |
| `ProjectileRange` | cells | 100000 units | How far the shot may travel. The built-in value is in distance units (256 per cell). |
| `Speed` | 0 to 100 | 0 | Projectile speed, scaled to 0 to 255. May be replaced, see below. |
| `Warhead` | name | none | [Warhead](Warhead-rules). |
| `Projectile` | name | none | Projectile. |

**Speed of ballistic shots.** After all weapons are read, if the projectile has `ROT=0`, the game replaces the weapon's speed with one computed from its range:

`speed = whole part of sqrt(range × gravity × 1.2)`

Here `range` is in distance units and `gravity` is `[AudioVisual]` `Gravity` (default 3), halved for a `Floater` projectile. So `Speed=` only matters for projectiles with a non-zero `ROT`. In each rules layer the speeds are computed before that layer's `[AudioVisual]` is read, so they use the gravity already in memory (normally the value from `RULES.INI`). A `Gravity` set only by a map does not change weapon speeds. Example: `Range=5` is 1280 units, and with gravity 3 the speed is the whole part of `sqrt(4608)`, which is 67.

### Behaviour

| Key | Default | Meaning |
|---|---|---|
| `Lobber` | no | Fires with a high arc. |
| `Charges` | no | Must charge before firing. |
| `Camera` | no | Camera weapon, used by some aircraft. |
| `Supress` | no | Halves a target's value for each allied building around it (spelled this way). The search size is `[CombatDamage]` `FireSupress`; the built-in 1 cell searches nothing. |
| `IonSensitive` | no | Cannot fire during an [ion storm](Ion-storm). |
| `TurboBoost` | no | **unused**. |

### Effects and sound

| Key | Default | Meaning |
|---|---|---|
| `Report` | empty | List of firing sounds. |
| `Anim` | empty | List of muzzle animations. |
| `IsLaser`, `IsBigLaser` | no | Draws a laser. See [Lasers and sonic waves](Lasers-and-sonic-waves). |
| `LaserInnerColor`, `LaserOuterColor`, `LaserOuterSpread` | 0,0,0 | Laser colours. |
| `LaserDuration` | 10 | Laser lifetime in frames. Stored in a signed byte, so keep it at 127 or less. |
| `IsSonic` | no | Sonic wave weapon. |
| `IsRailgun` | no | Railgun. |
| `UseFireParticles`, `UseSparkParticles` | no | Uses [particle systems](Particle-systems). |
| `AttachedParticleSystem` | none | Must name an existing particle system. |
| `Bright` | no | Lights the area on impact. |

Two special cases apply outside campaign games, whatever the files say: the weapon named exactly `155mm` is given `ROF` 150 and `Damage` 115, and the warhead named exactly `ARTYHE` gets fixed armour percentages and `ProneDamage` (see [Warhead rules](Warhead-rules#special-case-artyhe-outside-a-solo-game)).

## Projectile keys

See [Projectiles](Projectiles). Projectile sections can also use the keys shared by all map objects (see [Object type keys](Object-type-keys)), such as `Image` and `IgnoresFirestorm`.

### Flight

| Key | Default | Meaning |
|---|---|---|
| `ROT` | 0 | Homing turn rate. 0 means unguided. |
| `Acceleration` | 3 | Speed gain per frame. |
| `Arm` | 0 | Frames before it can detonate. |
| `Arcing` | no | Ballistic arc. |
| `Floater` | no | Reduced gravity. |
| `High` | no | Passes over walls and other tall overlays. |
| `VeryHigh` | no | Flies high before diving. |
| `Dropping` | no | Falls from above. |
| `Inviso` | no | Not drawn. |
| `Inaccurate` | no | Scatters. |
| `Ranged` | no | Has a limited flight (fuel). |
| `Proximity` | no | **unused**. |
| `Degenerates` | no | Damage fades in flight. |
| `Bouncy` | no | Bounces. |
| `Elasticity` | 0.75 | Bounce strength. |
| `RetargetAccuracy` | 0 | Chance that a cluster hit keeps its chosen target. |

### Targeting and splitting

| Key | Default | Meaning |
|---|---|---|
| `AA` | no | Can hit air targets. |
| `AG` | yes | Can hit ground targets. |
| `AV` | no | Makes the weapon look only for vehicles when picking targets. |
| `Airburst` | no | Splits in the air. |
| `AirburstWeapon` | none | Weapon fired by the split. |
| `Cluster` | 1 | Number of pieces. |
| `Splits` | equals `Airburst` | Splitting behaviour. It takes the current value of `Airburst` when not set. |

### Appearance

| Key | Where | Default | Meaning |
|---|---|---|---|
| `Color` | rules | first colour scheme | Colour scheme for the drawn shot. |
| `Shadow` | rules | yes | **unused**. |
| `AnimPalette` | art | no | Uses the animation palette. |
| `AnimLow`, `AnimHigh`, `AnimRate` | art | 0 | Animation frames and speed (small numbers, 0 to 255). |
| `Trailer` | art | none | Animation left behind. |
| `Rotates` | art | no | Has a frame for each facing. |

`Trailer` and `Rotates` are read only when the projectile's rules section has an `Image` key.

## Warhead keys

The full meaning, including armour percentages and special cases, is on [Warhead rules](Warhead-rules). The keys are:

| Key | Default |
|---|---|
| `Spread` | 1 |
| `Verses` | 100% for each of the five armours |
| `ProneDamage` | 1.0 |
| `Conventional`, `Wall`, `Wood`, `Tiberium`, `Sparky`, `Rocker`, `Fire`, `Bright`, `EMEffect`, `Veinhole` | no |
| `AnimList`, `Particle` | empty, none |
| `InfDeath` | 0 |
| `Deform`, `DeformThreshhold` (spelled this way) | 0 |
| `Webby` | no |
| `WebDuration`, `WebDurationVariation`, `WebRadius` | 300, 25, 2 |
| `LimpetFactor` | 0 |

## Worked example

A guided missile weapon could be written like this (values chosen for illustration):

```
[MyMissile]
Damage=40
ROF=60
Range=6
Speed=30
Projectile=MyProjectile
Warhead=MyWarhead

[MyProjectile]
ROT=8
AA=yes
Image=DRAGON

[MyWarhead]
Verses=100%,75%,60%,40%,20%
```

Because `ROT` is not 0, the speed stays at `30 × 256 / 100 = 76`. With `ROT=0` it would be replaced by the computed value.

## Red Alert 2 and Yuri's Revenge

The reTS engine has separate readers for the newer games. Warheads there use eleven armour classes, and weapons, projectiles and warheads have many further keys. The newer weapon reader includes a `TurboBoost` key too. Which defaults and meanings above carry over is not yet confirmed.

## Not covered

* Exact flight, damage and drawing rules. See [Projectiles](Projectiles), [Damage pipeline](Damage-pipeline) and [Explosions and terrain damage](Explosions-and-terrain-damage).
* Keys of animations and particle systems.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
