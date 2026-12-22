*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Objects that need to cooperate (a harvester and a refinery, a helicopter and a pad, a passenger and a transport) talk over a **radio**. One sends a short message, the other handles it and answers at once, within the same frame. A successful hello makes the two **contacts** of each other, and docking is a scripted exchange over that link.

## The contact link

In Tiberian Sun an object has **one** contact at a time. The rules:

1. A message without a named recipient goes to the current contact. With no contact, nothing is sent.
2. Saying **hello** first signs off from any previous contact. The link is stored only if the answer is yes.
3. The receiver accepts a hello only if it has strength left, is free (or already talking to the caller), and the two are allied in both directions. Otherwise it refuses.
4. **Over and out** ends the link on both sides.
5. Leaving the map signs off, and a destroyed contact is forgotten like any other reference (see [Object life cycle](Object-life-cycle-and-logic-order)).

Answers are things like yes, no, attach, all done, cannot, or nothing at all.

### Tethering

While docking, two objects can be **tethered**, a flag set on both together. It is set during unloading, backing up and hold-still orders and cleared by over and out. Code treats a tethered object as committed to its partner.

## Asking a building for service

A vehicle or aircraft that wants in first asks "may I load?". The building says no if it is not an ally, is being built or sold, is talking to someone else, or is unpowered or switched off. Otherwise the answer depends on its type key in RULES.INI:

| Building key | Accepts |
|---|---|
| `UnitRepair=yes` | vehicles and aircraft not already on the depot |
| `Helipad=yes` | aircraft (rearming them also needs `UnitReload=yes`) |
| `DockUnload=yes` | a Tiberium harvester, when nothing is attached |
| `Weeder=yes` | a vein harvester, when nothing is attached |
| `Hospital=yes`, `Armory=yes` | infantry, while the building has charges left and is not busy |

A harvester looking for a place to unload also asks "are you a refinery?". The building says no if it has something attached, already has a contact, is off the map, belongs to a **different house** (an ally is not enough) or is not a refinery, repair depot or weeder.

## Refinery docking

1. The harvester on the Enter mission reaches the refinery and asks to dock. A contact is made if there is none.
2. If it is standing still or heading somewhere else, the refinery tells it to move to the refinery's cell plus (2, 1).
3. When it reports it is already there, the refinery tethers it and orders it to back in.
4. The harvester turns to face east. Once still, it reports "I'm in", and the refinery gives it the Unload mission.

If backing in is not acknowledged, the harvester is told to scatter. What happens during unloading is on [Harvesting and refining](Harvesting-and-refining).

## Leaving a factory or depot

A unit that rolls out reports that it has unloaded. A weapons factory, or a repair depot when the unit is more than 1.5 cells (384 leptons) away, answers "run away". The unit then drops a destination that pointed at the building, changes Sleep or Enter to Guard, and scatters if it is not turning and has nowhere to go.

## Helipad rearming

This is for a pad with `UnitReload=yes`. The pad sends the aircraft to itself; "already there" tethers it, and "I'm in" puts the pad on the Repair mission and the aircraft on Sleep. Then:

1. If the aircraft has stopped and is not ready, the pad waits `ReloadRate` minutes (default 0.05, **45 frames**).
2. Each round: if the aircraft is ready (no target, and on the ground fully loaded, or airborne with ammunition) it is given Guard. Otherwise it gets one round and the pad waits 45 frames again.

An aircraft with at least half its ammunition and a target answers yes without taking the round. If the aircraft moves off, the pad goes idle.

## Repair depot

1. The depot waits until the vehicle has stopped within 64 leptons of its centre (150 for hovering units), then waits 3 frames.
2. It asks whether the vehicle wants to move on, then sends the first repair. A damaged computer harvester that has found nothing left to harvest is sold here instead of repaired.
3. Every `URepairRate` minutes (default 0.016, so about 15 frames) it sends one repair step. "No money" is announced and the depot goes back a step; "all done" is announced and the vehicle leaves.

## What one repair step does

1. Attached limpet drones are removed first.
2. A type that reloads by hand and is short of ammunition is refilled; that step does nothing else and is answered "no".
3. If the object is below full health, the cost is charged. Without enough money, the answer is "cannot".
4. Health rises by the step (at least 1). On reaching full it answers "all done".

| Who | Step | Cost per step |
|---|---|---|
| Vehicles, aircraft | `RepairStep` | `max(1, trunc((Cost / (Strength / RepairStep)) * RepairPercent))`, integer divisions |
| Infantry | `IRepairStep` | free |

Example: cost 700, strength 400, with the defaults: `400 / 5 = 80`, `700 / 80 = 8`, `8 * 0.25 = 2` credits per 5 points, 160 credits for a full repair. See also [Repairing, selling and capturing](Repairing-selling-and-capturing).

## Hospital and armory

Each visit uses one charge when it starts. The soldier waits `IRepairRate` minutes (about 15 frames). A hospital repeats repair steps until the soldier is healthy. An armory promotes the soldier (see [Veterancy and morale](Veterancy-and-morale)). Then the soldier is let out.

## Keys

All in `[General]` of RULES.INI.

| Key | Default | Effect |
|---|---|---|
| `ReloadRate` | 0.05 | Minutes per round rearmed at a pad |
| `RepairPercent` | 0.25 | Share of the unit's cost used for repair charges |
| `RepairStep` | 5 | Vehicle and aircraft health per step |
| `IRepairStep` | 1 | Infantry health per step |
| `URepairRate` | 0.016 | Minutes between depot repair steps |
| `IRepairRate` | 0.016 | Minutes for a hospital or armory step |

## Red Alert 2 and Yuri's Revenge

Buildings have as many radio links as they have docks (`NumberOfDocks`, at least 1), so a building with several docks can be in contact with several objects at once. The reTS engine implements radio contact for vehicles, soldiers, buildings and aircraft in these games. Message handling and docking sequences have not been confirmed here in detail.

## Not covered

- Transport loading and unloading, on [Transports, carryalls and drop pods](Transports-carryalls-and-drop-pods).
- Every message and every unit-specific reply.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
