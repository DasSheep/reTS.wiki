reTS ships no game assets. At start it is pointed at a folder containing an installed copy of the game and reads everything from there through one file layer that behaves like the original's: a list of mounted MIX archives plus loose files in the folder. This page describes how that folder is searched, in what order archives are mounted, how the expansion and the theater change the set, and how the rules files are layered. Reference pages for the formats: [MIX archives and the virtual file system](MIX-archives-and-filename-resolution), [encrypted MIX headers](MIX-archive-encryption).

## Where the data comes from

| Entry point | How the game folder is given |
|---|---|
| `rets-game <game dir> ...` | First command-line argument. See [Game window](Game-window). |
| `rets-host` | The embedding host mounts a game folder and passes it to the session. |
| `rets-engine-mcp` | The `game_dir` argument of the `load_scenario` capability. |
| Tests | The environment variable `RETS_TS_DIR`; tests that need game files skip when it is unset. Red Alert 2 and Yuri's Revenge tests use `RETS_RA2_DIR`. |

The sections from *Mount order* to *What is read from where* describe Tiberian Sun and Firestorm. Red Alert 2 and Yuri's Revenge use the same file layer with their own archives, in [their own section](#red-alert-2-and-yuris-revenge).

## The file layer

`Content` (module `content`) wraps `MixFiles` (module `mixfile`). The folder is listed once when the file layer is created; every regular file in it is recorded under its upper-cased name. File names are case-insensitive everywhere. Only the top level of the folder is read; archives nested inside archives are resolved through the archive index.

Lookup rules:

1. **Loose files win.** `open` and `read` return a loose file of that name if the folder has one, before any archive is consulted. This is the same precedence the original uses and the supported way to override a single file.
2. **Archives in mount order.** Otherwise the file's name is hashed (the original's name CRC over the upper-cased name) and each mounted archive's sorted index is binary-searched in list order. The first hit wins.
3. **Existence checks** (`is_available`) look in the archives first, then the folder.
4. **Cached archives.** An archive can be held in memory (`cache`). Reads from a cached archive come from memory; others are read from disk on demand. The bytes served are the same either way.

Encrypted archive headers are decrypted with the public-key and Blowfish code in `pk` and `blowfish`.

## Mount order

`Content::mount_ts(dir, firestorm, theater)` mounts, in this order (earlier means higher priority):

| Step | Archives |
|---|---|
| Patches | `PATCH.MIX` (raw mount, loose file only), `PCACHE.MIX` (cached). |
| Expansion data | `EXPAND99.MIX` down to `EXPAND00.MIX` (raw), and `ECACHE99.MIX` down to `ECACHE00.MIX` (cached). |
| Bootstrap (required) | `TIBSUN.MIX`, `CACHE.MIX` (cached), `LOCAL.MIX`. |
| Secondary (required) | `CONQUER.MIX`, every `MAPS*.MIX` found in the folder in name order, `MULTI.MIX`; with the expansion, `SOUNDS01.MIX`; then `SOUNDS.MIX`, `SCORES.MIX`, optional `SCORES01.MIX`, every `MOVIES*.MIX` in name order. |
| Theater | The data archive and short-name archive of the theater (`TEMPERAT.MIX` and `TEM.MIX` for temperate, `SNOW.MIX` and `SNO.MIX` for snow) and the isometric archive. |

`mount_ts` returns the content plus the list of required archives that were missing, so a caller can report a broken install. A difference from the original, marked in the code: the original mounts only the `MAPS` and `MOVIES` archives of the current disc, while here every installed one is mounted, since there is no disc swapping.

### Side archives

`prep_for_side(side, solo)` mounts the archives for the side being played (0 GDI, 1 Nod) after unmounting the previous side's: `SIDEC01.MIX` / `SIDEC02.MIX` and `SIDENC01.MIX` / `SIDENC02.MIX`, with the expansion's `E00..E99` variants in front, and for campaigns the `SIDECD` archives. `prep_speech_for_side` mounts `SPEECH01.MIX` / `SPEECH02.MIX`, preceded by the expansion's `E01VOX` archive when the expansion is enabled.

## Theaters

A map names its theater in its `[Map]` section (`Theater=TEMPERATE` or `SNOW`). The engine mounts the content once to read the map, then mounts again for that map's theater. Tiberian Sun and Firestorm have two theaters (`Theater::Temperate`, `Theater::Snow`). Red Alert 2 and Yuri's Revenge have more, listed below.

## Firestorm

Firestorm is Tiberian Sun with the expansion active, not a separate program. The expansion's presence changes content in four places: the extra archives above, `SOUND01.INI` replacing `SOUND.INI`, the additional rules and art files below, and the `E01` side and speech archives. Whether the expansion is played is a runtime switch on the content (`enable_firestorm`), chosen by the menu or by `--game ts|firestorm`; it can only be on if the expansion is installed.

## Rules layering

`Rules::initialize_session` builds the rules database from these files, in this order, each read through the file layer (so loose files override archive copies):

1. `ART.INI`; then `ARTFS.INI` (its movie list is added, and for Firestorm it is merged over the art data).
2. `SOUND.INI`, or `SOUND01.INI` when the expansion is installed.
3. `RULES.INI`.
4. `LANGRULE.INI` if present.
5. `FIRESTRM.INI` when playing Firestorm.
6. `LANGFS.INI` if present.
7. The scenario's own overrides, applied after the rules when the map is loaded.

Each file is applied by the same "addition" routine, so a later file overrides keys of an earlier one section by section, in the original's processing order. The multiplayer `AI.INI` and the player's settings (`SUN.INI`, `KEYBOARD.INI`) are read separately. Experimental Vinifera features (see [Architecture overview](Architecture-overview)) are switches on the rules, off by default.

## What is read from where

| Data | Source |
|---|---|
| Rules, art, sound lists | INI files in the archives or loose in the folder (above). |
| Maps | A path on disk if the name is a file, otherwise the archives (`MAPS*.MIX`). Random maps are generated from a seed. |
| Terrain tiles, shapes, voxels, palettes | Theater archives and `CONQUER.MIX` / `LOCAL.MIX`. |
| Sounds, speech, music | `SOUNDS*.MIX`, `SPEECH*.MIX`, `SCORES*.MIX`. |
| Movies | `MOVIES*.MIX`. |
| Strings and dialog layouts | `LANGUAGE.DLL` resources in the folder. |
| Player settings | `SUN.INI` and `KEYBOARD.INI` in the folder. |
| Hall of fame | `HALLFAME.DAT` in the folder. |
| Saved games, recordings, random-map settings | Files the player chooses or the game folder. |

## Red Alert 2 and Yuri's Revenge

The module is `ra2::content`. A folder that holds `RA2MD.MIX` is opened as Yuri's Revenge by the launchers, and one with only `RA2.MIX` as Red Alert 2; `rets-game` is told with `--game ra2` or `--game yr`. Yuri's Revenge needs the Red Alert 2 archives too, since it mounts both.

| Step | Red Alert 2 | Yuri's Revenge |
|---|---|---|
| Language | `LANGUAGE.MIX` | `LANGMD.MIX`, `LANGUAGE.MIX` |
| Expansion data | `EXPAND99.MIX` down to `EXPAND00.MIX` | `EXPANDMD99.MIX` down to `EXPANDMD00.MIX` |
| Main archives | `RA2.MIX`, `CACHE.MIX` (cached), `LOCAL.MIX` | `RA2MD.MIX`, `RA2.MIX`, `CACHEMD.MIX` and `CACHE.MIX` (both cached), `LOCALMD.MIX`, `LOCAL.MIX` |
| Added archives | every `ECACHE*.MIX` (cached), then every `ELOCAL*.MIX` | the same |
| Art | `CONQUER.MIX`, `CAMEO.MIX` | `CONQMD.MIX`, `GENERMD.MIX`, `GENERIC.MIX`, `ISOGENMD.MIX`, `ISOGEN.MIX`, `CONQUER.MIX`, `CAMEOMD.MIX`, `CAMEO.MIX` |
| Maps, music, movies | `MAPS*.MIX`, `MULTI.MIX`, `THEME.MIX`, `MOVIES*.MIX` | `MAPSMD*.MIX`, `MULTIMD.MIX`, `THEMEMD.MIX`, `MOVMD*.MIX`; the Red Alert 2 set of maps, music or movies where the folder has none of its own |

As in Tiberian Sun, every installed map and movie archive is mounted, where the original mounts those of the current disc only.

The theaters are temperate, snow and urban in Red Alert 2. Yuri's Revenge adds desert, new urban and lunar. The rules and art files are `RULES.INI` and `ART.INI`, or `RULESMD.INI` and `ARTMD.INI` in Yuri's Revenge. On-screen text comes from `RA2.CSF` or `RA2MD.CSF` (see [CSF string tables](CSF-stringtable-format)), hotkeys from `KEYBOARD.INI` or `KEYBOARDMD.INI`, and settings from `RA2.INI` or `RA2MD.INI`, of which the engine reads only a few keys so far. Saved games go to a `SAVES` folder inside the game folder; they are reTS's own format and cannot be exchanged with the original.

## Writing

The engine never writes into the archives. Import and download tooling (`rets-import`, `rets-content`) prepares a game folder; the engine only reads one.
