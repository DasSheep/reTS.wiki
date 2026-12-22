*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Buildings can be repaired with the wrench or sold for part of their price. Vehicles are repaired on a repair depot. Engineers capture enemy buildings and restore friendly ones.

## Keys

| Key | Section | Default | Meaning |
|---|---|---|---|
| `RepairStep` | `[General]` | 5 | Strength restored per step |
| `RepairPercent` | `[General]` | 0.25 | Cost share of a full repair |
| `RepairRate` | `[General]` | 0.016 | Minutes between building repair steps |
| `URepairRate` | `[General]` | 0.016 | Minutes between repair depot steps |
| `IRepairRate` | `[General]` | 0.016 | Minutes between hospital steps |
| `IRepairStep` | `[General]` | 1 | Strength per soldier step |
| `RefundPercent` | `[General]` | 0.5 | Share refunded to a human |
| `Repairable` | object | yes, no for infantry | Can be repaired. An engineer gets no cursor over a building without it |
| `CreditReserve` | `[AI]` | 1000 | Computer repair and sale threshold |
| `Unsellable` | building | no | Cannot be sold |
| `Capturable` | building | no | Engineers can take it |
| `UnitRepair` | building | no | Repair depot |

## Repairing a building

A player toggles repair with the wrench. It starts only if the building is damaged. Every `RepairRate` (14 frames at the default) one step happens:

- **Cost** = the price without any free unit, divided by the number of steps (`Strength / RepairStep`), then times `RepairPercent`. Both divisions and the final result are cut to whole numbers, and the minimum is 1.
- If the house cannot pay, repair stops.
- Otherwise strength rises by `RepairStep`; at full strength repair ends.

**Example.** A building with `Cost=1000`, `Strength=1000` and no free unit: 200 steps, `1000 / 200 = 5`, times 0.25 gives 1 credit per step.

### Computer players

A house whose IQ is at least `RepairSell` (`[IQ]`) manages its own repairs (see [IQ switchboard](IQ-switchboard)). With at least `CreditReserve` money it starts one repair, then waits a random delay before the next. A computer house repairs only some buildings: in multiplayer the ones it has placed, in the campaign the ones the map marks for repair, and in both the ones it has captured.

Below `CreditReserve` it may instead sell a building. All of these must hold: the building has been damaged by another house at some point, it is below the red health threshold, it has no tag, it is not a construction yard, and in the campaign the map allows it to be sold. The house's tech level must be at least `SellBack` (`[IQ]`), and a random roll of 0 to 50 must come out below the tech level.

## Repair depot and hospital

A vehicle that enters a repair depot is repaired step by step at `URepairRate`, at the same price formula, while it is below the green health threshold. It comes off at full strength, and any limpet drone on it is removed. The depot first rearms a unit that only reloads there, for free. It says when the money runs out. A computer's vehicle then returns to where it was.

Hospitals heal soldiers for free, `IRepairStep` at a time.

## Selling

A building can be sold when it is not `Unsellable`, has a build-up animation and is neither being built nor already being sold. An inactive firestorm wall section is also sellable.

1. Repair stops.
2. **Repair depot with a unit on it:** the unit is sold instead.
3. **Building with an upgrade:** the last upgrade is sold first and its refund paid; the building stays.
4. Otherwise the building plays its build-up backwards. Crew may walk out (see [Death, crews and survivors](Death-crews-and-survivors)); at most one of them is an engineer. No crew leaves a building that has `UndeploysInto`.
5. The money is refunded, and Tiberium stored inside is credited to the house.

A construction yard can also use this sequence to fold back into its vehicle: in multiplayer with the redeploy option, when a human player has given it a destination. It then gives no refund.

**Refund:** a human gets the price times `RefundPercent`. A computer gets the full price. The price includes the free unit delivered with the building.

A vehicle sold on a depot is refunded the same way.

Walls can also be sold, but give nothing back (see [Building placement and walls](Building-placement-and-walls)).

## Engineers

An engineer (`Engineer=yes`) that enters its target building is used up.

- **Own or allied building:** restored to full strength and any repair stops.
- **Enemy building:** captured, if it is `Capturable`.
- **Multi Engineer option (multiplayer):** while an enemy building is above the red health threshold, the engineer damages it instead, capturable or not. The damage is the smaller of `MaxStrength × (1 − ConditionRed/2) / 2` and whatever brings it down to half the red threshold.
- **Bridge repair hut:** repairs the bridge (see [Bridges](Bridges)).

The cursor shows "damage" rather than "capture" when health is above `EngineerCaptureLevel` (default 1.0, so it normally shows capture). This key changes only the cursor. A separate engineer damage value is read from the same key and is not used.

A spy entering an enemy building infiltrates it instead of capturing.

### What capture does

The building and whatever is docked on it pass to the captor. Any production it was running is abandoned, repair stops, radar and power are recounted, and the factory lists of both houses are updated. A captured construction yard keeps its original side. For a captured building the survivor count is worked out with twice the `SurvivorDivisor`, and a computer captor in multiplayer may sell its upgrades.

## Red Alert 2 and Yuri's Revenge

The reTS engine has repair, sale, depot and capture code for these games, including parts specific to them. The formulas above were checked for Tiberian Sun only.

## Not covered

- Vehicle thieves and demolition soldiers.
- Deploying vehicles into buildings.
- Spy effects.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
