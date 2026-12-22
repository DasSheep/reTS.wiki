*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

The radar is the small map on the sidebar. It shows the ground the player has explored, a coloured point for every object the player can see, the outline of the current view, and closing, spinning squares that draw the eye to important places. It belongs to the local player only: nothing on it changes the game simulation. This page covers when the radar works, how the picture is built, what appears on it, what a click does, and how radar events behave.

## When the radar is available

The player has a working radar only when all of these hold:

- No ion storm is active (see [Ion storm](Ion-storm)).
- The house produces at least as much power as it uses (see [Power and low power](Power-and-low-power)).
- Either the scenario grants a free radar, or the house has a suitable radar building.

A suitable building is one of the player's own with `Radar=yes`, switched on, on the map, and not being sold or queued to be sold. In a campaign it must also have been discovered by the player.

A quirk of the original: only the first such building in the list is looked at. If it is stunned (for example by an [electromagnetic pulse](Electromagnetic-pulse)), the radar stays off even if a second radar building is healthy.

## Opening and closing

The radar panel is an animation from `RADAR.SHP`. Frame 0 is closed and frame 40 is fully open. It moves one frame every 4 ticks of the system timer (60 ticks a second), so opening takes a little under three seconds regardless of game speed. A sound plays when it starts opening and another when it starts closing.

The panel can show one of three things:

| Mode | Shows |
|---|---|
| Map | The radar picture |
| Movie | A [VQA movie](VQA-movies) played in the radar frame |
| Player list | Each player's name and kill count (multiplayer only, on a key press) |

When an open radar switches from one mode to another, it does not close fully. The animation restarts from frame 25 and runs up to 40 again. A movie has priority: a mode change requested while one plays is remembered and applied afterwards.

The player list has one row per multiplayer house. The kill count is units destroyed plus buildings destroyed. Defeated players are drawn in grey, names longer than 18 characters are cut off with a full stop, and an empty name shows as a row of underscores.

## Building the map picture

The picture area is at most 140 by 108 pixels, placed 15 right and 12 down inside the radar frame.

The map is first laid out as a grid that follows the isometric view: each cell is two entries wide and one high, and a cell at (X, Y) sits at column `X - Y` plus a fixed offset and row `X + Y` minus a fixed offset. The grid is then scaled:

1. Scale so the width becomes 140 pixels.
2. If the height would then be 108 or more, scale so the height becomes 108 instead.
3. Centre the result in the picture area.

Each pixel is the area-weighted average of the grid entries it covers.

**Worked example.** A grid 196 wide and 120 high scales by 140 / 196, giving a height of about 85.7. That is under 108, so the picture is 140 by 85, moved down 11 pixels to centre it.

## Ground colours

A cell takes its colour from the first of these that applies:

1. A tree or other terrain object standing on it.
2. A high bridge over it.
3. An overlay on it. Bridges, walls and similar use the overlay's own colour. Tiberium uses the colour of its overlay image or cell animation.
4. The terrain tile's two stored radar colours, one for the left half and one for the right.

Terrain colours are scaled by theater: in temperate by 1.0, in snow by 0.8. They are then blended toward a brighter shade (1.6 times in temperate, 1.1 times in snow) in proportion to the cell's height divided by 12, so high ground is lighter. See [Theaters and terrain tiles](Theaters-and-terrain-tiles).

A quirk: for the first twelve overlay kinds of the second and third Tiberium sets, the green and blue channels are swapped.

Unexplored cells are black.

## Objects on the radar

Each visible object is drawn in its house colour. Buildings cover a small block of points matching their foundation; everything else is one point. A mobile object just off the edge of the picture but still within the playable area is held at the edge. When objects share a point, the player's own come first.

Whether an object shows:

| Object | Shows when |
|---|---|
| Type marked `Invisible=yes` | Never |
| Type marked `RadarVisible=yes` | Always |
| Object under the player's control | Once discovered by the player |
| Other building | Not cloaked and not hidden by fog or shroud, or sensed by the player |
| Other mobile object | Not cloaked, not more than 20 leptons below ground, without the radar-invisible veteran ability, and not in fog or shroud; or sensed by the player |

Disguised infantry are drawn in the viewing player's own colour. See [Cloaking, sensors and stealth generators](Cloaking-sensors-and-stealth-generators) and [Veterancy and morale](Veterancy-and-morale).

### Damage flash

When one of your objects takes damage, a timer of `RadarCombatFlashTime` frames starts (default 21). The timer is divided into steps of `FlashFrameTime` frames (default 7), and the point is drawn in the inverted colour during every other step. With the defaults that is a single inverted blink, 7 frames long, in the middle of the 21.

## The view outline and clicking

A white rectangle marks the area the main view shows.

With nothing selected, pressing the left button on the radar centres the view there. The target is pulled inward from the map edges so the view does not leave the playable area.

With units selected, the radar also accepts orders: move, attack, enter, capture, sabotage and harvest. The cursor changes to a small version of the matching cursor. Any other order is not offered on the radar, and a left click then just moves the view. When the click lands on an object's point, that object is the target. A move order or a view jump there goes to the cell the object is heading for. See [Selection, orders and cursors](Selection-orders-and-cursors).

## Radar events

A radar event is a square that starts large, closes in on a cell while rotating, stops upright, and then fades from the screen.

### Kinds

| Number | Kind | Colour | Raised by |
|---|---|---|---|
| 0 | Combat | Orange to dark red | Triggers |
| 1 | Non-combat | Green | Triggers |
| 2 | Drop zone | Green | Triggers |
| 3 | Base attacked | Orange to dark red | One of your buildings being attacked, or triggers |
| 4 | Harvester attacked | Orange to dark red | Your harvester being hit, or triggers |
| 5 | Enemy sensed | Yellow | Your sensors finding a cloaked or underground enemy, or triggers |

The number is the value used by trigger action 55 (see [Trigger actions](Trigger-actions)).

### Keys in `[General]`

| Key | Default | Meaning |
|---|---|---|
| `RadarEventMinRadius` | 5 | Final size of the square |
| `RadarEventSpeed` | 1.0 | How much the radius shrinks per step |
| `RadarEventRotationSpeed` | 0.1 | Starting rotation per step, in radians |
| `RadarEventColorSpeed` | 0.05 | How fast the colour runs along the sides |
| `RadarEventSuppressionDistances` | empty list | Per kind, in cells |
| `RadarEventVisibilityDurations` | empty list | Per kind, in game frames |
| `RadarEventDurations` | empty list | Per kind, in game frames |
| `RadarCombatFlashTime` | 21 | Damage flash length, in frames |
| `FlashFrameTime` | 7 | Flash step length, in frames |

The three lists are indexed by the kind number.

### Life of a mark

1. The starting radius is the distance from the marked point to the farthest edge of the picture. The square starts turned 45 degrees.
2. Each step the radius shrinks by `RadarEventSpeed` down to the minimum, and the square turns.
3. Once at minimum size, rotation slows by 2 percent of the starting speed per step, down to one third of it, until the square reaches an upright angle.
4. It then stops, and two countdowns begin. The square stays on screen for the visibility duration. The event itself is remembered for the full duration.

A step happens each time the radar is drawn. So the closing motion follows drawing, while the two countdowns are counted in game frames.

### Suppression

The base attacked mark raised by damage comes at most once per `SpeakDelay`, together with its spoken warning. For combat, harvester attacked and enemy sensed events, a new mark is refused while a mark of the same kind is closer than that kind's suppression distance. A remembered but no longer visible mark still counts. When a mark is refused, the voice warning that would go with it is skipped too.

### Jumping to the last event

A keyboard command centres the view on the last noted place. Every new mark sets it, and so do the loss of one of your units or buildings, the arrival of friendly reinforcements, and a new unit or soldier leaving a factory. A quirk of the original: the factory case also fires for other human players' factories, so in multiplayer the key can jump to an opponent's factory. The reTS engine does not note factory exits. See [Keyboard commands and waypoint paths](Keyboard-commands-and-waypoint-paths).

## Red Alert 2 and Yuri's Revenge

The engine has separate radar code for these games. The same ideas apply (cell grid, object points, closing squares, suppression by kind), with more event kinds, among them unit produced, unit lost, building infiltrated, building captured, beacon placed, superweapon detected and activated, and ally attacked. The last eight event places are kept.

## Not covered

- Movie playback in the radar frame (see [VQA movies](VQA-movies)).
- Optional multiplayer beacons.
- Red Alert 2 and Yuri's Revenge availability rules and colours.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
