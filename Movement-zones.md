*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Movement zones let the game answer "can this unit get there at all?" instantly, without searching for a path. Each cell is given a passability class, connected cells of the same class are grouped, and for each kind of mover the groups it can cross are merged into numbered regions. If two cells are in the same region, a path may exist. If not, the order is dropped before any search (see [A* pathfinding](A-star-pathfinding)).

## The movement zone key

`MovementZone=` (default `Normal`) picks the mover kind: `Normal`, `Crusher`, `Destroyer`, `AmphibiousDestroyer`, `AmphibiousCrusher`, `Amphibious`, `Subterannean` (spelled like that), `Infantry`, `InfantryDestroyer` or `Fly`. A name not in this list gives the type no movement zone at all, so every reachability question answers yes.

## Cell classes

The class is decided by the first matching rule:

| Test, in order | Class |
| --- | --- |
| Outside the playable area | Outside |
| Overlay that is crushable | Crush |
| Overlay that is a wall | Blocked |
| Overlay whose land has wheel cost 0 | No |
| Water or beach | Water |
| Land with wheel cost 0.01 or less | No |
| Active Firestorm wall | No |
| Terrain object that does not fill the whole cell | Partially blocked |
| Terrain object otherwise | Blocked |
| Anything else | Land |

Notes: the test uses the **wheel** cost for every mover. A terrain object is partially blocked when the theater's occupation bits for it are not all three set (`TemperateOccupationBits`, `SnowOccupationBits`). A laser fence section is meant to block, but the final step overwrites it with Land, so it does not.

## Who crosses what

| Zone | Land | Crush | Blocked | Water | No | Partial |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | yes | | | | | |
| Crusher | yes | yes | | | | |
| Destroyer | yes | yes | yes | | | |
| AmphibiousDestroyer | yes | yes | yes | yes | | |
| AmphibiousCrusher | yes | yes | | yes | | |
| Amphibious | yes | | | yes | | |
| Subterannean | yes | yes | yes | | yes | |
| Infantry | yes | | | | | yes |
| InfantryDestroyer | yes | yes | yes | | | yes |
| Fly | yes | yes | yes | yes | yes | yes |

Outside cells are crossed by none.

## Building the regions

1. Neighbouring cells (8 directions) with the same class and a height difference under 2 levels are flood filled into one zone. Quirk: the fill to the right accepts a difference under 4.
2. Zones that touch are recorded as neighbours if their height difference is under 2 (height is ignored for the No class).
3. Intact bridges and tunnel pairs add further links.
4. For each movement zone, linked zones of passable classes are merged into components numbered from 2. Impassable zones get 1, the outside gets -1.

A cell under a bridge reports the region of the deck end it connects to when asked about the deck.

## Asking the question

* A mover with no movement zone always says yes.
* A start outside the playable area but inside the radar area also says yes.
* Leaving the map is allowed for movers flagged to do so.
* Otherwise the two region numbers must be equal.

## Keeping them up to date

When something is cleared from a cell (a wall, a tree, a crater or vein change), the game tries a cheap update: if a neighbour is plain Land, the cell is now Land and the neighbourhood is simple (at most three changes of region going round it), the cell joins that zone; otherwise everything is rebuilt. Quirk: joining does not merge two zones that the cell now connects, until the next full rebuild. When something is added, the cell joins the first neighbour of the same class under the same simplicity test, and otherwise everything is rebuilt.

## Coarse blocks

Alongside the zones, the map is grouped into blocks of 2×2, 4×4 and 8×8 cells, each recording passability and threat. The path planner uses them for a rough route before searching cell by cell.

## Testing a single cell

A separate "is this cell clear" test is used for placement and movement:

* Winged movers pass.
* A given zone or height must match the cell (a deck is 4 levels up).
* Occupation by soldiers or vehicles blocks, unless the caller ignores them.
* Walls block unless the mover is a destroyer, or a crusher facing a crushable wall (in which case the land counts as clear).
* Zero ground cost for the speed type blocks, except on a bridge.

Searching for the nearest acceptable cell is covered in [Nearest valid spot placement](Nearest-valid-spot-placement).

## Red Alert 2 and Yuri's Revenge

The reTS engine has zone code for these games, an early preview. It adds the movement zones `Water` and `WaterBeach`, and `CrusherAll` in Yuri's Revenge. Beach is its own class, apart from water; a rock overlay blocks and rubble counts as land. The full crossing table for these games is not yet confirmed.

## Not covered

* The exact neighbour test in the cheap update.
* How the coarse blocks are searched.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
