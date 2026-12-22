*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (terrain lighting, light under bridges and light flashes have been compared pixel for pixel with the original; the individual rules on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The game lights the map **per cell**. Each cell gets a brightness (in thousandths, 1000 is normal) and a red, green and blue tint, built from the map's `[Lighting]` section, the cell's height and nearby lamps. The result selects a tinted palette table. Light flashes and searchlights are drawn on top of the finished picture.

## The scenario's light

`[Lighting]` is read from the map. Values are decimals (1.0 is normal).

| Key | Kept as | Without the key |
|---|---|---|
| `Ambient` | percent | 100 |
| `Red`, `Green`, `Blue` | percent | 100 |
| `Ground` | thousandths | 0 |
| `Level` | thousandths | 0 |
| `IonAmbient`, `IonRed`, `IonGreen`, `IonBlue` | percent | the map's `Ambient`, `Red`, `Green`, `Blue` |
| `IonGround`, `IonLevel` | thousandths | 0 (see quirk) |

**Quirk:** the fallback for the four ground and level keys is computed with whole-number division, so it is 0 even though the game's built-in starting values are not. Percentages are cut off, not rounded, so `Red=1.05` is stored as 104.

## Light of one cell

1. `brightness = 1000 × ambient / 100`, and each tint `= 1000 × tint / 100`.
2. For each lamp with `distance <= visibility` (both in leptons, on the flat):
   `share = (1000 × visibility − 1000 × distance) / visibility`, then add `share × lamp value / 1000` to the brightness (from its intensity) and to each tint.
3. `brightness += height × Level − Ground`. A second value for bridge decks uses `height + 4`.
4. **Normalise the tint** so its largest channel is 1000: `scale = largest × 65536 / 1000`, each channel times 65536 is divided by it, and the brightness is multiplied by `scale / 65536`. The result is capped at 2000. A tint whose scale is below 66 gives brightness 0.

The normalised brightness is what the terrain is drawn with (the bridge deck value is scaled the same way). A second copy of the brightness from step 3, **not** multiplied by the scale and held between 0 and 2000, is what buildings and units standing on the cell are drawn with.

During an ion storm the ion ground and level values are used.

Example: brightness 1000 with tint (500, 250, 100) becomes brightness 500 with tint (1000, 500, 200).

Because of the order of the arithmetic, a channel that ties with a dominant red channel can come out as 999 instead of 1000.

The tint is then rounded by the detail setting, so neighbouring cells can share a table:

| Detail level | Low bits cleared | Then adds |
|---|---|---|
| 0 | 6 | value / 16 |
| 1 | 5 | value / 32 |
| 2 | 4 | value / 64 |
| higher | none | nothing |

## Lamps

A building type with a non-zero `LightIntensity` carries a light source at its centre.

| Key (rules, building) | Default | Meaning |
|---|---|---|
| `LightVisibility` | 5000 | Reach in leptons |
| `LightIntensity` | 0 | Brightness added at the centre (1.0 is normal light); may be negative |
| `LightRedTint`, `LightGreenTint`, `LightBlueTint` | 1000.0 | Tint added at the centre |

**Quirk:** the tint default is one thousand times normal. A lamp without tint keys swamps the tint, and the 32-bit multiplication that folds it back into the terrain brightness overflows, so the ground near the lamp comes out erratically bright or black. Give a lamp all three tint keys. These values also fall back through whole-number division when a type is read a second time without the key.

The art key `ExtraLight` of a building adds brightness (thousandths) to the building's own picture.

## Changing ambient light

When the wanted ambient light differs from the current one, it moves by `AmbientChangeStep` (default 0.1, 10 points) every `AmbientChangeRate` minutes (default 0.2, 180 frames). Both keys are read from `[AudioVisual]`; a rate of 0 stops the change. Ambient light trigger events are checked after each step. An [ion storm](Ion-storm) sets the wanted value to `IonAmbient` and applies the ion tint to the ground and house colours.

## Objects

Soldiers, vehicles and aircraft are drawn with their cell's brightness plus `ExtraInfantryLight`, `ExtraUnitLight` or `ExtraAircraftLight` from `[AudioVisual]` (default 0). A soldier or ground vehicle that is not on a bridge loses 500 where the cell is shadowed by a cliff.

**Quirk:** every rules file with an `[AudioVisual]` section re-reads these. If a later file has the section but not the keys, a fraction below 1.0 falls back to 0. This can lose the bonus when an expansion rules file has that section.

[Voxel models](Voxel-models) have their own normal-based lighting. How a brightness value picks a palette table is described in [PAL files](PAL-palette-files).

## Light flashes

A hit by a warhead with `Bright=yes` leaves a flash. Its size is `damage / 4`, held between 21 and 63. The flash is a flat ellipse, 255 by 127 pixels, brightest in the middle, that grows and fades over about ten frames. Each covered pixel channel becomes `c + c × amount / 256`, capped at 255, so it brightens what is there and leaves black black.

## Searchlights

A building with `HasSpotlight=yes` has a moving pool of light. It can **sweep** (the starting mode; every other tower sweeps the other way), **circle** the tower, or **follow** an enemy within the movement radius. A sweeping light on a powered tower with a tag springs the "enemy in spotlight" events when a hostile soldier or vehicle is in the pool.

| `[General]` key | Default |
|---|---|
| `SpotlightMovementRadius` | 2000 |
| `SpotlightLocationRadius` | 1000 |
| `SpotlightSpeed` | 0.05 (radians per frame) |
| `SpotlightAcceleration` | 0.005 |
| `SpotlightAngle` | 20 (used as radians, not converted) |
| `SpotlightRadius` | 175 |

The detection radius grows with distance from the tower: `floor(stage × 7.4667) + SpotlightRadius`, where `stage` is how far the pool is beyond the location radius, in tenths of the remaining range.

## Red Alert 2 and Yuri's Revenge

The reTS engine lights cells and reads lamps for these games along the same lines, but their rules differ and are not described or confirmed here.

## Not covered

- When a lamp is switched off (power, damage, selling) in detail.
- Trigger actions that change the light.
- Laser and weapon lighting effects.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
