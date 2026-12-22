*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A reference for all 56 trigger event numbers (0 to 55) of Tiberian Sun. How events are combined, remembered and polled is on [Triggers and tags](Triggers-and-tags); what triggers then do is on [Trigger actions](Trigger-actions).

## Writing an event

`[Events]` holds one line per trigger: `id=count,` then three fields per event: **number**, **code**, **value**. Code 0 means the value is a number. Code 1 means it is a team type id, used by event 23.

A **house** value is a house type number. An **object type** value is the type's position in its list in the rules. A **waypoint** value is its number (A is 0).

## Reading the table

- **Kind**: **S** is a state, tested whenever the tag is offered anything. **M** is momentary, true only when that thing is reported. **M\*** is momentary and never remembered, even by a persistent trigger.
- **On**: where the event lets a tag be listened to: **C** cell, **O** object, **Z** map zone list, **H** house (polled each frame), **G** general (polled each frame).
- "Trigger's house" is the house on the `[Triggers]` line. "Named house" is the house in the value.

No event number is switched on or off by the Firestorm expansion in the code checked. Event 55 concerns the limpet drone. Which numbers first appeared with Firestorm is not established here.

## Events 0 to 18

| No. | Event | Value | Kind, On | When it is true |
|---|---|---|---|---|
| 0 | No event | none | S, CO | Never |
| 1 | Entered by | house, -1 for any | M\*, CO | A mobile object of that house steps onto the tagged cell (uncloaked), an infantryman enters the tagged object, or the tagged object is captured (the house compared is then its old owner) |
| 2 | Spied upon | none | M, O | **Nothing in the original reports it, so it never fires** |
| 3 | Thieved | house | M, H | **Never fires**, for the same reason |
| 4 | Discovered by player | none | M, CO | The player first discovers the carrier, if the player does not own it; also reported when the carrier is destroyed by an attacker |
| 5 | House discovered | house | S, H | The player has discovered any object of the named house |
| 6 | Attacked | none | M\*, O | The carrier takes a hit from an attacker (also reported as it dies). A house tag is also offered it when one of the house's buildings is hit, though this event alone does not make a tag a house tag |
| 7 | Destroyed | none | M, O | The carrier is destroyed **by an attacker** |
| 8 | Any event | none | S, COZHG | Always true |
| 9 | All units destroyed | house | S, H | The named house has no vehicles and no infantry |
| 10 | All buildings destroyed | house | S, H | The named house has no buildings |
| 11 | All destroyed | house | S, H | No buildings, vehicles or infantry |
| 12 | Credits at least | amount | S, H | Trigger's house has that much money or more |
| 13 | Elapsed time | seconds | S, G | The trigger's countdown has run out ([details](Triggers-and-tags#one-timer-per-trigger)) |
| 14 | Mission timer expired | none | S, G | The mission timer is running and stands at zero |
| 15 | Buildings lost | count | S, H | Trigger's house has lost at least that many buildings |
| 16 | Units lost | count | S, H | Trigger's house has lost at least that many units (infantry, vehicles, aircraft) |
| 17 | No factories left | none | S, H | Trigger's house has no buildings, or none on the map that produces anything |
| 18 | Civilians evacuated | none | M, H | **Never fires**: the evacuation is recorded, but nothing reports the event |

Notes on 9 to 11: aircraft are not counted, types marked insignificant are not counted, and buildings that count as vehicles are counted as units. If the number names no house in the scenario, these tests (and 5 and 30) pass.

## Events 19 to 37

| No. | Event | Value | Kind, On | When it is true |
|---|---|---|---|---|
| 19 | Has built building | building type | M, H | The last building the trigger's house produced is that type |
| 20 | Has built vehicle | vehicle type | M, H | The same for vehicles |
| 21 | Has built infantry | infantry type | M, H | The same for infantry |
| 22 | Has built aircraft | aircraft type | M, H | The same for aircraft |
| 23 | Team leaves map | team type (code 1) | M, G | A team of that type has no members left because it left the map. A team destroyed in combat does not count |
| 24 | Zone entry | house, -1 for any | M, CZ | An uncloaked mobile object of that house reaches a new cell while its **destination** lies in the same movement zone as the tagged cell |
| 25 | Crosses horizontal line | house, -1 for any | M, C | An uncloaked object steps into any cell of the map row that holds the tag |
| 26 | Crosses vertical line | house, -1 for any | M, C | The same for the column |
| 27 | Global is set | variable 0 to 49 | S, G | The global is on |
| 28 | Global is clear | variable | S, G | The global is off |
| 29 | Destroyed, not by infiltration | none | M, O | The carrier is destroyed by anything. Not reported when an infantryman is used up entering something |
| 30 | Low power | house | S, H | The named house produces less power than it drains |
| 31 | Bridge destroyed | none | M, C | A bridge span is broken where the tagged cell lies on or beside it |
| 32 | Building exists | building type | S, H | Trigger's house owns at least one of that type. One still being placed counts |
| 33 | Selected by player | none | M, O | The player selects the carrier, their own object. In a box selection only the first object selected reports it |
| 34 | Comes near waypoint | waypoint | M, O | The carrier finishes a cell step within 5 cells (1,280 leptons) of the waypoint |
| 35 | Enemy in spotlight | none | M, O | The carrier building's spotlight finds an enemy |
| 36 | Local is set | variable 0 to 49 | S, G | The local is on |
| 37 | Local is clear | variable | S, G | The local is off |

Events 19 to 22 are tested whenever the tag is polled, not only at the moment of production: "the last thing built" stays until the house builds another of that category. In a persistent trigger the event is then remembered for good.

## Events 38 to 55

| No. | Event | Value | Kind, On | When it is true |
|---|---|---|---|---|
| 38 | First damaged, by an attacker | none | M, O | The carrier was at full strength and an attacker changed that |
| 39 | Half health, by an attacker | none | M, O | A hit takes it from at least half to below half |
| 40 | Red health, by an attacker | none | M, O | A hit takes it from above the `ConditionRed` share of full strength to below it |
| 41 | First damaged, any cause | none | M, O | As 38, any cause |
| 42 | Half health, any cause | none | M, O | As 39, any cause |
| 43 | Red health, any cause | none | M, O | As 40, any cause |
| 44 | Attacked by house | house | M\*, O | The carrier survives a hit from an attacker of that house |
| 45 | Ambient light at or below | percent | S, G | Current ambient light is this value or lower (100 is normal) |
| 46 | Ambient light at or above | percent | S, G | This value or higher |
| 47 | Scenario time | seconds | S, G | At least that many seconds (15 frames each) since the start |
| 48 | Destroyed, any cause | none | M, O | The carrier is destroyed by anything, including being consumed by infiltration |
| 49 | Picked up crate | none | M, O | The carrier moves onto a crate whose overlay has `CrateTrigger=yes` |
| 50 | Any crate picked up | none | M, G | Such a crate was picked up by anyone this frame |
| 51 | Random delay | seconds | S, G | Countdown of about 50 to 150 percent of the value |
| 52 | Credits at most | amount | S, H | Trigger's house has that much money or less |
| 53 | Paralysed | none | M\*, O | The carrier is caught by an EMP or webbed |
| 54 | Enemy in spotlight, repeating | none | M\*, O | As 35, but never remembered |
| 55 | Limpeted | none | M, O | A limpet drone attaches to the carrier |

`ConditionRed` is in `[AudioVisual]`; the engine default is 0.5. It is the only threshold for events 40 and 43. A single blow that crosses both half and red reports only the red events.

## Quirks worth knowing

- A first hit by an attacker offers event 41 **twice**, once without and once with the attacker named.
- Event 44 compares the value with the attacker's house position in the game's house list. In scenarios that matches the house type number.
- A vehicle taken over by an entering infantryman still reports destruction at the takeover. Afterwards, while it carries an inheritable tag, its own death reports no destruction events (7, 29, 48), and the infantryman climbs out with the tag.

## Red Alert 2 and Yuri's Revenge

The engine reads and runs these events in part. Numbers 0 to 52 carry the same names as above. From 53 the lists differ: new events are inserted, and paralysed, repeating spotlight and limpeted move to later numbers. Behaviour of the shared numbers is not yet confirmed to match.

## Not covered

- The new Red Alert 2 and Yuri's Revenge events.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
