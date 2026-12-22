*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

This page covers carried units: ground and air transports with passengers, the carryall that lifts vehicles, parachutes, drop pods and the campaign dropship. A carried object is off the map and keeps its strength and orders until it is put down again.

## Passengers

A type's `Passengers=` is the number of objects it can hold (default 0). Tiberian Sun counts objects; there is no size limit per passenger. A passenger must be an ally. A ground transport refuses to load while standing on water or shore. The one that got in last comes out first.

**Boarding.** A soldier or vehicle on the enter mission radios the transport. If the transport is not moving, it answers, and if the passenger needs to move it is sent to a loading spot. On reaching the transport's cell the passenger goes aboard. An APC closes its door when full.

**Quirk:** if a carried object is removed by other means, the count is not lowered, so the hold reads fuller than it is until the next boarding.

## Unloading from a vehicle

A loaded vehicle ordered to unload:

1. Waits until it is not moving, then picks a facing that suits unloading (preferring little turning and avoiding south).
2. Turns.
3. Each pass of the mission puts out one passenger, first trying the cell behind it and then clockwise for the first cell the passenger can enter that is not under a bridge. The passenger is sent there.
4. If it cannot be placed, it stays aboard and unloading ends.
5. The delay between passes is the mission's normal delay plus a random 0 to 2 frames.

A vehicle on a bridge, or beside a cell under one, cannot be told to unload. Unloading is also refused if the ground here has no passable cost for the passenger's speed type.

## When the carrier dies

* A **vehicle** transport: soldiers may escape into its cell and scatter, unless the death was forced or the vehicle explodes, or the soldier cannot stand there. Vehicles and others die with it.
* **Aircraft, buildings and soldiers** holding cargo: everything inside is destroyed and credited to the killer.

## Air transports

An aircraft unload order finds a clear landing zone, flies there, lands and then puts out passengers one at a time, trying the cells around it in the order south, south west, south east, north west, north east, north, west, east. If the wanted spot is not clear, the search looks outward ring by ring, out to 31 cells, starting each ring from a random direction. With no passengers left it returns to idle.

An aircraft that has cargo and is told to fire **drops a passenger** instead.

## Parachutes

A parachuting object is placed at the aircraft's position with a parachute animation attached (`[AudioVisual] Parachute=`) and the chute sound.

* Under a parachute it gains 1 lepton per frame of fall speed, at most 3.
* Without one the fall speed is reduced by 1.4 and cut to a whole number each frame, so from rest it also gains 1 per frame, up to 100.
* A dropped soldier belonging to a human goes on guard; a computer's hunts.

## Carryalls

`Carryall=yes` on an aircraft lets it lift one allied vehicle. It climbs 10 per frame when loaded and hovers 100 leptons up rather than landing when carrying or in contact.

**Pickup.** The carryall radios the vehicle, which must accept the ride and hold still. The carryall flies over it, then lifts it. If the vehicle has moved, it starts again. A weapons factory cell cannot be targeted.

**Drop off.** The vehicle is set down under the carryall (on the deck if there is a bridge) with a fresh locomotor. The carryall then moves to a clear cell nearby. If the spot is unusable, the vehicle stays aboard and another is chosen.

## Drop pods

A drop pod is a locomotor that carries the passenger's own locomotor.

1. The pod aims at the destination and starts `DropPodHeight` above it, offset sideways by `DropPodHeight / tan(DropPodAngle)`. It prefers to come from the east side, then west, south, north: the first start on the visible map.
2. Each frame it covers `height / 10 + 2` leptons, at least `DropPodSpeed`, along the angle.
3. If `DropPodWeapon=` is set, every 6th frame it leaves smoke and every 3rd frame, unless an ally is at the target, it shells a random point within a third of a cell for twice the weapon's damage.
4. On touchdown the soldier is put down, goes idle and scatters. If it cannot stand there it explodes with 100 damage of the C4 warhead and is gone.

| `[General]` / `[AudioVisual]` key | Default |
| --- | --- |
| `DropPodHeight` | 1500 |
| `DropPodSpeed` | 40 |
| `DropPodAngle` (radians) | 90 degrees, then limited to 22.5 to 67.5 degrees when read |
| `DropPodWeapon` | none |
| `DropPod` (landing animations), `AtmosphereEntry` | animation lists |
| `DropPodInfantryMinimum` / `DropPodInfantryMaximum` | 3 / 5 |

The drop pod [superweapon](Superweapons) sends that random number of elite soldiers (types `E1` or `E2`, half chance each), allowing three times that many attempts in total, each starting near the last. They arrive on guard area.

## The campaign dropship

A scenario with `[Basic] StartingDropships=` above 0 shows a loadout screen at the start. Each of up to three dropships holds five units. `AllowableUnits=` and `AllowableUnitMaximums=` can cap types (-1 or missing means no cap). A team consisting of exactly one `DSHP` brings the player's next loadout, or nothing if it is empty; after three have been delivered it is an ordinary team. See [Reinforcements](Reinforcements).

## Red Alert 2 and Yuri's Revenge

The reTS engine has, as an early preview, passengers with `Passengers=` and `SizeLimit=`, one-at-a-time unloading, open-topped transports that let passengers fire, and paradrop planes. In the engine, passengers are stored as records and recreated when they leave. Carryalls are not implemented there. None of it has been compared with the originals.

## Not covered

* The loadout screen's drawing and layout.
* Engineers, spies and other soldiers entering buildings (see [Radio contact and docking](Radio-contact-and-docking)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
