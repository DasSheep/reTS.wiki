*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A finished building is placed by the player on clear ground near their base. Walls and pavement are special: once placed they stop being buildings and become part of the map. Walls can fill in a line, join to their neighbours, wear down and be sold. Production is covered in [Production and prerequisites](Production-and-prerequisites).

## Keys

| Key | Default | Meaning |
|---|---|---|
| `Adjacent` | 3 | How far from the base the building may be placed |
| `BaseNormal` | yes | Others may be built next to it. Forced off for the types named `NAFNCE` and `NAPOST` |
| `ToTile` | none | The building paints this terrain tile (pavement) |
| `WaterBound` | no | Placed on water |
| `PlaceAnywhere` | no | Skips the ground checks |
| `Upgrades` | 0 | Upgrade slots of a host building |
| `PowersUpBuilding` | none | The building this upgrade plugs into |
| `PowersUpToLevel` | -1 | The level the upgrade sets, or the next one |
| `Wall` | no | The building is a wall |
| `ToOverlay` (art) | none | The wall overlay a wall building becomes |
| `GuardRange` | 0 | For walls, how far a new wall looks for one to join |
| `Strength` (overlay) | 1 | Wall toughness per damage stage |
| `DamageLevels` (art of the overlay) | 1 | Number of damage stages |

## May it go here?

The cursor puts the middle of the footprint under the mouse. Three checks apply to the player.

**1. Ground.** Every footprint cell must be clear (`PlaceAnywhere` skips this):

- no object, soldier or vehicle on it;
- inside the playable area;
- no overlay, with the wall exceptions below;
- no bridge, now or earlier, and no slope;
- a land type that allows building.

`WaterBound` buildings replace the last two tests with one: the land type must be passable to floating units. They skip the bridge and slope tests.

**2. Proximity.** Somewhere in the ring reaching `Adjacent + 1` cells out from the footprint there must be a `BaseNormal` building of the player's own house. When placing a wall, an own wall cell in that ring also counts. Other buildings cannot be placed off walls.

**3. Shroud.** No footprint cell may be shrouded (see [Shroud and fog of war](Shroud-and-fog-of-war)).

Computer players are not held to the proximity and shroud checks; how they choose a spot is in [Computer base building](Computer-base-building).

A placed building plays its build-up animation before it starts working.

### Building over walls and fences

- A wall segment can be placed on the owner's own **damaged** wall of the same kind (GDI concrete, sandbag and Nod walls), replacing it.
- A wall tower or GDI gate can go on the owner's concrete or sandbag wall; a Nod gate on the owner's Nod wall.
- Laser fence posts and gates can go on the owner's laser fence sections (see [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences)).

## Upgrades

An upgrade is placed onto an own building named by `PowersUpBuilding`. A host with no upgrade yet accepts one; after that it takes more only while it is below its `Upgrades` count. An upgrade with `PowersUpToLevel` set only goes on a host that has none. Installing an upgrade restores the host to full health. The upgrade stops being an object of its own: its power and drain are added to the host, and it can change the host's weapon.

## Pavement

A building that paints ground (pavement) needs only one clear footprint cell. It changes the terrain tile of the clear cells, leaving roads alone, removes smudges under them, and then disappears. It may be placed under shroud.

## Walls

### Placing a line

A wall becomes an overlay with an owner. After placing it, the game looks in the four straight directions for another wall of the same kind and owner within `GuardRange` cells. If one is found and every cell between is clear, the gap is filled. The filled segments cost nothing.

Quirk: for `GAWALL`, `NAWALL` and `GAFSDF` the range is fixed at 5 cells, whatever the file says.

### Joining

Each wall cell shows which of its four straight neighbours it connects to. Concrete and sandbag walls also connect to wall towers and to GDI gates facing the right way; the Nod wall connects to Nod gates.

### Damage

A weapon damages walls only if its warhead has `Wall=yes`, or has `Wood=yes` and the wall's armour is `wood`. A hit moves a wall one damage stage at most:

1. If the damage is at least the overlay's `Strength`, the stage advances. Otherwise it advances with a chance proportional to damage against `Strength`.
2. When a wall with more than two levels reaches its last stage, undamaged neighbours of the same kind are hit as well.
3. The wall is removed when it passes its last stage, or reaches the last stage with nothing connected to it.

Some damaged and unconnected wall pieces have no art of their own; such a piece is removed too.

Removing a wall tower hits the undamaged wall pieces next to it.

### Ownership and selling

A wall placed by a house belongs to it. Walls that are part of a map are given to the house of the nearest building whose country can own walls (`WallOwner`, default yes; multiplayer switches it off for passive countries).

A human player can sell a wall cell with the sell cursor if the building that makes that wall is not unsellable. It gives no money back. See [Repairing, selling and capturing](Repairing-selling-and-capturing).

## Red Alert 2 and Yuri's Revenge

The reTS engine has placement, upgrade and wall code for these games. It has not been checked point by point against the rules above, which describe Tiberian Sun.

## Not covered

- Placement colours of the cursor.
- Firestorm walls (see [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences)).
- The map generator's wall placement.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
