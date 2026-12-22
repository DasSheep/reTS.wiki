*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

An object exists before it is on the map, is put down, takes its turn once per frame in a single ordered list, and is taken off again before it is destroyed. The order of that list is part of gameplay: it decides who fires first and who draws which random number. This page covers the states, the list and deletion. The other stages of a frame are on [Game loop and determinism](Game-loop-and-determinism).

## States of an object

| State | Meaning |
|---|---|
| In limbo | Exists but is not on the map: newly created, inside a transport or building, or removed |
| Placed | Has a position and is in a display layer and, if it thinks, in the logic list |
| Marked down | Its footprint is recorded in the cells (see [Cell occupation](Cell-occupation-and-sub-cell-spots)) |
| Inactive | Destroyed and waiting to be freed; anything scanning the object lists must skip it |

An object starts in limbo.

## Entering the map

Putting an object down at a position does this, in order:

1. Refuse if the object is not in limbo.
2. Ask whether the object can enter the cell. Anything but a clear "yes" refuses. This check is skipped while a scenario is being loaded.
3. Leave limbo and set the position. The type may adjust it first: infantry below ground are lifted to ground level, and buildings are aligned to the cell corner.
4. Mark it down. If that fails, it goes back to limbo.
5. Submit it to its display layer (see [Draw layers](Draw-layers-and-Y-order)).
6. If its type thinks, append it to the logic list. Types with alpha images also create their light effect here.
7. A vehicle, soldier, aircraft or building notifies the veins in the cells of its footprint.

## Leaving the map

Taking an object off runs the reverse, and matters because it cuts every link to the object:

1. It is unselected.
2. Every other system that holds a reference to it is told to drop it, and it stops being followed by the camera.
3. Its footprint is cleared from the cells.
4. It is removed from its display layer and from the logic list.
5. It is flagged as in limbo.

An object with a radio contact signs off first (see [Radio contact and docking](Radio-contact-and-docking)). So a unit that boards a transport is forgotten by whatever was targeting it.

## Which objects think

Vehicles, infantry, aircraft, buildings, projectiles, animations, terrain objects, particle systems, voxel debris, waves and building lights are in the logic list. Overlays, smudges and single particles are not. Veinhole terrain is not either.

## The logic list

The list is **unsorted**: an object is appended when it is put on the map, and keeps its place until removed. There is one list for all kinds, so a vehicle built late acts after a projectile fired early.

At scenario load the order follows the order the map is read: terrain objects, then vehicles, aircraft, infantry and buildings. Overlays are read before these, and what they create (their animations) comes first. The reTS engine keeps each building's own starting animations right behind it.

Once per frame the game walks the list by position, from first to last. Two edge cases follow from this:

- **Objects added during the walk act in the same frame**, because they land at the end and the length is read again on every step.
- **Removing an object skips its neighbour.** If an object removes itself (or an earlier entry) during its turn, everything behind shifts down one place, but the walk still advances. The object that moved into the current slot does not act until the next frame. This is in the original and the engine reproduces it.

Before the list, the frame also does triggers, map growth, teams and a few global effects; after it come ion blasts and alpha shapes, map and view updates, factories and then houses. Orders issued by players are carried out after that.

## What an object's turn contains

Each kind has its own turn, built in layers around a common core: falling first, then mission handling (see [Missions](Missions)). The rules for armed objects wrap around that core (some run before it, such as the rocking of a hit vehicle and door animation, the rest after it), and mobile objects then move. Vehicles and infantry can take up a queued mission both before and after the common part. Falling objects drop by their fall speed each frame: with a parachute the speed changes by -1 per frame down to a parachute limit, without one by the gravity value down to a free-fall limit. On landing, an object flagged to explode takes damage equal to its strength.

## Display layers are separate

The layer lists decide drawing order. Once per frame, before the logic list is walked, the ground layer gets one sorting pass (see [Draw layers](Draw-layers-and-Y-order)). The layer lists also feed the multiplayer checksum ([Sync checksum](Multiplayer-sync-checksum)), so their order matters for desyncs too.

## Deletion

Destroying an object does not free it at once:

1. Every reference to it is dropped.
2. It is taken off the map as above.
3. It is marked inactive and queued for deletion.

The queue is emptied at the **end of the frame**, after the frame counter has advanced and the frame-rate wait. So code later in the same frame can still be holding the object and must check whether it is inactive.

The reTS engine never reuses an object's slot, so a stale reference finds nothing instead of a different object. It defers only some kinds of deletion; the observable order of the logic list is the same as described.

## Red Alert 2 and Yuri's Revenge

The main walk of the logic list is written the same way, including the lack of any correction after a removal. The ground layer pass is the same, with a different sort key (see [Draw layers](Draw-layers-and-Y-order)). The reTS engine runs the frame order for these games, but not every object type's behaviour is in. The details of putting down and removing objects have not been confirmed here.

## Not covered

- What each kind does in its turn: see the movement, combat and economy pages.
- How scenario files are parsed.
- Saving the lists, on [Saved games and recordings](Saved-games-and-recordings).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
