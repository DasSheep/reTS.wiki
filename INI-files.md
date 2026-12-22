*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Almost every setting in the game is plain text in INI files: rules, art, AI, sounds, music and maps. This page describes how that text is read: how lines are split, what counts as a comment, what happens with repeated keys, how values are turned into numbers, switches and lists, and why key names are case sensitive. It is useful when a mod line seems to be ignored.

Tiberian Sun and Firestorm use the same reader. Which files are read, and in which order, is on [Rules and art loading order](Rules-and-art-loading-order).

## Lines, comments and sections

The reader takes one line at a time.

1. A line ends at a line feed. Carriage returns are dropped wherever they appear.
2. A line is kept up to 511 characters. The rest of a longer line is thrown away. It is not carried over to the next line.
3. Lines before the first section header are ignored.
4. A section header is a line that starts with `[` (leading spaces and tabs are allowed) and has a `]` later on. The name is exactly the text between them: blanks inside the brackets are not trimmed, so `[ E1 ]` is not the section `[E1]`. Anything after the `]` is ignored.
5. In a key line, everything from the first `;` is cut off. This also applies inside what you might think of as a quoted value: there is no quoting.
6. The line is then skipped if it is empty, starts with `=`, or has no `=`.
7. The name and the value are trimmed of spaces, tabs and other control characters. If either is empty, the line is ignored.

The last point has a practical result: `Image=` with nothing after it does not clear `Image`. It is as if the line were not there, so the value from an earlier layer or the built-in default stays.

One more edge case: in a file read into an empty database (the normal case), a last line that has no line feed after it is not stored. End your files with a newline.

A section with no key lines is not kept.

## Names are case sensitive

Section and key names are matched exactly as written. `cost=` is not the same key as `Cost=`, and `[e1]` is not the same section as `[E1]`. Values are different: yes/no values and most names given as values are matched without regard to case.

Type names behave differently. When a key names an object, weapon or warhead, the game matches that name against existing types without regard to case. The section for a type is then looked up using the spelling of the first mention. If the type list says `GAPOWR` and the section header says `[GaPowr]`, the section is not found.

The two spellings of one rule can also differ between sections. Difficulty sections use `FirePower`, while country sections use `Firepower`.

## How names are looked up

The game does not compare names as text. It turns each section and key name into a 32-bit number and searches those numbers.

1. It takes the bytes of the name.
2. If the length is not a multiple of 4, it adds one byte equal to the length modulo 4, then repeats the first byte of the last partial group of four until that group is full.
3. It computes the standard CRC-32 of the result (the same polynomial as in zip files).
4. The number is treated as signed. The entries are sorted by it and found with a binary search.

For example, `AI` becomes `4E4A458F` and `Cost` becomes `B8143BC2` (hexadecimal).

Because only the number is compared, two different names with the same number could not be told apart.

## Repeated keys and repeated sections

What happens depends on how the file is read.

| Case | Result |
|---|---|
| Same key twice in one section, in a file read on its own | Both lines are stored under one number. Which one is found depends on how the sort happens to arrange them. Do not rely on it. |
| Same section header twice in one file | Two separate sections are stored and only one of them is found. The keys of the other are invisible. |
| A second file merged into a database that already has content | Each key replaces an existing key of the same name. The later file wins and the sections are combined. |

Merging is used for `ARTFS.INI` on top of `ART.INI`, and for the mission briefing files. The rules layers (`RULES.INI`, `FIRESTRM.INI`, a map and so on) are not merged into one text. Each is read on its own and applied to the settings already in memory.

## Reading values

Each key is read by a reader that expects a certain kind of value. If the key is missing, the reader keeps a default, which for rules is normally the value already in memory.

| Kind | How the text is read |
|---|---|
| Whole number | An optional sign and digits, read up to the first other character. Text with no digits gives 0, not the default. A value starting with `$` or ending in `h` is taken as hexadecimal, as below. |
| Hexadecimal | A value starting with `$`, or ending with `h` or `H`, is read as hexadecimal. If no hexadecimal digits can be read, the default is kept. |
| Yes/no | Only the first character counts. `Y`, `T` or `1` mean yes. `N`, `F` or `0` mean no. Anything else keeps the default. `yellow` therefore means yes. |
| Decimal | Read as a 32-bit number with a decimal point. If a `%` appears anywhere in the value, the result is divided by 100. |
| Text | Cut to the length of the reader's buffer, then trimmed. |
| Distance in cells | A decimal number of cells, multiplied by 256 and truncated toward zero. A result of exactly -1 is treated as if the key were missing. |
| Angle in degrees | A whole number, converted to 256 steps per turn (`degrees × 256 / 360`). |
| Movement speed | A whole number limited to 0 to 100, then scaled by `256 / 100` and capped at 255. |
| Point | `x,y` or `x,y,z`. |
| Colour | `r,g,b` for red, green and blue, or `h,s,v` for colour schemes. |

See [Coordinates, distances and facings](Coordinates-distances-and-facings) for the units.

Two examples:

* `Range=5.5` gives 5.5 × 256 = 1408 distance units.
* `Speed=7` gives 7 × 256 / 100 = 17 (the fraction is dropped).

A decimal key holding text that is not a number gives an unpredictable value in the original game. The reTS engine keeps the default instead.

## Lists

A list value is split at commas. Empty items are skipped. Blanks around the individual names are **not** trimmed, so write lists without spaces:

* `Prerequisite=GAPOWR,GAPILE` is two names.
* `Owner=GDI, Nod` holds `GDI` and ` Nod` with a leading space. The second one does not match the country.

In lists that create types on demand, a name with a leading space can create a new, empty type of that odd name.

The names `none` and `<none>`, in any case, mean "no type" where a key names a type.

The reTS engine trims the blanks in the `PadAircraft` and `BuildConst` lists. The original does not.

## Length limits worth knowing

| Item | Limit |
|---|---|
| Line | 511 characters |
| Most lists of names (`Prerequisite`, `Owner`, `Dock`, `Explosion`, `BuildConst`, `PadAircraft` and the other type lists) | 127 characters, then cut. The last name can be cut in half |
| Type name in a type list | 31 characters read |
| Type ID | 23 characters |
| `Name=` | 47 characters |
| `Image=` | 24 characters |

## The language rules file and its checksum

`LANGRULE.INI` is an optional rules layer for translations. The original checks it against a `[Digest]` section stored inside the file, a checksum of the rest of its content. If the digest is missing or wrong, the original gives up on the rules setup at that point; because the file is also read when the game starts, the game then fails to start. The reTS engine reads the file without this check, so a `LANGRULE.INI` without a digest works here and would not in the original.

## Red Alert 2 and Yuri's Revenge

The reTS engine uses the same text reader for both newer games. The original newer games use a line buffer of the same size (512 characters) and the same yes/no rule. Whether every other detail on this page matches is not yet confirmed.

## Not covered

* How the game writes INI files (options and saved settings).
* The packed binary blocks inside map files.
* What happens if two different names produce the same number.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
