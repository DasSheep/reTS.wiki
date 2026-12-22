*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

**AI triggers** are how the computer decides which teams to build. Each one names one or two team types, a condition and a weight. From time to time a computer house collects the AI triggers that currently apply and draws one at random, favouring heavier weights. Weights then rise or fall with the results. These are separate from the scenario [triggers](Triggers-and-tags).

## Where they come from

`[AITriggerTypes]` is read from `AI.INI`, then `AIFS.INI` when Firestorm is active, then the scenario. Each entry is one line, `id=` followed by 18 fields:

| # | Field | Notes |
|---|---|---|
| 1 | Name | |
| 2 | First team type | or `<none>`; a trigger with no first team never applies |
| 3 | Owner house | a house type, `<all>` or `<none>` |
| 4 | Tech level | **ignored**: the needed level is computed from the task forces |
| 5 | Condition type | see below |
| 6 | Condition object | a soldier, vehicle, aircraft or building type |
| 7 | Condition parameters | 64 hex digits |
| 8, 9, 10 | Weight, minimum, maximum | fractions are dropped |
| 11 | Available in skirmish | 0 or 1 |
| 12 | (unused) | |
| 13 | Side | 0 any, 1 GDI only, 2 Nod only |
| 14 | Base defence flag | read but not used; see team type `IsBaseDefense` |
| 15 | Second team type | or `<none>` |
| 16, 17, 18 | Easy, medium, hard | 0 or 1 |

Triggers from the two AI files start enabled. A new trigger defined in a scenario starts **disabled** unless `[AITriggerTypesEnable]` turns it on with `id=yes`. Outside campaigns, any id listed there is enabled whatever its value. `IgnoreGlobalAITriggers=yes` in `[Basic]` silences the AI-file triggers.

## When a house asks

Each house has a team timer. For a playing house it first runs out at `175 × house number + TeamDelays` frames and after that every `TeamDelays` frames (`[General]`, one entry per difficulty).

When it does, the house rolls 1 to 100. It goes on only if the roll is not above its `RatioAITriggerTeam` (house section, default 100) and its AI triggers are switched on. They are off by default; they are switched on by a computer's construction yard deploying outside campaigns, by a computer taking over a base, and by the "begin AI triggers" [trigger action](Trigger-actions). Trigger actions can switch them off again.

Then:

1. Count the house's teams and how many are base-defence teams. Let `cap` be `TotalAITeamCap` for the difficulty.
2. If the count is below `cap`, or defence teams are fewer than half (rounded down), carry on; if defence teams exceed `MaximumAIDefensiveTeams`, defence triggers are skipped.
3. Otherwise the oldest defence team, if any, is disbanded, the count drops by one and defence triggers are skipped.
4. If the count is still below `cap`, gather the eligible triggers and draw one.
5. If a team of one of the drawn types is still gathering or regrouping in this house, nothing is built this time.
6. The drawn team types are marked `Autocreate` (permanently) and created, subject to each type's `Max`.

See [Teams and task forces](Teams-and-task-forces) for what happens next.

## Eligibility

A trigger must pass all of these.

- It is a **defence trigger** if its first team type is `IsBaseDefense` and its second is too or is absent.
- With no current enemy, only defence triggers pass. With `UseMinDefenseRule` (default yes) and fewer defence teams than `MinimumAIDefensiveTeams`, only defence triggers pass.
- Enabled, and in skirmish or multiplayer also flagged available in skirmish.
- Difficulty flag. A campaign uses the scenario's difficulty. Outside campaigns the house's difficulty is used with the ends **swapped**: a house in the first (easy) slot reads the hard flag, and one in the third reads the easy flag.
- Owner house. This is checked only in campaigns: `<none>` never applies, a named house must match.
- Side 1 or 2 must match the side the house plays as.
- The house's tech level must reach the highest `TechLevel` among both task forces. A member type with `TechLevel=-1` counts as 11.
- The condition is true.
- The house could produce every task force type. In a campaign an object it already owns and could recruit is accepted instead.
- Neither team type has reached its `Max`. A type with the default `Max=0` therefore never gets built this way.

## Conditions

| Type | True when |
|---|---|
| -1 | always |
| 0 | the enemy's count of the object passes the comparison |
| 1 | the house's own count passes the comparison |
| 2 | the enemy's power output minus drain is below 100 |
| 3 | the enemy's power output minus drain is below 0 |
| 4 | the enemy's money (credits plus stored Tiberium value) passes the comparison |

Counts include objects in play only. With no current enemy, only types -1 and 1 can be true. Other type numbers are never true.

The parameter field is read two hex digits to a byte. Bytes 0 to 3 are the number and bytes 4 to 7 the comparison, both little-endian. Comparison: 0 `<`, 1 `<=`, 2 `=`, 3 `>=`, 4 `>`, 5 `!=`. So a field beginning `0300000003000000` means "at least 3".

## The draw

Each eligible trigger contributes its weight. A number from 1 to the total is picked and the list is walked in order until the running sum reaches it. A total of 0 draws nothing.

## Learning

When a team is destroyed or disbanded, every AI trigger whose **first** team type matches records a result: success if the team reached the [success step](Script-actions), otherwise failure. This applies to teams of that type however they were created.

With `n` results so far and `s` successes before this one, let `r = n × (s / n - 0.5)` (0 when `n` is 0).

- Success: `weight += max(r, 0) + AITriggerSuccessWeightDelta`
- Failure: `weight += min(r × AITriggerTrackRecordCoefficient, 0) + AITriggerFailureWeightDelta`

The weight is then held between the trigger's minimum and maximum. The three keys are in `[General]`, defaulting to 1, -1 and 1.

## Red Alert 2 and Yuri's Revenge

The reTS engine has an early preview of the skirmish path. Three condition types are added: 5 the house's Iron Curtain is ready, 6 its Chronosphere is ready, 7 the neutral house's count of the object passes. A weight of exactly 5000 overrides the others. Yuri's Revenge has a third side value and treats a trigger as defensive if either team type is. Campaign behaviour is not yet confirmed.

## Not covered

- How a house chooses its enemy; see [Computer opponent](Computer-opponent).
- Saving of learned weights between games.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
