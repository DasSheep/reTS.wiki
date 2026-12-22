*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

There are two different kinds of underground travel. **Burrowing** vehicles (those with `MovementZone=Subterannean`, spelled that way in the game, and the tunnel locomotor) dig down, travel in a straight line and come up elsewhere. **Map tunnels** are fixed passages drawn on a map that ground units walk or drive through.

## Burrowing

### Where it can dig

A cell allows digging if it is off the visible map, or if its tile type allows it (`AllowBurrowing`, default yes), it is flat, has no bridge over it now or before, and holds no building or terrain object.

### The sequence

| State | What happens |
| --- | --- |
| Turning | Faces the destination at its turn rate. |
| Digging in | Waits `64 / ROT / TunnelSpeed` frames (whole number), with the dig sound and animation. |
| Descending | Sinks `max(5, speed × TunnelSpeed)` per frame to a height of -256. Other objects lose it as a target. |
| Tunneling | Moves **19 leptons per frame** in a straight line, ignoring its speed and `TunnelSpeed`, until within 20 leptons. |
| Ascending | Rises `max(5, speed × TunnelSpeed)` per frame to ground level. |
| Emerging | Waits `64 / ROT` frames, then stops and goes idle. |

Notes:

* The -256 depth is an absolute height, not relative to the ground above.
* While tunneling it is drawn as a ripple, and other players cannot fire on it unless they sense its cell.
* At arrival, if the exit cell cannot be entered, it picks a nearby burrowable cell in the same zone, then anywhere; with none it is destroyed.
* A stop order while tunneling, more than about a cell and a half from the goal, retargets to a nearby burrowable cell. While digging in it aborts and returns to idle; while descending it comes back up.
* It can fire only when idle.

| Key | Section | Default |
| --- | --- | --- |
| `TunnelSpeed` | `[General]` | 1 |
| `DigSound`, `Dig` | `[AudioVisual]` | sound and animation |

### Driving instead of digging

A burrowing vehicle does not always dig:

1. At rest on the ground, if both ends can be dug and the trip is short, it swaps to the drive locomotor. "Short" means it is in the same ordinary movement zone and either the same or a neighbouring cell, or fewer than 12 cells away in either direction with a walk of at most 15 cells.
2. It also drives if either end cannot be dug.
3. A forced order (such as a player's) to a place it cannot dig to or from makes a multi-leg route: drive off a bridge if needed, drive to a diggable spot, tunnel, then drive on.
4. An order given while it drives is queued; it first finishes reaching the cell it is heading for.
5. An order given while it is surfacing waits until it is out.

## Map tunnels

A map lists tunnels in its `[Tubes]` section. Each entry gives the entrance cell, the facing it is entered by, the exit cell, and up to about a hundred step directions ending in -1. A cell acts as a tunnel mouth only if it has tunnel ground and a tunnel entry; a mouth tile with no entry gets a zero-length one. A road through a hill is several tunnels side by side, and more for the way back.

A tunnel mouth can only be used along its direction: a step that goes against the tunnel's facing is refused.

### Inside a tunnel

A path step of 8 means "enter the tunnel". The unit then follows the step directions, its height changing evenly from the entrance ground to the exit ground.

| | Speed per frame |
| --- | --- |
| Vehicles | 1.5 times the converted speed, cut to an integer |
| Infantry | the converted speed |

At the exit:

* A vehicle waits while any vehicle or soldier stands on the exit cell, telling still ones to scatter. Once out, it moves on, scattering itself if the exit was its destination.
* A soldier checks whether it can enter the cell. If not, it tells still occupants to scatter and waits. If so, it takes a free spot.

Movement zones connect the two mouths, so a path can cross the hill. A human's jumpjet soldier standing near a tunnel mouth stays on foot.

## Red Alert 2 and Yuri's Revenge

The reTS engine has tunnel movement and map tunnel passage for these games, as an early preview: walkers and drivers can enter tunnels. Burrowing details and speeds have not been compared with the originals.

## Not covered

* Exact bridge cases for route planning.
* Trains in tunnels.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
