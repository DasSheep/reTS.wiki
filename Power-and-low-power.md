*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Every house has a power output and a drain. When drain exceeds output, production slows, radar goes dark, some buildings stop working, and powered base defences slowly take damage.

## Keys

| Key | Default | Meaning |
|---|---|---|
| `Power` (building) | 0 | Positive is output, negative is drain |
| `Powered` (building) | no | The building needs power to work |
| `TogglePower` (building) | yes | The player may switch it off |
| `MinProductionSpeed` (`[General]`) | 0.5 | Raises the production speed floor under low power. Values below 0.5 have no effect |
| `DamageDelay` (`[General]`) | 1 minute | Interval of low-power damage |
| `SpeakDelay` (`[AudioVisual]`) | 2 minutes | Interval of the spoken warning |

## Totals

- **Output** of a switched-on building is its `Power` times its health ratio, cut to a whole number. A damaged power plant produces less.
- **Drain** of a switched-on building is the full amount, whatever its health.
- A switched-off building counts for neither.
- In the campaign, the player's buildings that are not yet revealed do not count.

The totals are recalculated after changes such as damage, building, selling, capture or switching.

`WorstLowPowerBuildRateCoefficient` and `BestLowPowerBuildRateCoefficient` are read from `[General]` but have no effect in Tiberian Sun.

The **power fraction** is 1 when output covers drain or nothing drains, otherwise `output / drain` (0 with no output).

## Effects when the fraction is below 1

| System | Effect |
|---|---|
| Production | Slower, down to half speed (see [Production](Production-and-prerequisites#build-time)) |
| Radar | Off, though a GPS satellite is exempt (see [Radar](Radar-and-radar-events)) |
| Buildings with `Powered=yes`, a drain and `TogglePower=yes` | Not powered: cannot fire, powered animations stop, cloak generators go off |
| Any building with `Powered=yes` and a drain | Cannot fire |
| Charged weapons such as the obelisk | Need power to charge; the charge is lost without it |
| Laser fence posts | Switched accordingly (see [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences)) |
| Superweapons that need power | Suspended |
| Triggers | The low power event can fire (see [Triggers and tags](Triggers-and-tags)) |

**Quirk: sensor arrays.** Losing power or being switched off does not remove the cells a [sensor array](Cloaking-sensors-and-stealth-generators#sensor-arrays) already covers. An array finished while it has no power does not start sensing when power returns.

The player hears the low power warning, repeated every `SpeakDelay`, while they own the first building type listed in `BuildConst` (the construction yard).

**Damage.** Every `DamageDelay` while power is short, each building with a drain and health above the yellow threshold (switched off or not) takes 1 point of damage with the `C4Warhead`. This applies to every house.

## Switching buildings off

With the power cursor a player can switch off an own building that has `TogglePower` and either a drain or `Powered`. A switched-off factory cannot produce, and a building stunned by an [electromagnetic pulse](Electromagnetic-pulse) cannot be switched back on. A building works only when it is switched on, not stunned, still standing, and not short of power in the sense above.

## The power bar

The sidebar bar splits its lit part into red for the current drain, yellow for up to 100 spare units, and green for the rest of the surplus. When drain exceeds output only red is shown.

## Red Alert 2 and Yuri's Revenge

The reTS engine tracks output and drain for these games in separate code. Some power-related effects are only partly in place. The rules on this page were checked for Tiberian Sun only.

## Not covered

- The height and animation of the power bar.
- Upgrades' power values beyond the fact that they add to their host.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
