*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The player selects objects, moves the mouse over the map, and clicks. The cursor previews what the click will do, and the click turns into orders for everything selected. This page covers how objects are picked, how a click is turned into an action, which cursor goes with it, and what is drawn around selected objects. Selection belongs to your machine only; it is the resulting orders that reach the simulation (see [Lockstep orders and network play](Lockstep-orders-and-network-play)).

## Selecting

### Picking one object

The game looks at the objects drawn on screen and takes the one whose draw point is nearest the mouse, measured as `dx² + dy² / 2`, if that value is under 200. So the hit area is taller than it is wide. If none qualifies, it takes whatever stands in the cell under the mouse. Objects hidden by shroud, fog or cloak cannot be picked.

### Dragging a box

A left press becomes a selection box once the mouse has moved 5 pixels or more. Releasing selects your own selectable units inside it. Buildings are left out, except those that can pack up into a vehicle (construction yards and buildings marked `IsMobileWar`, the mobile war factory, excluded). Without Shift, the previous selection is cleared first.

### Rules that apply to any selection

- Objects with `Selectable=no` are never selected.
- Selecting another player's object clears the selection first, and only one such object can be selected at a time.
- Nothing can be selected while a building is waiting to be placed.
- A type marked `Leader=yes` goes to the front of the selection.
- What you selected of another player's is dropped once shroud covers it.

Keyboard ways of selecting are listed in [Keyboard commands and waypoint paths](Keyboard-commands-and-waypoint-paths).

## From click to action

With objects selected, one of them is chosen to decide the cursor:

| Rank | Selected object |
|---|---|
| Highest | Armed, mobile, with positive damage |
| | Armed and mobile |
| | Armed building |
| | Unarmed |
| Lowest | Immobilised (for example stunned) |

On the click itself, each selected object works out its own action against the clicked object, so a mixed group can do different things. A move to open ground is handled as a group.

### Held keys

For a unit of yours over an object:

| Keys | Result |
|---|---|
| Ctrl + Alt | Area guard |
| Alt | Move, even where the normal click would do something else |
| Shift | Add the object to the selection or remove it |
| Ctrl | Attack, even a friend or an object that is not normally a target |

### Common outcomes

The order of checks depends on the kind of unit, but the main results are:

| Selected | Over | Action |
|---|---|---|
| A single object | Itself | Deploy or unload, if it can |
| Armed unit | Enemy target | Attack |
| Unit | Friend that can take it aboard | Enter |
| Engineer | Damaged friendly building | Repair |
| Engineer | Capturable enemy building | Capture, or damage it while its health is above `EngineerCaptureLevel` |
| Healer | Damaged ally it can treat | Heal |
| Unit with repair weapon | Damaged allied vehicle | Repair |
| Harvester | Tiberium in sight | Harvest |
| Unit | Tunnel mouth | Enter the tunnel |
| Factory | Ground, with Alt | Set the rally point |
| Mobile unit | Ground it cannot enter | No move |

A click on a shrouded cell can only be a move (or a waypoint patrol), and only for types allowed to move into shroud (`MoveToShroud`, default yes). In a campaign the same applies to an object standing under shroud. Targets under ground cannot be attacked.

### Modes and special targeting

With nothing selected, the sell, repair, power, waypoint and superweapon modes decide the action instead. See [Sidebar routing](Sidebar-routing).

## Right click

A right click cancels one thing, in this order:

1. A building waiting to be placed.
2. Repair, sell or power mode.
3. Superweapon targeting.
4. Waypoint mode.
5. Otherwise, the whole selection.

A right button held and dragged scrolls the view and cancels nothing.

## Cursors

Cursors are frames of `MOUSE.SHP`. Animated ones change frame every 4 ticks of the system timer.

| Cursor | First frame | Frames |
|---|---|---|
| Normal | 0 | 1 |
| Can select | 18 | 13 |
| Can move | 31 | 10 |
| No move | 41 | 1 |
| Attack in range, single unit | 53 | 5 |
| Attack | 58 | 5 |
| Area guard | 68 | 5 |
| Enter | 89 | 10 |
| No enter | 99 | 1 |
| Deploy | 110 | 9 |
| No deploy | 119 | 1 |
| Sell building | 129 | 10 |
| Sell unit | 139 | 10 |
| No sell | 149 | 1 |
| Engineer repair | 150 | 20 |
| Repair mode | 170 | 20 |
| No repair | 190 | 1 |

Over shroud the cursor gives away nothing: an attack shows as a move, selecting, entering or capturing shows the plain pointer, and sell or repair show their "no" forms.

The "attack in range" cursor appears only when exactly one object is selected and the target is within its weapon range. The radar uses small versions of a few cursors (see [Radar and radar events](Radar-and-radar-events)).

## What is drawn around the selection

### Health bars

A selected unit gets a bracket from `SELECT.SHP` and a row of health pips: 8 for infantry, 17 for other units, filled in proportion to health. Buildings get a box outline and a health bar along the top edge. The colour is green, then yellow at or below `ConditionYellow`, then red at or below `ConditionRed` (both in `[AudioVisual]`).

Cargo, ammunition, stored Tiberium and similar pips are shown only for allies' objects and for buildings you have spied on.

### Order lines

After you give an order or select something, lines are shown for 25 frames from your selected mobile units: red from the gun to an attack target, or green to the end of the route. They can be turned off with `UnitActionLines` in `[Options]`.

A selected factory of yours shows a moving dashed green line to its rally point.

## Red Alert 2 and Yuri's Revenge

The engine has its own action and cursor code for these games. The same pattern holds (hover picks an action, each selected object answers the click), with additional actions and cursors. A double click on a unit selects others of its type.

## Not covered

- Voice responses (see [Sound effects and mixing](Sound-effects-and-mixing)).
- Edge scrolling and scroll cursors.
- The full per-unit order of action checks.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
