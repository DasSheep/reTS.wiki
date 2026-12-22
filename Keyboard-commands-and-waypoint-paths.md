*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Keyboard commands are named actions such as `StopObject` or `TeamSelect_1`, each bound to a key in `KEYBOARD.INI`. Waypoint paths are lists of numbered points that you lay out on the map and then send units along; at each point a unit behaves as if you had clicked there for it. This page lists the commands, their keys and the waypoint rules.

## How bindings work

The game reads the `[Hotkey]` section of `KEYBOARD.INI`. Each line is `CommandName=code`, and a code of 0 means unbound.

The code is a Windows virtual key number plus flags:

| Add | For |
|---|---|
| 256 | Shift |
| 512 | Ctrl |
| 1024 | Alt |
| 2048 | A key of the separate (grey) block, such as the arrow keys as opposed to the number pad |

Two bindings are fixed, whatever the file says: **Delete** deletes a waypoint and **Esc** opens the options menu. If nothing else is bound to them, **Space** also opens the options and **Tab** toggles the radar.

The keyboard options screen groups commands into Interface, Team, Selection and Control. Accepting it writes your bindings out to `Keyboard.ini`. Resetting deletes your file and reloads the game's own.

## Commands and default keys

The keys below are the ones the reTS engine uses when it finds no `KEYBOARD.INI`. They are meant to match the stock file; your own install's file takes precedence.

### Selection and teams

| Command | Key | Effect |
|---|---|---|
| `TeamCreate_1` to `_10` | Ctrl + 1..9, 0 | Make the selection this team |
| `TeamSelect_1` to `_10` | 1..9, 0 | Select the team |
| `TeamAddSelect_1` to `_10` | Shift + 1..9, 0 | Add the team to the selection |
| `TeamCenter_1` to `_10` | Alt + 1..9, 0 | Select the team and centre on it |
| `NextObject` / `PreviousObject` | N / B | Select the next or previous unit and centre on it |
| `SelectView` | E | Select your units on screen |
| `SelectType` | T | Select every unit on screen of the types already selected |
| `CenterView` | 5 on the number pad (Num Lock off) | Centre on the selection |
| `CenterBase` | H | Centre on your base |

The team, `NextObject` and `PreviousObject` commands also switch off the waypoint, repair, sell and power cursors.

Creating a team removes its old members that are not selected. `NextObject` and `PreviousObject` walk only your mobile units. When centring on more than two objects, the one farthest from the average is left out, so a single straggler does not drag the view away. `CenterBase` prefers a construction yard, then any building, then a base vehicle.

### Orders

| Command | Key | Effect |
|---|---|---|
| `StopObject` | S | Stop |
| `DeployObject` | D | Deploy, where the unit can |
| `GuardObject` | G | Area guard, for units that can both move and fire |
| `ScatterObject` | X | Scatter |
| `ToggleAlliance` | A | Multiplayer: ally with the other human player who owns the selected object, or break the alliance, when the game allows it |

Stop, deploy and scatter are sent as orders (see [Lockstep orders and network play](Lockstep-orders-and-network-play)).

### Interface

| Command | Key | Effect |
|---|---|---|
| `Options` | Esc | Options menu |
| `ToggleRepair` | R | Repair cursor |
| `ToggleSell` | none | Sell cursor |
| `TogglePower` | P | Power cursor |
| `WaypointMode` | W | Waypoint mode on or off |
| `DeleteWaypoint` | Delete, also the minus key | Delete the waypoint being held |
| `ToggleRadar` | none (Tab) | In multiplayer, switch between map and player list |
| `CenterOnRadarEvent` | V | Go to the last [radar event](Radar-and-radar-events) |
| `Follow` | F | Follow the selected object with the view; press again to stop |
| `View1` to `View4` | F9 to F12 | Go to a saved view |
| `SetView1` to `SetView4` | Ctrl + F9 to F12 | Save the current view |
| `ScrollNorth`, `ScrollEast`, `ScrollSouth`, `ScrollWest` | none | Scroll the map |
| `SidebarUp` / `SidebarDown` | Up / Down arrow | Scroll the sidebar |
| `SidebarPageUp` / `SidebarPageDown` | Left / Right arrow | Page the sidebar |
| `LeftSidebarUp` / `LeftSidebarDown` | Number pad Home / End | Scroll the left column |
| `RightSidebarUp` / `RightSidebarDown` | Number pad Page Up / Page Down | Scroll the right column |
| `LeftSidebarPageUp`, `LeftSidebarPageDown`, `RightSidebarPageUp`, `RightSidebarPageDown` | none | Page one column |
| `ScreenCapture` | Ctrl + C | Save a screenshot |
| `PageUser` | none | Internet games only |

The original saves screenshots as `SCRNnnnn.PCX`; the reTS engine writes PNG.

### Keys held during a click

| Held key | Meaning |
|---|---|
| Alt | Force move |
| Ctrl | Force fire |
| Shift | Add to the selection; also closes a waypoint loop |
| Q | Queue a move |

These four are built in. See [Selection, orders and cursors](Selection-orders-and-cursors).

## Waypoint paths

### Limits

| Rule | Value |
|---|---|
| Paths per player | 12 |
| Waypoints per path | `MaxWaypointPathLength` in `[General]`, default 15 |
| Cells | Two different paths cannot share a cell |

### Laying out a path

Pressing W enters waypoint mode on the first empty path and clears your selection. If all twelve paths are in use, the mode does not start. Then:

- **Click an empty cell** to add the next waypoint. Each shows its number, starting at 0.
- **Click a waypoint** of any path, with nothing selected, to open waypoint mode on that path.
- **In waypoint mode, click a waypoint** to pick it up and switch to its path. It follows the mouse over free cells; click again to drop it.
- **Shift-click a waypoint** of the current path (not its last) to make the path loop back to it.
- **Press Delete** while holding a waypoint to remove it.

A looped path accepts no more waypoints. The mode switches off by itself when a path reaches its maximum length. Leaving the mode while holding a waypoint puts it back where it was.

Two consequences of these rules:

- A path that is already at maximum length cannot be looped, because looping needs room to add.
- Deleting the last waypoint, or the one the loop returns to, removes the loop. Deleting an earlier one keeps the loop on the same *number*, so it now returns to a different point.

Each path has its own colour, taken from `WAYPOINT.PAL`. The path you are working on is drawn with a moving dashed line.

### Following a path

With units selected, click a waypoint. Each unit then goes to it and on through the path. At each waypoint the unit receives the order that a click on that cell would give it:

- An enemy there is dealt with as a click on it would be, usually by attacking.
- A friendly repair or reload building is used if the unit needs it.
- Otherwise the unit moves there. If the cell is taken, it keeps the same offset from the waypoint and goes beside it.

The unit moves on when it runs out of orders. An aircraft flies on once it is within one cell, without landing. Moving a waypoint redirects the units heading for it; deleting it renumbers the rest, and units bound for later points keep going to them. A unit that can do nothing at a waypoint leaves the path.

**Worked example.** Place points 0, 1 and 2, then Shift-click point 1. A unit sent to point 0 visits 0, 1, 2, then 1, 2, 1, 2 and so on: point 0 is the approach and 1 and 2 form the patrol.

## Red Alert 2 and Yuri's Revenge

The engine reads `KEYBOARD.INI` (`KEYBOARDMD.INI` for Yuri's Revenge) from the installed game. These games add commands and have their own waypoint ("planning") mode, which this page does not describe.

## Not covered

- Chat keys and optional extra commands beyond the base game.
- Mouse actions and cursors (see [Selection, orders and cursors](Selection-orders-and-cursors)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
