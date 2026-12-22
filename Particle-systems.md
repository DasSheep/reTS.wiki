*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details and the particle drawing have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A **particle system** is an emitter; a **particle** is one puff, flame, spark, gas cloud or rail dot. Particles are part of the simulation, not just decoration: gas and fire do damage, webs trap units, and nearly every particle draws random numbers, so they affect lockstep play. Types are listed in `[Particles]` and `[ParticleSystems]`.

## Behaviours

`BehavesLike` picks one of: `Gas`, `WeakGas`, `Smoke`, `Fire`, `Spark`, `Railgun`, `Web`. It is set separately on the system (how it emits) and the particle (how it lives and moves).

## Who creates systems

| Source | System |
|---|---|
| Warhead `Particle=` | A system at the blast. A **gas** system here is a special case, below |
| Weapon `AttachedParticleSystem=` with `UseFireParticles`, `UseSparkParticles` or `IsRailgun` | Carried by the shooter |
| Object `DamageParticleSystems=` | Damage smoke and damage sparks |
| Building `NaturalParticleSystem=` | Placed at `NaturalParticleLocation`, removed while fully cloaked |
| Voxel animation `AttachedSystem=` | Follows the debris |
| Barrel explosion | `BarrelParticle`, 25% chance |
| Trigger action 88 | A system at a waypoint (89 removes) |
| Veins and levitating units | Puffs into the gas cloud; `GasPuffSys` |

**The shared gas cloud.** At map start one system named `GasCloudSys` is created. A warhead whose `Particle=` is a gas system adds a particle to that cloud, so the particle you get is the one `GasCloudSys` holds, not the one your warhead's system holds.

While an object carries a fire, spark or railgun system, a weapon needing that kind cannot fire again.

**Damage smoke** starts when a hit takes the object below half health or below `ConditionRed`, if it is above ground and has no damage system yet: one smoke system is picked at random from `DamageParticleSystems`. It ends when the object is healed above `ConditionYellow`. **Damage sparks** (`DamageSparks=yes`, the default): below `ConditionYellow`, each frame in which it has no spark system yet there is a `ConditionYellowSparkingProbability` (0.01) chance, or `ConditionRedSparkingProbability` (0.02) below red, of a random spark system from the same list. Both sit at `DamageSmokeOffset`. A building dropping below half health also multiplies its natural system's current spawn interval by 1.5.

## Every system

Each frame the system runs its behaviour, then `Lifetime` counts down (default -1: never). A system marked for removal stops emitting and disappears once its last particle has. It is marked when its lifetime reaches 0 or its owner disappears or cloaks.

`ParticleCap` (default 50) is **not** a hard limit. It only sizes spark bursts and the spark light.

### Smoke emitter

1. It follows its owner unless the owner is a building.
2. When the game frame is a multiple of the current interval (starting at `SpawnFrames`) it emits one particle at its position, plus a random offset within `SpawnRadius` on X and Y and 10 up. Not while the owner is inside a tunnel.
3. The new particle is 25 steps more translucent once the interval exceeds `SpawnTranslucencyCutoff`, and slower by `(interval - SpawnFrames) × 0.35`, but never below 2.
4. The interval grows by `Slowdown` each frame. Once it exceeds `SpawnCutoff` the system is marked.

With `SpawnCutoff` left at 0, the system therefore emits at most once.

When a smoke particle dies and has a `NextParticle`, **two** replace it, mirrored about its position. Each axis offset has a size between `s` and `2s - 1`, where `s = Radius / 8` (cut to a whole number). Each child is 25 steps more translucent with a 5 in 6 chance. A `Radius` below 8 here divides by zero in the original; the reTS engine does not crash.

### Gas and web emitters

They create nothing on their own. They run their particles, and a dying particle with a `NextParticle` leaves one successor at `NextParticleOffset` with the same speed and drift.

### Spark emitter

For `SparkSpawnFrames` frames:

1. A burst happens with probability `SpawnSparkPercentage` per frame, and always on the last frame.
2. A burst has between `ParticleCap / 2` and `ParticleCap - 1` sparks (for an even cap; keep the cap at 2 or more).
3. Each spark gets a velocity `x` in `±XVelocity`, `y` in `±YVelocity`, `z` from `MinZVelocity` up by less than `ZVelocityRange`. `SpawnDirection` is added to the direction while the random speed is kept (the sparks of a firestorm death use one random direction per burst instead).

With `LightSize` set, a burst on the very first frame makes a spotlight flash (highest detail only). With `OneFrameLight=yes` it instead draws a light each frame, sized `LightSize × (particles / ParticleCap, held between 0.4 and 1)`, whose radius wanders between 17 and 41.

### Fire emitter

The flame thrower. The system needs a living owner. While the owner's turret is turning with a target, the stream is re-aimed along the turret and moved to the muzzle. It emits every `SpawnFrames` frames, and every third frame while re-aiming. The aim point sways sideways on a sine wave, up to 48 leptons (16 when the target is under 200 leptons away).

### Railgun emitter

The whole beam is made in one frame:

1. Count = distance × `ParticlesPerCoord` (default 0.1), cut to a whole number.
2. Particle `i` sits at fraction `i / count` of the line, offset by `SpiralRadius` (25) on a circle around the line at angle `distance × fraction × SpiralDeltaPerCoord` (0.025) radians.
3. Position, direction and speed get random jitter from `PositionPerturbationCoefficient`, `MovementPerturbationCoefficient` and `VelocityPerturbationCoefficient`. Speed jitter accumulates from particle to particle, and its lower limit is mistakenly taken from the **movement** coefficient.
4. With `Laser=yes` a fading line in `LaserColor` is added ([Lasers and sonic waves](Lasers-and-sonic-waves)).

Damage along the beam belongs to the weapon ([Weapons and firing](Weapons-and-firing)), not the particles.

## Particles

A new particle gets `Velocity` as speed (smoke: plus or minus a random 0 or 1) and a life of `MaxEC + random(MaxEC)` frames (railgun: `MaxEC + random 0 to 9`). Keep `MaxEC` above 0. It is lifted to ground level if created below it.

Many types step an animation frame counter ("state") about every `StateAIAdvance` frames (default 4; half the particles use one more, so clouds do not pulse in step). At `EndStateAI` the particle is removed if `DeleteOnStateLimit=yes`; otherwise gas and web loop to 0 and others hold.

| Behaviour | Each frame |
|---|---|
| Gas, WeakGas | On even frames, a 1 in 8 chance to nudge the drift by -1 to 1 on one axis (limit ±5); drift sinks while more than 5 above ground. Walls and buildings deflect it along the slope. `Gas` damages, `WeakGas` does not |
| Smoke | On odd frames, a 1 in 4 chance to nudge the drift (±5). Speed above 3 drops by `Deacc` |
| Fire | Moves by speed with a random factor, loses `Deacc`, dies at speed 0 or when it meets higher ground |
| Spark | Falls (the move uses the vertical speed minus `Gravity`, which also builds up each frame), dies on ground, walls and buildings, runs through `ColorList` |
| Railgun | Flies straight, speed changes by up to ±0.05, runs through `ColorList` |
| Web | Applies its warhead to every object in its cell with zero damage |

### A movement quirk

Gas and smoke particles move with **each other's** motion rules:

- **`BehavesLike=Smoke` particles** are pushed by the wind every frame (2 leptons × `WindEffect` per axis), **rise** by their speed and add their drift. They vanish if they rise into the underside of a bridge.
- **`Gas` and `WeakGas` particles** are pushed 2 leptons every `10 / WindEffect` frames (values above 10 divide by zero in the original). On odd frames they move with their drift, settle by up to 2 per frame toward 5 above ground, and never go lower.

The wind comes from `[General] WindDirection` (0 to 7 clockwise from north). If unset the original reads outside its wind table; the reTS engine applies no wind.

### Damage

- **Gas:** every `MaxDC` frames, if `Damage` is not 0, every object on the ground in the cell takes `Damage` with the particle's `Warhead`, with no attacker. Distance falloff uses the horizontal offset.
- **Fire:** every `MaxDC` frames while the state is at most `FinalDamageState` (default `EndStateAI`), objects in the cell (or on the bridge deck) take `Damage`, at one tenth of the true distance. The shooter is spared.

See [Damage pipeline](Damage-pipeline). On a map with the tiberium death to visceroid flag, a gas kill can leave a visceroid.

## Drawing

Gas, smoke and fire use shape frames. Fire shapes hold four direction blocks of `EndStateAI` frames, in order north-south, north-east/south-west, east-west, south-east/north-west. Sparks and railgun particles are single pixels blended from `ColorList` (`StartColor1` and `StartColor2` pick a random first colour). `Translucency` 25, 50 and 75 apply at the highest detail only; low detail hides smoke and spark particles.

## Particle type keys

| Key | Default | Use |
|---|---|---|
| `BehavesLike` | none | Behaviour |
| `MaxEC` / `MaxDC` | 1 / 0 | Life / damage interval in frames |
| `Damage`, `Warhead` | 0, none | Damage dealt |
| `Velocity`, `Deacc` | 0, 0 | Speed and slowing |
| `XVelocity`, `YVelocity`, `MinZVelocity`, `ZVelocityRange` | 1, 1, 0, 1 | Spark launch |
| `WindEffect` | 0 | Wind strength |
| `Radius` | 0 | Smoke burst spread |
| `StartStateAI`, `EndStateAI`, `StateAIAdvance` | 0, 0, 4 | State counter |
| `FinalDamageState` | `EndStateAI` | Last damaging fire state |
| `Normalized` | no | Sets the state interval so the frames fit the flight to the aim point |
| `DeleteOnStateLimit` | no | Remove at the last state |
| `Translucency`, `Translucent25State`, `Translucent50State` | 0, -1, -1 | Transparency; state switches apply to fire |
| `NextParticle`, `NextParticleOffset` | none, 0,0,0 | Successor |
| `ColorList`, `ColorSpeed`, `StartColor1`, `StartColor2` | empty, 0 | Pixel colours |
| `StartFrame`, `NumLoopFrames` | 0, 1 | Read; not used by the particle logic |

## System type keys

| Key | Default | Use |
|---|---|---|
| `BehavesLike`, `HoldsWhat` | none | Emitter behaviour, particle type |
| `Lifetime` | -1 | Frames to live |
| `SpawnFrames`, `Slowdown`, `SpawnCutoff`, `SpawnTranslucencyCutoff` | 1, 0, 0, 0 | Smoke pacing (`SpawnFrames` also fire) |
| `SpawnRadius` | 0 | Smoke scatter |
| `ParticleCap` | 50 | Spark count and light |
| `SparkSpawnFrames`, `SpawnSparkPercentage`, `SpawnDirection` | 0, 0, 0,0,0 | Spark bursts |
| `LightSize`, `OneFrameLight` | 0, no | Spark light |
| `ParticlesPerCoord`, `SpiralDeltaPerCoord`, `SpiralRadius` | 0.1, 0.025, 25 | Railgun shape |
| `PositionPerturbationCoefficient`, `MovementPerturbationCoefficient`, `VelocityPerturbationCoefficient` | 0 | Railgun jitter |
| `Laser`, `LaserColor` | no, black | Railgun line |
| `Spawns` | no | Read; not used |

## Red Alert 2 and Yuri's Revenge

Partly implemented: the reTS engine has particles and particle systems for these games. The behaviour is not confirmed to match this page in detail.

## Not covered

- Exact depth and lighting tests when pixels and shapes are drawn.
- Railgun beam damage.
- The `DefaultRepairParticleSystem` and other default smoke keys.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
