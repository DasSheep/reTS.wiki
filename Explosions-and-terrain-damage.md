*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

An explosion is more than damage to objects. It can rock vehicles, set off Tiberium and barrels, break walls and bridges, dent the ground, crack ice, and leave marks. The damage number each victim takes is in [Damage pipeline](Damage-pipeline). This page is about which things are reached and what else happens.

## Order of one blast

Nothing happens in an inert scenario or without a warhead. A blast of strength 0 only continues for a webbing warhead.

1. Damage the objects.
2. Rock vehicles.
3. Chain reaction and walls in the centre cell.
4. Bridges.
5. Exploding overlay (barrel).
6. Terrain dent.
7. Cliff collapse.
8. Warhead particle system.
9. Ice.

## Who is hit

The blast looks at the centre cell and its 8 neighbours. It takes each cell's occupants (deck occupants when the blast is on a bridge), leaving out the shooter. A blast above ground level also picks up aircraft, jumpjet soldiers and jellyfish within 256 leptons, including ones in flight.

For each object the distance is measured to its centre. A height difference under one level (104 leptons) is ignored. Aircraft distances are halved. A building that is the first occupant of the centre cell counts as distance 0. Only objects **closer than 384 leptons** (1.5 cells) take damage. Invisible buildings are skipped. An ion storm warhead spares members of teams marked ion-immune. With the harvester-immunity option, harvesters are left out.

## Wide area damage

Big explosions (nuclear strikes and exploding objects, see [Death, crews and survivors](Death-crews-and-survivors)) use a square of cells, radius `r` = radius in leptons rounded up to whole cells. Each cell inside the map gets its own ordinary blast at ground level, with damage:

- at the centre cell, the raw damage;
- at distance `d` (whole cells, cut down) from the centre, raw damage × `d` / `r`.

**Quirk:** the multiplier **grows** with distance. With `r=3`, the cells next to the centre get one third of the damage and the edge gets all of it (corner cells even more). Because each cell blast reaches 1.5 cells, an object can be hit several times. Each cell blast does everything an ordinary blast does, and a strong wide blast makes one extra dent roll at the centre.

## Rocking

With a `Rocker=yes` warhead, the force is strength × 0.01, at most 4, and it must be above 0.3. Every voxel vehicle or aircraft in the 7 × 7 cells around the blast is set rocking, more weakly with distance and `Weight`. Objects in the centre cell are pushed away from the shooter rather than the blast point.

## Tiberium chain reaction

An overlay with `ChainReaction=yes` burns if it is not Tiberium, or the warhead has `Tiberium=yes`. It then loses strength / 10 stages, and, if the cell has Tiberium above stage 1, there is a chance of 5 × stage percent that it detonates:

1. Half the stages burn. Damage = stages burned × the Tiberium's `Power`.
2. A blast with the C4 warhead of that damage goes off (it does not start another chain directly).
3. Each of the 8 neighbours with Tiberium above stage 2 is lit with 80% chance, after a random 1 to 8 seconds (15 to 120 frames), by an invisible animation whose damage can continue the ripple.

## Walls, barrels and trees

**Walls** (`Wall=yes` overlay) are damaged by a warhead with `Wall=yes`, or with `Wood=yes` against wood armor walls. A blast of at least the wall's `Strength` advances its damage stage for sure; weaker ones do so with chance damage / (`Strength` + 1). See [Building placement and walls](Building-placement-and-walls).

**Exploding overlays** (`Explodes=yes`, such as barrels) vanish and: play `BarrelExplode`, blast `AmmoCrateDamage` (default 100) with the C4 warhead, maybe throw one piece of `BarrelDebris` (15% per listed piece, first success), 25% chance of the `BarrelParticle` system, and light exploding neighbours north, east, south and west after a short delay (4 to 6 frames).

**Trees** are harmed only by `Wood=yes` warheads and are not harmed if immune. A `Sparky` warhead can set a wooden tree alight. Each frame a burning tree has a 1 in 100 chance to try to spread: each neighbouring tree then catches with probability `TreeFlammability` (default 0.1). A Tiberium-spawning tree (`SpawnsTiberium`) blows up when killed: a blast of 100 with the C4 warhead, then a chain reaction.

## Bridges, cliffs and ice

- **Bridges** need the destroyable-bridges option and a `Wall=yes` warhead. A bridge is damaged when a random number from 1 to `BridgeStrength` (default 1000) is below the blast strength. The ion cannon always succeeds and tries up to 4 times on high bridges. See [Bridges](Bridges).
- **Cliffs** on the destroyable cliff tiles collapse with `CollapseChance` percent (default 100).
- **Ice** (snow theater, warhead `Wall` or `Fire`) cracks the centre cell; hitting already cracked ice breaks it open. A broken patch is four cells, though a blast (with no direction) breaks the same cell four times over. Ice refreezes over time (`IceSolidifyFrameTime`, default 500 frames; `IceGrowthRate`, default 1 minute).

## Terrain dents

When strength is above the warhead's `DeformThreshhold` (that spelling), there is a chance of strength × `Deform` percent, cut to a whole number, of a dent. It is not rolled on a bridge deck. A dent lowers one random corner of the cell at once and the other three 5 frames later, pulling neighbouring ground with it so no slope is steeper than a ramp. It needs cells that allow it: no overlay, no bridge, no buildings or other fixed things, and a morphable tile. Smudges there are removed.

## Marks and animations

An animation with `Scorch` or `Crater` leaves a mark as it reaches its middle frame, if it is less than 30 leptons above the ground. With both keys, half the time it scorches and half it craters. A crater also removes 6 stages of Tiberium. The mark is a random [smudge](Overlays-smudges-and-terrain-objects) of the right kind that fits (flat, no smudge or overlay, morphable); large smudges are only used for large animations (image wider than 48 and taller than 40 pixels). `Damage` on an animation builds up per animation stage and is dealt as ordinary blasts.

The impact animation comes from the warhead's `AnimList`, picked by damage in steps of 25 (random for EMP warheads). On water, a `Conventional` warhead uses `SplashList` in steps of 35. A `Bright` weapon or warhead also flashes, size damage / 4 kept between 21 and 63.

## Debris

Thrown voxel debris (see [Voxel models](Voxel-models)) falls, bounces, and on a bounce damages ground objects in that cell within its `DamageRadius`. When its `Duration` runs out or it comes to rest, on land or a bridge, it plays `ExpireAnim` and only then blasts with its `Damage` and `Warhead`: **no `ExpireAnim`, no blast.** In water it splashes.

**Quirk:** a bounce hit overwrites the debris type's `Damage` with the amount the victim actually took (after armour and distance). Later hits and blasts of every piece of that type start from the new figure. Meteors (`IsMeteor`) can spawn more debris, dig a crater (`[General] CraterLevel`, default 4) and, if marked as Tiberium, seed Tiberium around the hit.

## Red Alert 2 and Yuri's Revenge

The engine runs its own blast for these games: the radius comes from the warhead's `CellSpread`, a building is hit per foundation cell and may be counted more than once, walls have an extra "destroys any wall" warhead, and Yuri's Revenge can harm the shooter with certain types. Warheads can throw their own debris in Yuri's Revenge. Rocking, barrel chains, Tiberium reactions and the separate handling of aircraft in flight are not yet implemented there.

## Not covered

- The damage formula ([Damage pipeline](Damage-pipeline), [Warhead rules](Warhead-rules)).
- Vein-based and veinhole damage ([Veins and veinholes](Veins-and-veinholes)).
- Firestorm walls ([Firestorm walls and laser fences](Firestorm-walls-and-laser-fences)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
