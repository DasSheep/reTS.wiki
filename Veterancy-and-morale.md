*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately; two gaps are noted below). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Units earn experience by destroying things, and pass through the ranks rookie, veteran and elite. A rank does nothing by itself: it switches on the **abilities** listed for the unit type. Morale exists only for infantry, as a **fear** value that makes them drop to the ground or run.

## Experience and rank

Experience is a single floating-point number.

| Experience | Rank |
|---|---|
| below 0 | worse than rookie |
| 0 to below 1 | rookie |
| 1 to below 2 | veteran |
| 2 and above | elite |

### Gaining it from kills

```text
experience = min(experience + victim_value / (killer_cost * VeteranRatio), VeteranCap)
```

- `victim_value` is the victim's cost with its owner's cost bias applied; for buildings it includes a free unit or the aircraft that come with a pad.
- `killer_cost` is the killer's cost, **also adjusted with the victim's owner's bias**.
- The killer's type must be trainable: `Trainable=yes` is the default except for buildings, where it is no.
- There is no alliance check in Tiberian Sun: destroying your own or allied objects gives experience.

**The cap also pulls down.** Because the result is the smaller of the two, a unit that is already above `VeteranCap` drops to the cap the next time it gets credit for a kill. With the default cap of 1, a unit made elite by a crate, armory, reinforcement or drop pod falls back to veteran after its next kill.

With the defaults (ratio 10, cap 1), a 700-credit unit needs 7000 credits of kills to become veteran, and kills stop there. Elite needs `VeteranCap=2` or higher (14000 credits), or one of the other sources.

### Other sources

| Source | Result |
|---|---|
| Scenario object entry | the stored number divided by 100 |
| Reinforcement team, `VeteranLevel` | 0 gives -0.25, 1 (default) gives rookie, 2 veteran, 3 elite |
| Scenario option for veteran starting units | elite |
| Drop pod superweapon infantry | elite |
| Armory | a soldier below rookie becomes veteran; any other soldier becomes elite |
| Veterancy crate | every vehicle, soldier, aircraft and building on the ground layer within `CrateRadius` (default 640 leptons) of the crate, **of any owner including enemies**, gains one rank per level of the crate |
| A building packing back into a vehicle | the vehicle keeps the experience |

## Abilities

`VeteranAbilities=` and `EliteAbilities=` on a type are comma lists (case does not matter). Write them **without spaces after the commas**: a name with a leading space is not recognised and is silently skipped. A veteran has the first list; an elite has both.

| Ability | Effect |
|---|---|
| `FASTER` | speed becomes `trunc(speed * (1 + VeteranSpeed))`, after house bias |
| `STRONGER` | damage taken becomes `trunc(damage / (VeteranArmor + 1))` |
| `FIREPOWER` | damage dealt `trunc((VeteranCombat + 1) * firepower)` |
| `ROF` | reload delay `trunc(delay / (VeteranROF + 1))`, after house bias and the random 0 to 2; delays between the shots of a burst are not changed |
| `SIGHT` | sight range times `VeteranSight + 1`, truncated |
| `SELF_HEAL` | +1 health every `RepairRate` minutes (14 frames) while at or below `ConditionYellow`; the type key `SelfHealing=yes` does the same |
| `TIBERIUM_HEAL` | on a Tiberium cell, one repair step about every 15 frames; same as `TiberiumHeal=yes` |
| `SCATTER` | gets out of the way |
| `FEARLESS` | no fear (below) |
| `CLOAK` | can cloak, see [Cloaking and subterranean movement](Cloaking-sensors-and-stealth-generators) |
| `SENSORS` | detects hidden units |
| `CRUSHER` | a vehicle can crush crushable things (infantry, walls and the like) |
| `C4` | infantry can demolish buildings |
| `GUARD_AREA` | idles on Area Guard |
| `TIBERIUM_PROOF`, `VEIN_PROOF` | infantry take no Tiberium damage; the unit is immune to veins |
| `EXPLODES` | explodes when destroyed |
| `RADAR_INVISIBLE` | hidden from radar |

The `Veteran*` numbers only apply to a unit that lists the matching ability. Rank is shown by a pip on the unit; a worse-than-rookie unit has its own pip.

| `[General]` key | Default |
|---|---|
| `VeteranRatio` | 10 |
| `VeteranCombat`, `VeteranSpeed`, `VeteranSight`, `VeteranArmor`, `VeteranROF` | 1 each |
| `VeteranCap` | 1 |

`CrateRadius` (default 640 leptons) is in `[CrateRules]`.

## Fear

Infantry carry a fear value from 0 to 255. The named levels are anxious (10), scared (100) and panic (200).

**When hit** by damage that does not kill:

1. If there is an attacker and fear is below 100: a `Fraidycat` type jumps to 200; a type that is not fearless jumps to 100 (a dog at or below `ConditionRed` health jumps to 200).
2. Otherwise, a non-fearless soldier gains 10, halved if health is above `ConditionRed` and halved again if above `ConditionYellow`. Both default to 0.5, so it gains 2 when above half health and 10 otherwise.

**Each frame**, fear falls by 1 (not for fearless types). While it is positive:

- A soldier with fear of 10 or more lies down. For a human player only if it is not moving and has no destination; computer soldiers drop even while moving.
- With fear under 10 it gets up.
- A `Fraidycat` with fear above 10 that is standing still scatters.
- A dog at 200 or more lies down on Tiberium, or runs to it.

Running out of ammunition frightens a `Fraidycat` to 255. A soldier with no ammunition left gets a full load back when fear counts down to 0.

## Prone

| Effect | Rule |
|---|---|
| Damage taken | positive damage (unless forced) times the warhead's `ProneDamage` (default 1.0), at least 1 |
| Speed | with `Crawls=yes` in ART.INI, `speed - speed/3`; **without it, `speed + speed/2`** (faster) |
| Firing | uses the `FireProne` frame instead of `FireUp` (ART.INI) |
| Idle animations | none |

The type keys are `Fearless`, `Fraidycat` and `Doggie` (RULES.INI, default no) and `Crawls` (ART.INI). See [Damage pipeline](Damage-pipeline) for how damage is applied.

## Gaps in the reTS engine

- The original counts the free unit or pad aircraft in the value of a destroyed building. The engine uses the building's price alone, so such a kill gives less experience (and score).
- In the original a building type with `Trainable=yes` can gain experience. The engine gives buildings none.

## Red Alert 2 and Yuri's Revenge

The rank thresholds (1 and 2), the gain formula and the `[General]` defaults are the same. Differences:

- Killing an ally gives nothing. A veteran victim is worth double and an elite victim triple.
- In Yuri's Revenge, types marked `DontScore` give nothing, and experience can pass to an open-topped transport, a missile's launcher or a garrison soldier. The reTS engine does not yet credit the open-topped, missile launcher or garrison cases.
- Infantry fear uses a threshold of 50 (not 10) to lie down or get up, and a per-hit base of 50. A coward hit by an attacker goes to 255 and does not lie down. The reTS engine implements fear for these games; its values have not all been checked here.

## Not covered

- Berserk cyborgs and death animations (see [Damage pipeline](Damage-pipeline)).
- Score and statistics.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
