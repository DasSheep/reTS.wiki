*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A **reinforcement** creates a whole team at once, for free, and brings it onto the map. It comes from the map edge, out of a building, down in drop pods, up from underground, or appears at a waypoint. [Trigger action](Trigger-actions) 7 uses the team type's `Waypoint`; action 80 uses a waypoint given by the action.

## The team

- Every task force entry is created for the team type's `House`, in task force order.
- `VeteranLevel`: 0 sets rookie experience (-0.25), 2 veteran, 3 elite, 1 leaves it normal.
- `Full=yes`: members with Tiberium storage arrive full.
- The team counts as ready at once, so its script starts without waiting. `Max` is not checked.
- A script with no lines is given "attack waypoint `A`" and keeps it for the rest of the game.

See [Teams and task forces](Teams-and-task-forces) for team behaviour.

## Transports

Members with passenger seats act as transports: aircraft if the task force has a passenger aircraft, otherwise vehicles. All the other members are put aboard the **last** transport created, whatever its capacity. If that transport is an aircraft and the script has an unload step, it is a loaner that leaves the map afterwards.

## Out of a building or vehicle

If the group is only infantry, does not use drop pods, and there is an origin waypoint, the game first looks at that cell and its eight neighbours. A vehicle with passenger seats is used if found, otherwise a building. **The owner is not checked.** Soldiers come out of the building (any that cannot are deleted) or go aboard the vehicle, which is told to unload. No reinforcement announcement is made on this path.

## Where they enter

| Case | Placement |
|---|---|
| Drop pods (`Droppod=yes`, infantry only) | At the free cell nearest the origin, each following soldier at a neighbouring cell |
| Every entering unit tunnels | Created underground near the origin, then surfaces |
| Action 80 | At the free cell nearest the waypoint |
| Otherwise | From the map edge |

For an edge arrival, an origin waypoint picks the side of the visible map nearest to it. The game scans along that side from the origin's position for a cell where both the outside cell and the next cell in are passable and empty. For the south side it looks below the map in each column and takes the cell nearest the origin.

With no origin, the house's `Edge` key (default North) picks the side and a random position on it.

For an edge arrival, the members' starting facing comes from the house's `Edge`, even when the waypoint chose another side.

The whole group is put down at the same cell, without checking whether it is occupied. Ground units then guard. If one cannot be placed and there is no usable neighbouring cell outside the map, the remaining members are lost.

## Announcement

When a group arrives at the edge, by pod, tunnel or waypoint and belongs to the player or an ally, EVA announces reinforcements and the spot becomes the last radar event.

## Dropships

A team whose task force has a single `DSHP` entry is a dropship delivery, up to three times for a house. It carries the loadout the player chose for that dropship in the campaign loadout screen. With no loadout, nothing arrives.

## Red Alert 2 and Yuri's Revenge

An early preview, much simpler than the original. Units appear around the waypoint (or the middle of the house's map edge) and guard; a script with no lines gets a guard step; `Droppod=yes` sends a paradrop plane. Transport loading, edge scanning and veterancy are not yet confirmed.

## Not covered

- Superweapon-style air deliveries; see [Superweapons](Superweapons).
- Drop pod flight itself.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
