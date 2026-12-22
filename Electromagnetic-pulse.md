*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are not yet confirmed.*

An electromagnetic pulse (EMP) does no damage. It switches things off for a number of frames. It is applied **once, at the moment it goes off**, to what is inside its circle then. Objects that drive in afterwards are not affected.

## Where pulses come from

| Origin | Radius (cells) | Duration (frames) |
|---|---|---|
| A projectile with an `EMEffect=yes` warhead | warhead `Spread` | the projectile's damage, after firing bonuses |
| The EMP cannon superweapon (`EMPulseCannon=yes` building) | warhead `Spread` of its weapon | the weapon's `Damage` |
| Mobile EMP vehicle (`IsMobileEMP=yes`) | warhead `Spread` of `MobileEMPulseWeapon` | that weapon's `Damage` |
| The "do explosion" trigger action with the weapon `empulseweapon` (this also does the weapon's normal explosion damage) | that warhead's `Spread` | that weapon's `Damage` |

Note that `Spread` here is a radius in cells, not the damage falloff value described in [Damage pipeline](Damage-pipeline). A pulse of duration 0 does nothing.

**EMP cannon.** Using the superweapon picks the nearest powered EMP cannon of the house to the target cell. It turns its turret and barrel to the point, plays the charge animation, waits 32 frames and fires a ballistic shot. See [Superweapons](Superweapons).

**Mobile EMP.** The vehicle gains 1 charge per frame up to `MaxCharge` unless stunned. The deploy order releases the pulse at its own position if it is full, and sets the charge back to 0. If the weapon is missing from the rules, the charge is still spent.

## What a pulse reaches

The cells in the pulse are those with `dx² + dy² ≤ radius²`. Then:

1. **Aircraft on the ground** closer than `radius × 256` leptons spring their "paralyzed" trigger event. They are also told to crash, which only works on an aircraft in the air, so nothing falls. **Flying aircraft are not affected.**
2. **Units underground** (tunnelling) with `dx² + dy² < radius²` are stunned (note the strict test).
3. **Each cell:**
   - If a building is there, only the building is considered, and only if the cell is its centre cell. It is switched off. A limpet mine is destroyed instead, a core defender is left on, and an invisible building is skipped. Vehicles standing on any cell of a building are therefore missed.
   - Otherwise, the vehicles, landed aircraft and **cyborg** soldiers on the ground in the cell are stunned (not those on a bridge deck). Ordinary soldiers are unaffected. Large and small visceroids are immune, and the core defender only triggers its event. A shooting vehicle or aircraft does not stun itself.

**Quirk:** in a cell holding several objects, the check starts at the one nearest the cell's north-west corner and works on down the cell's list, so objects listed before it are missed. This can spare some cyborgs in a squad.

The paralyzed trigger event springs for what is caught.

## Effects of being stunned

The stun counts down by 1 per frame. A second pulse **replaces** the remaining time, even with a shorter one.

While stunned:

- A unit cannot fire ([Weapons and firing](Weapons-and-firing)), move under orders, or deploy, and it cannot cloak again. Locomotors stop; hovering and flying units lose their power.
- A mobile EMP stops charging.
- Sparks (`EMPulseSparkles`) play on stunned vehicles, aircraft and cyborgs, starting after a random 0 to 25 frames. Of buildings, only deployed vehicles get sparks.

A stunned building:

- Is switched off: no weapon, its light and powered animations stop, a cloak generator drops its field, and a radar building stops giving radar.
- Still produces its `Power` and still uses its drain, because the house power sums only look at the on/off switch and health. An EMP does not black out a base.

When the time ends, the object gets its power back, the sparks finish their loop, and a harvester goes back to harvesting.

## What a pulse does not do

- It does not damage anything through the warhead: an `EMEffect` detonation goes straight to the pulse, so `Verses` and falloff play no part, and webbing does not apply.
- It does not follow or spread. The circle is checked once; a unit that leaves or enters afterwards keeps or escapes its state accordingly.
- It does not spare friends. Ownership is not tested. Only a shooting vehicle or aircraft is left out.

## Keys

| Key | Section | Effect |
|---|---|---|
| `EMEffect` | warhead | Detonation makes a pulse instead of blast damage |
| `Spread` | warhead | Pulse radius in cells |
| `Damage` | weapon | Duration in frames |
| `EMPulseCannon` | building | EMP cannon superweapon building |
| `IsMobileEMP`, `MaxCharge` | vehicle | Mobile EMP and its charge time |
| `EMPulseSparkles` | `[AudioVisual]` | Spark animation |

## A worked example

A pulse of radius 3 cells and damage 600 covers the 29 cells with `dx² + dy² ≤ 9`. A tank in those cells is frozen for 600 frames, which is 40 seconds at 15 frames per second. A second pulse of damage 150 that catches it at 500 frames left shortens its wait to 150 frames.

## Red Alert 2 and Yuri's Revenge

The original games still read `EMEffect`, but no weapon or action that creates a pulse is known. The reTS engine reads the warhead flag and checks whether a shooter is under EMP, but does not create pulses from weapons. Whether these games use EMP in play is not yet confirmed.

## Not covered

- Immunity options added by mods.
- The effect on factories and production queues.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
