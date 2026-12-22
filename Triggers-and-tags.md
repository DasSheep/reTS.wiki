*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Scripted missions are built from **triggers** and **tags**. A trigger is a set of events (the conditions) and a list of actions (the effects). A tag is what carries triggers: it rides on objects, cells, houses or the general game logic, decides how often the trigger can fire, and is what gets destroyed when it is used up. The events and actions are listed by number in [Trigger events](Trigger-events) and [Trigger actions](Trigger-actions).

## Map sections

| Section | Line format | Notes |
|---|---|---|
| `[Triggers]` | `id=house,linked,name,disabled,easy,medium,hard,inherit` | `house` is a house type name; `<none>` means the first house type, not "nobody". `linked` is another trigger id or `<none>` |
| `[Events]` | `id=count, then number,code,value per event` | Same id as the trigger. See [Trigger events](Trigger-events) |
| `[Actions]` | `id=count, then eight fields per action` | Same id as the trigger. See [Trigger actions](Trigger-actions) |
| `[Tags]` | `id=persistence,name,trigger` | Persistence 0, 1 or 2 |
| `[CellTags]` | `cell=tag` | Puts a tag on a map cell; a cell that already has a tag keeps it |
| `[VariableNames]` | `index=name,value` | The scenario's local variables. In the rules file the same section names the global ones |

Placed objects name their tag on their own map line. All objects naming the same tag share **one** instance of it, which counts its carriers.

`disabled` is 0 for a trigger that starts enabled and non-zero for one that waits for an "enable trigger" action. The **three difficulty flags have no effect** in the original: each starts switched on and the reader only ever switches it on, so a 0 changes nothing. `inherit` marks a tag to be passed on in some hand-overs, such as a vehicle taken over by an entering soldier.

## Chains of linked triggers

The `linked` field chains triggers together. A tag names the first one, and creating the tag creates one running trigger for every member of the chain. All of them receive every event the tag receives; each tests its own events and runs its own actions. The chain is evaluated from the last linked trigger back to the one the tag names.

## Where a tag is listened to

When a scenario starts, each tag type is examined: every event of every trigger in its chain (and a few actions) says what it can attach to. The union decides which lists the tag goes on.

| Kind | How its triggers are offered events |
|---|---|
| Cell (`[CellTags]`) | Objects entering or crossing the cell |
| Object | Things happening to a carrier: damaged, destroyed, discovered, selected and so on |
| Map | Every time a mobile object reaches a new cell (zone entry) |
| House | Every frame, from the house of the trigger the tag names |
| General | Every frame, from the game logic |

A tag can be on several lists at once. Adding a time or variable event to an object's trigger therefore puts its tag on the general list too, where it is polled every frame with no object.

## Order inside a frame

1. **General tags** are polled first, at the start of the logic update. Each gets, as they apply: "crate picked up", the four variable events (only if a variable changed), the two ambient light events (only if the light stepped), elapsed time, random time, and "mission timer expired". The first of these that fires the tag ends its turn for that frame.
2. Teams and objects then act. Object, cell and zone events happen here, at the moment of the deed.
3. Each house then polls its **house tags**.

After the general pass the "changed" marks are cleared and a mission timer that reached zero is stopped. If a general tag removes itself while firing, the next tag in the list can be skipped for that frame.

## Testing one trigger

A disabled or already condemned trigger ignores everything. Otherwise **every** event in the list must be true in the same pass, or already remembered. There is no OR: use two triggers.

Events fall into two groups. **State events** (credits, variables, unit counts, elapsed time and so on) are examined whenever the tag is offered anything at all. **Momentary events** (attacked, destroyed, entered, discovered and so on) are true only in the pass that reports that very thing.

The rules for memory are unusual:

- In a **persistent** trigger (persistence 2), a momentary event that has been seen is remembered and stays true. Exceptions, which must happen again each time: entered (1), attacked (6), attacked by a house (44), paralysed (53) and the repeating spotlight event (54).
- In a volatile or semi-persistent trigger nothing is remembered, so two momentary events must arrive in one report, which in practice means they seldom combine.
- One quirk breaks this: when a zone, line-crossing, "building exists", "has built" or "team left map" event passes, the trigger behaves as persistent for that event and the ones tested after it (the ones written **before** it in the line, since events are tested last to first). Entry event 1 also does this but is itself never remembered.
- Nothing forgets a remembered event. Enabling a trigger only restarts its timers. So a persistent trigger with a "has built" event stays satisfied for the rest of the mission.

### One timer per trigger

Elapsed time (13) and random delay (51) share a single countdown per running trigger. It is set in **seconds times 15 frames** when the trigger is created, again when it is enabled, each time all events of a persistent (or quirk-persistent) trigger pass, and when a variable the trigger watches changes. A random delay of N seconds is N/2 (rounded down) plus a random whole number from 0 to N, so roughly 50 to 150 percent. It draws from the game's [random number generator](Random-number-generator) each time it is set. If a trigger has both events, the one written first in the line wins.

## Persistence

| Value | Name | What happens when the events pass |
|---|---|---|
| 0 | Volatile | Actions run, the carrier lets go, and the whole tag is destroyed |
| 1 | Semi-persistent | If only one carrier is left: actions run and the tag is destroyed. Otherwise the carrier just detaches and nothing runs |
| 2 | Persistent | Actions run; the tag stays |

Semi-persistent is how "destroy all of these" is made: give several objects the same tag and the action runs when the last one triggers it. A semi-persistent tag with **no** object or cell carrying it (one that is only on the general or house lists) never fires.

Because a volatile tag is destroyed as a whole, the first trigger of a chain to fire takes the others with it (they can still fire in that same pass). Actions run in the order written. A tag does not re-enter itself while it is firing.

A house tag that is not first in its house's list is **offered again at once** after it fires. For a persistent trigger whose conditions stay true (low power, for instance) the code as written would repeat it without end. Put such conditions in a volatile trigger, or pair them with an elapsed time event.

## Forcing, enabling, destroying

- **Force trigger** runs the actions of every running trigger of that type without testing events. It does not use the trigger up, and does nothing to a disabled one.
- **Enable** and **disable** switch every running instance; enabling restarts the timers.
- **Destroy trigger** removes the running instances. **Destroy tag** removes the tag and its triggers from everything.

## Allow win

In a campaign, each tag type with the "allow win" action (15) adds one block to the house of its trigger when the scenario starts. The house cannot win while blocked. The block is removed only when that **tag is destroyed**, and the win is then held back four more seconds. A persistent tag is not destroyed by firing, so it blocks until something destroys it.

## Variables

There are 50 **local** and 50 **global** variables, each on or off. Globals are carried between campaign missions. Setting a variable to a new value restarts the timers of triggers that watch it, so "global 3 set, then 20 seconds elapsed" counts 20 seconds from the change. An index outside 0 to 49 is ignored when set; do not rely on what testing one does. Variables can be changed by trigger actions and by [script steps](Script-actions).

## Red Alert 2 and Yuri's Revenge

Partly implemented. The engine reads triggers and tags and runs general, house, object and cell tags. One confirmed difference: house tags are polled **every eighth frame**, from the last to the first, and are not re-offered after firing. The event and action lists are longer than in Tiberian Sun. The rest of this page is not yet confirmed for these games.

## Not covered

- Which objects pass their tags on in every hand-over case.
- How the map editor presents these sections.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
