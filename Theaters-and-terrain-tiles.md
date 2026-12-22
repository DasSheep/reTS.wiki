*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (terrain drawn by the engine has been compared pixel for pixel with the original on whole temperate, snow and Firestorm maps; the individual rules on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A theater is the climate of a map. It picks the art archives, the terrain palette, the file name endings and the control file that lists the **tile sets**. Each map cell points to one tile type and one **sub-tile** inside it. The tile file for that type holds a 48 by 24 pixel diamond per sub-tile, plus height, ground kind, slope and depth data. The engine also swaps edge tiles in and out so that rough, sand, green and paved ground blend into their surroundings.

## Theaters

Tiberian Sun and Firestorm have two theaters. A map names one in `Theater=` under `[Map]`.

| Theater | Control file | Tile art archive | File ending | Marble-madness ending | Building art letter |
|---|---|---|---|---|---|
| `TEMPERATE` | `TEMPERAT.INI` | `ISOTEMP.MIX` | `.TEM` | `.MMT` | `T` |
| `SNOW` | `SNOW.INI` | `ISOSNOW.MIX` | `.SNO` | `.MMS` | `A` |

For each theater the game mounts three archives named after the theater: its data archive (`TEMPERAT.MIX`), its short archive (`TEM.MIX`) and its tile art archive (`ISOTEMP.MIX`). It reads the terrain palette `ISOTEM.PAL` or `ISOSNO.PAL` (six-bit values shifted left by two, see [PAL palettes](PAL-palette-files)) and the unit palette `UNITTEM.PAL` or `UNITSNO.PAL`.

Art files follow the theater in two ways:

- An art entry with `Theater=yes` uses the theater ending instead of `.SHP`.
- An art entry with `NewTheater=yes` has the **second letter** of the file name replaced by `T` or `A`, but only if the name starts with `GA`, `NA`, `GT`, `NT`, `CA` or `CT`.

The snow theater also changes gameplay: trees and rocks use their snow occupation bits (see [Overlays, smudges and terrain objects](Overlays-smudges-and-terrain-objects)), and ice can crack and regrow.

## The control file

The control file has a `[General]` section and numbered sections `[TileSet0000]`, `[TileSet0001]` and so on. Reading stops at the first number whose section has no `TilesInSet`.

### `[General]`

Each key holds a **tile set number**. The engine turns it into the index of that set's first tile type. A missing key means the theater has no such set.

| Group | Keys |
|---|---|
| Ground | `ClearTile`, `RoughTile`, `SandTile`, `GreenTile`, `PaveTile`, `MiscPaveTile`, `CrystalTile`, `SwampTile`, `BlueMoldTile`, `BlackTile`, `HeightBase`, `RoughGround`, `Rocks` |
| Edge pieces | `ClearToRoughLat`, `ClearToSandLat`, `ClearToGreenLat`, `ClearToPaveLat`, `ClearToCrystalLat`, `WaterToSwampLat`, `ClearToBlueMoldLat` |
| Slopes | `RampBase`, `RampSmooth`, `MMRampBase`, `SlopeSetPieces`, `SlopeSetPieces2`, `MonorailSlopes`, `CliffRamps`, `PavedRoadSlopes`, `DirtRoadSlopes` |
| Cliffs and water | `CliffSet`, `ShorePieces`, `WaterSet`, `DestroyableCliffs`, `WaterCaves`, `WaterCliffs`, `CrystalCliff`, `WaterfallEast`, `WaterfallWest`, `WaterfallNorth`, `WaterfallSouth` |
| Ice | `Ice1Set`, `Ice2Set`, `Ice3Set`, `IceShoreSet` |
| Roads, bridges, tunnels | `PavedRoads`, `PavedRoadEnds`, `Medians`, `DirtRoadJunction`, `DirtRoadCurve`, `DirtRoadStraight`, `BridgeSet`, `TrainBridgeSet`, `Tunnels`, `TrackTunnels`, `DirtTunnels`, `DirtTrackTunnels` |

`BridgeTopLeft1`, `BridgeTopLeft2`, `BridgeTopRight1`, `BridgeTopRight2`, `BridgeBottomLeft1`, `BridgeBottomLeft2`, `BridgeBottomRight1`, `BridgeBottomRight2`, `BridgeMiddle1` and `BridgeMiddle2` are also read from this section.

### `[TileSetNNNN]`

| Key | Default | Effect |
|---|---|---|
| `TilesInSet` | none | Number of tiles in the set |
| `LastTilesInSet` | absent | Size the set had in older maps (see below) |
| `SetName` | `No Name` | Name, and the section that holds tile animations |
| `FileName` | `TILE` | Stem of the tile file names |
| `MarbleMadness`, `NonMarbleMadness` | none | Set numbers of the alternate look of this set |
| `Morphable` | no | Terrain may be deformed on these tiles |
| `AllowToPlace` | yes | Editor and builder flag |
| `AllowBurrowing` | yes | Burrowing units may surface or dig here |
| `AllowTiberium` | no | Tiberium may grow here |
| `RequiredForRMG` | no | Keep the art loaded for random maps |
| `ToSnowTheater`, `ToTemperateTheater` | none | Counterpart set in the other theater |
| `ShadowCaster` | no | The set casts shadows onto the ground in front. Use it on at most five sets: the original does not check, the reTS engine ignores further ones |
| `ShadowTiles` | 0 | Tiles are marked as shadow casters only if this is not 0 |

### File names and variations

Tile `n` of a set (counting from 1) is `FileName` plus `n` as two digits, for example `clear01.tem`. Further **variations** of the same tile add a letter: `clear01a.tem`, `clear01b.tem`. Letters are tried in order until one is missing. If a file is not found with the theater ending, the `.MMT` or `.MMS` name is tried, unless `NonMarbleMadness=0`.

### Inserted tiles

When a set has `LastTilesInSet` different from `TilesInSet`, maps that were saved with the smaller set still load. Each such set records an insert point (the old running tile count at the end of that set) and a size difference. A tile index read from a map is raised by the difference of every insert point that is not above the **original** index.

## The tile file format

All numbers are little-endian. The file starts with a 16-byte header and a table of record offsets.

| Offset | Size | Field |
|---:|---:|---|
| 0 | 4 | Width of the tile in cells |
| 4 | 4 | Height of the tile in cells |
| 8 | 4 | Diamond width in pixels |
| 12 | 4 | Diamond height in pixels |
| 16 | 4 × (w × h) | One offset per sub-tile, from the start of the file; 0 = no sub-tile |

The original game reads the two cell dimensions as single bytes when it loads a file, so they are limited to 255. Each sub-tile record is **52 bytes**, followed by its pixels.

| Offset | Size | Field |
|---:|---:|---|
| 0 | 4 | X position of the sub-tile inside the tile, pixels |
| 4 | 4 | Y position |
| 8 | 4 | Extra image offset, from the start of this record |
| 12 | 4 | Depth data offset, from the start of this record |
| 16 | 4 | Extra image depth data offset, from the start of this record |
| 20 | 4 | Extra image X |
| 24 | 4 | Extra image Y |
| 28 | 4 | Extra image width |
| 32 | 4 | Extra image height |
| 36 | 4 | Flags: bit 0 has extra image, bit 1 has depth data, bit 2 randomised variation |
| 40 | 1 | Height levels this sub-tile raises its cell |
| 41 | 1 | Ground kind, 0 to 15 (signed) |
| 42 | 1 | Ramp type (signed, 0 = flat) |
| 43 | 3 | Radar colour, low (RGB) |
| 46 | 3 | Radar colour, high (RGB) |
| 49 | 3 | Padding |

The ground kind goes through a fixed table to the cell's LandType; see [Map and cell grid](Map-and-cell-grid#landtype).

### Pixels

Directly after the record come the diamond's palette indices, **576 bytes** for a 48 by 24 tile, stored row by row without the empty corners. Row `r` (counting from 0) has a width of `4 × (r + 1)` pixels for rows 0 to 11 and `4 × (23 − r)` pixels for rows 12 to 23, so the last row is empty. Each row is centred: it starts at column `(48 − width) / 2`.

Depth data, when present, has the same 576-byte layout. The **extra image** (a cliff face or anything that stands above the diamond) is a plain rectangle of `width × height` indices where 0 is transparent. It is placed at `(extra X − X, extra Y − Y)` relative to the diamond, and has its own depth rectangle. See [Blitting, depth and alpha](Blitting-depth-and-alpha).

## Which variation a cell shows

1. A cell without a tile draws the clear tile.
2. If the sub-tile is flagged randomised, the variation is 1 for a damaged bridge cell and 0 otherwise.
3. Otherwise the variation comes from a fixed pattern on the cell position. For a sub-tile other than number 0, the position of the tile's origin is used, divided by the tile's size in cells, so those sub-tiles agree with each other. Sub-tile 0 uses its own cell position without that step, so on a multi-cell tile it can show a different variation from the rest (a quirk of the original).
   - With 4 variations or fewer: the sequence `0 1 2 3 3 2 1 0 2 3 0 1 1 0 3 2`, indexed by `(X & 3) + 4 × (Y & 3)`.
   - With more: an 8 by 8 table of values 0 to 7, indexed by `(X & 7) + 8 × (Y & 7)`. The table is drawn once from the cosmetic random generator, redrawing a value that equals one of its eight neighbours already filled (indices wrap around the table).

The chosen number wraps by the number of variations that exist.

## Edge joining (LAT)

When a cell's attributes are recalculated, the game replaces its tile with the edge piece that matches its four neighbours. This runs for one family after another, in this order: rough, sand, green, pavement, crystal, swamp, blue mould. It applies only if the cell's tile is the family's plain tile or one of its 16 edge pieces.

The four neighbours are taken north, east, south, west. Each neighbour that is **not** the same ground sets a bit: north 1, east 2, south 4, west 8. If the sum is 0 the cell takes the plain tile, otherwise the tile at `first edge piece + sum`.

```
edge index = 1*N + 2*E + 4*S + 8*W     (1 where the neighbour differs)
```

Example: a pavement cell with pavement to the north and west only has east and south open, so the sum is 2 + 4 = 6 and it becomes the seventh tile (index 6) of `ClearToPaveLat`.

What counts as the same ground, besides the family's plain tile and edge pieces:

| Family | Also joins |
|---|---|
| Pavement | the first 14 tiles of `MiscPaveTile`, 14 of `Medians`, 8 of `PavedRoads` |
| Crystal | `CrystalCliff` pieces on their crystal half: piece 0 with sub-tiles 0 and 1, piece 1 with sub-tiles 2 and up, piece 4 with even sub-tiles, piece 5 with odd ones |
| Swamp | the ten tile indices from `SwampTile` to `SwampTile + 9`; the plain-tile rule is replaced by this range |

A map edge neighbour is the shared off-map cell (see [Map and cell grid](Map-and-cell-grid)).

### Slope smoothing

The last step handles ramp tiles (the four tiles from `RampBase` and the twelve from `RampSmooth`). For a cell with ramp type 1 to 4, the game looks at the two neighbours along the slope's axis. Each flat neighbour sets a bit: 1 for the first, 2 for the second.

| Ramp type | First (bit 1) | Second (bit 2) | Smoothed tile |
|---|---|---|---|
| 1 | west | east | `RampSmooth + open − 1` |
| 2 | north | south | `RampSmooth + 2 + open` |
| 3 | east | west | `RampSmooth + 5 + open` |
| 4 | south | north | `RampSmooth + 8 + open` |

With no flat neighbour the cell takes `RampBase + ramp − 1`.

## Tiles that bring animations

The section named by `SetName` may hold `Tile01Anim`, `Tile02Anim` and so on, with `Tile01XOffset`, `Tile01YOffset`, `Tile01AttachesTo` (sub-tile number) and `Tile01ZAdjust`. When the matching cell is set up, the [animation](Animations) is created once at that offset and attached to the cell.

## Ice in the snow theater

After loading, the original game changes the ground kind of the first sub-tile of tiles 17 to 63 in each of `Ice1Set`, `Ice2Set` and `Ice3Set` to **water**. The change is made to the art in memory before unused art is released. A tile that was released and is read again later comes back as ice. The reTS engine keeps this behaviour.

## Red Alert 2 and Yuri's Revenge

Red Alert 2 has three theaters (`TEMPERATE`, `SNOW`, `URBAN`); Yuri's Revenge adds `DESERT`, `NEWURBAN` and `LUNAR`.

| Theater | Control file stem | Ending | Letter |
|---|---|---|---|
| Temperate | `TEMPERAT` | `.TEM` | `T` |
| Snow | `SNOW` | `.SNO` | `A` |
| Urban | `URBAN` | `.URB` | `U` |
| Desert | `DESERT` | `.DES` | `D` |
| New urban | `URBANN` | `.UBN` | `N` |
| Lunar | `LUNAR` | `.LUN` | `L` |

Yuri's Revenge looks for control files with an `MD` suffix. The tile record layout is the same, the diamond is 60 by 30 pixels (900 bytes), and the reTS engine reads these files. Edge joining covers rough, sand, green and pavement plus slope smoothing; green ground also joins the shore pieces and water bridges, and paved roads cover 21 tiles. Theater selection, tile loading and edge joining are implemented; no comparison with the original is claimed.

## Not covered

- How cliff and slope shadows are chosen from `C_SHADOW.SHP`.
- The marble-madness switch and the editor-only keys.
- Which art the snow and temperate counterpart keys are used by.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
