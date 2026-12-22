*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A crate is an overlay that gives a bonus, or a penalty, to the first object that drives or walks into its cell. In skirmish and multiplayer the bonus is drawn at random from weighted shares. In the campaign it is fixed by which crate image is used.

## Keys

| Key | Section | Default | Meaning |
|---|---|---|---|
| `WoodCrateImg`, `CrateImg` | `[CrateRules]` | none | Wood and silver crate overlays |
| `CrateMinimum` | `[CrateRules]` | 1 | Fewest crates at the start |
| `CrateMaximum` | `[CrateRules]` | 255 | Most crates at the start |
| `CrateRadius` | `[CrateRules]` | 2.5 cells | Reach of area bonuses |
| `CrateRegen` | `[CrateRules]` | 10 | Minutes, scale of a crate's lifetime |
| `UnitCrateType` | `[CrateRules]` | none | Forces the unit given |
| `SoloCrateMoney` | `[CrateRules]` | 2000 | Campaign money |
| `SilverCrate`, `WoodCrate` | `[CrateRules]` | HealBase, Money | Campaign contents |
| `Crates` | `[MultiplayerDefaults]` | yes | A new crate replaces a collected one |
| `Crate`, `CrateTrigger` | overlay | no | The overlay is a crate; it fires triggers |
| `CrateGoodie` | unit | no | May come out of a unit crate |

## Placement

In a game with the crates option on, the game starts with as many crates as there are human players, held between `CrateMinimum` and `CrateMaximum`. A random cell inside the playable area is chosen. Another spot is picked only when the cell already carries an overlay and is neither clear water nor clear ground. Crates placed this way are always the wooden one. At most 256 crates are tracked.

Each tracked crate lives a random time between half and twice `CrateRegen` minutes. When it expires it is removed and a new one is placed elsewhere.

## Picking one up

A ground mover that enters the cell collects it. In multiplayer, objects of neutral passive houses do not take crates. A `CrateTrigger` crate fires the pickup trigger event of the collector's tag (see [Triggers and tags](Triggers-and-tags)).

In the campaign, the silver crate gives `SilverCrate`, the wooden one `WoodCrate`, and money is `SoloCrateMoney`.

In skirmish and multiplayer:

1. A roll over the total shares chooses the bonus.
2. If the house has no buildings, more than 1500 money, no construction vehicle and bases are on, it gets a construction vehicle.
3. A useless result becomes money (see the table).
4. The crate is removed, and with `Crates` on a new one appears at once. This step reads the `Crates` rules key.

## Contents

The `[Powerups]` section sets each entry as `shares,animation,value`. A value written with `%` is divided by 100. The built-in values are 0, so effects that use a value depend on the file.

| Entry | Built-in shares | Effect | Becomes money when |
|---|---|---|---|
| Money | 50 | The value plus 0 to 900 | |
| Unit | 20 | A unit on or near the crate | house has over 50 units, or it cannot be placed |
| Squad | 20 | Nothing of its own: always money | |
| Armor | 10 | Damage taken **multiplied** by the value, in range (see below) | collector already has it |
| Speed | 10 | Speed multiplied, in range | collector already has it |
| Firepower | 10 | Firepower multiplied, in range | collector already has it, or is unarmed |
| Explosion | 5 | Damage to the collector and five blasts around | |
| Napalm | 5 | A fire blast that also hurts the collector | |
| Cloak | 3 | Objects in range can cloak | collector can already cloak |
| Invulnerability | 3 | No effect | |
| HealBase | 1 | Fully heals the house's objects | |
| Darkness | 1 | Shrouds the player's map again | |
| Reveal | 1 | Reveals the map to the player; if it is already revealed, shrouds it instead | |
| ICBM | 1 | A one-time nuclear missile (see [Superweapons](Superweapons)) | |
| Veteran | 1 | Raises objects in range by the value in ranks (see [Veterancy and morale](Veterancy-and-morale)) | |
| Gas | 1 | Poison gas on the cell and its eight neighbours | |
| Tiberium | 1 | A patch and 10 to 20 more seeds around it, never of the second kind | |
| IonStorm, Pod | 1 each | No effect | |

The built-in shares total 145.

Area bonuses (cloak, veteran, armor, speed, firepower) apply to **every object on the ground in range, whoever owns it**.

**Quirk: the armor crate.** It sets the object's armour factor to `1 / value`, and damage is later divided by that factor. So a value above 1 makes the object take more damage, not less.

### The unit given

The first that applies:

1. `UnitCrateType`, if set.
2. The construction vehicle from step 2 above.
3. A harvester, if the house has a refinery but no harvester.
4. A random unit with `CrateGoodie=yes` that the house may own.

## Carried crates

A unit with `CarriesCrate=yes` drops a wooden crate near where it dies, if the map's script settings for truck or train cargo allow it.

## Red Alert 2 and Yuri's Revenge

The reTS engine has a separate crate system for these games. It has not been checked point by point against the rules above, which describe Tiberian Sun.

## Not covered

- Crate art and sounds.
- Trigger actions that create crates (see [Trigger actions](Trigger-actions)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
