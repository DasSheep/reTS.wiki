*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Tiberium is an overlay on the map that grows thicker, spreads to neighbouring cells, is mined by harvesters and hurts unprotected infantry. Two random, percentage-based passes drive growth and spread, one set per kind of Tiberium. Blossom trees plant new patches. Money and unloading are covered in [Harvesting and refining](Harvesting-and-refining); veins are a separate system in [Veins and veinholes](Veins-and-veinholes).

## Kinds

The kinds are listed in the `[Tiberiums]` section, and each has its own section.

| Key | Default | Meaning |
|---|---|---|
| `Spread` | 0 | Frames between spread passes |
| `SpreadPercentage` | 0.1 | Share of queued cells handled per spread pass |
| `Growth` | 0 | Frames between growth passes |
| `GrowthPercentage` | 0.1 | Share of queued cells handled per growth pass |
| `Value` | 0 | Credits per bale |
| `Power` | 0 | Damage strength (infantry and explosions) |
| `Color`, `Debris` | | Display colour and debris animations |
| `Image` | | Which block of overlay art the kind uses |

For one stock kind, picked out by its section name, the game sets `Power` to 17 whatever the file says.

`Image` picks the overlay block and so the number of stages:

| `Image` | Overlay art | Stages | Slopes |
|---|---|---|---|
| 1 or other value | 12 flat and 8 ramp variants | 12 | yes |
| 2 | a large single-stage block with 12 variants | 1 | no |
| 3 or 4 | the second or third Tiberium block, 12 flat and 8 ramp variants | 12 | yes |

A kind with no `Image` key gets no overlay art and no stages. A patch with 12 stages runs from stage 0 to 11. A cell's worth is `Value × (stage + 1)`. A Tiberium overlay that belongs to no block counts as the first kind. A kind with one stage can neither grow nor spread.

## Settings

| Setting | Where | Default | Effect |
|---|---|---|---|
| `TiberiumGrows` | `[SpecialFlags]` | no | Growth passes run at 0.3 times the delay |
| `TiberiumSpreads` | `[SpecialFlags]` | yes | Patches can spread |
| `TiberiumGrowthEnabled` | `[Basic]` of the map | yes | Switches both passes off. A trigger action can toggle it |

Network multiplayer setup turns both special flags on. The two `[SpecialFlags]` keys of a map are read in campaign games only, so a skirmish game leaves `TiberiumGrows` off and a map cannot turn it on. Growth still happens with the flag off; the flag only makes it faster.

## Timing

In each frame's game logic the veinholes are updated first, then Tiberium growth, then Tiberium spread; objects are processed later (see [Object life cycle and logic order](Object-life-cycle-and-logic-order)). Each kind has one timer for growth and one for spread. When a timer reaches zero the pass runs and the timer restarts:

- growth delay = `Growth` (times 0.3 when `TiberiumGrows` is on), cut to a whole number;
- spread delay = `Spread`, not scaled.

All growth passes run before all spread passes.

## Queues

Each kind keeps two priority queues of cells, one for growth and one for spread. The score only sets the order; a cell does not wait until its score's frame arrives. Random draws come from the game's [random number generator](Random-number-generator).

**Growth pass**, when the queue is not empty and the percentage is above 0.00001:

1. Take `queued × GrowthPercentage`, clamped to 5..50, call it `n`.
2. Draw a count between 1 and `n`.
3. Take that many cells, best score first. A cell that no longer holds this kind still counts.
4. A matching cell grows one stage. If it is still below stage 11 it goes back in the queue with score `frame + random 0..49`, and is offered to the spread queue.

**Spread pass**:

1. Take `queued × SpreadPercentage`, clamped to 5..25, and draw a count between 1 and that.
2. For each cell taken, count the neighbours that could receive Tiberium (whether the kind has art for a slope is not checked at this step).
3. A cell with none is unmarked. Otherwise it spreads once, which counts toward the draw.
4. If it had more than one possible neighbour, it goes back to the front of the queue, so the same pass can take it again.

Quirk: a cell with exactly one possible neighbour stays marked as queued, so it is not offered again until the mark is cleared or the queue is rebuilt.

A queue that is close to full (by the number of cells in the playfield) is rebuilt from the map.

A cell can spread when `TiberiumSpreads` is on, `SpreadPercentage` is not zero, the cell is unoccupied and its stage is greater than half the kind's index (rounded down). So the first two kinds need stage 1 or more and the next two need stage 2 or more.

## Where Tiberium can appear

A cell accepts new Tiberium only when all of these hold:

- it is inside the playable area;
- there is no bridge over it, now or earlier;
- there is no living building on it (invisible buildings excepted);
- there is no blossom tree on it;
- its land type allows building;
- it has no overlay;
- it is flat, or one of the four simple slopes and the kind has slope art;
- its terrain tile has `AllowTiberium`.

A spread tries the eight neighbours, starting at a random direction, and puts a patch at **stage 5** on the first one that accepts it. If a patch of the same kind receives more, the stages are added, up to the last stage.

## Losing stages

Harvesting, explosions and craters remove stages. If the patch has more stages than are removed, it just shrinks. Otherwise the overlay is removed, the cell's spread mark is cleared, and its eight neighbours are offered for spreading again. Removing the whole patch yields its old stage number, one less than the number of visible stages.

Quirk: a full patch (stage 11) that is only partly removed is not put back on the growth queue. It stays where it is until something else queues it again, such as a queue rebuild or a loaded save.

## Map start and saved games

After a map is loaded, each Tiberium cell's stage is replaced according to how many of its eight neighbours hold the same kind:

| Neighbours | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| Stage | 0 | 1 | 3 | 4 | 6 | 7 | 8 | 10 | 11 |

The queues are not stored in saved games; they are rebuilt from the map on load. The timers are stored.

## Blossom trees

A terrain object with `SpawnsTiberium=yes` seeds its surroundings. It needs `IsAnimated` to do so.

| Key | Default | Meaning |
|---|---|---|
| `TiberiumToSpawn` | 0 | Which kind |
| `AnimationRate` | 0 | Frames per animation step |
| `AnimationProbability` | 0 | Chance per frame, when idle, to start a pulse |

Halfway through the animation it forces one spread from its own cell, at stage 5. This forced spread happens even when `TiberiumSpreads` or `TiberiumGrowthEnabled` is off. The cell under such a tree counts as holding the tree's kind.

## Effects on objects

- A soldier who finishes a step on Tiberium, without `TiberiumProof` or the matching veteran ability, takes `Power / 10` damage (at least 1) with the `C4Warhead`. If it dies and `TiberiumDeathToVisceroid` (`[Basic]`, default yes) is set, a neutral small visceroid appears unless a vehicle is already on the cell.
- An object with `TiberiumHeal` (key or ability) that is damaged below `ConditionGreen` and standing on Tiberium gains one repair step (at least 1 point) every `TiberiumHeal` minutes (default 1/60, which is 15 frames). Once it rises above `ConditionGreen` it is set to full.
- A unit whose type has the `TiberiumHeal` key (the veteran ability does not count) leaves small patches of the first kind, stage 0 to 2, on its cell and the four side neighbours when it dies.

## Explosions

With the overlay key `ChainReaction=yes`, a blast from a warhead with `Tiberium=yes` (or a passing sonic wave) on a patch above stage 1 has a `5 × stage` percent chance to ignite it. Half the stages burn and explode with damage `stages burned × Power`, and neighbouring patches above stage 2 each have an 80 percent chance to be set off shortly after. See [Explosions and terrain damage](Explosions-and-terrain-damage).

## Red Alert 2 and Yuri's Revenge

The reTS engine has a separate ore growth and spread system for these games. It uses the same queue design and the same 0.3 growth factor. A spread places stage 3 instead of 5, and ore does not spread, grow or seed onto slopes. As in Tiberian Sun, a cell mined empty offers its eight neighbours to the spread queue, and a full patch that is only partly removed is not put back on the growth queue.

## Not covered

- Crates that place Tiberium (see [Crates](Crates)).
- Display of Tiberium and its radar colour.
- Map generator placement.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
