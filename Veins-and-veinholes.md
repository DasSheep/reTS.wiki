*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are not yet confirmed.*

A veinhole is a creature set into the ground that grows veins across the map. Veins damage ground objects that stand on them, can be cut by a weed harvester, and shrink away after the veinhole is destroyed. They are separate from [Tiberium](Tiberium-growth-and-spread).

## Keys

| Key | Section | Default | Meaning |
|---|---|---|---|
| `VeinDamage` | `[General]` | 2 | Damage per hit to an object on veins |
| `MaxVeinholeGrowth` | `[General]` | 1000 | Size limit of one veinhole's growth |
| `VeinholeGrowthRate` | `[General]` | 100 | Base frames between growth steps |
| `VeinholeShrinkRate` | `[General]` | 100 | Base frames between shrink steps |
| `VeinholeTypeClass` | `[General]` | | Terrain type that gives the veinhole its strength and armour |
| `VeinholeWarhead` | `[CombatDamage]` | | Warhead of vein damage |
| `VeinAttack` | `[AudioVisual]` | | Animation shown when veins attack |
| `VeinGrowthEnabled` | `[Basic]` of the map | yes | Switches growth off |
| `WeedCapacity` | `[General]` | 0 | How much weed a house can store |

Objects with `ImmuneToVeins` or the vein-proof veteran ability are not harmed.

## Vein cells

Veins are an overlay. A cell with overlay data 48 or more is **solid** vein. Lower values are the edge pieces that join a vein to its neighbours; their shape follows which of the four straight neighbours are connected. Solid cells pick one of three images at random.

A cell can take veins when it is flat or a simple slope, its land is not water, rock, ice or beach, and it has no other overlay. The four straight neighbours must not be water, rock, ice or beach, or carry another overlay. A flat cell also cannot take veins next to a steeper slope that has none.

## At map start

Each veinhole claims the veins connected to the area five cells wide around it. Veins that no veinhole claims are removed, although the ground stays marked as weed ground.

## Growth

The growth timer restarts at `VeinholeGrowthRate` plus a random value up to half that rate. A veinhole grows only while its growth count is at least 40 below `MaxVeinholeGrowth` and its vein count at least 100 below it, and vein growth is enabled. Each step:

1. It takes 1 to 5 candidate cells, best score first.
2. An edge cell becomes a vein.
3. When a cell is solid, its four straight neighbours become candidates, if they can take veins, differ in height by less than two levels, and are not claimed by any veinhole.

A candidate's score is `frame / 50 + random 1..50`, so growth spreads outward with irregular edges.

## Behaviour

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Alert: something within 2 cells
    Alert --> Idle: nothing near
    Idle --> Attacking: damaged and survives
    Attacking --> Idle: undisturbed for 8 seconds
    Alert --> Attacking: damaged and survives
    Attacking --> Dying: killed
    Idle --> Dying: killed
    Alert --> Dying: killed
```

- Something close by only makes it open up.
- After it is damaged it stays roused for 8 seconds (120 frames) and attacks. When its mouth is fully open it puffs out a `GasCloudM1` gas particle in a random direction (see [Particle systems](Particle-systems)).
- An idle veinhole twitches now and then.

A veinhole takes damage through the normal [damage pipeline](Damage-pipeline) against the armour of its terrain type. An explosion reaches it only when the blast covers the centre cell of the veinhole; the eight cells around the centre carry veinhole overlay but do not pass damage on.

## Vein attack

When an object low on the ground enters or stands on solid, flat veins that are not already attacking, a `VeinAttack` animation starts on that cell. Every second frame, each unprotected object there takes `VeinDamage` with the `VeinholeWarhead`. The animation ends when nothing is left on the ground there, or the cell stops being solid flat vein.

## Death

When killed, the veinhole plays its closing motion and then:

1. The centre and its straight neighbours are redrawn and the diagonals cleared, and veins are placed again around it.
2. The veins it owned are queued for removal, the farthest from the centre first.
3. Every `VeinholeShrinkRate` frames plus a random extra, 1 to 4 cells are removed.
4. When none are left, the veinhole is gone, together with any veins within two cells.

## Weed harvesting

A unit with `Weeder=yes` mines only solid veins. Each cut removes the solid cell (it becomes an edge piece or bare, and can regrow while the veinhole lives) and loads up to 2 units of weed. It unloads at a building with `Weeder=yes`. The house stores weed up to `WeedCapacity`; the excess is lost. When the store is exactly full and the chemical missile is not ready, the store is emptied and the missile is set charging (see [Superweapons](Superweapons)). More on the harvest cycle is in [Harvesting and refining](Harvesting-and-refining).

A computer player builds a weed facility only when the map has a veinhole.

## Red Alert 2 and Yuri's Revenge

Whether veins play any part in these games has not been confirmed for this page.

## Not covered

- Visceroids and their merging.
- How the map generator creates veinholes.
- The veinhole's animation frames.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
