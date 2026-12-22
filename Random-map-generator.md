*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the reTS engine's tests compare ten generated maps' ground and random number position, one preview picture, and the first 3,000 frames of four skirmishes on such maps with the original; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The random map generator turns a small set of settings and a seed number into a skirmish map: a flat diamond with water, cliffs, ramps, starting areas, Tiberium, towns, hills and plants. The same settings and seed give the same map. Settings can be saved to a `.SED` file.

Firestorm adds the mutated climate, veinhole monsters, Tiberium wildlife, ion storms and the passing day.

## Settings

A settings file has one section, `[RandomMap]`.

| Key | Range | Default | Meaning |
| --- | --- | --- | --- |
| `Description` | text | | name |
| `Width`, `Height` | 0 to 3 | 0 | size step |
| `NumPlayers` | 2 to 8 | 2 | starting points |
| `Seed` | dialog: 0 to 65535 | -1 | random seed |
| `Biome` | 0 tundra, 1 taiga, 2 temperate, 3 desert, 4 mutated | 0 | climate (mutated needs Firestorm, else temperate) |
| `Time` | 0 morning, 1 afternoon, 2 dusk, 3 night | 1 | time of day |
| `RegionSize` | 0 to 100 | 0 | size of cliff regions |
| `Ruggedness` | 0 to 100 | 0 | hills |
| `Accessibility` | 0 to 100 | 0 | chance of extra ramps |
| `WaterAmount` | 0 to 100 | 0 | water |
| `Tiberium` | 1 to 100 in the dialog | 0 | amount |
| `TiberiumLayout` | 0 to 100 | 0 | number of extra Tiberium fields |
| `Vegetation` | 0 to 100 | 0 | plants |
| `UrbanPresence` | 0 to 100 | 0 | towns |
| `VeinholeMonsters` | 0 to 5 | 0 | Firestorm |
| `TiberiumWildlife` | 0 to 100 | 0 | Firestorm; the dialog only offers some or none |
| `UseIonStorms`, `UseBlueTiberium`, `UseTransitions` | yes/no | no | Firestorm |

The dialog only offers the wildlife box, so saving from it sets the amount to 30 or 0. It also asks for blue Tiberium whenever Firestorm is on and the Tiberium amount is above 0.

A "surprise me" draw randomises everything except the player count. Blue Tiberium, ion storms and transitions each come up about half the time (ion storms and transitions only with Firestorm), and wildlife is usually on with a random amount.

Climates below temperate use the snow theater, the others temperate (see [Theaters and terrain tiles](Theaters-and-terrain-tiles)). Ambient light is 0.75 in the morning and at dusk, 1.0 in the afternoon and 0.5 at night (see [Lighting and tinting](Lighting-and-tinting)). With transitions, the file `MORNING.INI`, `DAY.INI`, `DUSK.INI` or `NIGHT.INI` supplies triggers; with ion storms, `ION.INI` does (see [Ion storm](Ion-storm)).

## Size

The playable width and height each come from the player count and a size step *s*:

| Players | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Smallest side | 50 | 65 | 75 | 85 | 100 | 120 | 135 |
| Largest side | 100 | 115 | 128 | 140 | 160 | 170 | 175 |

`side = smallest × (1 - f) + largest × f`, with `f = s / 3`, truncated. The whole map is 4 cells wider and 12 cells taller. Ground starts flat at level 4.

The generator has its own random number stream seeded with `Seed`. Some later steps also use the game's own stream (see [Random number generator](Random-number-generator)).

## The order of work

1. Draw a 1 in 4 chance for a waterfall and set the ground level.
2. Water, if `WaterAmount` is not 0.
3. Smooth ice (tundra).
4. Divide the land into regions.
5. Join regions with ramps and bridges.
6. Build cliffs.
7. Pick starting points and clear the start areas.
8. Lamps, veinholes.
9. Tiberium.
10. Towns or hamlets.
11. Hills.
12. Plants and rocks.
13. Vein and Tiberium growth setup, tile cleanup and the radar picture.

After that the starting units are placed (see [Skirmish start](Skirmish-start-and-starting-units)).

## Water

The target number of water cells is

```
trunc(ratio × width × height × WaterAmount × 0.02 + 100)
```

with ratio 0.40 (tundra), 0.35 (taiga and temperate), 0.10 (desert) and 0.30 (mutated); 0 if `WaterAmount` is 0. A river is tried first if the climate is not desert and `WaterAmount` is above 20, then a lake with what is left. Each gets up to 10 tries. Lakes that end up at 75 cells or fewer, or below a quarter of their drawn size, are undone. In the tundra the water is ice. Mutated lakes turn partly into swamp up to 2 times.

## Regions, ramps and bridges

Dry regions larger than about `2 × (0.05 + 0.005 × RegionSize) × width × height` cells are split, so a higher `RegionSize` gives fewer, larger regions. Neighbouring regions of different height get one ramp, or 2 to 3 with a probability set by `Accessibility`. Across water, a low bridge may join two neighbouring land areas that are both at the base height (see [Bridges](Bridges)).

## Starting points

1. Only areas larger than `max(600, 6% of width × height)` cells in the main reachable part of the map are used.
2. Up to `15 × players` candidate spots are collected, each a 10 by 10 area of clear or buildable ground.
3. Points are picked to lie far apart. The total is `trunc(TiberiumLayout / 100 × 10 + players + 3)`; the first `players` become the start waypoints and the rest sites for Tiberium fields.
4. Each start area is given 400 free cells. If any player cannot get them, the starting points are chosen again. Quirk: cells already claimed stay claimed.

## Tiberium

For each spare site the amount is `players × (30 × Tiberium + 2500) / sites` plus a random spread of up to ±100. Each start also gets a field of `500 + 15 × (its average distance to the spare sites, less the smallest such average)`.

Fields are green Tiberium unless blue is allowed; then a site is green 70% of the time and a start field 75%. Green start fields have a Tiberium tree, and 25% of green site fields do. Start areas are left empty. See [Tiberium growth and spread](Tiberium-growth-and-spread).

With wildlife on (Firestorm), beasts appear among `JFISH`, `VISC_SML`, `VISC_LRG` and `DOGGIE`. Quirk: the number is computed from `rand(0, 4) - 2` as an unsigned value, so rolls of 0 or 1 produce a very large number.

## Towns, hills and plants

- **Towns** (not snow): if `UrbanPresence` is above 0, up to 10 tries place towns on paved ground with streets, civilian buildings, people and vehicles.
- **Hamlets** (snow): if `UrbanPresence` is above 0, up to 10 tries place hamlets (at most twice `UrbanPresence`), each with dirt roads and 8 to 12 rural buildings.
- **Hills:** the heights wander randomly; with `Ruggedness` below 2 there are none. Start areas and the ground at cliffs and shores are held.
- **Plants:** forests, rough ground and, depending on climate, grass, sand, rocks, or mold and crystals on mutated land, in proportion to `Vegetation`.

See [Overlays, smudges and terrain objects](Overlays-smudges-and-terrain-objects).

## Extras

- **Lamps:** around each start in a ring at 8 cells: 2 at dusk, 4 at night or with transitions.
- **Veinholes** (temperate theater, not snow): up to the set number, each on a free 5 by 5 area (see [Veins and veinholes](Veins-and-veinholes)).

## Preview

The dialog shows a small picture of the map. The reTS engine draws it once; the original redraws it after several steps of generation.

## Red Alert 2 and Yuri's Revenge

The reTS engine has a separate generator for RA2 and YR with different settings (map types such as archipelago, continent, inland and mountainous, snow or temperate). It makes water, cliffs, ramps, starting points, tech buildings, ore and trees. Waterfalls, hills, ground patches and ore lamps are not implemented, and where it falls short of the original the maps will differ. Other details are not yet confirmed.

## Not covered

- Exact shape of rivers, lakes, cliffs, roads and towns.
- Multiplayer transfer of a random map.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
