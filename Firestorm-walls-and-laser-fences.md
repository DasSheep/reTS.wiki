*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are not yet confirmed.*

The firestorm wall is a row of wall sections that is harmless until its owner raises the firestorm superweapon; while raised it kills almost anything that touches it, stops enemy projectiles and cannot be damaged. The laser fence is a run of fence pieces strung automatically between two posts, live only while both posts have power. Both are buildings, marked by type keys.

| Building key | Marks |
|---|---|
| `FirestormWall=yes` | A firestorm wall section |
| `LaserFencePost=yes` | A laser fence post |
| `LaserFence=yes` | The fence piece strung between posts (the first such type is used) |
| `GuardRange=` | On posts and walls, how far in cells a neighbour is looked for |
| `IgnoresFirestorm=yes` | On objects and projectiles, immune to most firestorm effects |

The building types named `GAFSDF`, `GAWALL` and `NAWALL` always get a `GuardRange` of 5 cells, whatever the INI says.

## Firestorm walls

### Placing

When a section is placed, each of the four straight directions is searched up to `GuardRange` cells for another of the owner's sections. If one is found with only buildable ground between, the gap is filled with new sections.

Each section looks at its four neighbours and picks its art from which of them are wall (north, east, south, west), with a second set of frames for the raised state.

A player can sell a section only while the wall is down; it is removed at once with no refund. Firestorm walls cannot be powered on or off.

### Raising and lowering

The state belongs to the house, not to a section: firing the firestorm superweapon raises or lowers all of that house's sections at once, and movement zones are rebuilt. Charging and run time are described under [Superweapons](Superweapons#firestorm). The player hears "firestorm defense offline" when their own wall drops.

The wall also drops when:

* Its superweapon is put on hold by low power or is removed.
* The house's last working `[General] GDIFirestormGenerator` is destroyed, switched off or otherwise lost. A generator still being built or sold does not count.

### While raised

* Its cells are impassable for ground movement, including the owner's own units.
* Units, infantry and aircraft standing in a section's cell are destroyed with `FirestormWarhead`, leaving no survivors, unless their type has `IgnoresFirestorm=yes`. This is checked when a section changes state or its neighbours change.
* At the same moments, anything within 2 cells that is in the act of moving into the cell is destroyed with the C4 warhead.
* Flying aircraft that pass over a section are destroyed, at any height and even if they belong to the owner, unless their type has `IgnoresFirestorm=yes`.
* Jumpjet units passing over are destroyed too. **Quirk:** this check ignores `IgnoresFirestorm`.
* A projectile without `IgnoresFirestorm=yes` that is over a section not belonging to the firing house is removed with no damage, at any height. Allies of the wall's owner lose their shots too. Invisible (instant hit) projectiles are tested along the whole straight path at launch and stop at the first such section. **Quirk:** this launch test ignores `IgnoresFirestorm`, so an instant hit shot is stopped even with it.

A death in the air shows `FirestormAirAnim` (more than 100 leptons above ground); otherwise `FirestormGroundAnim` plays at the wall. A vehicle or aircraft destroyed by `FirestormWarhead` also throws 7 to 9 copies of `DefaultFirestormExplosionSystem`, see [Particle systems](Particle-systems).

**Path test detail.** For a straight horizontal or vertical shot each cell up to but not including the target cell is tested. For a slanted shot the engine steps across cell boundary lines, so the starting cell is not tested and a cell beside the true line can be. The reTS engine keeps this.

### Damage

A raised section takes no damage. Instead, each hit shortens the time the wall can stay up: the remaining time drops by `damage * DamageToFirestormDamageCoefficient` frames (`[General]`, default 0.1), not below 0. A lowered section is damaged like any building.

**Quirk:** a computer house raises and lowers its wall without the charge and drain bookkeeping. Its stored charge is never turned into run time, so a raised computer wall does not run out.

### Effects

A raised section that is not part of a straight north-south or east-west run carries `FirestormActiveAnim`, and every 8th frame has a 1 in 16 chance of adding a translucent `FirestormIdleAnim` flicker. **Quirk:** each state update of an already lit section removes the active animation, and the next update brings it back.

## Laser fences

### Stringing

When a post enters play, it looks north, east, south and west, up to `GuardRange` cells (at least 1). The first building met in a direction must be one of the owner's posts, which is not being sold. Then each cell between is filled with a fence piece. If any piece cannot be placed, the whole run is removed. Tiberium and veins along the run are burned away. A fence piece can be laid over Tiberium or veins, but not on a bridge cell or slope there.

Placing a post on an owned fence piece removes that piece. Putting another of the owner's structures, such as a gate, on a run makes the post at the end of the run drop that run.

### Power

A run is energised only if both of its posts are powered, switched on and not being built or sold. Otherwise the run is idle: visible, but passable and harmless. Posts re-check their runs when house power changes, when they are switched, stunned by an EM pulse, or finish building. See [Power and low power](Power-and-low-power).

### Effects of an energised run

* Units, aircraft and infantry standing in a cell when the run is energised are destroyed with the C4 warhead.
* A ground object that moves into an energised piece is destroyed with the C4 warhead. Infantry die with the fixed death animation number 5.
* The pieces block movement.
* A low flying, non-homing projectile can hit an energised piece. Homing projectiles, shots from the fence owner and its allies, and any shot at an idle piece pass.
* Fence pieces themselves take no ordinary damage.

To break a fence, destroy a post. A destroyed post makes its runs explode (C4 damage to each piece). A post that is sold or removed takes its runs away quietly, and a captured post drops its runs and strings new ones for the new owner.

A quirk in following a run: an empty cell does not break it, only a different building does.

## Red Alert 2 and Yuri's Revenge

The reTS engine's support for the later games is an early preview, and fence or firestorm behaviour there is not confirmed.

## Not covered

* Exact wall and fence art frame numbers.
* The placement preview drawn while dragging a wall or post.
* Gates, and ordinary walls made of overlays (see [Building placement and walls](Building-placement-and-walls)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
