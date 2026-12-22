*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Bridges can be shot down and repaired. There are two sorts: **high bridges**, with a raised deck that traffic crosses above the ground below (road and rail versions), and **low bridges**, made of overlay pieces at ground level. An engineer repairs either from a repair hut. How heights and decks are laid out on the map is in [Map and cell grid](Map-and-cell-grid).

## Keys

| Key | Section | Default | Meaning |
|---|---|---|---|
| `DestroyableBridges` | `[SpecialFlags]` | yes | Bridges can be damaged |
| `BridgeDestruction` | `[MultiplayerDefaults]` | yes | Multiplayer option |
| `BridgeStrength` | `[CombatDamage]` | 1000 | Scale of the chance to damage a bridge |
| `BridgeExplosions` | `[AudioVisual]` | empty | Animations of a collapse |
| `BridgeRepairHut` | building | no | Engineers repair bridges here |
| `Wall` | warhead | no | Needed to damage bridges |

With the multiplayer option off, bridges cannot be destroyed.

## Which blasts count

A blast can damage a bridge only if bridge destruction is on and the warhead has `Wall=yes`. For high bridges the blast must hit a deck piece or a support tile. Where a deck passes overhead, only a blast near deck height counts (from two height levels below the deck to one above), so shots on the road underneath leave the bridge alone.

The roll: a random number from 1 to `BridgeStrength` must be **smaller** than the blast's damage. A blast of 100 against the default 1000 has about a 10 percent chance (99 in 1000). The ion cannon warhead skips the roll, and against high bridges tries up to four times until the bridge gives way. See [Explosions and terrain damage](Explosions-and-terrain-damage).

## High bridges

A hit on the deck goes in two steps:

1. The piece of deck becomes **damaged**, and the pieces next to it are damaged too.
2. A second successful hit on a damaged piece destroys it. The span falls, including parts that nothing holds any more.

Quirk: a hit on the side of a support, outside the deck, only damages the support and the deck next to it. It does not bring an intact span down, however often it is repeated.

When a piece of deck goes:

- objects on the deck fall, and are destroyed when they land;
- objects on the ground beneath it are killed;
- objects already moving onto the lost deck are killed;
- debris and `BridgeExplosions` appear;
- movement zones are recalculated (see [Movement zones](Movement-zones)).

A rail bridge follows the same rules using its own tiles.

## Low bridges

A low bridge is three cells wide and changes a row at a time. A row goes from intact, to damaged, to destroyed, and the neighbouring rows take matching ragged pieces.

Quirk: a successful roll applies **two** steps at once, so one lucky hit on an intact row destroys it. Damaged end pieces do not go further.

When a row changes, anything standing on or moving into a cell it can no longer be in is killed.

## Destruction triggers

Tags along a destroyed span and beside it are told that the bridge fell, so maps can react (see [Triggers and tags](Triggers-and-tags)).

## Repair

A building with `BridgeRepairHut=yes` lets an engineer repair. The cursor offers repair only if there is something broken to fix near the hut. When the engineer enters:

1. Other infantry heading for the hut give up on it.
2. If a low bridge lies within two cells, the whole run is put back to intact.
3. Otherwise the game finds the high or rail bridge nearby and restores it span by span, from support to support.

The engineer is used up, and the player hears that the bridge is repaired (see [Repairing, selling and capturing](Repairing-selling-and-capturing)).

## Red Alert 2 and Yuri's Revenge

The reTS engine has separate high and low bridge code for these games. It has not been checked point by point against the rules above, which describe Tiberian Sun.

## Not covered

- The exact overlay and tile numbers of each damage state.
- How pathfinding treats bridges (see [A-star pathfinding](A-star-pathfinding)).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
