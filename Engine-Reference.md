How the Westwood isometric engine behind Tiberian Sun, Firestorm, Red Alert 2
and Yuri's Revenge actually behaves: formulas, stage order, constants, edge
cases and quirks, written for modders and engine fans.

*Last verified: 2026-12-22. The 24 older pages were re-checked against the reTS engine on 2026-12-14. The 65 pages added on 2026-12-22 were each written from the engine's behaviour and then checked again in a separate pass; most of their details have not been tested one by one in a running game.*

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

## All pages

### Basics

- [Truncating arithmetic and frame timers](Truncating-arithmetic-and-frame-timers): rounding toward zero and frame timers
- [Random number generator](Random-number-generator): how random numbers are made and shared
- [Coordinates, distances and facings](Coordinates-distances-and-facings): leptons, cells, levels, distance and angles
- [Object life cycle and logic order](Object-life-cycle-and-logic-order): how objects are created, updated each frame and removed
- [Missions](Missions): the orders objects carry and how often they act on them
- [Radio contact and docking](Radio-contact-and-docking): how objects talk to refineries, pads and depots
- [Veterancy and morale](Veterancy-and-morale): experience, ranks, abilities, fear
- [Saved games and recordings](Saved-games-and-recordings): what a save and a recording hold

### Rules and INI keys

- [INI files](INI-files): how INI text is read, value by value
- [Rules and art loading order](Rules-and-art-loading-order): which file wins
- [Object type keys](Object-type-keys): every key of buildings, vehicles, infantry and aircraft
- [Weapon, projectile and warhead keys](Weapon-projectile-and-warhead-keys): every key of weapons, projectiles and warheads
- [General rules keys](General-rules-keys): the global sections, difficulty, countries, map flags
- [Warhead rules](Warhead-rules): how warhead sections are read

### Map and terrain

- [Map and cell grid](Map-and-cell-grid): cells, heights, land types
- [Theaters and terrain tiles](Theaters-and-terrain-tiles): theaters, tile sets, the TMP format, edge tiles
- [Overlays, smudges and terrain objects](Overlays-smudges-and-terrain-objects): walls, ore, craters, trees
- [Bridges](Bridges): high and low bridges, damage and repair
- [Random map generator](Random-map-generator): how random maps are made

### Movement

- [Locomotors](Locomotors): the kinds of movement and what they share
- [Drive and hover locomotors](Drive-and-hover-locomotors): vehicles and hovercraft
- [Walk and mech locomotors](Walk-and-mech-locomotors): infantry and walkers
- [Fly, jumpjet and levitate locomotors](Fly-jumpjet-and-levitate-locomotors): aircraft, jump jets and floaters
- [Subterranean movement and map tunnels](Subterranean-movement-and-map-tunnels): burrowers and tunnels
- [Transports, carryalls and drop pods](Transports-carryalls-and-drop-pods): passengers, carryalls, dropships, pods
- [Movement zones](Movement-zones): which ground connects to which
- [A* pathfinding](A-star-pathfinding): the path search
- [Cell occupation and sub cell spots](Cell-occupation-and-sub-cell-spots): who stands where in a cell
- [Nearest valid spot placement](Nearest-valid-spot-placement): finding a free cell nearby

### Combat

- [Weapons and firing](Weapons-and-firing): weapon choice, range, reload, bursts
- [Projectiles](Projectiles): flight, homing, fuses, bomblets
- [Targeting and threat](Targeting-and-threat): how targets are chosen
- [Damage pipeline](Damage-pipeline): from weapon damage to lost health
- [Explosions and terrain damage](Explosions-and-terrain-damage): blasts, craters, ice, debris
- [Death, crews and survivors](Death-crews-and-survivors): what an object leaves behind
- [Electromagnetic pulse](Electromagnetic-pulse): what a pulse disables and for how long
- [Lasers and sonic waves](Lasers-and-sonic-waves): beams and the disruptor's wave
- [Particle systems](Particle-systems): gas, fire, smoke, sparks, railguns
- [Superweapons](Superweapons): charging and each weapon's effect
- [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences): the two powered barriers
- [Ion storm](Ion-storm): the global storm and its strikes

### Vision and stealth

- [Shroud and fog of war](Shroud-and-fog-of-war): what a player has seen and still sees
- [Cloaking, sensors and stealth generators](Cloaking-sensors-and-stealth-generators): cloaking, uncloaking, detection

### Economy and base

- [Tiberium growth and spread](Tiberium-growth-and-spread): fields, growth, spread
- [Veins and veinholes](Veins-and-veinholes): veins and the monster at their centre
- [Harvesting and refining](Harvesting-and-refining): the harvester's cycle and storage
- [Production and prerequisites](Production-and-prerequisites): cost, build time, queues, limits
- [Power and low power](Power-and-low-power): supply, drain and what fails
- [Building placement and walls](Building-placement-and-walls): where a building may stand
- [Repairing, selling and capturing](Repairing-selling-and-capturing): repair, sale, engineers
- [Crates](Crates): what crates hold and how they come back

### Map scripting

- [Triggers and tags](Triggers-and-tags): how triggers are attached and evaluated
- [Trigger events](Trigger-events): every event by number
- [Trigger actions](Trigger-actions): every action by number
- [Teams and task forces](Teams-and-task-forces): team types and how teams gather
- [Script actions](Script-actions): every script step by number
- [AI triggers](AI-triggers): when the computer starts a team
- [Reinforcements](Reinforcements): how arriving teams enter the map
- [Campaign progression](Campaign-progression): from one mission to the next

### Houses and the computer

- [Computer opponent](Computer-opponent): what a computer house does each frame
- [Computer base building](Computer-base-building): base plans, placement, defence
- [IQ switchboard](IQ-switchboard): what each IQ level turns on
- [House alliances](House-alliances): who is allied with whom
- [Skirmish start and starting units](Skirmish-start-and-starting-units): who starts where with what
- [Victory, defeat and scores](Victory-defeat-and-scores): how a game ends

### Drawing

- [Tactical projection](Tactical-projection): from the map to the screen
- [Draw layers and Y order](Draw-layers-and-Y-order): what is drawn over what
- [Blitting, depth and alpha](Blitting-depth-and-alpha): how pixels are written
- [Lighting and tinting](Lighting-and-tinting): map light, lamps, colours
- [Animations](Animations): animation types and all their keys
- [Voxel models](Voxel-models): the VXL and HVA formats

### Files and formats

- [MIX archives and filename resolution](MIX-archives-and-filename-resolution): archives and file lookup
- [MIX archive encryption](MIX-archive-encryption): encrypted archive headers
- [Map compression and pack sections](Map-compression-and-pack-sections): packed map data
- [SHP sprite format](SHP-sprite-format): sprites
- [PAL palette files](PAL-palette-files): palettes
- [CSF stringtable format](CSF-stringtable-format): Red Alert 2 string tables
- [VQA movies](VQA-movies): the movie format and playback

### Interface and sound

- [Selection, orders and cursors](Selection-orders-and-cursors): what a click selects and orders
- [Keyboard commands and waypoint paths](Keyboard-commands-and-waypoint-paths): every command and its default key
- [Sidebar routing](Sidebar-routing): which tab or column an item goes to
- [Radar and radar events](Radar-and-radar-events): the radar and its marks
- [Sound effects and mixing](Sound-effects-and-mixing): the AUD format, priority and volume
- [Music and speech](Music-and-speech): scores and announcements

### Multiplayer

- [Lockstep orders and network play](Lockstep-orders-and-network-play): how machines stay in step
- [LAN lobby protocol](LAN-lobby-protocol): how players find and join a game
- [Skirmish and LAN game options](Skirmish-and-LAN-game-options): the options that are saved
- [Multiplayer sync checksum](Multiplayer-sync-checksum): how a mismatch is found
- [Observer mode](Observer-mode): watching without playing
