# reTS documentation

**reTS** is a standalone engine, written in Rust, for the isometric games
[Westwood Studios](https://rets.dassheep.tech/credits) created: **Tiberian Sun**, **Firestorm**, **Red Alert 2** and **Yuri's Revenge**.
It runs the original games from the player's own game data, and aims to match
them exactly: the same rules, the same timing, the same quirks.

*Last verified against the current engine and release state: 2026-12-22.*

> [!TIP]
> **Play it in your browser**
>
> All four games run in a browser at
> [rets-web.dassheep.tech](https://rets-web.dassheep.tech), with your own game
> data: Tiberian Sun and Firestorm in full, Red Alert 2 and Yuri's Revenge as
> an early preview. There is no desktop download yet, and the engine source is not yet
> published. See [For players](For-players).

## What exists today

- **A native engine for Tiberian Sun and Firestorm.** Map drawing, objects on
  the map and the game simulation are done and checked against the original
  game: drawing pixel by pixel, the simulation by comparing the full game state
  on every frame of the same recorded matches. The simulation is being checked
  again, with longer games played against the original.
- **Tiberian Sun and Firestorm, playable.** Skirmish and both campaigns from the
  original menus to the score screen, with the sidebar, radar, voices, music
  and movies, saving and loading, random maps, and network play by IP address
  (not yet in the browser).
- **Red Alert 2 and Yuri's Revenge, as an early preview** on the same engine.
  Skirmish and the campaigns run from the original menus, with the sidebar,
  radar, sound, movies, saving and loading, random maps and network play by IP
  address (not yet in the browser). Parts are missing or unfinished, and no
  comparison with the original games matches exactly yet. See the
  [Status](https://rets.dassheep.tech/status) page for what is left.
- **Play in a browser.** The same engine runs in a web browser at
  [rets-web.dassheep.tech](https://rets-web.dassheep.tech).
- **Touch screens and any window size** are being added: touch controls for
  phones and tablets, and a sidebar whose size is set apart from the
  battlefield's.

## What makes reTS different

- **Accuracy is the bar.** A system counts as done only when it matches the
  original game. Gameplay-affecting quirks are kept, not fixed.
- **Standalone.** No original executable and no compatibility layer; the
  engine reads the game's own data files.
- **One engine, distinct games.** Tiberian Sun, Firestorm, Red Alert 2 and
  Yuri's Revenge share what they really share, and keep their real differences.
- **Modern mode comes after fidelity.** Larger maps, more players and multicore
  simulation are planned on top of the faithful engine, as a separate option.

## How these docs are organised

This wiki is the project's documentation, written for human developers and for
LLM agents alike. The [website](https://rets.dassheep.tech) carries the status,
roadmap and devblog.

| You want to… | Start here |
|---|---|
| Play reTS | [For players](For-players) |
| Build the engine | [Build from source](Build-from-source), then [Running](Running-the-game) |
| Understand how it is put together | [Architecture overview](Architecture-overview) |
| Know exactly how the engine behaves | [Engine Reference](Engine-Reference) |
| Contribute | [Contributing](Contributing), [Conventions](Code-conventions), [Testing](Testing) |
| Mod the games | [For modders](For-modders) |
| Work on reTS with an AI agent | [For AI agents](For-AI-agents), [MCP gateway](MCP-gateway) |
| Follow progress | [Status](https://rets.dassheep.tech/status), [Roadmap](https://rets.dassheep.tech/roadmap), [Devblog](https://rets.dassheep.tech/devblog) |

For agents: the whole wiki is a git repository you can clone as markdown,
`git clone https://github.com/DasSheep/reTS.wiki.git`, and
[/status.json](https://rets.dassheep.tech/status.json) is the current status as
data. See [For AI agents](For-AI-agents).
