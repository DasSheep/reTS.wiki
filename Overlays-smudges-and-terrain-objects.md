*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the drawn overlays, smudges and terrain objects have been compared pixel for pixel with the original; the individual rules on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Three kinds of map clutter sit on top of the terrain tiles. An **overlay** is a single number per cell (Tiberium, walls, bridges, rocks, veins, crates). A **smudge** is a flat scorch mark or crater recorded on the cells it covers. A **terrain object** is a real object standing on the map, such as a tree or a Tiberium blossom tree, with strength, occupation and animation.

## Overlays

Each cell holds an overlay type number and one byte of **overlay data**, whose meaning depends on the type (usually the shape frame). The number is the position in `[OverlayTypes]`, so the order of that list matters. The engine also names some positions by number, for example some walls (0 to 3, 22, 26), the high bridges (24, 25, 59, 60), the low bridge pieces (74 to 99, ends 122 to 125), the veins (126) and the veinhole (167 and its dummy 178).

Maps store overlays in `[OverlayPack]` and `[OverlayDataPack]`; see [Map packs](Map-compression-and-pack-sections).

### Placing from a map

- A type with no shape image and no `CellAnim` is skipped.
- Crates are skipped outside campaign games.
- Cells outside the radar area get nothing.
- A cell with a ramp type above 4 takes no overlay (the veinhole's dummy cells excepted).
- A veinhole fills the eight neighbours with the dummy type.
- `OverlayDataPack` is applied after all types are placed.

During play, a new overlay is refused on top of an existing one that has `Overrides=yes`, and most types also need the cell to be clear for tracked movement.

### Overlay type keys

| Key | Where | Default | Effect |
|---|---|---|---|
| `Land` | rules | `Clear` | LandType the cell takes |
| `Strength` | rules | 1 | Damage points |
| `Wall` | rules | no | Behaves as a wall |
| `High` | rules | no | High overlay |
| `Tiberium` | rules | no | Tiberium; armour becomes wood and a `Clear` land becomes `Tiberium` |
| `Crate`, `CrateTrigger` | rules | no | Crate behaviour |
| `Explodes` | rules | no | Explodes |
| `Overrides` | rules | no | Cannot be overwritten in play |
| `CellAnim` | rules | none | Animation created with the overlay, one and a half cells further in X and Y |
| `NoUseTileLandType` | rules | yes | The overlay's `Land` replaces the tile's |
| `IsVeinholeMonster`, `IsVeins` | rules | no | Vein system |
| `ChainReaction` | rules | no | Takes part in chain reactions |
| `DrawFlat` | rules | yes | Drawn with the ground's depth gradient |
| `IsARock` | rules | no | Rock; affects drawing depth |
| `DamageLevels` | art | 1 | Number of damage stages |
| `DemandLoad` | art | no | Load the image on first use |

### Drawing

Overlay images are [SHP](SHP-sprite-format) files. The second half of the frames are the shadows, drawn darkening.

- Tiberium, walls, veins and crates sit 12 pixels higher than the cell; railroad 1 pixel more, veins 1 pixel more again.
- Tiberium picks its image from its kind's block of overlay types by `(X × Y) mod Variety`, with separate blocks on the four simple ramps, and is coloured by the kind's colour scheme. It is drawn at normal brightness, so the map lighting does not darken it.
- Walls and veins use the **player's** colour scheme; other overlays use the lighting of their cell.
- On a bridge deck, the two full frames (0 and 9) get a variation of 0 to 3 from the cell position, so a long span does not repeat.

Related pages: [Tiberium growth and spread](Tiberium-growth-and-spread), [Veins and veinholes](Veins-and-veinholes), [Building placement and walls](Building-placement-and-walls), [Bridges](Bridges), [Crates](Crates).

## Smudges

Types are listed in `[SmudgeTypes]`. A map's `[Smudge]` section holds entries `n=TYPE,x,y[,flag]`; a non-zero fourth field skips the entry. Smudges from a map are placed without any fit check.

| Key | Default | Effect |
|---|---|---|
| `Crater` | no | Member of the crater pool |
| `Burn` | no | Member of the scorch pool |
| `Width`, `Height` | 1 | Size in cells |

### Which smudge an explosion leaves

The request carries the size of the explosion's largest frame and a "large" flag.

1. Collect the types of the wanted pool that **fit** at the cell.
2. From those, take a preferred list. Large request: types bigger than 1 cell in both directions. Otherwise: 1 by 1 types, plus any type if the frame is wider than 48 and taller than 40 pixels.
3. Pick uniformly from the preferred list, or from all fitting types if it is empty, using the game random generator (a list of one draws nothing). If nothing fits, nothing happens.
4. The chosen smudge is placed only if it still fits.

A smudge **fits** if every covered cell is flat, has no smudge and no overlay, is on a morphable tile and, unless the request is large, has no building. Only the origin cell is tested for being on the radar. Cells off the map are written to the shared off-map cell, which then blocks later large craters that reach off the map.

Each covered cell records the type and its piece number (row by row). The whole image is drawn from every covered cell, shifted back to the origin, using the cell's lighting.

## Terrain objects

Types are listed in `[TerrainTypes]`. A map's `[Terrain]` section holds `cell=TYPE`, where the key is `y × 1000 + x` for `NewINIFormat` 4 and above, `y × 128 + x` before.

| Key | Default | Effect |
|---|---|---|
| `Strength` | `[General] TreeStrength` (25) | Hit points |
| `Armor` | wood | Armour class |
| `Immune` | no | Cannot be damaged |
| `TemperateOccupationBits`, `SnowOccupationBits` | 7 | Which of the three infantry spots are blocked (bits 1, 2, 4); the temperate value is used in temperate maps, the snow value otherwise |
| `SpawnsTiberium` | no | Blossom tree; clears the cell's overlay when placed |
| `TiberiumToSpawn` | 0 | Tiberium kind it stands for |
| `IsAnimated` | no | Uses the animation below |
| `AnimationRate` | 0 | Frames per stage |
| `AnimationProbability` | 0 | Chance per frame to start |
| `WaterBound` | no | Placed on water |
| `IsFlammable` | no | Read, but no use of it was found |
| `IsVeinhole` | no | Veinhole marker; no logic of its own, but can be targeted |
| `YDrawFudge` | 0 | Vertical drawing offset in pixels |
| `Foundation` (art) | 1x1 | Cells covered |

### Damage and fire

- Only a warhead with `Wood=yes` hurts a terrain object, and `Immune=yes` blocks it. See [Damage pipeline](Damage-pipeline).
- A warhead with `Sparky=yes` that does damage sets it alight, if it has wood armour, is not a blossom tree and is not already burning. One of the two `TreeFire` animations is picked by one random draw.
- While burning, each frame there is a 1 in 100 chance that the object tries its eight neighbours; each unlit tree catches with probability `TreeFlammability` (default 0.1).
- At zero strength the object is removed at once. A blossom tree first explodes with 100 damage from the `C4Warhead`, followed by a chain reaction.

### Blossom trees

When an animated type is idle, a random fraction below `AnimationProbability` starts its animation. A blossom tree that reaches the middle frame of its image stops, goes back to frame 0 and spreads Tiberium next to it.

### Drawing

Frame 0 is the normal picture; a non-animated object below 2 strength shows frame 1. The second half of the frames are shadows. Blossom trees are drawn 16 pixels higher in the Tiberium colours.

## Red Alert 2 and Yuri's Revenge

The reTS engine reads overlay, smudge and terrain types for both, places them from maps, draws them and animates blossom trees. The overlay numbering differs in places (for example the rail bridges). Other rules on this page are not yet confirmed for these games, and nothing has been compared with the original.

## Not covered

- Wall damage and joining, bridge destruction, crate contents.
- What `High` and `ChainReaction` change in detail.
- The veinhole creature.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
