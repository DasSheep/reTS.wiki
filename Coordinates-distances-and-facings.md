*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The world is a grid of square cells, and positions inside it are measured in **leptons**, 256 to a cell, with a height axis in the same unit. Directions are 16-bit binary angles. Distances and angles come from lookup tables that are slightly inaccurate, and several results depend on that. An engine that uses the ordinary maths library will drift.

## Units

| Quantity | Value |
|---|---|
| Cell side | 256 leptons |
| Cell diagonal | 362.0386657714844 leptons (table square root) |
| Map array | 512 by 512 cells |
| One height level | 104 leptons |
| Bridge deck above its cell | 4 levels, 416 leptons |
| Frames | 15 to a second in rule values, 900 to a minute |

A level is derived as `tan(30 degrees) * cell diagonal / 2`, truncated to 104.

## Cells and positions

A **cell** is a pair of signed 16-bit numbers (X east, Y south). Its index in the map array is `X + Y * 512`. A **position** is three 32-bit integers (X, Y, Z) in leptons.

| Conversion | Rule |
|---|---|
| Cell to position | the cell centre: `X * 256 + 128`, `Y * 256 + 128`, with a given height (0 if none) |
| Position to cell | `X / 256`, `Y / 256`, dividing toward zero |
| Snap to cell centre | clears the low 8 bits of X and Y and adds 128; height unchanged |
| Cell corner | `(X / 256) * 256`, dividing toward zero |

Snapping masks bits and the other two divide, so they disagree for negative coordinates: an X of -10 is in cell 0, but snaps to -128.

The eight neighbour directions are numbered clockwise from north:

| Number | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Direction | N | NE | E | SE | S | SW | W | NW |
| Cell step | 0,-1 | 1,-1 | 1,0 | 1,1 | 0,1 | -1,1 | -1,0 | -1,-1 |

## Ground height

The height of the ground at a position is `level * 104` for the cell, plus a ramp term if the cell is sloped. Let `fx` and `fy` be the low 8 bits of X and Y, and `s = 104 / 256`. The ramp term is clamped to the range 0 to the maximum shown, added, and the sum truncated.

| Ramp type | Term | Maximum |
|---|---|---|
| 1, 2 | `fx*s`, `fy*s` | 104 |
| 3, 4 | `104 - fx*s`, `104 - fy*s` | 104 |
| 5 | `(fx+fy)*s - 104` | 104 |
| 6 | `(fy-fx)*s` | 104 |
| 7 | `104 - (fx+fy)*s` | 104 |
| 8 | `(fx-fy)*s` | 104 |
| 9, 13 | `(fx+fy)*s` | 104 (9), 208 (13) |
| 10, 14 | `104 + (fy-fx)*s` | 104 (10), 208 (14) |
| 11, 15 | `208 - (fx+fy)*s` | 104 (11), 208 (15) |
| 12, 16 | `104 + (fx-fy)*s` | 104 (12), 208 (16) |
| 17 to 20 | 52 everywhere | 52 |

How heights turn into screen pixels is on [Tactical projection](Tactical-projection).

## Distances

The distance between two positions is the straight-line distance in **three dimensions**, computed with the table square root and truncated to an integer. Cell distances use the same method on cell numbers, so the result is whole cells, truncated.

The table square root halves the floating-point exponent and looks up the root of the mantissa using only its **top 13 bits**. The lower bits are ignored, so the result is at or below the true root. When the true answer is a whole number, truncation can then lose one:

| Offset (X, Y) | True length | Game distance |
|---|---|---|
| (300, 400) | 500 | 500 |
| (200, 100) | 223.61 | 223 |
| (256, 256) | 362.04 | 362 |
| (129, 0) | 129 | **128** |

Explosion damage uses its own variant: if the height difference is under one level (104), height is ignored. See [Damage pipeline](Damage-pipeline).

## Binary angles

A direction is a 16-bit value in which a full turn is 65536 units: 0 is north, 0x4000 east, 0x8000 south and 0xC000 west. Sums and differences wrap. Read as a signed number, a difference is negative when the short way is counter-clockwise. INI values and type data often use a 256-step form, which is the 16-bit angle divided by 256.

To round a direction to the nearest of N steps (4, 8, 32 or 256), take the unsigned angle, shift it right by `15 - log2(N)`, add 1, halve, and take the remainder by N.

Two quirks follow from the arithmetic:

- "Turn about" adds 0x7FFF, one unit short of half a turn, so an angle exactly between two compass points rounds to the lower one after being reversed.
- Comparing the size of two directions compares their absolute values as signed numbers.

### Direction between two points

The heading is `atan2(from.y - to.y, to.x - from.x)` (screen-style Y turned upward), converted with a circle of **65534** units instead of 65536:

```text
angle = trunc( (radians - pi/2) / -(2*pi / 65534) )
```

With the table arc tangent, the cardinal headings come out as north 0, east 16383, south 32767 and west -16383. East is one unit short of 0x4000. Rounded to 8 or 32 steps they are still the right compass points. A point aimed at itself gives east.

### Moving along a direction

To move a distance along a heading, the angle is turned back to radians as `(angle - 16383) * -(2*pi / 65534)`, then X gets `+ cos * distance` and Y gets `- sin * distance`. Each result is truncated toward zero.

A **scatter** draws one number from the scenario generator, uses its low byte as one of 256 headings and moves the given distance. If the result leaves the 512 by 512 grid, the original point is returned.

## Table trigonometry

Sine and cosine read a table of 8192 samples per turn, each the true value truncated to a single-precision number. Arc tangent reads a table of 4097 entries indexed by the ratio y/x in steps of about 0.0244; a ratio past the table (about 100) is treated as a right angle. Arc sine and tangent have tables too.

Visible consequences: `sin(60 degrees)` returns 0.8658975 rather than 0.8660254, and the cosine of a **negative** angle is rounded to the table differently from a positive one, so it can be off by about two table steps (an error of up to about 0.0015, against 0.0004 for a positive angle). Both are reproduced in the engine. Floating-point steps in the original round toward zero; see [Truncating arithmetic and frame timers](Truncating-arithmetic-and-frame-timers).

## Turning at a rate

Bodies and turrets that turn keep a desired direction, the direction the turn started from, a countdown in frames and a rate of turn. The rate is the type's turn value in 256ths of a circle per frame (held to at most 127).

1. When a new desired direction is set, the start is the direction right now, and the countdown is `abs(desired - start) / rate`, whole frames.
2. While it counts down, the current direction is `desired - remaining * step`, where `step` is the signed arc divided by the total frame count.
3. When it reaches 0, or if the rate is 0, the current direction is the desired one.

Because of the two integer divisions, a turn begins with a small jump. Example: a turn value of 5 is 1280 units per frame; a quarter turn of 16384 takes 12 frames with a step of 1365, so the first frame shows 4 and not 0. A turn smaller than one step takes 0 frames and is instant.

## Red Alert 2 and Yuri's Revenge

The reTS engine uses the same cell size, level height (104), bridge height (416), distance method and heading conversion for these games. The ground height routine reads the same in both game families. The screen scale differs (a cell diamond is 60 by 30 pixels). Turning and table details in those games have not been checked one by one.

## Not covered

- The screen projection and picking, on [Tactical projection](Tactical-projection).
- Spot positions inside a cell, on [Cell occupation and sub-cell spots](Cell-occupation-and-sub-cell-spots).
- Projectile velocity and pitch.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
