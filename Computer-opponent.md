*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A computer house in Tiberian Sun runs a few things on every frame (timers, defeat checks, production picks) and a slower strategy step about every seven seconds (choose an enemy, fire super weapons, raise money). It builds its base from a plan (see [Computer base building](Computer-base-building)), buys units mostly to fill its teams, and attacks through [AI triggers](AI-triggers) and [teams](Teams-and-task-forces). The difficulty setting changes strength, delays, starting money and a few choices.

Firestorm uses the same routines. It adds its own buildings and units, and one Firestorm rule appears in base planning.

## What happens each frame

Each house is updated once per frame, in house list order, after factories have run. In short:

1. If the house's power changed, power and drain are summed again and the radar state is refreshed.
2. Every 100th frame, each [anger](#anger-and-the-enemy) level above 1 drops by 1.
3. A computer house that is already building its base, or whose IQ is at least `[IQ] Production` (default 5), is marked as building, starts production and becomes alert.
4. Pending win, loss or destruction of the house is carried out (see [Victory, defeat and scores](Victory-defeat-and-scores)).
5. When the team timer reaches 0, new [teams](Teams-and-task-forces) are suggested and the timer restarts at the difficulty's `TeamDelays` value. The first value of the timer is `175 × house index + TeamDelays`, so houses do not all act on the same frame. In the original this step is not limited to computer houses.
6. When the low power damage timer reaches 0 and power is below the drain, each of the house's buildings that drains power and has more than `ConditionYellow` health takes 1 point of damage with the C4 warhead. The timer restarts at `900 × DamageDelay` frames (`DamageDelay` default 1 minute).
7. Player announcements, super weapon charging, the [multiplayer defeat check](Victory-defeat-and-scores#multiplayer-defeat) and house tags run.
8. For a computer house that is not passive (such as Neutral), the strategy step runs if its timer ended, and then production choices are made.

The game runs 15 frames per second at normal speed, so 900 frames are one minute.

## The strategy step

The next step comes after `105 + rand(1, 7)` frames, so every 106 to 112 frames. It does the following in order.

**Choose an enemy.** When the enemy pick timer has run out, the house has no enemy, the game is not a campaign and the house has a base, the nearest other house (by distance between base centres) that is not passive or defeated gains 1 anger. A house's enemy is the house it is angriest at among those that are not defeated and not allied. With equal levels the earlier house in the list wins. A defeated enemy is dropped and its anger cleared.

**Super weapons.** These are fired outside campaigns, or in a campaign when IQ is at least `[IQ] SuperWeapons` (default 4). See [below](#super-weapons).

**Mood.** While building up, having less than 25 credits makes the house "broke"; having 25 or more ends that state. A house is "under attack" for 900 frames after one of its buildings was last hit. Because the "last hit" time starts at frame 0, a house counts as under attack during the first minute of a game.

**Emergencies** (outside campaigns):

- **Fire sale.** If the house is not under attack, has buildings, and none of them can produce anything, it sells every building, and its vehicles, infantry and aircraft leave their teams and hunt.

Trigger action 9 or team script step 30 puts a house into its end state. From then on each strategy step sells its buildings and sends its forces to hunt.
- **Raising money.** See [below](#running-out-of-money).

## Anger and the enemy

Anger grows from two main sources:

- Damage: the victim's house gains anger toward the attacker's house, `raw cost of the victim × damage ÷ maximum strength`, truncated (see [Damage pipeline](Damage-pipeline)).
- The enemy pick above adds 1.

See also [Targeting and threat](Targeting-and-threat) and [House alliances](House-alliances). When `[AI] Paranoid` is yes (the default), the surviving computer houses ally with each other and break with every human house once a computer house at full IQ is defeated. The same happens when a human forms an alliance (see [House alliances](House-alliances#the-paranoid-coalition)).

## Choosing what to build

A computer house keeps one pending choice for each of building, unit, infantry and aircraft. A production mode limits which of them it picks:

| Mode | Picks |
| --- | --- |
| Everything (start, and always in campaigns) | building, unit, infantry, aircraft |
| Buildings | a building; if there is no choice or it cannot be built yet, also the rest |
| Units | a unit; unless it is a harvester also infantry and aircraft; a building if nothing was picked or a pick cannot be built |
| Nothing | nothing |

The mode changes when a computer's finished product leaves its factory. Let *cut* be `[General] AIAlternateProductionCreditCutoff` (default 1000) and *money* the available money.

- **Everything**, money below *cut*: switch to Units if the product was a building, otherwise to Buildings.
- **Buildings**: money at least *cut* gives Everything; otherwise a finished building gives Units.
- **Units**: money at least *cut* gives Everything. Otherwise, after a product that was not a building, the house switches to Buildings if it has no war factory, has no barracks, drains more power than it produces, or a 50% roll succeeds.
- **Nothing**: money above *cut* gives Everything.

A factory that is idle and not being built or sold starts the chosen item when the house has started production and has more than 10 credits. A finished product that cannot leave is tried again after `[General] PlacementDelay` (default 0.05 minutes, 45 frames).

### Units, infantry and aircraft

For vehicles, the harvester rule comes first. A harvester is picked when all of these hold: IQ is at least `[IQ] Harvester` (default 3), Tiberium is not short, the house is a computer, the harvester's tech level is within the house's, and it has fewer harvesters than `refineries × n`. Here *n* is 1 in a campaign or for difficulty index 2, and 2 otherwise.

Otherwise the house builds what its teams are missing:

1. Count the missing members of its teams that can still be reinforced, or have never been full. Subtract free units of each type that could join. Remember, for each type, the oldest team that wants it.
2. Keep the types with a count above 0 that the house can build and afford.
3. Roll a number in [0, 1). If it is below `FillEarliestTeamProbability ÷ 100`, take the type wanted by the oldest team.
4. Otherwise take a random type from the "best" list.

Quirk: the best list holds every candidate seen since the running maximum count was last raised, so it can include types that are wanted less than the most wanted one. Infantry and aircraft follow the same steps without the harvester rule.

## Money

- In skirmish and multiplayer each computer house gets extra credits at the start: `MultiplayerAICM ÷ 100 × available money`, truncated.
- Outside campaigns a computer house's harvest goes straight to its credits at the Tiberium's value, with no storage limit. Its score still rises by 5 per unit harvested.

### Running out of money

A computer house can earn money if it has a refinery and a harvester, or can still buy what is missing. With a refinery but no harvester it needs a war factory and the price of a harvester, or enough for a harvester plus the war factory, or enough for a refinery. With no refinery it needs more than a refinery's price.

If it cannot earn, it checks whether it has to raise money: it does nothing while a refinery is already under construction. It does not act if the missing item (harvester if it has a refinery, otherwise a refinery) is the current choice and a factory holding it can be paid for, or if it is not the current choice and there is money enough to buy it.

Otherwise it sells. It needs the price of a harvester (if it has a refinery and a war factory) or of a refinery. It goes through its base plan from the end:

- An upgraded building loses its last upgrade and the house is credited that upgrade's full cost.
- Another standing building is sold.
- A wall entry is removed from the plan.

As soon as money plus refund exceeds what is needed, it drops its factories and choices. It then either builds a harvester (mode Units), or puts a refinery at the first unbuilt place of the plan and removes later refinery entries (mode Buildings). If selling runs out, everything hunts. Quirk: everything also hunts when the goal is only reached at the first entry of the plan.

## Repair and selling

This applies when IQ is at least `[IQ] RepairSell` (default 3) and the building is not being built or sold.

- With money at least `[AI] CreditReserve` (default 1000), a damaged building that may be repaired starts repairs (a computer only repairs buildings it captured or that are flagged for repair, which covers all of its buildings in skirmish), one start per house until a random timer between `RepairDelay × 225` and `RepairDelay × 1800` frames runs out.
- With less money, a damaged building may be sold instead. It must (in a campaign) be allowed to sell, have been made annoyed by damage, have no tag, not be a construction yard, have health below `ConditionRed`, the tech level must be at least `[IQ] SellBack` (default 2), and `rand(0, 50)` must be below the tech level.

See [Repairing, selling and capturing](Repairing-selling-and-capturing).

## Difficulty

The values come from the `[Easy]`, `[Normal]` and `[Difficult]` sections, which this page calls index 0, 1 and 2. Keys and their defaults when the section is present:

| Key | Default | Meaning |
| --- | --- | --- |
| `FirePower`, `Groundspeed`, `Airspeed`, `Armor`, `ROF`, `Cost`, `BuildTime` | 1 | multipliers on the house's strength, speed, reload, prices and build time |
| `RepairDelay` | 0.02 | minutes between repair starts |
| `BuildDelay` | 0.03 | read, but has no effect |
| `BuildSlowdown` | no | read, but has no effect |
| `DestroyWalls` | yes | computer units may pick walls as targets on their own |
| `ContentScan` | no | a transport's cargo counts toward its threat value (not in the reTS engine yet, see [IQ switchboard](IQ-switchboard)) |

Outside campaigns the multipliers (not the delays or the yes/no keys) are multiplied with the house type's own values.

The index counts the opposite way from what you might expect. In skirmish the AI level slider runs 0 to 2 (default 1) and a computer's index is `2 - slider`. So the slider's top gives the computer index 0, the `[Easy]` section, despite its name. Human players use index 1. In a campaign the player uses the chosen difficulty *d* and the computer `2 - d`. When more than one human plays and `[AI] CompEasyBonus` is yes (default), the computer's index drops by 1 if above 0. In skirmish the computer gets the highest IQ (`MaxIQLevels`).

Some `[General]` values are lists with one entry per index:

| Key | Effect |
| --- | --- |
| `TeamDelays` | frames between team suggestions |
| `AIHateDelays` | frames before the first enemy pick |
| `MultiplayerAICM` | percent bonus starting credits |
| `FillEarliestTeamProbability` | percent chance to fill the oldest team |
| `TotalAITeamCap`, `MinimumAIDefensiveTeams`, `MaximumAIDefensiveTeams` | team limits, see [AI triggers](AI-triggers) |

## Super weapons

Each strategy step fires each ready weapon. See also [Superweapons](Superweapons).

- **Multi missile and chemical missile** (needs an enemy): aim at the enemy building whose cell has the highest threat value. A fully cloaked building is rated `rand(0, 100)` instead. Ties go to the most recently created building.
- **Ion cannon** (needs an enemy): every enemy object on the ground is given a value and one of the best is picked at random. The base value is 1.
  - Infantry that the shot would kill (strength at most `IonCannonDamage`, default 700) are worth `AIIonCannonEngineerValue` for engineers, `AIIonCannonThiefValue` for vehicle thieves, else 2.
  - Buildings are worth 3, or if the shot would kill them: the value set for construction yard, war factory, power plant, base defence, plug, temple or helipad, else 4.
  - Vehicles that would die are worth the harvester, MCV or loaded APC value, else 2.
  - A cloaked object is rated `rand(0, best + 10)`.
  - On index 0 the computer also considers objects still being produced in the enemy's factories.
- **Hunter seeker**: launched whenever the house has an enemy.
- **Drop pods** (needs an enemy): land on a random side of its own base, at `rand(r, 2r)` cells, where *r* is the base radius clamped to 3 to 8 cells, then at the nearest free spot.

The strategy step's super weapon routine does not fire other super weapons.

## Red Alert 2 and Yuri's Revenge

The reTS engine implements the RA2 and YR strategy step (enemy choice by distance and anger, ready super weapons, moods, fire sale and money raising), base planning and defence placement, and vehicle, infantry and aircraft choice that follows the same team-driven pattern. Behaviour that differs from Tiberian Sun is not described here, and other details are not yet confirmed.

## Not covered

- Team creation, member recruitment and team scripts: [Teams and task forces](Teams-and-task-forces), [Script actions](Script-actions).
- AI trigger weighting: [AI triggers](AI-triggers).
- Campaign-only computer behaviour.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
