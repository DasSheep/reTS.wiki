*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented and work differently.*

An object can be hidden by its own cloaking device (from its type, a crate or a veterancy ability) or by standing in the field of its house's stealth generator. A hidden object cannot be targeted by another house unless that house's sensor array covers its cell. Taking damage, firing, bumping into things and certain neighbours break the cloak. Firestorm uses the same system.

## Where cloaking comes from

| Source | Who it works on | Notes |
|---|---|---|
| `Cloakable=yes` | vehicles, soldiers, buildings | The key has **no effect on aircraft** |
| Cloak crate | every object on the ground within `CrateRadius` of the crate, **of any house** | Permanent. If the collector is already cloakable the crate becomes money |
| `CLOAK` veterancy ability | the object that earned it | It also cannot be forced to uncloak by immobilisation |
| Stealth generator field | anything of the owning house inside it | Allies get no cover |

## The states

An object is uncloaked, cloaking, cloaked or uncloaking. Vehicles, soldiers and aircraft fade with a stage counter that steps once every `CloakingSpeed` frames (default 7; 0 is treated as 1 while cloaking). `CloakingStages` (default 9) sets the scale. The stage as a fraction of `CloakingStages`, times 256 and cut to a whole number, picks the look:

| Value | Look |
|---|---|
| stage 0 | normal |
| below 64 | indistinct |
| 64 to 127 | darkened |
| 128 to 191 | shadowy |
| 192 to 254 | ripple |
| 255 or more | hidden |

- **Cloaking** counts up from 0 and becomes fully cloaked as soon as the look reaches "shadowy", that is at half the stages. With the defaults that is stage 5, after 5 steps of 7 frames.
- **Uncloaking** counts down from `CloakingStages - 1` and ends at stage 0: 8 steps with the defaults.
- A **building** ignores the stage counter. It fades one level per frame through 15 levels in either direction. Levels 1 to 5 look indistinct, 6 to 10 darkened, 11 and more hidden.

Once an object is hidden, its owner still sees it as shadowy. So does anyone whose sensors cover its cell, and, outside the campaign, a mutual ally. Everyone else sees nothing.

On its own screen the owner never sees the ripple step: during a fade the owner's picture stays "shadowy" for the last quarter.

`Invisible=yes` is separate: such an object is visible only to its owner, cloak or no cloak.

`CloakSound` (`[AudioVisual]`) plays both when a cloak starts and when it breaks.

## When an object starts to cloak

Each frame an uncloaked object that is allowed to recloak (and not immobilised), or has the `CLOAK` ability, tries to start. All of these must hold:

1. It is not already cloaked.
2. Its weapon is not rearming.
3. Its current target, if any, is out of weapon range.
4. Its fade counter is at rest (buildings skip this test).
5. The recloak delay has run out.
6. For a building, no scanner stands on or next to it (see below).

Also:

- It does not start this way while in radio contact with a weapons factory.
- Below the red health line (`ConditionRed`), a ready object starts only on a 4% roll each frame. While fading in it can also fall back out: at the darkened look there is a 10% roll per frame to uncloak again.
- With `CloakStop=yes` a moving unit does not start on its own. Inside a stealth field it can still cloak while moving. Moving does **not** break an existing cloak.

An object standing in its house's stealth field gets a second chance to start each frame, even without any cloaking of its own.

When a computer house's vehicle finishes cloaking, it scatters.

### The recloak delay

`CloakDelay` (`[General]`, minutes of 900 frames) starts over whenever an object is told to uncloak, even if it was not cloaked, and again when the fade-out completes. The original game's default is 0. The reTS engine uses a default of 0.02 (18 frames) when the key is missing, so it differs from the original there.

## What breaks a cloak

| Cause | Detail |
|---|---|
| Damage | Any hit the object survives |
| Firing | A cloaked or fading unit or building cannot fire; trying to fire uncloaks it. Aircraft may fire while fading, not while fully cloaked |
| Bumping | Ground movers that find their way blocked by a cloaked object shimmer everything on the ground in that cell |
| Walking past a scanner | A cloaked mover entering a cell next to an enemy object with `Sensors=yes` or the `SENSORS` ability uncloaks |
| Jump jets | A moving jump jet unit uncloaks everything in a square around it, on the ground and on bridges, including itself and friends. The half width is `CloakDetectionRadius` in `[JumpjetControls]` (default 0: its own cell) |
| Leaving a field | An object that is not cloakable by type or crate, and lacks the `CLOAK` ability, uncloaks once it is outside its house's field |
| Immobilisation | A webbed, stunned or dying object uncloaks, unless it has the ability or stands in a field |
| Crushing | A vehicle that crushes something uncloaks |
| Planting C4 | The commando uncloaks |

**Soldiers are scanners by default.** Every infantry type starts with `Sensors=yes`; the key has to be set to `no` to turn it off. So an enemy soldier next to the path of a cloaked unit gives it away.

### Scanners next to buildings

A building uncloaks, and cannot cloak, while an object with `Sensors=yes` belonging to **another house** stands on its footprint or in the ring of cells around it. Two quirks: the test is for another house, not for an enemy, so an ally's soldier has the same effect; and the veterancy ability does not count here.

## Losing track of a target

The moment an object starts to cloak, everything from other houses that was aiming at it lets go, unless the attacker's house senses its cell. Radio contact with non-allies ends.

A cloaked object is not a legal target for another house without sensors on its cell. A player's own cloakable objects on Guard do not pick targets by themselves, so that they stay hidden.

## Stealth generators

A building with `CloakGenerator=yes` lays a field over the cells around its centre, for its own house only. The field is a filled circle of radius `CloakRadiusInCells` (default 20), drawn with the classic midpoint circle method, so its edge is a little rounder than a strict distance test.

- **Growth:** one cell of radius per frame. Objects in newly covered cells try to cloak at once. When the growing edge reaches the centre cell of one of the house's own buildings, the growth for that frame stops there and resumes on the next.
- **Shrinking:** the same, one radius per frame, with the same pause. When the field reaches zero, other powered and idle generators with centres closer than twice (radius + 2) cells regrow their edge to fill the hole.
- **On and off:** it follows the house's power. It starts when the house has full power (or the building is not `Powered`) and the building is switched on; it shrinks when the house is short of power and the building itself no longer counts as powered (a `Powered` building that draws power but cannot be toggled stays on).
- **Destroyed, sold or captured:** the whole field goes at once. Nearby generators fill the hole as above.

## Sensor arrays

A building with `SensorArray=yes` senses a circle of cells with `x² + y² < r²`, where `r` is its `CloakRadiusInCells` (the same key as the generator). Sensing does not uncloak anything by itself: it lets that house see and target the hidden objects there, and it covers only that house, not allies. Sensed underground movers are also drawn with their selection box.

The array switches on when the building opens, provided it is powered then, and off when the building leaves the map. Quirks:

- A shortage of power later does **not** switch it off.
- If it opens while the house is short of power and it needs power, it stays off until something else refreshes the arrays (a stealth generator finishing its growth, or another array leaving the map).
- **Capturing** an array does not move its coverage. The old owner keeps the sensed cells.

## Keys

| Key | Section | Engine default | Effect |
|---|---|---|---|
| `CloakingStages` | `[General]` | 9 | Length of the fade scale |
| `CloakDelay` | `[General]` | 0.02 (original: 0) | Minutes before recloaking |
| `CrateRadius` | `[CrateRules]` | 2.5 cells | Reach of the cloak crate |
| `CloakDetectionRadius` | `[JumpjetControls]` | 0 | Jump jet detection half width, cells |
| `CloakSound` | `[AudioVisual]` | none | Sound of both directions |
| `Cloakable` | object type | no | Has a cloaking device |
| `CloakingSpeed` | object type | 7 | Frames per fade step |
| `CloakStop` | object type | no | Must stand still to start cloaking |
| `Sensors` | object type | no, yes for infantry | Breaks cloaks when adjacent |
| `Invisible` | object type | no | Visible to the owner only |
| `InvisibleInGame` | building type | no | Never drawn or targeted; implies `Invisible` |
| `CloakGenerator` | building type | no | Stealth generator |
| `SensorArray` | building type | no | Sensor array |
| `CloakRadiusInCells` | building type | 20 | Radius of field or coverage |

## Red Alert 2 and Yuri's Revenge

Partly implemented. The reTS engine has a cloaking device, cloak generator fields and sensor arrays for these games, and also **disguise** (the spy and the mirage tank) and disguise detectors, which Tiberian Sun handles differently. Sensor coverage there is counted per cell, so overlapping arrays do not cancel each other. The details on this page are not confirmed for these games.

## Not covered

- Disguised soldiers (`Disguise`).
- The flag carrier in capture the flag, which the original keeps from staying cloaked; the reTS engine does not have this yet.
- The exact translucency drawing of each look, and radar blips.
- Vehicles that travel underground.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
