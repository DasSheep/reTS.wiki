*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The drive locomotor moves wheeled and tracked vehicles along fixed curve tracks from cell to cell. The hover locomotor moves craft that float on a cushion: it steers freely, speeds up and slows down gradually, and bobs up and down. Shared rules for paths and blocked cells are in [Locomotors](Locomotors).

## Drive: turning and tracks

A vehicle turns toward its desired facing at its `ROT=` rate. A vehicle without a turret does not advance while it is turning in place.

Movement between cells follows a precomputed track chosen from the current facing and the next step of the path, so turns are smooth curves. A sharp curve is replaced by a straight move when the cell on the curve or the destination holds a crushable overlay. Some curves cross two cells and use two path steps at once; the second cell is checked first. Special tracks cover backing into a refinery, pulling out of it and leaving a weapons factory.

Distance is banked: each frame the vehicle adds its current speed to a counter and moves one track point for each **7 leptons** in it, keeping the remainder. A vehicle at converted speed 10 covers one or two points a frame.

## Drive: speed

When a new track starts, a target speed fraction is chosen from the destination cell:

1. Take the terrain cost of the destination land for the vehicle's `SpeedType`, capped at 1. If the destination is 2 or more levels higher or lower, road is used instead.
2. If the destination ground is higher, multiply by `TrackedUphill` (Track speed type) or `WheeledUphill`. If lower, `TrackedDownhill` or `WheeledDownhill`. These default to 1.
3. A result of 0 becomes 0.5.
4. If health is at or below `ConditionYellow` (default 0.5), multiply by 0.75.

If the type has `Accelerates=yes` (default), the actual speed fraction moves toward the target each frame:

| Situation | Change per frame |
| --- | --- |
| Below target | add `AccelerationFactor` (default 0.03), not past the target |
| Above target | subtract converted speed × `DeaccelerationFactor` (default 0.002), not below the target |
| Closer to the destination than `SlowdownDistance` (default 500 leptons) | subtract converted speed × `DeaccelerationFactor`, with a floor of 0.3 |
| While crushing | target is limited to 0.2 |

Note the quirk: the deceleration factor is multiplied by the converted speed, so faster vehicles brake harder. Stopping a vehicle limits its target speed to 0.3. With `Accelerates=no` the speed jumps straight to the target.

**Worked example.** A vehicle with `Speed=6` has converted speed 15. Its deceleration is 15 × 0.002 = 0.03 per frame. From full speed to the 0.3 floor takes about 23 frames inside the slowdown distance.

## Drive: slopes, rocking and wakes

The body tilts to the slope of the cell it is on and blends to a new slope over 3 frames. Crushing a wall rocks a crusher. A moving vehicle on water, not on a bridge, leaves a wake animation every 10 frames.

## Hover: steering and throttle

A hover craft keeps a separate heading that turns at **twice** its `ROT=`. It moves in a straight line along that heading, while the model turns toward the cell after next.

The throttle is:

| Condition | Throttle wanted |
| --- | --- |
| Heading more than 45 degrees off the next cell | 0 |
| Within one cell of the destination | 0.5 |
| Otherwise | 1 |

If the next two path steps go the same way, the wanted value is multiplied by `HoverBoost` (default 1.3) and then capped at 1. So the boost matters only near the destination (0.65 in place of 0.5).

The actual throttle climbs by `1 / (HoverAcceleration × 900)` per frame and falls by `1 / (HoverBrake × 900)`. With the default 0.03 for both, going from stop to full takes about 27 frames. Speed per frame is the object's current speed times the throttle, cut to an integer. Hover movement does not use the terrain cost or slope factors that driving does.

A hover craft given a stop keeps sliding into the cell it has already reserved.

## Hover: the cushion

Every frame the height above ground is adjusted:

1. Start with the current height. If the next path cell is higher than this one, pretend the craft is `HoverHeight` lower, so it starts to rise early.
2. Add the current bounce velocity, then `2 × sin(phase)`. The phase runs over a period of `HoverBob × 900` frames (multiplied by 1.1 for objects with an even ID) offset by twice the ID, so craft do not bob in step.
3. A negative height becomes 0 and the bounce resets.
4. If the clearance is below `HoverHeight` and the craft is powered, add `(2 × HoverHeight - clearance) / HoverHeight × Gravity` to the bounce. If the clearance is below a quarter of `HoverHeight`, add `Gravity / 3` (integer) as well, powered or not.
5. Subtract `Gravity`, then multiply the bounce by `HoverDampen`.

| Key | Section | Default |
| --- | --- | --- |
| `HoverHeight` | `[General]` | 120 leptons |
| `HoverBob` | `[General]` | 30 |
| `HoverBoost` | `[General]` | 1.3 |
| `HoverAcceleration` | `[General]` | 0.03 |
| `HoverBrake` | `[General]` | 0.03 |
| `HoverDampen` | `[General]` | 0.8 |
| `Gravity` | `[AudioVisual]` | 3 |

These are the built-in defaults; your rules file may set others.

## Hover: push, shove and power

* A push moves a powered craft one cell in a direction if that cell can be entered and it has not already been pushed.
* A shove is a push plus a spin: the facing turns by a random 20 to 30 steps of 256 (either way) in the first frame, one step less in each following frame, until it stops. When the spin ends over water at low height the craft falls in.
* Losing power sets the craft spinning in the same way, without the push (unless it is asleep), and stops it. It stays counted as powered until it has settled to the ground. An unpowered craft is drawn tilted on the slope beneath it.
* An ion storm cuts hover power, except for a craft in contact with a weapons factory or on the factory's exit cells. See [Ion storm](Ion-storm).

A hover craft moves to a bridge deck when it enters a cell under a bridge while at least bridge height above ground. It draws in the ground layer and also leaves wakes on water.

## Red Alert 2 and Yuri's Revenge

The reTS engine has separate drive, hover and ship movement for these games, as an early preview. Hover craft turn at twice their turn rate there too. The curve tracks, speed rules and hover cushion have not been compared with the originals, so treat the numbers above as Tiberian Sun only.

## Not covered

* The shapes of the individual curve tracks.
* The full step-by-step of the drive start-of-move checks, summarised in [Locomotors](Locomotors).
* Sinking.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
