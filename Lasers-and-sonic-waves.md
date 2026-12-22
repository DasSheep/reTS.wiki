*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the sonic wave's damage is simulation, which is compared with the original frame by frame on recorded games, though this page's details have not each been compared separately; no separate comparison with the original exists for the drawing). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Three kinds of energy effects appear when weapons fire. A **laser beam** is only a picture: the hit comes from the weapon's projectile. A **sonic wave** (the disruptor) is a moving area that damages everything under it every frame. The **ion cannon blast** is a ring that runs over the ground and rocks what it passes. Firestorm uses the same code.

## Weapon keys

| Key | Engine default | Effect |
|---|---|---|
| `IsLaser` | no | Draws a beam and a red shimmer |
| `LaserInnerColor` | 0,0,0 | Colour of the core line |
| `LaserOuterColor` | 0,0,0 (none) | Glow lines beside the core |
| `LaserOuterSpread` | 0,0,0 | Random variation of the glow, per channel |
| `LaserDuration` | 10 | Frames the beam lasts |
| `IsBigLaser` | no | Wider shimmer |
| `IsSonic` | no | Fires a sonic wave |
| `AmbientDamage` | 0 | Damage per frame per cell of a sonic wave (also used by railguns) |

Projectiles are covered in [Projectiles](Projectiles), rearm in [Weapons and firing](Weapons-and-firing).

## Laser beam

A beam runs from the muzzle to the target's aim point. Both ends are fixed when it is fired. It is removed after `LaserDuration` frames.

- The core is an anti-aliased line in `LaserInnerColor`, depth tested so that terrain and buildings can hide it.
- If `LaserOuterColor` is not black, two glow lines run beside it, offset by one pixel according to the beam's direction. Each draw adds a random amount within `±LaserOuterSpread` to each channel. Except at the lowest detail level, the glow lines only affect the **red** channel of the picture.
- At the lowest detail level plain, non anti-aliased lines are drawn.
- In a fog game the beam is not drawn when both ends are fogged.

The glow variation uses the non-critical random stream, so it cannot desynchronise a game.

### The red shimmer

A laser weapon also leaves a polygon along the beam, extended 5% past both ends, that reddens what is behind it. Its half width is 34 leptons, or 44 with `IsBigLaser`. It is drawn at the highest detail level only. Its strength starts at 160 (out of 256 extra red) and drops by 6 per frame; it is removed below 32, after 22 frames. This is independent of `LaserDuration`.

## Sonic wave

A sonic shot fires a projectile with **zero damage**; all harm comes from the wave. The shooter cannot fire that weapon again while its wave exists.

### Life cycle

1. The wave is a box from the muzzle to the target (aimed 50 leptons high), half width 100 leptons.
2. Its **front** starts at the muzzle and advances 0.05 of the length per frame, so it takes about 20 frames to arrive. A value above 0.98 snaps to 1.
3. While active, the box follows the shooter's muzzle and the target.
4. It becomes inactive for good when the shooter or target is gone, the shooter has turned to another target, the target is more than **6 cell diagonals** (about 2172 leptons) from the shooter, or the wave has run for 81 frames.
5. Its **back** then moves forward by 0.05 per frame until it catches the front, and the wave is removed. A wave never lives beyond 101 frames.

A target that cloaks or leaves the game counts as gone.

### Which cells are hit

The wave is sampled every 0.05 of its length. While active, the cells under the **centre line** up to the front are affected (not counting the cell the wave starts in), so the hit area is one cell-line, not the width of the drawn box. While fading out, the sampling starts at the back, and one of the two edges of the box (chosen by the facing) is added to the centre line.

### Damage

Each frame, in every affected cell:

- Every object except the shooter takes `AmbientDamage` of the shooter's **primary** weapon with its warhead, at distance 0, credited to the shooter. That includes friendly units.
- A cell under a bridge uses the deck if the wave started high enough.
- A chain-reaction overlay is set off, a wall is worn down by `AmbientDamage`, and a destroyable cliff may collapse (`CollapseChance`).

A quirk: the damage number is shared by the objects of one cell. Whatever the armour and posture of one object turned it into is what the next object starts from. So the order of objects in a cell matters.

Damage goes through the normal [Damage pipeline](Damage-pipeline). See [Explosions and terrain damage](Explosions-and-terrain-damage) for the terrain effects.

### Drawing

Pixels under the wave that nothing stands in front of are pushed 0 to 3 pixels along the wave's direction following a ripple pattern, and their green and blue are brightened by (110 + 8 × ripple strength) / 256, where the strength is 0 to 12. The ripple spreads from a point that depends on where the view sits on screen.

## Ion cannon blast

Used by the [Ion Cannon superweapon](Superweapons) and the matching trigger action. It lasts 80 frames.

**First frame:**

1. The screen jolts if the spot is visible.
2. An animation plays: `IonBlast` (`[AudioVisual]`), or on water the last entry of `SplashList`; then the `IonBeam` animation.
3. `IonCannonDamage` (default 700) is dealt with `IonCannonWarhead` (`[CombatDamage]`) and no attacker, then a flash lights the area. Under a bridge, a second explosion of the same strength goes off at deck height first.

**Every frame:** soldiers and vehicles within 3 cells (a 7 by 7 square) whose distance from the centre on screen, plus 8, is under 128 pixels are checked against the ring. Where the ring is passing:

- they stop (except those coming out of a war factory),
- they are drawn lifted by twice the wave height,
- voxel vehicles tip with the slope of the wave.

The ring moves outward about 3.9 pixels per frame. At highest detail it also distorts the ground it passes.

## Red Alert 2 and Yuri's Revenge

Partly implemented. The reTS engine has lasers, waves, radiation beams and related effects for these games. Their rules are different and are not confirmed against this page.

## Not covered

- Exact pixel blending of the anti-aliased lines.
- Railgun beams and their particles ([Particle systems](Particle-systems)).
- Laser fences ([Firestorm walls and laser fences](Firestorm-walls-and-laser-fences)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
