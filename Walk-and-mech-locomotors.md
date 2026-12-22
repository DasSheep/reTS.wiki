*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Walking moves infantry. The mech locomotor moves two-legged vehicles. Both go straight from the middle of one spot to the next, at their current speed per frame, with no curve tracks and no acceleration. They differ mainly in turning: infantry face their new direction at once, while a mech turns at its turn rate. Shared rules are in [Locomotors](Locomotors).

## Infantry walking

**Starting a step.** When there is no step under way and there is a destination but no path:

1. Wait until `PathDelay` has passed, then search.
2. A failed search for a destination more than one cell away already drops the destination and target (see [Locomotors](Locomotors)).
3. If the failed search was in the same movement zone, the walker stops; a soldier within `CloseEnough` and not tethered forgets the destination, and otherwise a retry counter of 10 counts down. When it is used up the game plays the refusal sound for a fresh order and checks again that the destination and target can still be reached.
4. A destination in another zone is cleared.

**Where the step goes.** A soldier heads for a free sub-cell spot in the next cell, not the cell centre (see [Cell occupation and sub-cell spots](Cell-occupation-and-sub-cell-spots)). Some missions (capture, enter, guard area, patrol) may take any spot when the destination is the thing in that cell. A path value of 8 means enter a map tunnel (see [Subterranean movement](Subterranean-movement-and-map-tunnels)).

**Moving.** The soldier faces the spot, runs at full speed fraction and moves its current speed in leptons each frame, re-aiming every frame. When the flat distance to the spot is under **17 leptons** it snaps to it, moves to the next path step, processes the cell (triggers and so on) and then, if this was the destination and the height difference is less than 2 levels, stops.

A prone soldier moves at a changed speed (see [Locomotors](Locomotors)). A soldier that is immobilised waits. Telling a walker to stop makes it forget the destination but finish the current step.

## Blocked infantry

| Blocker | What happens |
| --- | --- |
| Stopped friendly | First time: search again. Second time: if within `CloseEnough` (and not in radio contact, not on tunnel ground, height close), stop. Otherwise tell the cell's occupants to scatter. |
| Moving unit | Start the blockage delay. Each time the path delay has passed, search again, avoiding it more strongly once the blockage delay has run out. |
| Closed gate | Ask it to open; the retry counter goes back to 10. |
| Destroyable | First time search again, then attack the object or wall. |
| Cloaked | It shimmers; search again. |
| Impassable | Search again once, then stop. |

## Mechs

A mech turns toward the next cell at its `ROT=` rate and does nothing else while turning. It heads for the **centre** of the next cell (at bridge height when it passes onto a bridge), and arrives when closer than **16 leptons**.

Differences from infantry:

* On arrival the mech first checks whether the destination is reached and then processes the cell. Infantry do these in the other order.
* While walking it releases its own cell reservation and moves its current speed per frame.
* While waiting out the path delay behind a moving unit, it turns to face the blocked cell.
* A mech counts as moving while it is rotating.

Mechs react to blocked cells with the same pattern as infantry.

## Mechs and sandbags

A mech with `Crusher=yes` may walk into a cell that is only "destroyable" if the wall overlay there is the first overlay type, the sandbag wall. When the next cell on its path holds sandbags it starts crushing, and if the type has `TiltsWhenCrushes=yes` it rocks forward. The check is against the first overlay type by number, not by name, so a mod that reorders overlays changes which wall gets this treatment.

## Short jumpjet hops

A jumpjet soldier with no other swap under way whose path is shorter than 4 steps may walk instead: the walking locomotor takes over, the path is cleared and it walks to the destination. See [Fly, jumpjet and levitate](Fly-jumpjet-and-levitate-locomotors) for when a jumpjet soldier chooses to fly.

## Animation

A walking soldier that is really moving shows the walk animation, or the crawl animation when prone. A flying jumpjet soldier shows the fly animation above 0.8 speed and the hover animation otherwise.

## Red Alert 2 and Yuri's Revenge

The reTS engine has its own walking code for these games, an early preview. It uses the same 17 lepton arrival distance and the same prone speed rule. Mech walking is not ported there; a type with a mech locomotor drives instead. Nothing here has been compared with the originals.

## Not covered

* The infantry action and animation state machine.
* Sub-cell spot choice, covered on [its own page](Cell-occupation-and-sub-cell-spots).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
