*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Sound effects are named in a sound list with a priority and a volume. A sound from a place on the map gets quieter the farther it is outside the view. The original mixes at most five sounds at once, and when all are busy a new sound can take the place of a less important one. The recordings are `.AUD` files.

## The sound list

The list comes from `SOUND.INI`, or `SOUND01.INI` when Firestorm is installed. `[SoundList]` names the sounds; each name is also the file name (`name.AUD`) and may have its own section:

| Key | Type | Default | Effect |
|---|---|---|---|
| `Priority` | integer | 10 | Higher wins a busy track |
| `Volume` | number | 1.0 | Multiplies the playing volume |

Rules and art entries refer to sounds by name; unknown names are ignored. Examples are `Report` on weapons and animations, `VoiceSelect`, `VoiceMove`, `VoiceAttack`, `VoiceDie` and `VoiceFeedback` on object types, and the single sounds in `[AudioVisual]` such as `SellSound`, `RadarOn`, `ScoldSound`, `GenericBeep` or `BuildingSlam`. See [Object type keys](Object-type-keys) and [General rules keys](General-rules-keys).

Where a key holds a list, one entry is chosen at random. Spoken unit replies to your orders use a separate random source, so they never affect the game. Some effects do not:

- A weapon's fire sound is picked with a number that each object draws from the game's synchronized random sequence when it is created.
- `VoiceFeedback`, the ice cracking sound and some weapon impact sounds draw from the synchronized sequence each time, so they shift later random results in the game.

## Volume and distance

For a sound at a map position:

1. If the position is inside the view, loudness is 1.
2. Otherwise take how many pixels it is outside the view on each axis, keep the larger, and use `1 - pixels / 1360`, at least 0.

So a sound more than 1360 pixels off screen is silent. There is no left/right panning.

The played volume is `min(1, sound effect setting * Volume * loudness)`. The track priority is `Priority` times that volume, rounded down, so a distant or quiet sound is also easier to displace. Unit voice responses go through the same path. The credit counter's tick plays at half loudness.

The volume (0 to 255) is turned into an attenuation in decibels of `33.3 * log10(volume / 255)`. Full volume is 0 dB and half volume about 10 dB down.

**Example.** A sound with `Priority=20` and `Volume=1.0`, 680 pixels off screen, with the effect setting at 0.7: loudness is 0.5, volume 0.35, track priority 7.

## Choosing a track

There are five tracks. A new sound takes:

1. a free track (searched from the fifth down), or
2. the first track that is not playing music and whose priority is **lower** than the new sound's, or
3. none, and the sound is not played.

Speech and music use the same player. A music score cannot be displaced. The engine gives movie sound its own extra tracks.

## Player settings

`[Audio]` in `SUN.INI` holds `SoundVolume` (default 0.7), `VoiceVolume` (1.0) and `ScoreVolume` (0.5), each from 0 to 1.

## The AUD format

All values are little-endian. A 12-byte header is followed by the sound data.

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Sample rate in Hz |
| 2 | 4 | Size of the data |
| 6 | 4 | Size when unpacked |
| 10 | 1 | Flags: bit 0 stereo, bit 1 16-bit |
| 11 | 1 | Compression (99 is ADPCM) |

A rate between 20000 and 24000 (exclusive) is treated as 22050.

With compression 99, the data is a row of chunks:

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Packed bytes in this chunk |
| 2 | 2 | Unpacked bytes in this chunk |
| 4 | 4 | Marker `0xDEAF` |
| 8 | packed bytes | Data |

If both sizes are equal the chunk is stored as plain samples. A wrong marker or a short chunk ends the sound.

### ADPCM

Compression 99 is 4 bits per 16-bit sample, low nibble of each byte first. It uses the standard IMA ADPCM step table (89 entries, 7 to 32767). For each nibble `c` with current step `s`:

1. `d = s/8`, plus `s/4` if bit 0 of `c`, plus `s/2` if bit 1, plus `s` if bit 2 (each division truncates).
2. The sample goes up by `d`, or down if bit 3 is set, limited to -32768..32767.
3. The step index changes by -1, -1, -1, -1, 2, 4, 6, 8 for the low three bits 0 to 7, limited to 0..88.

The sample and step index start at 0 and carry across chunks.

Any other compression value is played as plain samples. The original can also unpack stereo and 8-bit ADPCM. The reTS engine plays ADPCM only in 16-bit mono. A host can also supply sounds converted to Ogg Opus.

## Red Alert 2 and Yuri's Revenge

The engine has its own sound event, mixing and audio index code for these games, which use a different sound definition and storage layout. Their rules are not yet confirmed here.

## Not covered

- Sound features added by community extensions (panning, fades, ambient loops).
- Speech and music: see [Music and speech](Music-and-speech).
- Sound in movies: see [VQA movies](VQA-movies).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
