*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the drawn animations have been compared pixel for pixel with the original; the individual rules on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

An **animation** is a short-lived object that plays the frames of a shape image: explosions, fires, smoke, debris, muzzle flashes, crystals. Besides looking good it can hurt things, leave scorch marks and craters, throw debris and turn into another animation. Types are listed in `[Animations]`; almost all of their settings are read from the art file.

## One frame of an animation

1. A burning-man animation runs its own movement. A thrown animation moves; if it hits the ground it finishes there.
2. A `TrailerAnim` is left behind (every frame if `TrailerSeperation` is 1, else on frames divisible by it).
3. A brand new animation waits one frame.
4. A start delay counts down. When it reaches zero, the animation **starts**.
5. When the frame timer runs out, the **stage** advances by one. Then, in this order: damage, the middle event, ping-pong turn, end or loop.

**Starting** plays the `Report` sound and, if asked for and there is Tiberium in the cell, runs the Tiberium chain reaction. If the biggest frame of the image is frame 0, the middle event also happens now.

## Stages, speed and loops

The drawn frame is `Start + stage`. `End` is the number of stages and `LoopEnd` the looping limit; both default to the frame count of the image. `Rate` is in frames per minute: the delay between stages is `900 / Rate` game frames, rounded down (default delay 1).

`RandomRate=a,b` picks a delay between `900 / a` and `900 / b` for each new animation. **Quirk:** if the first delay comes out larger than the second, both become the second. So `RandomRate=60,900` always gives a delay of 1; write the faster rate first.

With `Normalized=yes` the delay is adjusted to the game speed setting (0 to 7). Delays below 5 use this table; larger ones are `delay × 8 / (speed + 1)`:

| Delay \ speed | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 3 | 3 | 3 | 2 | 2 | 2 | 1 | 1 |
| 3 | 5 | 4 | 4 | 3 | 3 | 2 | 2 | 1 |
| 4 | 7 | 6 | 5 | 4 | 4 | 4 | 3 | 2 |

The **loop count** is `max(requested, 1) × LoopCount`, kept in one byte and at least 1. A value of 255 (for example `LoopCount=-1`) never runs down.

- With one loop left, the animation ends when the stage reaches `End`.
- With more, it goes back to `LoopStart` when the stage reaches `LoopEnd − Start`, optionally waiting a `RandomLoopDelay`.
- `Reverse=yes` starts at `LoopEnd` and counts down, ending or looping at stage `Start`.
- `PingPong=yes` turns round at either end before the end test, so it does not end on its own.

### Chaining with `Next`

At the end, an animation with `Next` changes into that type instead of being removed, and starts again. **Quirk:** the new stage is set to `Start` itself, although `Start` is added again when drawing.

## Damage and marks

With `Damage` above 0, each new stage adds `Damage` to an accumulator (five times as much when attached to a terrain object). Once it reaches 1, the whole part is dealt as an explosion at the animation and the remainder is kept. A new animation starts with 1 in the accumulator, so the first hit comes at the first stage step. The warhead is `FlameDamage2`, except for the type named `INVISO`, which uses `C4Warhead`. See [Damage pipeline](Damage-pipeline).

The **middle event** happens when the biggest frame (largest area) comes up. Below 30 leptons of height:

- `Scorch=yes` leaves a scorch mark. If `Crater=yes` too, a coin flip chooses between scorch and crater.
- `Crater=yes` takes 6 off the Tiberium in the cell and leaves a crater. See [smudges](Overlays-smudges-and-terrain-objects#smudges).

Then:

- `Flamer=yes` lights one small fire within 64 leptons, and with a 50% chance each, another within 160 and a large one within 112. Each plays 1 or 2 loops.
- Otherwise `Scorch=yes`, below 10 leptons and not on water, beach, ice or rock, adds one small fire.

`TiberiumChainReaction=yes` removes the Tiberium under the animation on start, does an explosion of `TiberiumExplosionDamage` with `C4Warhead`, and in 1 case of 3 throws one of that Tiberium's debris animations.

## Thrown animations

`Bouncer=yes` (debris) and `IsMeteor=yes` get a velocity at creation. A bouncer draws `x` and `y` from `-MaxXYVel` up to just under `+MaxXYVel`, and `z` from `MinZVel` to `MaxZVel`. A meteor draws `x` and `y` the same way, uses `MinZVel` as its `z`, and starts 51 to 70 frames of travel back from the target point. It therefore needs a negative `MinZVel` to come down from above.

The animation ends at its **first** ground contact. At that moment:

- `BounceAnim` and `BounceSound` play, and objects in the cell within `DamageRadius` (sum of the x and y distances) take `Damage` with `Warhead`.
- On water (not on a bridge): a splash (meteors use the last entry of the splash list; others add a wake and the first entry). Nothing else follows.
- On land: `ExpireAnim`, and only if there is one, an explosion of `Damage` with `Warhead`. `ExpireSound` plays. `Spawns` creates `random(0..SpawnCount) + random(0..SpawnCount)` animations. A meteor deforms the ground according to `CraterLevel`. `IsTiberium` seeds Tiberium of `TiberiumSpawnType` around it.

**Quirk:** the Tiberium seeding walks a square of `TiberiumSpreadRadius`, but only one axis moves the target, and it is used as a compass direction.

## Burning infantry

`IsFlamingGuy=yes` runs for open water within 5 cells, else to a random open neighbour, 18 leptons per frame, for up to 8 legs (a first one and 7 more). The image holds `RunningFrames` frames for each of 8 facings, advanced every 3 game frames. Reaching water, running out of legs or having nowhere to go switches to the dying part, from stage `RunningFrames × 8 + 1` to half the image; the other half are shadows.

## Attachment, layers and drawing

An animation can ride on an object; it then moves with it and disappears with it. Attached and `Surface=yes` animations are in the ground layer, others in the air layer. See [Draw layers](Draw-layers-and-Y-order).

The palette is, in order: the player's colours for `IsVeins`; the cell's lighting for animations belonging to a cell; a house or Tiberium colour if one was given; else the animation palette (`AltPalette=yes`: the first colour scheme). `UseNormalLight=yes` ignores map lighting. A building's attached animations take its owner's colours when `ShouldUseCellDrawer=yes`.

With `Translucent=yes` the animation gets more transparent as it plays: 25% past 20% of its stages, 50% past 40%, 75% past 60%. Otherwise `Translucency=25`, `50` or `75` fixes the level. `DetailLevel` hides the animation below that detail setting; `TranslucencyDetailLevel` does the same for translucency.

## Art keys

| Key | Default | Effect |
|---|---|---|
| `Rate` | delay 1 | Frames per minute |
| `RandomRate` | none | Range of rates |
| `Normalized` | no | Follow game speed |
| `Start`, `End`, `LoopStart`, `LoopEnd` | 0, frames, 0, frames | Stage range |
| `LoopCount` | 0 (plays once) | Loops |
| `RandomLoopDelay` | 0,0 | Frames to wait between loops |
| `Reverse`, `PingPong` | no | Direction |
| `Next` | none | Follow-up |
| `Report` | none | Start sound |
| `StartSound` | none | Read, not played |
| `Damage` | 0 | Damage per stage step |
| `Warhead`, `DamageRadius` | none, 0 | Impact of thrown animations |
| `Scorch`, `Crater`, `Flamer` | no | Middle event |
| `Bouncer`, `IsMeteor` | no | Thrown |
| `Elasticity` | 0.8 | Bounce setting |
| `MaxXYVel`, `MinZVel`, `MaxZVel` | 15, 3.5, 3.5 | Throw speeds (`MaxZVel` is not read from INI) |
| `BounceAnim`, `ExpireAnim`, `TrailerAnim`, `Spawns` | none | Other animations |
| `BounceSound`, `ExpireSound` | none | Sounds |
| `SpawnCount`, `TrailerSeperation` | 0 | See above |
| `IsTiberium`, `TiberiumSpawnType`, `TiberiumSpreadRadius` | no, none, 0 | Seeding |
| `TiberiumChainReaction` | no | See above |
| `IsVeins` | no | Vein attack; damages what stands on [veins](Veins-and-veinholes) |
| `IsAnimatedTiberium` | no | Crystal; removed when its overlay is gone |
| `IsFlamingGuy`, `RunningFrames` | no, 0 | Burning man |
| `Surface` | no | Ground layer |
| `Flat` | no | Drawn with ground depth |
| `Tiled` | no | Image repeated upward to the screen edge |
| `AltPalette`, `UseNormalLight`, `ShouldUseCellDrawer` | no, no, yes | Colouring |
| `Translucent`, `Translucency` | no, 0 | Transparency |
| `DetailLevel`, `TranslucencyDetailLevel` | 0 | Detail setting needed |
| `YSortAdjust`, `YDrawOffset` | 0 | Sorting and pixel offset |
| `ShouldFogRemove` | yes | Hidden in fog |
| `Sticky` | no | Read; no use was found |
| `Theater`, `NewTheater` | no | Per-theater image names |
| `DemandLoad`, `FreeAfterPlaying` | no | Memory use |

`[Animations]` types are also used by [overlays](Overlays-smudges-and-terrain-objects) (`CellAnim`), terrain tiles ([theaters](Theaters-and-terrain-tiles)) and buildings.

## Red Alert 2 and Yuri's Revenge

The reTS engine runs the stage clock, loops, random loop delays, chaining, damage, burning infantry and thrown animations for these games, and draws them. Some impact effects of thrown animations, such as Tiberium seeding, are not yet carried. These games add art keys that this page does not cover, and nothing here has been compared with the original.

## Not covered

- Building animation slots and their keys.
- Particles and particle systems.
- Bounce physics after the throw, and how `Elasticity` acts in it.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
