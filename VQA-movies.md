*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are not yet confirmed for this format.*

VQA is the movie format of Tiberian Sun. A picture is built from small pixel blocks taken from a codebook (vector quantisation), and sound travels in the same file as 4:1 ADPCM. The game shows movies either full screen with the game stopped, or small ones in the radar's place while play goes on.

## Container

A VQA file is an IFF-style chunk file. It starts with `FORM`, a size and the form type `WVQA`. Each chunk is a 4-letter name, a **big-endian** 4-byte size and the body, padded to an even length. Values inside the header and data chunks are little-endian.

| Chunk | Content |
|---|---|
| `VQHD` | Header |
| `FINF` | Frame table (the engine does not use it) |
| `SND2` | ADPCM sound for one frame |
| `SN2J` | ADPCM decoder state |
| `VQFR`, `VQFK`, `VQFL` | Frame, key frame, loop data; each holds sub-chunks |

A `VQFL` carries data (such as a codebook) without counting as a shown frame.

## Header (`VQHD`)

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Version |
| 2 | 2 | Flags; bit 0 means the movie has sound |
| 4 | 2 | Number of frames |
| 6, 8 | 2 each | Picture width and height |
| 10, 11 | 1 each | Block width and height |
| 12 | 1 | Frames per second |
| 13 | 1 | Codebook group size |
| 14 | 2 | Number of one-colour blocks |
| 16 | 2 | Codebook entries |
| 18, 20 | 2 each | X and Y position |
| 22 | 2 | Largest frame size |
| 24 | 2 | Sound sample rate |
| 26, 27 | 1 each | Channels, bits per sample |
| 28 | 2 | Alternate sample rate |
| 30, 31 | 1 each | Alternate channels and bits |
| 32 | 1 | Colour mode |
| 33 | 1 | Padding |
| 34 | 4 | Largest stored codebook |
| 38 | 4 | Sound preload bytes |

The reTS engine reads only 16-bit colour movies (colour mode 4) with blocks 4 wide and 2 or 4 high, a picture size that is a multiple of the block size, and, if there is sound, 16-bit mono or stereo. The original's player also knows palette movies and other sound chunks; the engine does not yet.

## Frame sub-chunks

| Sub-chunk | Content |
|---|---|
| `CBFZ` | Whole codebook, LCW compressed |
| `VPTR` | Block commands |
| `VPRZ` | Block commands, LCW compressed |

The engine stops playback at any other sub-chunk inside a frame. The original also handles uncompressed and partial codebooks and palettes.

### Codebook

Each entry is one block of 4 x 2 or 4 x 4 pixels, 2 bytes per pixel, row by row, in 15-bit colour (5 bits each). The value `0x8000` (only the top bit set) marks a **transparent** pixel. On a 16-bit screen green is shifted up one bit (its low bit stays 0).

### LCW compression

| First byte | Meaning |
|---|---|
| `0ccc oooo`, byte `o` | Copy `c + 3` bytes from `o` (12 bits) back |
| `10cc cccc` | `c` literal bytes follow; `0x80` alone ends the data |
| `11cc cccc`, word | Copy `c + 3` bytes from the word offset |
| `0xFE`, word `n`, byte `v` | Write `v` `n` times |
| `0xFF`, word `n`, word | Copy `n` bytes from the word offset |

If the data begins with a zero byte, the word offsets count back from the current output position instead of from the start. See also [Map compression](Map-compression-and-pack-sections).

### Block commands

The picture is filled block by block, left to right, top to bottom. Each command is a 16-bit word; the top 3 bits are the operation, the low 13 bits `n` the argument. In operations 0 to 2 only the low byte is used as a block number or skip count, and a run length is `((n >> 7) and 0x3E) + 2`.

| Op | Action |
|---|---|
| 0 | Skip (low byte) blocks; they keep the previous frame's pixels |
| 1 | Draw block (low byte) `run` times |
| 2 | Draw block (low byte) once, then `run` more blocks, each named by one following byte |
| 3 | Draw block `n` once |
| 4 | Draw block `n` once, transparent pixels left out |
| 5 | Draw block `n` as many times as the following byte says |
| 6 | As 5, with transparency |

## Sound

`SND2` holds 4-bit IMA-style ADPCM producing 16-bit samples, low nibble first. A stereo chunk holds the whole left channel in its first half and the right channel in its second half. `SN2J` resets the decoder: per channel, a 2-byte step index (stored times 32, limited to 88) and a 4-byte predictor. The decoder is the same kind as for [sound effects](Sound-effects-and-mixing#adpcm).

## Which movies play when

Movie names are listed in the `[Movies]` section of the art data (`ART.INI`, and `ARTFS.INI` with Firestorm). Scripts and missions refer to them by name, without `.VQA`.

A scenario's `[Basic]` section can name:

| Key | Played |
|---|---|
| `Intro`, `Brief` | Before a mission starts, when the briefing is shown |
| `Action` | After the briefing, with the mission's transit music if it has one |
| `Win`, `Lose` | On victory or defeat |
| `PostScore`, `PreMapSelect` | After a won mission's score screen |

Triggers have a "play movie" action and a "play movie in the radar" action; see [Trigger actions](Trigger-actions).

## Playing full screen

- Movies play only in campaign games, not in skirmish or network play.
- A movie smaller than 320 wide **and** 200 high is not shown full screen.
- With the `StretchMovies` option (`[Video]`, off by default), a movie smaller than the screen in both directions is widened to the screen width, keeping its shape and centred vertically. On a screen wider than the movie's shape the top and bottom are cut off.
- Volume follows the sound effect volume setting.
- Escape ends a movie where skipping is allowed.

## Playing in the radar

Radar movies are queued. When one is waiting and no announcement is playing, "incoming transmission" is spoken and the radar opens. The movie then starts once speech has finished, all other sound plays at half volume, and the radar returns to its earlier mode after the last queued movie. See [Radar and radar events](Radar-and-radar-events).

The engine keeps movie time by the sound that has played, falling back to a timer without sound, and skips overdue pictures. It reads up to four frames ahead.

## Red Alert 2 and Yuri's Revenge

The engine has a radar movie path for these games. Which movie format and rules they use is not yet confirmed here.

## Not covered

- Palette-based and caption chunks, and other codebook chunk kinds.
- The mission selection screen's animations.
- Films converted to other formats by an installer.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
