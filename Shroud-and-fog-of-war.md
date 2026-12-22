*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here except where noted (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented and count sight differently.*

The **shroud** hides ground the player has not seen. The optional **fog of war** hides ground the player saw earlier but no longer watches. Only the local player's view is tracked: computer houses have no shroud and ignore both. Firestorm uses the same system.

Fog of war exists only outside the campaign, when the game option is on. The campaign always plays without it.

## How far an object sees

1. Start with the type's `Sight=` (default 0).
2. Height bonus: 10% for every full `LeptonsPerSightIncrease` (default 50 leptons) of the object's height. The product is cut to a whole number.
3. With the `SIGHT` veterancy ability, multiply by `VeteranSight + 1` (default `VeteranSight` 1, so double) and cut again.
4. A range of 0 sees nothing. The range used on the map is at most 10.

A level is 104 leptons. With `Sight=5` on level 2, the height is 208 leptons, the bonus is 40%, and the range is 7.

## What a look reveals

The centre is the cell where the object **appears** on screen, so a raised object's circle is shifted up the screen by its height. A cell is revealed when:

- its column is within the range of the centre's,
- its straight distance to the centre, cut to a whole number, is within the range, and
- with `RevealByHeight=yes` (default), the test cell is no more than **three levels** above the viewer's level.

The test cell is not a line of sight: it is one cell only, found from the target cell by going back one step toward the centre, offset (2, 2) cells to allow for how height shifts the picture.

With `RevealByHeight=no`, a routine look by a moving object scans only the outer three rings.

### Who looks

A look counts for the player if the object is the player's, an ally's (`AllyReveal=yes`, default), belongs to a house whose radar the player has spied, or carries the player's limpet mine. The object must be inside the playable area. In multiplayer, neutral passive houses do not look.

| Object | When it looks |
|---|---|
| Vehicles and soldiers on the ground | As they reach the centre of each cell |
| Soldiers in the air | Once a second while moving (the player's only) |
| Aircraft | Once a second (the player's and allies'). Plain `Sight=` in the air (no height or veterancy bonus), 1 cell on the ground |
| Jump jets, teleporting, flying and burrowing movers | When they arrive |
| Buildings | When they open or are first seen by their owner |

An aircraft with `Sight=0` in a fog game lifts the fog over `AircraftFogReveal` cells (default 6), but only where the shroud is already gone.

**Engine difference:** the reTS engine lets a flying soldier look even while hovering still.

## Other reveals

- **Being shot at from the dark.** When an object the player cannot see (never discovered, or under shroud or fog) fires at something of the player's, a radius of 2 around the shooter is revealed. The reTS engine also does this when the target belongs to a human ally.
- **The player's aircraft firing near shroud.** If the aircraft is in or next to shroud, or its target is shrouded, it reveals `AttackingAircraftSightRange` cells (default 5) around itself.
- **Drop zone flare:** reveals `DropZoneRadius` (default 4 cells).
- **A new alliance** (with `AllyReveal`) shows what the new ally's objects see.
- **Spying a radar** shows what the victim's objects see, and keeps sharing their sight.
- **Defeat in multiplayer** reveals the whole map to the defeated player.
- **Crates:** the reveal crate uncovers the whole map, or shrouds it again if it is already uncovered. The darkness crate shrouds it.

### Trigger actions

| Number | Effect |
|---|---|
| 16 | Reveal the whole map |
| 17 | Reveal `RevealTriggerRadius` cells (default 5) around a waypoint |
| 18 | Reveal around every cell of the movement zone (crusher zone type) that the waypoint is in, radius 2 each |
| 31 | The shroud creeps back one step |
| 51 | Shroud the whole map again (the player's objects then look) |

Once the whole map has been revealed, 16, 17 and 18 do nothing until it is shrouded again.

A quirk: the reveal crate clears only the shroud, while action 16 clears shroud and fog. In a fog game, after the crate the map is visible as terrain but still fogged.

## Edges

Each revealed cell picks an edge shape from which of its eight neighbours are still hidden. There are shapes for most combinations, but not all. When a neighbour would need a shape that does not exist, it is revealed too, and this repeats until every edge can be drawn. This is why a reveal can reach slightly past the circle. Shroud and fog each keep their own edges.

## Growing back

| | Shroud | Fog |
|---|---|---|
| Condition | `ShroudGrow=yes` (default no) and `ShroudRate` not 0 | Fog game and `FogRate` not 0 |
| Interval | `ShroudRate` minutes (default 4, that is 3600 frames) | `FogRate` minutes (default 0.05, that is 45 frames) |
| Effect | One ring of edge cells closes, then the player's objects look again | One ring of edge cells that nothing is watching falls back into fog |

All four keys are in `[AudioVisual]`. A minute here is 900 frames.

## What the fog hides

- Vehicles, soldiers and aircraft in fogged ground are not drawn, and are deselected when the fog closes over them.
- A building whose whole foundation is fogged leaves a **remembered picture**: how it looked at that moment, including its animations. The picture stays until the cell is seen again, even if the building has since been destroyed. A cloaked building leaves no picture.
- A building placed in fogged ground does not appear.
- Projectiles and lasers inside the fog are not drawn.

When a fog game starts, everything not yet seen is fogged.

## Discovery

The first time the player sees an object, it becomes **discovered**, and it stays discovered even if the shroud returns. In the campaign, the player's units only choose discovered enemies as targets on their own (aircraft excepted). Discovery also springs the "discovered" trigger event.

**Quirk:** an object on ambush switches to hunting only when the side that discovers it is a computer house. Being seen by you does not by itself wake it. For combat rules see [Targeting and threat](Targeting-and-threat).

## Moving into the shroud

`MoveToShroud` defaults to yes for ground units and to **no for aircraft**. With `no`, a unit cannot be ordered into shrouded ground. In the campaign, shrouded cells also count as blocked for the player's aircraft.

Even with `MoveToShroud=yes`, ordering a unit onto an *object* hidden in the shroud does nothing for aircraft, nor for burrowing units unless `AllowShroudedSubteranneanMoves=yes`.

## Keys

| Key | Section | Engine default |
|---|---|---|
| `Sight` | object type | 0 |
| `MoveToShroud` | object type | yes (aircraft: no) |
| `RevealByHeight` | `[General]` | yes |
| `LeptonsPerSightIncrease` | `[General]` | 50 |
| `VeteranSight` | `[General]` | 1 |
| `RevealTriggerRadius` | `[General]` | 5 |
| `AircraftFogReveal` | `[General]` | 6 |
| `AttackingAircraftSightRange` | `[General]` | 5 |
| `BlendedFog` (fogged ground darkens instead of dithering) | `[General]` | yes |
| `AllowShroudedSubteranneanMoves` | `[General]` | no |
| `AllyReveal` | `[AudioVisual]` | yes |
| `ShroudGrow`, `ShroudRate`, `FogRate` | `[AudioVisual]` | no, 4, 0.05 |
| `DropZoneRadius` | `[AudioVisual]` | 4 cells |

## Red Alert 2 and Yuri's Revenge

Partly implemented. The reTS engine keeps a **counted** sight there: each object adds its view and takes it back when it moves or dies, enemy gap generators lay shroud back over their area, and a working spy satellite shows the whole map. The reveal and reshroud trigger actions are in. The rest of this page is not confirmed for these games.

## Not covered

- The shroud and fog drawing passes and shapes.
- How pathfinding treats remembered buildings.
- Radar display of shrouded and fogged cells.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
