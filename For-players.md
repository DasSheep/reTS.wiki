*Last verified against the current release state: 2026-12-24.*

## Play in your browser

All four games run at
**[rets-web.dassheep.tech](https://rets-web.dassheep.tech)**. Nothing to
install: open the page, add your game data once, and play. Tiberian Sun and
Firestorm are playable in full. Red Alert 2 and Yuri's Revenge are an early
preview.

1. Open the page and pick your game.
2. Choose **Add game data** and say where your game comes from: your own discs
   or installed game, a download link you already have, or, for Tiberian Sun
   and Firestorm, the freeware release.
3. Press **Play**. The original menus open.

reTS keeps the game data in the browser's own storage on your device. It is
not uploaded anywhere. A browser that runs short of space may clear that
storage; adding the game data again brings it back. The page can also be
installed as an app, which keeps its own storage and starts without a network
connection.

Use a current browser: reTS draws with WebGPU. Touch controls for phones and
tablets are there, but have been tried mostly in simulators.

## What works

| | Tiberian Sun and Firestorm | Red Alert 2 and Yuri's Revenge (early preview) |
|---|---|---|
| Skirmish | Yes | Yes |
| Campaigns with their movies | Yes | Yes, with the co-operative missions |
| Saving and loading | Yes | Yes |
| Random maps | Yes | Yes |
| Network play by IP address | Yes, on the desktop | Yes, on the desktop |
| Finding games on a local network | Yes; in the browser through a relay server | Yes, not yet in the browser |
| Internet menu (login, lobby, games) | Yes | Not yet |
| World Domination Tour | Yes, Firestorm | |
| Mods | Yes, see below | Not yet |
| Modern mode | Preview, see below | Not yet |

In the Red Alert 2 and Yuri's Revenge preview some features
are missing, and play can differ from the original. A saved game may not load in a
later version. Expect rough edges.

Network games have been tried between two programs or browsers, not yet with players in
different homes.

The [Status](https://rets.dassheep.tech/status) page lists what is done and what
is left, updated from the project's tracker.

## Modern mode

Pick Tiberian Sun or Firestorm and choose **Modern** on the start page. It opens
new menus over a live battle and plays skirmishes on a new simulation. On a phone or
tablet you get a screen made for thumbs, which plays on the classic engine for now.
Campaigns, saved games and network games run on the classic engine in either mode. Aircraft
that return to reload, superweapons and transports are not in Modern skirmishes yet.

## Mods for Tiberian Sun and Firestorm

Open **Mods** on the start page. Add a mod from an archive, or download a listed one from
its author's own server. Each mod version keeps its own saved games. The programs inside a mod are never run: reTS has
the features of Vinifera 1.1.0.0 and the changes of ts-patches built in. If a mod needs
something else, the page says so and lets you ask for it.

Without a mod, **Vinifera features** in Settings turns those features on for the
plain games. It is off unless you choose it.

## What you need

- Your own copy of the game data. reTS ships no game code or assets: no art,
  sound, music, movies, maps or rules. Tiberian Sun and Firestorm were made
  freeware by EA in 2010; Red Alert 2 and Yuri's Revenge are sold in the
  Command & Conquer collections.
- A current browser. The original games are old and light; reTS is built to
  run them at full speed without stutter.

## Desktop builds

There is no desktop download yet. Desktop builds for Windows, macOS and Linux
will be published on the project's
[GitHub releases](https://github.com/DasSheep/reTS/releases), and the
[devblog](https://rets.dassheep.tech/devblog) will announce them.

## Reporting a problem

If something plays differently from the original game, in any of the four, open an
[issue](https://github.com/DasSheep/reTS/issues) with the map, what you did,
and what happened. A screenshot or a recording helps.
