*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (terrain, objects, shadows and fog have been compared pixel for pixel with the original; the individual rules on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The game draws 8-bit images onto a 16-bit screen (5 bits red, 6 green, 5 blue). A **blitter** is the routine that copies one row: it turns palette numbers into screen colours and may test **depth**, apply the **alpha** (light) buffer, darken or blend. Which routine runs is chosen from flags given with each shape.

## Choosing a blitter

Pixel value 0 is transparent in most blitters. [SHP](SHP-sprite-format) frames may be plain or run-length compressed; each kind has its own family with the same effects. Flags are looked at in this order:

1. **Remap** (house colours): palette numbers go through a remap table first.
2. **Translucency** 25, 50 or 75%.
3. **Darken** (shadows).
4. **No transparency** (every pixel, including 0, is copied). This only holds without depth testing: with depth read or write the flag picks the ordinary transparent routines.
5. Otherwise a normal transparent copy.

Within each, depth read or read and write, and alpha, pick the variant.

| Effect | Screen pixel becomes |
|---|---|
| Normal | colour from the palette table |
| Darken | old pixel at half brightness (the image colour is ignored) |
| Translucent 25 | three parts new, one part old |
| Translucent 50 | half new, half old |
| Translucent 75 | one part new, three parts old |

The blends shift the channels down and mask them, so they lose the lowest bits. Note that the number is the **transparency**: 75 is the faintest.

## The depth buffer

A 16-bit value per screen pixel of the tactical view. **Smaller is nearer**, and it is cleared to `0xFFFF`. A pixel is drawn only if its depth is **strictly less** than the stored one. Write variants then store it.

The depth of a row starts from the screen position (rows lower on the screen are nearer), plus a height offset given by the caller (negative for higher ground). Some shapes also carry a per-pixel depth image, subtracted as signed bytes, so buildings and bridges can hide things correctly. See [Voxel models](Voxel-models) and [Draw layers](Draw-layers-and-Y-order).

The **gradient** says how depth changes down a shape:

| Gradient | Change per screen row |
|---|---|
| Ground (flat on the floor) | 1 nearer each row |
| 45 degrees | 2 nearer every 3 rows |
| 90 degrees (upright) | 1 farther every 3 rows, anchored at the bottom row |
| 135 degrees | as Ground |

The buffer is a ring: scrolling moves its start and clears only the newly exposed rows and columns.

## The alpha buffer

A second ring of the same size holds a light value per pixel. It is cleared to **127**, which means unchanged; lower is darker. The shroud and fog edges write into it, and so do light images (below).

Alpha blitters combine it with the object's brightness `b` (0 to 2000):

1. `row = min((261 × b) >> 11, 254)`, so normal light (1000) gives 127.
2. `level = min(alpha × row × (L − 1) / 32258, L − 1)`, with `L` the number of brightness levels of the palette.
3. The pixel is taken from that level of the palette's table. See [PAL files](PAL-palette-files) and [Lighting](Lighting-and-tinting).

### Light images (`AlphaImage`)

A type with `AlphaImage=name` gets a second image multiplied into the alpha buffer: `new = min(old × pixel / 127, 255)`. So pixels above 127 brighten and pixels below darken. The image stays where the object was placed on the map, even if the object moves, and goes away with the object.

## Quirks

These belong to particular blitters in the original, and the engine reproduces them:

- The uncompressed house-colour blitter that reads and writes depth with alpha **never moves along the alpha buffer**: a whole row uses the alpha of its first pixel.
- The compressed 25% and 75% translucent blitters that write depth without the alpha buffer do not advance the depth position across transparent runs, so depth is read from the wrong place for the rest of the row.

## The predator effect

A [cloaking](Cloaking-sensors-and-stealth-generators) object in its ripple stages asks for a translucent draw with a distortion offset, derived from its ID (`ID mod 400`; a second term added to the ID is never changed from 0). **The row routines are never given the offset**, so no distortion appears: the object is simply drawn 25% or 50% translucent.

## Red Alert 2 and Yuri's Revenge

The reTS engine draws shapes with palettes, depth and translucency for these games. Their blitters have not been described or confirmed here.

## Not covered

- The exact draw order of a frame: see [Rendering and presentation](Rendering-and-presentation).
- Line, glow and laser drawing.
- How fog and shroud shapes are chosen: see [Shroud and fog of war](Shroud-and-fog-of-war).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
