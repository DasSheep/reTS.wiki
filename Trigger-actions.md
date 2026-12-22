*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately; presentation actions have no separate comparison). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A reference for all 106 trigger action numbers (0 to 105) of Tiberian Sun. Conditions are on [Trigger events](Trigger-events); how and when triggers fire is on [Triggers and tags](Triggers-and-tags). Actions run in the order written.

## Writing an action

`[Actions]` holds one line per trigger: `id=count,` then **eight fields per action**: number, code, value, four numbers `x,y,w,h`, and a waypoint in letters (`A`, `B`, ... `Z`, `AA`, ...).

| Code | The value field is |
|---|---|
| 0 | A number |
| 1 | A team type |
| 2 | A trigger type |
| 3 | A tag type |
| 4 | A team type, and the eighth field is then a number, not a waypoint (used by 101 and 105) |

For codes 1 to 4, `-1` means none, a value shorter than three characters is a position in the type list, and anything else is an id.

Two places can hold a waypoint, and each action reads only one of them. In the tables, **value = waypoint** means the third field holds the waypoint's **number**; **at waypoint** means the eighth field holds its **letters**.

"Trigger's house" is the house on the `[Triggers]` line. "Named house" is a house type number in the value field. "The player" is the local player.

The Firestorm expansion does not switch any action number on or off. 92 and 93 work the Firestorm defense; what they change on the map is the house's Firestorm wall sections. Which numbers first appeared with Firestorm is not established here.

## Winning, houses and the computer (0 to 15)

| No. | Action | Value | Effect |
|---|---|---|---|
| 0 | No action | none | Nothing |
| 1 | Winner is | house | If it is the player's house the player wins, otherwise loses |
| 2 | Loser is | house | If it is the player's house the player loses, otherwise wins |
| 3 | Production begins | house | The computer house may start producing |
| 4 | Create team | team (code 1) | Creates one team for the **team type's** house, ignoring its maximum count. No units are created; it [recruits](Teams-and-task-forces) |
| 5 | Destroy team | team | Disbands every team of the type; members survive |
| 6 | All to hunt | house | That house's mobile units on the map leave their teams and hunt |
| 7 | Reinforcement | team | Delivers the team as [reinforcements](Reinforcements) |
| 8 | Drop zone flare | at waypoint | Plays the harmless `DropZoneAnim` from `[AudioVisual]`. It reveals no shroud |
| 9 | Fire sale | house | Puts a computer house into its end game: sell off and attack. Nothing happens for a human house |
| 10 | Play movie | movie number | Full screen; the game waits |
| 11 | Text message | line number | Shows that line of the `[Tutorial]` section of TUTORIAL.INI for `MessageDelay` minutes |
| 12 | Destroy trigger | trigger (code 2) | Removes all running instances |
| 13 | Autocreate begins | house | Marks the house as alerted. Nothing in the original acts on that mark, so the action **does nothing** |
| 14 | Change house | house | Every object on the map carrying this trigger is captured by the named house |
| 15 | Allow win | none | Does nothing when run; see [Allow win](Triggers-and-tags#allow-win) |

## Map view, sound and triggers (16 to 31)

| No. | Action | Value | Effect |
|---|---|---|---|
| 16 | Reveal all | none | Uncovers the whole map for the player |
| 17 | Reveal around | value = waypoint | Uncovers `RevealTriggerRadius` cells (engine default 5) |
| 18 | Reveal zone | value = waypoint | For every cell sharing that waypoint's crusher movement zone, reveals a radius of 2 |
| 19 | Play sound | sound number | Not placed on the map |
| 20 | Play music | theme number | Queues the theme |
| 21 | Play speech | speech number | EVA line |
| 22 | Force trigger | trigger | Runs its actions without testing events |
| 23 | Start timer | none | Resumes the mission timer if stopped |
| 24 | Stop timer | none | Pauses it if running |
| 25 | Extend timer | seconds | Adds time |
| 26 | Shorten timer | seconds | Removes time, not below zero |
| 27 | Set timer | seconds | Sets and starts |
| 28 | Set global | variable | Turns it on |
| 29 | Clear global | variable | Turns it off |
| 30 | Base building | 0 or 1 | Switches the trigger's house's base building. Switching on also centres the base on its first construction yard |
| 31 | Grow shroud | none | Creeps the shroud back one step |

The timer counts 15 frames per second. Actions 25 and 26 also start a stopped timer. 17 and 18 do nothing once the whole map has been revealed, by 16 or otherwise.

## Objects, special weapons and effects (32 to 52)

| No. | Action | Value | Effect |
|---|---|---|---|
| 32 | Destroy attached | none | Every object carrying the trigger takes damage equal to its strength with `C4Warhead`. For a cell tag, the bridge at the cell is also attacked |
| 33 | One-time special weapon | superweapon number | Gives the trigger's house one shot, ready at once. Nothing if it already has the weapon |
| 34 | Repeating special weapon | superweapon number | Gives it permanently; no building needed |
| 35 | Preferred target | target type | Stored for the trigger's house, but **nothing reads it** |
| 36 | All change house | house | Everything the trigger's house owns is captured by the named house |
| 37 | Make ally | house | Trigger's house and named house ally **both ways**; -1 ignored |
| 38 | Make enemy | house | They become enemies both ways |
| 39 | Change zoom | number | Accepted and **does nothing** |
| 40 | Resize playable view | `x,y,w,h` fields | Changes the map's local bounds and rebuilds zones and radar; EVA announces new terrain |
| 41 | Play animation | animation number, at waypoint | Decoration only, on the bridge if there is one |
| 42 | Explosion | weapon number, at waypoint | The weapon's damage, warhead, explosion animation and light flash. A weapon named `EMPulseWeapon` also throws a pulse |
| 43 | Meteor impact | voxel animation number, at waypoint | Creates it; EVA warns of a meteor storm |
| 44 | Start ion storm | seconds | [Ion storm](Ion-storm) after the `IonStormWarning` delay; nothing if one is running |
| 45 | Stop ion storm | none | Ends it |
| 46 | Lock input | none | Player control off, EVA announces it |
| 47 | Unlock input | none | Control back |
| 48 | Centre view | scroll speed 0 to 4, at waypoint | Scrolls there; higher is faster. Other values are not safe |
| 49 | Zoom in | none | Zooms by `ZoomInFactor`, hides the mouse, ignores input, pauses one second |
| 50 | Zoom out | none | Restores the view |
| 51 | Reshroud | none | Covers the whole map again |
| 52 | Spotlight behaviour | 0 none, 1 sweep, 2 circle, 3 follow | For buildings carrying the trigger that have a spotlight |

Target types for 35: 0 none, 1 anything, 2 buildings, 3 harvesters and refineries, 4 infantry, 5 vehicles, 6 factories, 7 base defences, 8 threats near the base, 9 power.

## Triggers, map damage and lights (53 to 73)

| No. | Action | Value | Effect |
|---|---|---|---|
| 53 | Enable trigger | trigger | Enables all instances and restarts their timers |
| 54 | Disable trigger | trigger | Disables them |
| 55 | Radar event | 0 to 5, at waypoint | Radar ping: combat, non-combat, drop zone, base attacked, harvester attacked, enemy sensed |
| 56 | Set local | variable | On |
| 57 | Clear local | variable | Off |
| 58 | Meteor shower | size 0 to 3, at waypoint | 1, 5, 9 or 15 meteors plus 0 to 2, scattered about the waypoint in a spread that grows with the count |
| 59 | Reduce Tiberium | value = waypoint | Strips the **waypoint's cell only** (the original aims every step of its 5-cell loop at the same cell) |
| 60 | Sell attached | none | Sells buildings carrying the trigger |
| 61 | Turn attached off | none | Powers down those that drain power or need it |
| 62 | Turn attached on | none | Powers them back up unless stunned |
| 63 | Apply damage | value = waypoint | Five blasts of 100 with `C4Warhead`: at the centre and 85 leptons diagonally each way. Then up to four attempts to damage a bridge there |
| 64 | Small light flash | value = waypoint | Light only, strength 50 |
| 65 | Medium light flash | value = waypoint | Strength 100 |
| 66 | Large light flash | value = waypoint | Strength 300 |
| 67 | Announce win | none | Flags the player as winner without the usual savour delay |
| 68 | Announce lose | none | The same for losing |
| 69 | Force end | none | Ends the scenario; counts as a win if nothing was decided |
| 70 | Destroy tag | tag (code 3) | Removes the tag and its triggers |
| 71 | Ambient step | bit pattern of a number | How far light moves per step, as `AmbientChangeStep` |
| 72 | Ambient rate | bit pattern | Minutes between steps, as `AmbientChangeRate` |
| 73 | Ambient light | percent | New target level; during an ion storm it applies afterwards |

**71 and 72 quirk:** the value field is read as a whole number and then reinterpreted as a 32-bit floating-point number. Writing `0.2` does not work; you must write the integer with the same bits (for 0.2 that is `1045220557`).

## Computer behaviour and waking (74 to 91)

| No. | Action | Value | Effect |
|---|---|---|---|
| 74 | Start [AI triggers](AI-triggers) | house | Switches them on for the named house |
| 75 | Stop AI triggers | house | Switches them off |
| 76 | AI trigger team ratio | percent | Sets the trigger's house's chance of drawing from [AI triggers](AI-triggers) |
| 77 | Team aircraft ratio | percent | Stored for the trigger's house, but **nothing reads it** |
| 78 | Team infantry ratio | percent | The same: no effect |
| 79 | Team vehicle ratio | percent | The same: no effect |
| 80 | Reinforcement at waypoint | team, at waypoint | As 7 but arriving at this waypoint |
| 81 | Wake self | none | Sleeping or harmless non-building carriers of the trigger go to guard |
| 82 | Wake all sleepers | none | Sleeping mobile units **not** owned by the trigger's house go to guard |
| 83 | Wake all harmless | none | Harmless mobile units that the trigger's house **does** own go to guard |
| 84 | Wake group | group number | Sleeping or harmless units of that group go to guard |
| 85 | Vein growth | 0 or 1 | Off or on |
| 86 | Tiberium growth | 0 or 1 | Off or on |
| 87 | Ice growth | 0 or 1 | Off or on |
| 88 | Particle effect | particle system number, at waypoint | Creates it on the ground |
| 89 | Remove particles | at waypoint | Deletes particle systems on that cell |
| 90 | Lightning strike | at waypoint | One ion storm bolt, with or without a storm |
| 91 | Go berserk | none | Infantry carrying the trigger go berserk: they can then pick allies as targets |

Action 84 has an indexing slip in the original: it walks its list of mobile units using the length of the longer list of all units and buildings, so it reads past the end. The reTS engine visits only real units.

## Superweapons, sound and teams (92 to 105)

| No. | Action | Value | Effect |
|---|---|---|---|
| 92 | Firestorm defense on | none | Raises the trigger's house's Firestorm wall if it is down. A human house's defense must be charged and ready; a computer house's rises regardless of charge |
| 93 | Firestorm defense off | none | Lowers it if it is up |
| 94 | Ion cannon | at waypoint | The blast, with no charge needed |
| 95 | Cluster missile | at waypoint | The `MultiLauncher` weapon, launched from the nearest map edge |
| 96 | Chemical missile | at waypoint | The `ChemLauncher` weapon, likewise |
| 97 | Toggle train cargo | none | Flips whether destroyed cargo trains drop crates |
| 98 | Sound at random waypoint | sound number | Picks one of the defined waypoints with the game's random numbers |
| 99 | Sound at waypoint | sound number, at waypoint | Heard according to distance |
| 100 | In-game movie | movie number | Plays without stopping the game |
| 101 | Flash team | code 4: team, then frames | All members of all teams of the type flash |
| 102 | Disable speech | none | Silences EVA |
| 103 | Enable speech | none | Restores EVA |
| 104 | Set group | group number | Sets the group of the **one object** that set off the trigger |
| 105 | Talk bubble | code 4: team, then 1, 2 (question) or 3 (exclamation) | A bubble over a member of the first live team of the type, also uncovering 2 cells around it for the player. Bubble 0, or no team named, clears the bubble; a named type with no live team changes nothing |

See [Superweapons](Superweapons) for what 94 to 96 launch and [Sound effects and mixing](Sound-effects-and-mixing) for sound numbering.

## Red Alert 2 and Yuri's Revenge

The engine reads and runs these actions in part. Numbers 0 to 100 carry the same names as above. From 101 the lists differ, and the later games add many more. Behaviour of the shared numbers is not yet confirmed to match.

## Not covered

- What is drawn and heard for presentation actions in the reTS front end has not been checked action by action.
- The Red Alert 2 and Yuri's Revenge additions.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
