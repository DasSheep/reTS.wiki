*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A team's **script** is a list of up to 50 numbered steps, each written `number,value` in the script's section. This page lists every step number the game knows. How teams form and move is described in [Teams and task forces](Teams-and-task-forces).

## How steps run

- The team runs one step at a time, once per frame, until the step declares itself finished. It then moves to the next line.
- Lines are counted by their order in the section after gaps are removed.
- When the last line finishes, the team is disbanded.
- Steps marked **once** finish on the first frame. Steps marked **stays** have no end.
- The value is a plain integer whose meaning depends on the step. "Waypoint" means a waypoint number (0 is `A`).
- A team that regroups after losses starts its script again from the first line.

The game has no Firestorm check on any step number: all of 0 to 52 are accepted with or without the expansion. Which steps a map editor offers is not covered here.

## The steps

| No. | Step | Value | Behaviour |
|---|---|---|---|
| -1 | None | none | No effect. A team on this step, or on a number above 52, just waits |
| 0 | Attack | target class (below) | Attack until nothing of that class is found or no member has ammunition |
| 1 | Attack waypoint | waypoint | Attack the object standing there, or the cell. Ends when the target is gone or ammunition is out |
| 2 | Go berserk | none | Once. Soldiers only: they are set berserk |
| 3 | Move to waypoint | waypoint | If the leader cannot stand on the cell, a nearby cell is used. A cell outside the visible map makes the team leave the map |
| 4 | Move to cell | cell number | Cell is `x = value mod 128`, `y = value / 128`, so larger maps are not addressable correctly |
| 5 | Guard | seconds | Regroup and hold for `value × 15` frames |
| 6 | Jump to line | line number, first is 1 | Once. Loops have no counter |
| 7 | Win | none | Once. The **local player** wins, whoever owns the team |
| 8 | Unload | 0 to 3 | Transports unload, then members may leave the team (below) |
| 9 | Deploy | none | Vehicles that turn into buildings deploy; if blocked, the spot is asked to clear and the step retries until done |
| 10 | Follow friend | none | **Stays.** Keep by the nearest allied vehicle or soldier of another house, and attack its target |
| 11 | Do mission | mission number | **Stays.** Idle members take that mission (below) |
| 12 | Set global | variable | Once |
| 13 | Idle animation | 1 for the second, otherwise the first | Once. Soldiers only |
| 14 | Load | none | Members board the team's transport one at a time; ends when no transport has room or nobody is left outside |
| 15 | Spy on waypoint | waypoint | If something stands there, soldiers able to capture try to capture it and the others attack. An empty cell stalls the team |
| 16 | Patrol | waypoint | Move there, looking for targets in range every `PatrolScan` minutes (`[AI]`, default 0.016, about 14 frames), and attack what is found. Ends on arrival |
| 17 | Change script | script index | Switches the script but leaves it before the first line and not started (see below) |
| 18 | Change team type | team type index | Once. A new team of that type takes the members it has room for; the rest go free |
| 19 | Panic | none | Once. Soldiers that can feel fear get maximum fear |
| 20 | Change house | house type number | Once. Every member is captured by that house |
| 21 | Scatter | none | Once |
| 22 | Flee to shroud | none | Move to a shrouded cell near the team |
| 23 | Lose | none | Once. The **local player** loses |
| 24 | Play speech | speech number | Once. EVA line |
| 25 | Play sound | sound number | Once |
| 26 | Play movie | movie number | Once. Full screen |
| 27 | Play music | theme number | Once. Queues the track |
| 28 | Reduce Tiberium | none | Once. Removes all the Tiberium from the cell under each member; other cells are untouched |
| 29 | Begin production | none | Once. The team type's house starts production |
| 30 | Fire sale | none | Once. A computer house goes into its final all-out state: sells and attacks. No effect for a human house |
| 31 | Self destruct | none | Once. Each member takes damage equal to its strength with the C4 warhead |
| 32 | Start ion storm | duration in **frames** | Once. Nothing if a storm is running. Unlike trigger action 44, the value is not multiplied by 15. See [Ion storm](Ion-storm) |
| 33 | Stop ion storm | none | Once |
| 34 | Centre view | scroll speed 0 to 4 | Once. Scrolls to the team. Other values are not safe |
| 35 | Reshroud map | none | Once |
| 36 | Reveal map | none | Once |
| 37 | Delete members | none | Once. Members vanish with no death effects |
| 38 | Clear global | variable | Once |
| 39 | Set local | variable | Once |
| 40 | Clear local | variable | Once |
| 41 | Stop panic | none | Once. Soldiers only; the fearless are unaffected |
| 42 | Face direction | 0 to 7, 0 is north, clockwise | Turn once stopped. Finishes as soon as no member is moving, which can be while they are still turning |
| 43 | Wait until loaded | none | Waits until **every** member is filled to its passenger limit (members with no seats count as filled) |
| 44 | Unload truck | none | Once. `TRUCKB` members become `TRUCKA` |
| 45 | Load truck | none | Once. `TRUCKA` members become `TRUCKB` |
| 46 | Attack building by property | building and property | Attack the chosen building (below) |
| 47 | Move to building by property | building and property | Move next to it |
| 48 | Scout | none | Visit other houses in random order, near one of their buildings. Ends when all have been visited |
| 49 | Success | none | Once. Marks the team successful for [AI trigger](AI-triggers) weighting |
| 50 | Flash | flash count | Once. Members flash |
| 51 | Play animation | animation and loop count | Once. `value = animation index + loops × 65536`; one attached to each member |
| 52 | Talk bubble | 1, 2 (question), 3 (exclamation), 0 clears | Once. Over the first member |

## Details

### Attack classes (step 0)

| Value | Class |
|---|---|
| 0 | None: the step finishes at once |
| 1 | Anything |
| 2 | Buildings |
| 3 | Objects with Tiberium storage (harvesters and the like) |
| 4 | Infantry |
| 5 | Vehicles |
| 6 | Factories |
| 7 | Base defences |
| 8 | Threats; chooses the same way as 1 |
| 9 | Power plants |

Other values pick nothing and the step finishes. When a target is destroyed the step looks for the next one of the class.

### Unload (step 8)

The step waits until no member carries passengers. A transport standing on a building waits before unloading. Then:

| Value | Members with no seats (or ground units in an air-transport team) | Transports |
|---|---|---|
| 0 | stay | stay |
| 1 | leave the team | stay |
| 2 | stay | leave the team |
| 3 | leave the team | leave the team |

With `TransportsReturnOnUnload=yes`, transports always leave and head back to where they started moving. That memory is erased each time the script advances a line, so a transport emptied after a separate move step stays where it is.

### Do mission (step 11)

Missions by number: 0 Sleep, 1 Attack, 2 Move, 3 QMove, 4 Retreat, 5 Guard, 6 Sticky, 7 Enter, 8 Capture, 9 Harvest, 10 Area Guard, 11 Return, 12 Stop, 13 Ambush, 14 Hunt, 15 Unload, 16 Sabotage, 17 Construction, 18 Selling, 19 Repair, 20 Rescue, 21 Missile, 22 Harmless, 23 Open, 24 Patrol. See [Missions](Missions).

A member with no target and no destination that is more than twice `Stray` from the team's centre is first brought back (except for Area Guard).

### Building by property (steps 46 and 47)

`value = building type index + property × 65536`, where the property is 0 least threatened, 1 most threatened, 2 nearest, 3 farthest. Allied buildings are excluded (unless their owner is the house's current enemy). A building of the house's current enemy beats any other. With `OnlyTargetHouseEnemy=yes` only the enemy's count. The step finishes when no building is found. Step 46 picks another once its target is destroyed; step 47 also finishes on arrival.

### Change script (step 17)

The new script is loaded but nothing advances it to its first line, so the team stands idle. It begins only if something else restarts the script, such as the team regrouping and filling up again.

## Red Alert 2 and Yuri's Revenge

Numbers 0 to 52 keep their names. Red Alert 2 adds 53 gather at enemy, 54 gather at base, 55 Iron Curtain the team, 56 and 57 chronoshift preparations, 58 move to own building. Yuri's Revenge adds 59 attack building at waypoint, 60 enter grinder, 61 occupy tank bunker, 62 enter bio reactor, 63 occupy battle bunker, 64 garrison structure.

This is an early preview in the reTS engine. Steps 10, 13, 28, 44, 45 and 48 currently do nothing there, and 50 to 52 only signal the camera. Exact behaviour of the rest is not yet confirmed.

## Not covered

- The exact target scoring used by attack and patrol steps; see [Targeting and threat](Targeting-and-threat).
- Which cell the shroud step chooses.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
