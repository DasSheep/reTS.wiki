*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A superweapon is a house ability that charges over time and then does one of seven fixed things: ion cannon strike, multi missile, chemical missile, EM pulse, firestorm wall, hunter seeker or drop pods. Buildings grant the ability, power keeps it charging, and triggers or crates can also hand it out. The types are listed in `[SuperWeaponTypes]`; which of the seven effects a type has is set by its `Type=` key.

Each house holds one slot for every listed type, so it has at most one of each, however many buildings grant it.

## Type keys

Each entry of `[SuperWeaponTypes]` has its own section.

| Key | Engine default | Effect |
|---|---|---|
| `Name` | the section name | Display name |
| `Type` | none | Effect: `MultiMissile`, `EMPulse`, `Firestorm`, `IonCannon`, `HunterSeeker`, `ChemMissile` or `DropPod` |
| `RechargeTime` | 5 (4500 frames) | Charge time in minutes of 900 frames. 0 keeps the default |
| `Action` | none | Targeting cursor: `Nuke`, `EMPulse`, `IonCannon`, `ChemBomb` or `DropPod`. With none, a click on the cameo fires at once |
| `IsPowered` | yes | Low power puts the charge on hold |
| `AuxBuilding` | none | A building the house must also own for a granting building to count |
| `ManualControl` | no | The charge does not start by itself |
| `UseChargeDrain` | no | Charge and drain weapon (the firestorm) |
| `WeaponType` | none | Weapon fired by a missile silo |
| `SidebarImage` | the section name | Cameo file |
| `RechargeVoice`, `ChargingVoice`, `ImpatientVoice`, `SuspendVoice` | none | Said when ready, when charging starts, when clicked too early, when clicked while the clock is stopped |

A building type grants a weapon with `SuperWeapon=` or `SuperWeapon2=`. Building upgrades can carry these keys too. `NukeSilo=` marks a building that launches missiles and `EMPulseCannon=` marks the EM pulse cannon.

## Charging and availability

**Getting a weapon.** When a building is placed or lost, a weapon is fired, or the house's power changes between enough and too little, the house recalculates. A weapon it does not have is enabled if a building or upgrade grants it. It starts charging from zero, or, if the house is low on power at that moment, is enabled on hold.

**Losing and holding.** For a weapon that came from buildings:

* If no building or upgrade grants it any more, it is removed, and its charge is lost.
* If the granting buildings are switched off, or power output is below drain, a weapon with `IsPowered=yes` is put on hold. The remaining charge time is kept and resumes later. A ready weapon on hold cannot be fired.
* A charge and drain weapon is different: coming off hold, it starts charging from zero.
* A defeated house loses all of its weapons.

Weapons granted by a trigger or a crate (see below) do not depend on buildings or power.

**Ready.** When the countdown reaches 0 the weapon is ready and `RechargeVoice` plays for the local player. The sidebar clock has 54 stages: `54 * (RechargeTime - remaining) / RechargeTime`, capped at 53 until ready.

**Firing.** A normal weapon that is ready performs its effect and starts recharging at once. A `ManualControl` weapon instead resets its countdown and leaves it stopped. A one-time weapon is removed after one use.

**Weed charge.** A weapon of type `ChemMissile` is also recharged when the house's weed store holds exactly `[General] WeedCapacity` and the weapon is not ready: its countdown restarts at the full `RechargeTime`, and the store is emptied of its first weed type. If the weapon is on hold at that moment, the weed is used up and nothing is recharged. Stock setups can use this with `ManualControl` so that weed is what starts the charge. See [Veins and veinholes](Veins-and-veinholes).

## Effects

### Ion cannon

Starts a strike at the target cell at once. The strike deals `IonCannonDamage` with `IonCannonWarhead` and plays its ring effect; see [Lasers and sonic waves](Lasers-and-sonic-waves#ion-cannon-blast).

### Multi missile and chemical missile

A building-granted weapon looks for the first building type with `NukeSilo=yes` whose `SuperWeapon` or `SuperWeapon2` is this weapon, then for the house's first building of that type. If there is none, nothing is launched and the charge is still spent.

The silo then runs these steps:

1. The door opens (the active building state).
2. When it is open, the silo holds it for 14 frames.
3. A projectile is launched 160 leptons north of the silo's centre at a starting speed of 100, aimed at the target cell. Damage is 200, the warhead, speed and range come from the launching weapon.
4. Anyone who does not control the launching house hears "missile launch detected".
5. The door closes, and after 6 more frames the silo goes back on guard.

**Quirk: which weapon is fired.** The silo remembers the effect number of the weapon (multi missile is 0, chemical missile is 5) and later reads it as a position in `[SuperWeaponTypes]`. So a multi missile fires the `WeaponType` of the first listed superweapon, and a chemical missile that of the sixth. Keep the listed order if you change these entries. The engine does the same.

A one-time missile (from a crate or a trigger) needs no silo. It enters from the map edge nearest the target, using the weapon named `MultiLauncher` or `ChemLauncher`, at that weapon's speed, with a range of 100000 and a starting speed of 100.

The missile's flight and its hit follow the projectile keys. A projectile with `Splits` or `Airburst` releases bomblets when it detonates; see [Projectiles](Projectiles).

### EM pulse

The house's powered `EMPulseCannon` building nearest to the target turns and tilts towards it, shows a charge animation (`PULSBALL`) for 32 frames, and fires its primary weapon in a ballistic arc. The pulse itself comes from the warhead, see [Electromagnetic pulse](Electromagnetic-pulse).

The targeting cursor is allowed where the target is closer (strictly) than the weapon's range in whole cells to the nearest cannon.

**Quirk:** a one-time EM pulse weapon does nothing. The firing routine refuses a one-time weapon that is present, and the use is then consumed.

### Firestorm

Raises or lowers the house's firestorm walls, see [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences). It is a charge and drain weapon:

* It charges for `RechargeTime`. It cannot be used before the first charge completes.
* Turning it on converts the stored charge into run time: `(RechargeTime - remaining) * ChargeToDrainRatio` frames. `[General] ChargeToDrainRatio` defaults to 3.
* Turning it off early converts back: the countdown becomes `RechargeTime - run time left / ChargeToDrainRatio`. The wall can be raised again at once with whatever has been stored.
* If it runs out, the walls drop and a full recharge is needed.

A computer house toggles it without this conversion, and its normal superweapon routine does not fire it; triggers can.

### Hunter seeker

One drone appears near the last of the house's buildings listed in `[SpecialWeapons] HSBuilding`. It uses `[General] GDIHunterSeeker` for the GDI side and `NodHunterSeeker` otherwise. If there is no such building or free spot, the charge is spent without effect. The drone picks a random target:

* A human in a multiplayer game takes non-allied units, buildings, infantry and aircraft of playing houses first.
* A computer in a multiplayer game hunts only its current enemy house, if it has one.
* Otherwise any non-allied object can be chosen.
* Invisible objects and objects that cannot be targeted are skipped, as are harvesters when harvesters are immune.

Flight and attack are covered in [Fly, jumpjet and levitate locomotors](Fly-jumpjet-and-levitate-locomotors#hunter-seeker).

### Drop pods

1. The number of soldiers is drawn from `DropPodInfantryMinimum` to `DropPodInfantryMaximum` (defaults 3 and 5), with up to 3 attempts per soldier.
2. Each is `E1` or `E2` at even odds (these two names are fixed).
3. The soldier is placed on a free spot near the working cell, made elite, and comes down in a drop pod on area guard.
4. The next working cell is a free neighbour of that spot, searched from a random direction.

A soldier that cannot enter the spot is discarded. For the flight itself see [Transports, carryalls and drop pods](Transports-carryalls-and-drop-pods).

## Computer use

A computer house fires ready weapons itself. In campaign games its IQ must be at least `[IQ] SuperWeapons` (default 4). See [Computer opponent](Computer-opponent).

| Weapon | Target choice |
|---|---|
| Multi and chemical missile | The enemy building on the cell with the highest threat value. A fully cloaked building gets a random value from 0 to 100 instead. On a tie, the most recently built one wins |
| Ion cannon | The highest rated enemy object on the ground; ties are picked at random. See below |
| Hunter seeker | Fires whenever it has an enemy |
| Drop pods | A free spot near a random point on one of the four sides of its base |
| EM pulse, firestorm | Not fired by this routine |

**Ion cannon rating.** Infantry and vehicles rate 2 and buildings rate 3. A building that the strike would kill (strength at most `IonCannonDamage`) is rated by class, in this order: builds buildings, builds vehicles, makes more power than it drains, base defence, plug, temple, helipad, otherwise 4. Infantry and vehicles that would die are rated as engineer, thief, harvester, MCV or transport. The values are per difficulty lists under `[General]`: `AIIonCannonConYardValue`, `...WarFactoryValue`, `...PowerValue`, `...BaseDefenseValue`, `...PlugValue`, `...TempleValue`, `...HelipadValue`, `...EngineerValue`, `...ThiefValue`, `...HarvesterValue`, `...MCVValue` and `...APCValue`. A cloaked object gets a random value from 0 to the current best plus 10. At the easy difficulty setting, objects still in an enemy factory are also considered, so a shot can be held or wasted on them.

## Grants from triggers and crates

| Source | Result |
|---|---|
| Trigger action 33 | One-time weapon, ready immediately |
| Trigger action 34 | Permanent weapon that needs no building and charges normally |
| Trigger action 35 | Stores a preferred target type for the house, which nothing reads |
| Trigger actions 92 and 93 | Raise or lower the firestorm by firing the house's firestorm weapon |
| Trigger actions 94, 95, 96 | Ion strike, multi missile or chemical missile at a waypoint, with no superweapon needed. The missiles enter from the nearest map edge |
| Crate (ICBM) | A one-time copy of the weapon whose `Action` is `Nuke` |

See [Trigger actions](Trigger-actions) and [Crates](Crates).

## Red Alert 2 and Yuri's Revenge

The reTS engine has an early preview of the later games' superweapons: nuclear missile, Iron Curtain, lightning storm, Chronosphere, paradrops, and in Yuri's Revenge psychic dominator, spy plane, genetic mutator, force shield and psychic reveal. It also reads extra type keys such as `PreClick`, `PostClick` and `ShowTimer`. These have not been compared with the original games, so treat them as not confirmed.

## Not covered

* Sidebar drawing and the on-screen timers.
* The missile and pulse projectiles' flight maths.
* The exact values that the stock game files give these keys.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
