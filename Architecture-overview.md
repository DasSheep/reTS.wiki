reTS is a Rust workspace that reimplements the engine of Tiberian Sun, Firestorm, Red Alert 2 and Yuri's Revenge as a faithful, standalone-playable game. This page lists the crates, says which are live and which are experimental or planned, and shows how one pass of the main loop moves from input to simulation to drawing to sound. The source repository is https://github.com/DasSheep/reTS (pre-release).

## Classic core and modern core

| Core | Status | What it is |
|---|---|---|
| Classic core | Live. Tiberian Sun and Firestorm play; Red Alert 2 and Yuri's Revenge run as an early preview | `crates/rets-engine` holds plain Rust state and drawing. It reproduces the original frame for frame: objects are processed one after another in the original's order, and each ported behaviour carries a citation to the original behaviour it reproduces. |
| Modern core | Started December 2026; preview of Tiberian Sun and Firestorm skirmishes | `crates/rets-core` holds a world and unit logic of its own, one base for Tiberian Sun and Red Alert 2 content. All objects decide at once, on many threads, from the world as it was at the start of the step; the results are applied in a fixed order, so they are the same on any number of threads. It does not load original saves or play against the original over a network. |

Both cores share the game's files, formats and verified formulas, not the world or the order of work. Unless a page says otherwise, everything in this wiki is about the classic core.

## One engine, two families

All four games are in the one crate, `rets-engine`. Tiberian Sun and Firestorm
use the modules at the top of the crate. Red Alert 2 and Yuri's Revenge have
their own world, objects and rules under `ra2/`, and share the parts that are
the same in both generations and hold no game state: archives and INI files,
name hashing, fixed-point and trigonometry tables, surfaces and shapes. Red
Alert 2 and Yuri's Revenge are one body of code: where they differ, the code
asks which game is running, so one build plays both.

`rets-game` follows the same split. Tiberian Sun and Firestorm run through
`Game::pass`, described under [How a frame flows](#how-a-frame-flows); Red Alert
2 and Yuri's Revenge run through `Ra2Host` (`src/ra2host.rs`), which
`rets-host` also uses for its embedding hosts.

## Crates

The workspace is defined in `Cargo.toml` (`members`). "Used by the game" means the `rets-game` desktop binary depends on it directly or through another crate.

### Live: the playable game

| Crate | What it does |
|---|---|
| `rets-engine` | The native engine: file layer (MIX archives, INI), rules, world and map, objects, movement, combat, houses and AI, scenarios and triggers, software renderer, sidebar and menus, audio mixer, movies, lockstep network protocol, saved games. Red Alert 2 and Yuri's Revenge live in its `ra2` module. See [Engine modules](Engine-modules). |
| `rets-engine-derive` | Derive macros (`Keep`, `Renew`) that write and read the engine's saved-game encoding. |
| `rets-game` | The playable game: a window, menus and one pass of the main loop over `rets-engine`. Also usable without a window. See [Game window](Game-window). |
| `rets-video` | Shared movie playback: VQA decoding and the BIK video and audio codecs. Used by the engine for movies. |
| `rets-formats` | File-format parsers and loaders (archives, INI, string tables, sprites and voxels). A dependency of the engine and several tools. |
| `rets-compat-vinifera` | The features of Vinifera 1.1.0.0 for Tiberian Sun, written independently, each behind a switch that is off in the classic game. |
| `rets-control` | Capabilities over a running world (read-only queries and player orders), written once for headless MCP sessions and for a game started with `--control`. |

### Live: hosts and tooling

| Crate | What it does |
|---|---|
| `rets-host` | A host-driven session over the game for embedding hosts (web, Apple, Windows): the host mounts a game folder, pushes input, advances with its own clock, borrows the composed frame and pulls mixed audio. Has a C ABI behind the `ffi` feature. |
| `rets-engine-mcp` | The MCP server over the native engine: load scenarios, query content, rules and the world, render frames. It exposes the fixed four-tool gateway described in [MCP gateway](MCP-gateway). |
| `rets-authoring` | Portable asset-authoring kernels (for example voxels) shared by the workbench tools and MCP. No GUI and no world state. |
| `rets-import` | Game-data import and setup support shared by the launcher and the embedding hosts (manifests, program data, text decoding). Not game behaviour. |
| `rets-content` | Game-data fetching: link resolution, resumable verified downloads, data-only unpacking and known-file recognition. Nothing downloaded is executed. |
| `rets-media` | Converts movies and sounds to modern formats and opens either form, so every reader goes through one door. |
| `rets-build-identity` | A macro that stamps a binary with the source revision it was compiled from. |

### Modern mode (preview)

| Crate | What it does |
|---|---|
| `rets-core` | The modern simulation: decide, commit, resolve, settle; rules in layers. |
| `rets-script` | WebAssembly scripts for mods, with a limit on their work. |
| `rets-ground`, `rets-match` | Hand the original maps to the modern core, and play a skirmish on it. |
| `rets-snapshot`, `rets-gpu` | A plain-data picture of a world after a step, and the GPU renderer that draws it. Used in the browser. |
| `rets-instance` | Several games side by side, such as the battle behind the menus. |
| `rets-frontend-ui`, `rets-ui-kit` | The modern menus' layout and input, and the vector interface art. |
| `rets-accuracy` | Runs the same trials on both cores and compares the numbers. |

### Experimental, standalone or planned

| Crate | Status |
|---|---|
| `rets-render` | Prototype modern renderer (presentation only, no simulation state). Its GPU path sits behind the optional `gpu` feature. Not used by the game. |
| `rets-platform` | Trait definitions for host observations shared by the game and tools. No windowing, graphics or audio backend is chosen there. Not used by the game. |
| `rets-mapgen` | Source-qualified classic map generation plus a separate extensible generation document. Terrain stages without a qualified source return their requirement instead of a map. The engine has its own random-map module. |
| `rets-net` | IP networking foundation. Makes no claim of full-match compatibility with the original. The game's lockstep protocol lives in `rets-engine`. |
| `rets-session-policy` | Pure checks for official solo commands. |
| `rets-online`, `rets-online-server`, `rets-online-client` | Online services: accounts, chat, game rooms and stats (core, server and game-side client). The client part is behind the Internet menu of Tiberian Sun and Firestorm. |
| `rets-wdt` | Asset-free World Domination Tour domain and map-generator handoff. |

The older emulated stack (`rets-sim`, `rets-rules`, `rets-quirks`, `rets-frontend` and the classic client) was retired on 2026-12-13 and is not part of the workspace.

## Layering

```mermaid
flowchart TD
  formats[rets-formats / rets-video] --> engine[rets-engine]
  derive[rets-engine-derive] --> engine
  engine --> game[rets-game]
  engine --> control[rets-control]
  control --> game
  game --> host[rets-host]
  control --> mcp[rets-engine-mcp]
  host --> mcp
  game --> window[desktop window and sound device]
  host --> embed[web / Apple / Windows hosts]
```

`rets-engine` has no windowing, audio-device or network-socket dependency. Everything that touches the operating system sits in `rets-game` (window, sound device, UDP) or in a host that embeds `rets-host`.

## How a frame flows

This is the Tiberian Sun and Firestorm path. One pass of the main loop is `Game::pass` in `rets-game`. It runs on every wake-up of the window, which is at most once per 16 ms tick; a simulation frame runs only when the frame timer says one is due (see [Game loop and determinism](Game-loop-and-determinism)).

```mermaid
flowchart LR
  input[mouse and keys] --> pass[Game::pass]
  pass --> draw[draw the view if needed]
  draw --> logic[logic frame if due]
  logic --> sound[turn cues into sound]
  sound --> present[present picture]
```

1. **Input.** The window turns mouse and key events into the game's own units (screen pixels, key numbers with shift/control/alt bits). Orders become events on the queue; nothing in input changes the world directly during a frame.
2. **Pass bookkeeping.** The sidebar, cursor, scrolling and tool tips update every pass, whether or not a frame is due.
3. **Draw.** If a frame is due, or something changed, the tactical view is drawn into a 16-bit page, then the sidebar and overlays. The picture of a frame is drawn before that frame's logic runs, as in the original.
4. **Simulation.** If a frame is due, `World::logic_ai` runs one logic frame (solo) or the network layer exchanges orders and then runs it (multiplayer).
5. **Sound.** The world's cues for the frame (sounds, speech, music requests) are turned into mixer voices; a device thread pulls samples from the mixer.
6. **Present.** The window converts the 16-bit page to 32-bit pixels, scales it to the largest size that fits and shows it.

Details: [Rendering and presentation](Rendering-and-presentation), [Content loading](Content-loading).
