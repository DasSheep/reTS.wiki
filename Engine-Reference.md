How the Westwood isometric engine behind Tiberian Sun, Firestorm, Red Alert 2
and Yuri's Revenge actually behaves: formulas, stage order, constants, edge
cases and quirks, written for modders and engine fans.

*Last verified: 2026-12-14, when every page was re-checked against the reTS engine. What the pages say about Red Alert 2 and Yuri's Revenge in the engine was re-checked on 2026-12-22.*

## What "verified" means here

- **Tiberian Sun and Firestorm** pages describe what the reTS engine does, which
  follows the original engine. Where a system has been compared directly with
  the original game (drawing pixel by pixel, the simulation by a per-frame
  checksum of the whole game state), the page says so. Where it hasn't, the
  page says "implemented in the reTS engine" rather than claiming a comparison.
- **Red Alert 2 and Yuri's Revenge** run in the reTS engine as an early
  preview. Each page says whether the engine implements its topic for them,
  fully or partly, and what is missing. No comparison with the original of
  either game matches exactly yet, so "implemented" never means "compared"
  for these two. Nothing is assumed identical just because it looks likely.
- **Differences between the games are kept.** Tiberian Sun and Firestorm are
  separate profiles; so are Red Alert 2 and Yuri's Revenge.
- Where reTS deliberately differs from the original (for example to avoid a
  crash), the page says so.

Each page starts with a version line that states exactly what is confirmed for
which game.

## Sections

- **Primitives:** coordinates and distance, truncating arithmetic and timers,
  random numbers.
- **World:** the map cell grid, heights and land types.
- **Movement:** pathfinding, cell occupation, finding a nearby free spot.
- **Combat:** the damage pipeline, ion storms.
- **Data and rules:** how warhead rules are read.
- **Assets and formats:** MIX archives and their encryption, map packs, SHP
  sprites, palettes, string tables.
- **Presentation:** the screen projection and draw layers.
- **AI and houses:** the IQ switchboard and alliances.
- **Campaign:** progression between missions and carry-over.
- **Netcode:** the sync checksum and observers.
- **UI:** sidebar routing and saved game options.
