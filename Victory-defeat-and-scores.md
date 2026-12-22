*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately; the score screens have no separate comparison with the original). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A game ends when a house is flagged to win or lose. In skirmish and multiplayer a house with nothing left is defeated, and the game is over when the remaining sides are allies. In campaigns, map triggers decide. After the game a score screen rates the houses. This page covers both.

Tiberian Sun and Firestorm follow the same rules here.

## The three flags

Each house has a "will win", "will lose" and "will be destroyed" flag, and one short countdown of `900 × [AudioVisual] SavourDelay` frames (default 0.03, so 27 frames, about 2 seconds). In network games the countdown is stretched to at least the network's look-ahead and rounded so that it ends on a multiple of 10 frames.

- **Win** is set only if no flag is set.
- **Lose** cancels a pending win. It is not set if "lose" or "destroyed" is already set.
- **Destroyed** is set only if no flag is set.

The flags act when the countdown ends. A win is not carried out in a campaign while the house still has "allow win" blockage (below). If the flagged house is the player's, the player wins or loses; if it is another house, the result is the reverse. A "destroyed" flag destroys everything the house owns. When both a win and a loss are pending in the main loop, the win is handled first.

## Destroying a house's forces

Vehicles, aircraft, buildings and infantry each take damage equal to their strength with the C4 warhead, forced. Each is hit up to 6 times and then removed (aircraft once). See [Damage pipeline](Damage-pipeline).

## Campaigns

Map [triggers](Triggers-and-tags) decide (see [Trigger actions](Trigger-actions)):

- A "win" action naming the player's house flags a win; naming another house flags a loss. A "lose" action works the other way round.
- "Announce win" and "announce lose" set the flag without restarting the countdown.
- A "force end" action decides the game if it is not already decided.
- Teams have script steps that flag a win or loss (see [Script actions](Script-actions)).

**Allow win.** Each tag type that uses the allow-win action adds 1 to its house's blockage when the map loads. When such a tag is deleted the blockage drops by 1 and the countdown is set to 4 seconds. While blockage is above 0 the house cannot win.

See [Campaign progression](Campaign-progression) for what follows a win.

## Multiplayer defeat

Each frame after the first, each house that is not passive and not yet defeated is checked. Campaigns have no such check.

- **Short game on:** defeated when it has no buildings and no vehicle of the `BaseUnit` type.
- **Short game off:** defeated when it has no buildings, aircraft, infantry or vehicles. With harvester truce on, harvesters do not count. Objects marked insignificant are never counted.

A defeated house loses everything that is left (as above). Then:

1. It is marked defeated. With `[AI] Paranoid=yes`, a defeated computer at full IQ makes the computers ally with each other.
2. With harvester truce on, the house's vehicles are removed.
3. If the player was defeated, the map is revealed and the loss is announced; otherwise a message says the player was defeated.
4. The game is over if only one non-passive house remains, or all remaining houses are allies of each other, or no human is left. In skirmish, passive houses such as Neutral take part in the alliance test.

Then you win if your house is not defeated, and lose if it is. Quirk: the flag is raised on the house that was just defeated, so your victory over the last computer is internally signalled as a loss and then judged by your own defeated state. See [Skirmish and LAN game options](Skirmish-and-LAN-game-options) and [House alliances](House-alliances).

## Points

Points are kept per house for scoring:

- **Kill:** the killer's house gains the victim's cost.
- **Capture:** the new owner gains the cost, counted like a kill.
- **Harvesting:** 5 points per unit of Tiberium harvested.

Losses are counted too. A building only counts as lost if it has a recorded attacker, and insignificant buildings do not count.

## Multiplayer score screen

For each non-passive house:

| Column | Value |
| --- | --- |
| wins | not defeated |
| bonus | if not defeated: `max(200, average points of the other houses) ÷ 2` |
| lost | units lost plus buildings lost |
| kills | total kills |
| economy | `trunc(100 × remaining ÷ (remaining + lost))`, where *remaining* counts the house's buildings, vehicles, infantry and aircraft still in play |
| score | `bonus + max(0, points)` |

The list is sorted with winners first, then by score.

Quirk: afterwards, scores are pushed into order. Let *average* be `max(100, mean points of the listed houses)`. Passing over the list, whenever a score is below the one after it, it is replaced by `rand(1, average)` plus the next score. So a winner with fewer points is padded above a loser with more.

## Campaign score screen

The efficiency shown is

```
trunc((money ÷ starting credits + remaining ÷ (remaining + lost)) ÷ 2 × 100)
```

over the player's house and its mutual allies (money from the player only). Quirk: the harvested total that would cap this is never updated, so the figure can exceed 100. The casualty graph compares the player and allies with all others, for buildings and for units, on the side that matches the player's faction.

## Red Alert 2 and Yuri's Revenge

The reTS engine implements the skirmish defeat check, including short game (buildings or construction vehicles), and the multiplayer and campaign debriefing screens. Parts of the defeat handling, such as capture the flag cleanup, the defeat announcements, the map reveal and team game modes, are not implemented yet. Other rules are not yet confirmed.

## Not covered

- The campaign hall of fame table.
- Network play specifics beyond the countdown.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
