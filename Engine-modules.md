`crates/rets-engine/src` holds more than 200 modules at its top level, one file per concept, all declared public in `lib.rs`, and more than 200 under `ra2/` for Red Alert 2 and Yuri's Revenge. The tables down to the last section are the Tiberian Sun and Firestorm modules; [Red Alert 2 and Yuri's Revenge](#red-alert-2-and-yuris-revenge) has its own. This page groups them by system with one line per module so you can find where a behaviour lives; the [Engine Reference](Engine-Reference) describes the behaviour itself, system by system. Module names are file names under `crates/rets-engine/src/`.

Two conventions help when reading the code. Every ported behaviour carries a comment citing the original behaviour it reproduces, and a deliberate difference is marked `Deviation:`. Anything not yet ported is marked `Source-gap:`. Objects live in typed lists and are referred to by `ObjRef` (kind plus index); slots are never reused, so a handle to a deleted object finds an empty slot.

## File and content layer


| Module | Role |
|---|---|
| `content` | Mounts an installed game in the original's startup order and resolves file names across the mounted archives. |
| `mixfile` | MIX archive reader and the file-name search (loose files win over archives). |
| `pk`, `blowfish`, `straw` | Public-key and Blowfish decryption of MIX headers; pull-stream pipes used by the map loader. |
| `crc`, `index` | Name hash behind every INI section and key; the hash-keyed table behind INI lookups. |
| `lcw`, `lzo` | The two decompressors used by maps and shapes. |
| `shapeset`, `pcx`, `palette`, `hsv`, `resource` | Sprite sets read in place, PCX pictures, 256-colour palettes, hue-saturation-value colours, resources read out of the installed program files. |
| `strings`, `options` | The game's string table; the player's settings kept in `SUN.INI`. |
| `theater`, `isotype` | The two Tiberian Sun theaters (temperate, snow) and isometric tile types. |

## Rules and INI


| Module | Role |
|---|---|
| `ini` | The INI database: line parsing, section and key lookup and the value readers, matching the original's parsing. |
| `rules` | The rules database: type lists built from the rules file, the expansion additions and the map's own overrides, in the original's processing order. |
| `objtype`, `techtype` | Shared art-facing and placement-facing parts of every object type. |
| `builtype`, `infatype`, `unittype`, `airctype`, `animtype`, `overtype`, `housetype`, `weapontype`, `terrain`, `smudge`, `tiberium`, `scheme` | Type definitions for buildings, infantry, vehicles, aircraft, animations, overlays, houses and sides, weapons/warheads/projectiles, terrain objects, smudges, tiberium kinds and colour schemes. |
| `aitypes` | Scenario AI data: task forces, scripts, team types and trigger types. |

## World and map


| Module | Role |
|---|---|
| `world` | The loaded game world: the scenario read in the original's order, all object lists, the frame counter and the logic frame (`World::logic_ai`). |
| `map`, `cell`, `coord`, `geometry` | The 512x512 cell array (only a window is playable), cell data, `Cell` and `Coord` (leptons), points and rectangles. |
| `display`, `scenario`, `enviro` | Map loading from a scenario, scenario state (lighting), and what a mission says about its place in the campaign. |
| `mapquery`, `occupy`, `zone` | Is-a-cell-clear questions, cell occupation, movement zones. |
| `layer`, `logic` | Render layers and the logic list (the order objects think each frame). |
| `bridge`, `walls`, `laserfence`, `tube`, `tunnel`, `lat`, `ice`, `deform`, `cellanim`, `overlay` | Bridges, walls, laser fences, tunnels, transition tiles, ice, ground deformation, cell animations, overlay placement. |
| `tiberium`, `tibgrowth`, `vein` | Tiberium kinds, growth and spread, veins and veinhole monsters. |
| `shroud`, `fog`, `cloak` | Shroud, fog of war, cloaking and sensors. |
| `mapgen/` | Random map generation (cliffs, hills, ramps, roads, water, towns, plants, tiberium, start positions). |
| `mapsel`, `preview` | The next-mission map choice and the small map preview picture. |

## Objects

Buildings, infantry, vehicles and aircraft share the movement and combat state of a "foot" or "techno" object.

| Module | Role |
|---|---|
| `techno`, `foot`, `mission`, `radio`, `link` | Drawing shared by placed objects, movement state of mobile objects, missions (the order an object follows), radio messages between objects, links between objects. |
| `building`, `buildingai`, `buildplace`, `gate`, `repairsell`, `depot`, `power`, `blight` | Placed buildings, their per-frame logic, placing a finished building, gates, repair and sell, service depots, power, light towers. |
| `infantry`, `veteran`, `flaming` | Placed infantry, veterancy, the burning soldier. |
| `unit`, `cargo`, `droppod`, `dropship`, `crates` | Placed vehicles, cargo holds, drop pods and dropships, crates. |
| `aircraft`, `fly` | Placed aircraft and the fly locomotor. |
| `anim`, `stage`, `particle`, `partsys`, `vanim`, `bounce`, `spotlight`, `alphashp` | Animations, frame-stepping stages, particles and particle systems, flying voxel pieces, bouncing debris, spotlights, alpha shapes. |
| `voxlib`, `voxel`, `voxdrsys`, `matrix3d`, `motlib`, `locodraw` | Voxel models, their lighting and draw system, matrices, per-frame motion transforms, how a locomotor poses a body. |

## Movement and pathfinding


| Module | Role |
|---|---|
| `astar` | The path search: hierarchical, with caps and retries. |
| `footworld/` | Vehicles and infantry moving in the world: orders, patrol, harvesting, deploying, capture, transports and airlift. |
| `drive`, `walk`, `hover`, `mech`, `jumpjet`, `levitate`, `tunnel`, `fly`, `droppod` | The locomotors. |
| `face`, `velocity`, `fastmath`, `chop` | Binary-angle facings, projectile velocity, table-driven trigonometry, round-toward-zero arithmetic. |
| `waypath`, `placement` | Player waypoint paths; a building in hand and its placement cursor. |

## Combat


| Module | Role |
|---|---|
| `combat` | Damage formulas: damage against armour, spread and explosion damage. |
| `fire`, `bullet`, `wave`, `laser`, `blast` | Firing a weapon, projectiles in flight, wave weapons, beams, secondary blast effects. |
| `death` | Taking damage through to death and what that sets off. |
| `threat`, `threatmap` | Targeting and the per-house danger grid. |
| `superweapon`, `ionstorm`, `ionblast`, `empulse`, `firestorm` | Super weapons, ion storms and blasts, EMP pulses, the Firestorm wall. |

## Houses and AI


| Module | Role |
|---|---|
| `house` | Houses in play: ownership, colours, money, allies, defeat. |
| `houseai`, `baseplan`, `baseplace`, `basedefend` | A computer house's thinking, its base plan, where it builds, where its forces wait. |
| `factory`, `createunits`, `skirmish`, `victory` | Production, skirmish starting units, skirmish setup, win and loss. |
| `team`, `team/`, `aitrig`, `reinf`, `takeover` | Teams and scripts, AI triggers, reinforcements, the computer taking over a player who left. |

## Scenario, campaign and triggers


| Module | Role |
|---|---|
| `trigger`, `cue`, `event` | Tags and triggers in play, what triggers tell the player, the event queue. |
| `campaign`, `mschoice`, `loadout`, `score`, `restate`, `egos` | Campaigns, which mission follows which, the dropship screen, the score after a mission, re-reading mission orders, the credits. |
| `save`, `record` | Saved games, and recording a game and playing it back. |
| `timer` | Count-down timers driven by the frame counter. |

## Rendering

Narrative: [Rendering and presentation](Rendering-and-presentation).

| Module | Role |
|---|---|
| `tactical` | The tactical view: world-to-screen projection, scrolling, and the full frame render. |
| `surface`, `blit`, `draw`, `line`, `convert` | 16-bit surfaces, blitters, shape drawing, lines, palette-to-pixel conversion. |
| `zbuffer`, `abuffer`, `alphalighting` | Depth and alpha buffers and the alpha-lighting lookup. |
| `lightcon`, `lightcalc`, `light`, `ionstorm` | Lighting tints and intensity tables. |
| `font`, `msfont`, `sheetfont`, `systext` | Bitmap fonts and system text. |
| `marks`, `orderlines`, `mouse` | Selection boxes and pips, order lines, the mouse picture. |

## UI, sidebar and menus


| Module | Role |
|---|---|
| `panel`, `sidebar`, `radar`, `credits`, `power` | The sidebar column, build lists, radar, money display, power bar. |
| `select`, `click`, `action`, `commands`, `scroll`, `tooltip`, `msglist`, `revent` | What is under the mouse, clicks, what a click does, key commands, scrolling, tool tips, on-screen messages, radar events. |
| `menu`, `dialog`, `ownrdraw`, `msgbox`, `goptions`, `gamedlg`, `sounddlg`, `hotkeydlg`, `mainopt`, `loaddlg`, `verdlg`, `waitdlg` | The graphical menu pages and the game's dialogs. |

## Audio

| Module | Role |
|---|---|
| `mixer` | The software sound player: tracks, sample decoding and mixing. |
| `sound`, `audio` | The sound list and which sounds the rules give each thing; the world's cues turned into sounds. |
| `vox`, `theme` | Speech and music. |

## Video

| Module | Role |
|---|---|
| `vqa` | Movie files (picture and sound a frame at a time), built on `rets-video`. |
| `movies` | Full-screen films and films in the radar's place. |

## Network


| Module | Role |
|---|---|
| `net` | Lockstep multiplayer: every machine runs the same frames from the same orders. |
| `wire`, `link`, `parcel`, `gchan` | Orders as bytes, a connection to one other player, messages outside frames, the channel shared by all machines before a game. |
| `lobby`, `netdlg` | Where players find each other; the dialogs before a network game. |
| `sync` | The per-frame game checksum. |

## Diagnostics and utilities

| Module | Role |
|---|---|
| `sync`, `random`, `record` | Checksum, the random generators, recordings (see [Game loop and determinism](Game-loop-and-determinism)). |
| `debugkey` | Debug edits the original had only in its debug build. |
| `mainloop` | The frame clock (tick length and the frame timer). |

## Red Alert 2 and Yuri's Revenge

These modules are under `crates/rets-engine/src/ra2/`. One set serves both games; `game` says which is running. Many share a name with a Tiberian Sun module but are separate code, because the games differ. The table names the main ones.

| Area | Modules |
|---|---|
| Files and text | `content` (archive mount order), `ccini`, `stringtable` (CSF text), `theater` (three theaters in Red Alert 2, six in Yuri's Revenge) |
| Rules and types | `rules`, `techtype`, `objtype`, `builtype`, `infatype`, `unittype`, `bullettype`, `weapon`, `warhead`, `overtype`, `suprtype` |
| World and map | `world`, `scenario`, `map`, `cell`, `isotile`, `bridge`, `walls`, `overlay`, `tiberium`, `tibsystem`, `crates` |
| Random maps | `mapgen/` |
| Objects | `actors`, `techno`, `foot`, `infantry`, `unit`, `building`, `aircraft`, `animsim`, `slavemgr`, `spawnmgr`, `capturemgr` |
| Movement and pathfinding | `astar`, `search`, `zone`, `subzone`, `passability`, `occupancy`, `movement`, and the locomotors `drive`, `ship`, `jumpjet`, `rocket`, `teleport`, `tunnel` |
| Combat | `combat_fire`, `combat_damage`, `prism`, `ebolt`, `temporal`, `parasite`, `radsite`, `superclass`, `specials` |
| Houses and AI | `house`, `housex`, `ai`, `aieconomy`, `basebuild`, `production`, `team`, `aitrig`, `housecheck` (defeat and victory) |
| Campaign and triggers | `campaign`, `campaign_world`, `campscor`, `trigger`, `taction`, `scenstart` |
| Drawing | `tactical`, `scene`, `lighting`, `lightcalc`, `convert`, `palette`, `shrouddraw`, `voxdraw` |
| Interface | `frontend`, `sidebar`, `strip`, `tab`, `radar`, `mouse`, `uicmnds` (hotkeys), `planmode` (waypoint planning), `diplomacy` |
| Sound and music | `voc`, `vox`, `theme`, `audiomix` |
| Network and saves | `net`, `netlobby`, `event`, `gamecrc`, `random`, `saveload` |
