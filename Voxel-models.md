*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (vehicles, aircraft, turrets and voxel guns drawn by the engine have been compared pixel for pixel with the original; the individual formulas on this page have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Vehicles and aircraft with `Voxel=yes` in art are not sprites. Each is a box of coloured 3D points (a **VXL** file) with a per-frame placement matrix for each part (an **HVA** file). The game turns the model to the object's facing and slope, lights each voxel from a table of surface normals, draws it into a small 8-bit buffer, and copies that to the screen in the owner's colours.

## Files that make up a model

`Image` in art names the base file.

| Files | Piece | Loaded for |
|---|---|---|
| `NAME.VXL` + `NAME.HVA` | Body | Every voxel type |
| `NAMETUR.VXL` + `.HVA` | Turret | Vehicles with a turret (also sprite vehicles) and other voxel types such as aircraft, if the file exists |
| `NAMEBARL.VXL` + `.HVA` | Barrel | As for the turret |
| `NAMEW.VXL` + `.HVA` | Second image | The vehicle whose INI name is `APC`, when it has no turret; drawn instead of the body when it is on water |

The body must exist. Every VXL that is present needs a readable HVA. For a voxel type, if the body is missing or any of these files fails to load, the game drops the body and turret pieces and the type has no voxel body.

Art keys used here: `Voxel`, `TurretOffset` (default 0) and `ShadowIndex` (default 0).

## The VXL file

Little-endian. The order is: header, palettes, part headers, body data, part records.

### Header (32 bytes)

| Offset | Size | Field |
|---:|---:|---|
| 0 | 16 | Name |
| 16 | 4 | Number of palettes |
| 20 | 4 | Number of part headers (L) |
| 24 | 4 | Number of part records (R) |
| 28 | 4 | Size of the body data in bytes |

Then, per palette, **770 bytes**: first and last house-colour index (1 byte each) and 256 RGB triples. Units are not drawn with this palette; they use `VOXELS.VPL`.

### Part header (28 bytes, L times)

| Offset | Size | Field |
|---:|---:|---|
| 0 | 16 | Part name |
| 16 | 4 | Index of the part's first record |
| 20 | 4 | Unused |
| 24 | 1 | Unused |
| 25 | 3 | Padding |

### Body data

One block of the size given in the header, holding the span tables and voxel spans of all parts.

### Part record (92 bytes, R times)

| Offset | Size | Field |
|---:|---:|---|
| 0 | 4 | Offset of the span start table in the body |
| 4 | 4 | Offset of the span end table in the body |
| 8 | 4 | Offset of the span data in the body |
| 12 | 4 | Scale (float) |
| 16 | 48 | Transform, 3 rows of 4 floats (not used for drawing) |
| 64 | 12 | Bounds minimum (3 floats) |
| 76 | 12 | Bounds maximum (3 floats) |
| 88 | 1 | Size X in voxels |
| 89 | 1 | Size Y |
| 90 | 1 | Size Z |
| 91 | 1 | Normal table number, 1 to 4; 0 = unlit |

The bounds give the eight corners of the part's box. The size of one voxel along an axis is the box edge divided by the voxel count.

### Spans

Each table has `size X × size Y` 32-bit entries, one per vertical column, indexed `x + size X × y`. An entry is an offset from the part's span data; all bits set (-1) marks an empty column. The start table points at the first byte of a column, the end table at its last byte, so a column can be walked from either end.

A column is a series of runs until `size Z` voxels are accounted for:

| Bytes | Meaning |
|---|---|
| 1 | Empty voxels to skip |
| 1 | Number of voxels `n` |
| `n × 2` | Colour index and normal index per voxel (`n × 1`, colour only, when the normal table number is 0) |
| 1 | `n` again |

## The HVA file

| Offset | Size | Field |
|---:|---:|---|
| 0 | 16 | Name |
| 16 | 4 | Frame count F |
| 20 | 4 | Part count P |
| 24 | 16 × P | Part names (skipped) |
| 24 + 16P | 48 × P × F | Matrices: all parts of frame 0, then all parts of frame 1, and so on |

Each matrix is 3 rows of 4 floats; the fourth column is the translation. At load the translation column is multiplied by the **scale of the first part** of the VXL. A frame number wraps by the frame count.

## VOXELS.VPL

This file holds the shading table shared by all voxel objects.

| Offset | Size | Field |
|---:|---:|---|
| 0 | 4 | First house-colour index |
| 4 | 4 | Last house-colour index |
| 8 | 4 | Number of shade steps N |
| 12 | 4 | Unused |
| 16 | 768 | Palette |
| 784 | N × 256 | Shade table: `[step][colour]` gives the output colour index |

## Normals and lighting

There are four fixed normal tables, built into the game, with **16, 36, 64 and 245** unit vectors for table numbers 1 to 4. Before drawing an object, the game builds a 256-entry lookup from normal index to shade step:

```
step(i) = trunc( max(0, normal_i · L) × 16 )
```

`L` is the light direction turned into the object's own frame. Entries 253, 254 and 255 are set to 16. Step 16 is neutral; with unit vectors, the Tiberian Sun formula gives 0 to 16. The table of the body's **first part** is used for the whole object, and the light is computed without the HVA part matrices. Then:

```
pixel = VPL[step][colour]
```

The light starts as the direction (−1, 0, 0) tilted 45 degrees about the Y axis. The game's value of pi here is 3.1415.

The resulting index goes through the owner's colour scheme and the light level of the object, the same way sprite pixels do (see [PAL palettes](PAL-palette-files) and [Lighting and tinting](Lighting-and-tinting)).

## Placing and drawing

1. The **body matrix** comes from the locomotor: the slope matrix of the cell times a turn to the facing (32 steps). Tracked and wheeled vehicles blend between slopes over 3 frames and tip when rocking; flyers add bank and pitch. See the movement pages, for example [Drive and hover locomotors](Drive-and-hover-locomotors).
2. The **view** is fixed: turn −45 degrees about Z, then tilt −60 degrees about X.
3. Each part's matrix for the current HVA frame is applied after the body matrix.
4. For a moving vehicle the body frame is `(frames walked / 2) mod frame count`.
5. The eight box corners of every part are projected. The corner farthest from the viewer selects the walk order, so voxels are drawn from far to near. Parts are sorted by their nearest depth and drawn farthest first. No depth buffer is used inside the model.
6. Lit voxels are written **two pixels wide** to close gaps.
7. The result is rendered in a **256 by 256** 8-bit buffer, then copied to the view with the object's depth and light. The original caches rendered bodies; the reTS engine redraws them.

### Turret and barrel

For a turreted vehicle the game first moves the body matrix forward by `TurretOffset / 8` (integer division), turns it by the difference between turret and body facing, and moves it back 2 units while recoiling. The barrel pitches about a point taken from the weapon's `FireFLH` divided by 8. The barrel is drawn **over** the turret only when the turret faces one of the two quarters towards the viewer (facing quadrant 1 or 2), otherwise under it. Body, turret and barrel are composed in one 8-bit picture before reaching the screen.

While walking frames advance, the turret and barrel get a vertical nudge: 0 for frames 0, 7 and 15; −1 pixel for 1, 6, 8 and 14; −2 pixels for the rest.

### Shadows

The shadow uses **one part only**, the one numbered `ShadowIndex`, at HVA frame 0. Its bottom corners are flattened onto the ground, offset along the light, and every column that holds any voxel darkens the screen. Objects that are not fully uncloaked cast none, and a flashing object loses its shadow on alternate phases of the flash.

### A slope quirk

Both sets of slope matrices use two tilt angles the wrong way round. Ramps 1 to 4 (rising along a cell axis) are tilted by about 29.3 degrees and ramps 5 to 12 (corners) by about 21.3 degrees; ramps 13 to 16 use the larger angle. Ramps 0 and 17 to 20 are flat. The reTS engine keeps this.

## Red Alert 2 and Yuri's Revenge

The reTS engine loads and draws vehicle voxels for both, using the same file formats, the same four normal tables and a picture cache. Lighting adds a **specular term**, with `h` the normalised halfway vector between the light and the view direction:

```
s = max(0, (n·h) / (3 − 3 (n·h) + (n·h)))
step = trunc( (max(0, n·L) + s) × 16 )
```

Those games also add indexed turrets and barrels. The rest of their piece selection and placement is not yet confirmed here, and nothing has been compared with the original.

## Not covered

- Voxel debris and voxel projectiles beyond the shared format.
- Sinking, submerged and disguised drawing.
- Building turrets and barrels that use voxels (their offsets have their own keys).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
