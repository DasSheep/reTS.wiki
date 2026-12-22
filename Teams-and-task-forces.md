*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A **team** is a group of vehicles, soldiers and aircraft that follows one script as a unit. A **team type** says what the team is like, a **task force** says which objects it needs, and a **script** says what it does. The computer creates teams from [AI triggers](AI-triggers), scenarios create them with [trigger actions](Trigger-actions) or [reinforcements](Reinforcements), and the steps are listed in [Script actions](Script-actions).

## Where the definitions come from

`[TeamTypes]`, `[TaskForces]` and `[ScriptTypes]` are numbered lists of ids, each id having a section of its own. They are read from `AI.INI`, then, when Firestorm is active, from `AIFS.INI`, then from the scenario. A later team type of the same id overwrites the keys it names. A later task force or script replaces the whole member or step list.

A task force section has entries `0` to `5`, each `count,type`. The type can be a soldier, vehicle or aircraft; an entry naming an unknown type is dropped. `Group=` (default -1) is used by teams that do not set their own.

A script section has entries `0` to `49`, each `number,value`. Missing numbers are skipped and the remaining lines close up.

## Team type keys

Defaults are what the engine uses when the key is absent.

| Key | Type, default | Effect |
|---|---|---|
| `House` | house type, none | Owner when the creator does not give one |
| `TaskForce`, `Script` | id, none | Members and orders |
| `Waypoint` | letters, none | Where the team gathers and where reinforcements arrive |
| `Tag` | tag id, none | Each team gets its own instance of the tag, carried by its members |
| `Max` | integer, **0** | How many teams of this type may exist. Negative means no limit. See below |
| `Priority` | integer, 7 | A team may take members from a team with a strictly lower value |
| `Group` | integer, -1 | Which group of objects to recruit. -1 uses the task force's `Group`; -2 means any |
| `Reinforce` | bool, no | Keep recruiting after setting out, and regroup after heavy losses |
| `Recruiter` | bool, no | Recruit regardless of group |
| `Autocreate` | bool, no | Changes which objects may be recruited (see below). It does **not** by itself make the computer build the team. Drawing a team type from an AI trigger turns it on for good |
| `AreTeamMembersRecruitable` | bool, yes | Sets whether members can later be taken by `Autocreate` teams |
| `IsBaseDefense` | bool, no | Counts as a defence team for the computer's team limits |
| `OnlyTargetHouseEnemy` | bool, no | Target searches are limited to the house's current enemy |
| `Suicide` | bool, no | Members do not react to damage or switch to an attacker |
| `Aggressive` | bool, no | While moving, members that have a target stay on it and are not pulled along |
| `Annoyance` | bool, no | When attacked on the move, the team also regroups |
| `GuardSlower` | bool, no | "Slow" members (unarmed, `TechLevel=-1`, or able to deploy into a building) count twice when the team's centre is worked out |
| `AvoidThreats` | bool, no | Route planning fully avoids threatened areas |
| `IonImmune` | bool, no | Ion storm strikes spare the members |
| `Loadable` | bool, no | The player may order infantry to board a member transport |
| `OnTransOnly` | bool, no | The team's tag goes only on members that can carry passengers |
| `TransportsReturnOnUnload` | bool, no | Emptied transports leave the team and drive back |
| `VeteranLevel` | integer, 1 | Reinforcements only: 0 rookie, 1 normal, 2 veteran, 3 elite |
| `Full` | bool, no | Reinforcements only: members with Tiberium storage arrive filled |
| `Droppod` | bool, no | Reinforcements only: all-infantry teams arrive by drop pod |
| `Whiner` | bool, no | Read, but has no effect: the code that would act on it cannot be reached |
| `LooseRecruit`, `Prebuild`, `TechLevel` | | Read, but nothing in the game acts on them |

`Waypoint` letters run `A` to `Z`, then `AA` onwards.

## Creating a team

A new team is refused when its type already has `Max` teams. A campaign counts all teams of the type; skirmish and multiplayer count those of the owning house. With `Max` negative there is no limit. Trigger actions that create teams and scripted reinforcements ignore the limit. Since the default is 0, a team type with no `Max` can only be made by those scripted routes.

A new team starts with no members, its script before the first line, and its gathering point at `Waypoint`.

## What a team does each frame

1. A suspended team waits until its timer runs out.
2. If membership changed, strength is recalculated (see below).
3. A team that is under way but under strength **regroups**.
4. A team that is not under way and is full (or was forced into action, as reinforcements are) **sets out**: the script restarts from the first line.
5. It updates its centre.
6. It recruits, if it is not under way, or is short of members and has `Reinforce=yes`. A human player's team stops recruiting for good once it has been full.
7. An empty team is disbanded if it has ever been full or set out. Outside campaigns, a team still empty after more than `DissolveUnfilledTeamDelay` frames (`[General]`, default 5000) is disbanded too.
8. Otherwise, a team under way runs its current script step, or finishes regrouping first. A new team waits and recruits: its members are not yet ordered to `Waypoint`.

When a script runs past its last line the team is disbanded and its members are free again.

### Strength

Let `wanted` be the total count in the task force.

- The team is **full** when it has exactly `wanted` members.
- With `Reinforce=yes` it is **under strength** when `members <= wanted / 3` (rounded down), or, if `wanted` is 2 or less, when `members < wanted`.
- With `Reinforce=no` it is under strength only until it has been full once. It then fights to the last member and never refills.

## Recruiting

Each frame the team takes at most one object for each task force entry that is short. A candidate must:

- belong to the team's house, be alive, and not be in radio contact (docking, loading);
- have no order, or an order whose mission section allows `Recruitable`;
- not already be in a team of equal or higher `Priority`;
- match a task force type that is not yet filled;
- not be an armed aircraft with no ammunition left;
- pass the recruit flag from its map line. A normal team needs the object's team-recruitable flag. An `Autocreate` team needs its autocreate-recruitable flag instead.

Unless the team has `Recruiter=yes` or group -2, the candidate's group number must equal the team's. The candidate closest to the team's `Waypoint` (or, without one, its centre) wins. With `Recruiter=yes`, a candidate from another group carries a small distance penalty, under half a cell. A recruited vehicle brings aboard passengers along if the task force has room for them. A new member takes the team's group number.

## Moving and regrouping

The team's **centre** is the average position of the members that have joined up and are on the map. If the member nearest the target could stand on that spot, the team uses that member itself as the centre.

A full team first draws together around its centre before the script starts. While doing so, or while regrouping, members further than `Stray` (`[General]`, default 2 cells) from the centre are ordered toward it and the rest stand guard. A newly joined member must first get within that distance before the script gives it orders.

A move step is finished when every member is within `Stray` of the destination (three times that for aircraft) and none still has somewhere to go.

**Regrouping** happens when a team under way becomes under strength. The script is reset, and the team picks a spot near one of its own unarmed buildings. Each building is scored as its distance from the team times (threat at the building + 1), halved for a repair bay, and the lowest score with a reachable spot wins. With no such building the team gathers where it is. Once full again it restarts its script from the top.

## Reaction to damage

When a member is damaged by an object and the team is not `Suicide`:

- A team not under way gives no new orders at once; it forgets its centre and draws together again later.
- A team under way whose most recently joined member is an armed ground unit may switch its target to the attacker. It keeps its current target if that target is armed and in range of the team's centre, and it never switches to an aircraft. With `Annoyance=yes` it also marks itself to regroup.

## Suspension for base defence

When a computer house's base is attacked and it calls for help, every one of its teams with `Priority` below `SuspendPriority` (`[General]`, default 20) releases all members. The team then sleeps for `SuspendDelay` minutes (default 2, 900 frames per minute). When it wakes, a team that had already been full or set out is disbanded as empty; the others start recruiting again.

## Red Alert 2 and Yuri's Revenge

The reTS engine runs teams for these games as an early preview, with the same overall model. Visible differences in the data: the default `Max` is -1 (no limit), and there are extra keys such as `UseTransportOrigin` and `TransportWaypoint`. Recruiting, formation and regrouping details are not yet confirmed here.

## Not covered

- How the game picks which house attacks whom; see [Computer opponent](Computer-opponent).
- Saved-game layout of teams.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
