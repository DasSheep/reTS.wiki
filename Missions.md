*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Every vehicle, soldier, aircraft and building carries a **mission**: the standing order it is acting on, such as Guard, Move or Harvest. The mission runs as a small state machine. Its handler is called, does one step, and says how many frames to wait before the next call. Each mission also has a section in RULES.INI that sets its speed of reaction and what the object may do while on it.

## The missions

The name is also the RULES.INI section name.

| No. | Name | Outline |
|---|---|---|
| 0 | Sleep | Does nothing |
| 1 | Attack | Closes on the target and fights; without a target, goes idle |
| 2 | Move | Travels to the destination, then goes idle |
| 3 | QMove | Queued move: stored as Move when assigned |
| 4 | Retreat | Heads for a cell on the map edge |
| 5 | Guard | Waits and picks up targets in range |
| 6 | Sticky | Runs the Guard handler, but will not take up queued missions |
| 7 | Enter | Docks with or boards its contact |
| 8 | Capture | Walks into a building |
| 9 | Harvest | Gathers Tiberium |
| 10 | Area Guard | Guards a spot and returns to it |
| 11 | Return | No behaviour of its own |
| 12 | Stop | No behaviour of its own |
| 13 | Ambush | No behaviour of its own |
| 14 | Hunt | Searches the whole map for targets |
| 15 | Unload | Lets passengers out, dumps a load, or opens a factory door |
| 16 | Sabotage | Runs the Capture handler |
| 17 | Construction | A building rising |
| 18 | Selling | A building being sold |
| 19 | Repair | Repair, rearm or treatment work |
| 20 | Rescue | Deals with threats, goes where its house says, then area-guards |
| 21 | Missile | A missile silo firing |
| 22 | Harmless | No behaviour of its own |
| 23 | Open | A gate opening and closing |
| 24 | Patrol | Follows patrol points |

A handler that a kind of object does not replace just waits **450 frames** (30 seconds). That is why Sleep, Harmless, Stop, Ambush and Return look inert. An object with no mission runs the same wait as Sleep.

## Current, queued and suspended

An object holds three mission slots.

| Operation | Effect |
|---|---|
| Set | Becomes current at once; the queue is cleared |
| Assign | Goes in the queue. Ignored while the current mission is Selling. Assigning the current mission again with an empty queue does nothing |
| Take up (commence) | The queued mission becomes current, the step counter returns to 0 and the wait timer to 0 |
| Override | Becomes current at once; the queued mission, or else the current one, is saved. Ignored while Selling |
| Restore | The saved mission becomes current again |

Taking up happens only when the object is ready:

- **Vehicles** refuse while on Sticky or Rescue, while dumping a load, and (except for Enter) while moving on the ground, unless on Guard, or attacking without a target, or waiting after unloading. A vehicle with its doors still open, or sitting in or just outside a weapons factory, also waits in some cases.
- **Infantry** refuse on Sticky or Rescue, while firing or falling, while moving (except on Guard, Hunt, or Attack without a target), and during animations that may not be interrupted.
- **Buildings** wait for a ready flag set by their animation or their own logic.
- **Aircraft** wait for a ready flag and refuse on Sticky, Rescue or during a locked straight run.

## Running a mission

On each object's turn, if its wait timer is 0 and it has strength left, the handler for the current mission runs and its return value becomes the timer.

Most combat and movement handlers return **`Rate` in frames plus a random 0 to 2**, drawn from the scenario generator. Exceptions worth knowing:

| Case | Wait |
|---|---|
| Guard, mobile object still reloading | the reload time left; no random number is drawn |
| Area Guard | `Rate` + 1 to 5; aircraft double `Rate` first |
| Guard, armed building | `AARate` + 0 to 2 |
| Guard, unarmed building with `HasStupidGuardMode=yes` (**the default**) | 100 |
| Guard, other unarmed building with `UnitRepair=yes` | `Rate` + 0 to 2 |
| Guard, other unarmed building | `Rate` * 3 + 0 to 2 |
| Anti-aircraft building (`SAM`) attacking | 1 |

A quirk: a player's armed aircraft docked on the ground, with no target and no reload to wait for, returns the **number of the Guard mission** as its delay, so it waits 5 frames.

## Outline of the common handlers

- **Guard** (vehicles, infantry): if there is no target, look for one in weapon range, and play an idle animation if none is found. Computer harvesters with a dock go straight back to Harvest; a computer's undeployed base vehicle may deploy.
- **Area Guard**: remember the spot. If farther from it than three quarters of the threat range and not firing, go back. Scan around the spot; engage what is found.
- **Hunt**: scan without a range limit and approach. Engineers switch to Capture, soldiers carrying explosives to Sabotage against buildings, vehicle thieves to Capture. An undeployed base vehicle looks for a spot and deploys instead.
- **Move**: on arrival, go idle. A computer's units also pick up targets in range on the way, unless in a suicide team.
- **Attack**: keep approaching the target. Infantry with explosives turn a building target into Sabotage, and capturing types into Capture.

"Going idle" picks a new mission from what the object is, who owns it and its team, usually Guard or Area Guard.

## Mission control keys

Each section is named after the mission (`[Guard]`, `[Area Guard]`, and so on). A missing section leaves the defaults.

| Key | Type | Default | Effect |
|---|---|---|---|
| `Rate` | minutes (a `%` value is divided by 100) | 0.016 | Delay = `trunc(900 * Rate)`; the default gives 14 frames |
| `AARate` | minutes | `Rate` if absent or 0 | Used by armed buildings |
| `NoThreat` | yes/no | no | The object is not picked as a target; if hit and not a zombie, it goes idle |
| `Zombie` | yes/no | no | A vehicle or soldier keeps this mission when told to go idle |
| `Recruitable` | yes/no | yes | Whether a team may recruit an object that is on this mission (also checked when campaign houses gather base defenders) |
| `Paralyzed` | yes/no | no | A vehicle or soldier keeps this mission when told to go idle; a vehicle also will not scatter from a threat |
| `Retaliate` | yes/no | yes | May shoot back at an attacker |
| `Scatter` | yes/no | yes | May move out of the way on its own |

## Red Alert 2 and Yuri's Revenge

The same scheme is used, with the same control keys and defaults. The list is longer: it adds Eaten (between Capture and Harvest), Paradrop Approach, Paradrop Overfly, Wait and Attack Move, and Yuri's Revenge also Spyplane Approach and Spyplane Overfly, so the numbers after Capture differ. The reTS engine has the mission state and many handlers for these games; their individual delays and rules are not confirmed here.

## Not covered

- Harvest, repair and docking steps: see [Radio contact and docking](Radio-contact-and-docking).
- Team missions and script steps.
- Every aircraft flight stage.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
