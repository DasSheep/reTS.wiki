*Last verified against the current engine and release state: 2026-12-22.*

> [!CAUTION]
> **No public authoring surface yet**
>
> There is no desktop build or modding API yet. This page separates what the
> engine already reads from what is planned.

## What the engine reads today

reTS loads Tiberian Sun and Firestorm content the way the original does: the
same archives in the same order, loose files overriding packed ones, and the
same rules layering (`RULES.INI`, then `FIRESTRM.INI` for Firestorm, then the
map's own rules). Maps, rules and art changes that only touch these data files
are therefore read as the original reads them, including its quirks.

Red Alert 2 and Yuri's Revenge content loads the same way from their own
archives and files (`RULES.INI` and `ART.INI`, or `RULESMD.INI` and `ARTMD.INI`
for Yuri's Revenge). Those games are an early preview: a key can be read before
the behaviour behind it is finished, so a mod that loads may still play
differently. See [Content loading](Content-loading#red-alert-2-and-yuris-revenge).

## Where to look things up

The [Engine Reference](Engine-Reference) documents exact behaviour. These pages
matter most to modders:

| You want to know | Page |
|---|---|
| What a key in a unit or building section does | [Object type keys](Object-type-keys) |
| What a weapon, projectile or warhead key does | [Weapon, projectile and warhead keys](Weapon-projectile-and-warhead-keys), [Warhead rules](Warhead-rules) |
| What a key in a global section does | [General rules keys](General-rules-keys) |
| How values are written, and which file wins | [INI files](INI-files), [Rules and art loading order](Rules-and-art-loading-order) |
| How damage is worked out | [Damage pipeline](Damage-pipeline) |
| What a trigger event or action number does | [Trigger events](Trigger-events), [Trigger actions](Trigger-actions) |
| What a team script step does | [Script actions](Script-actions), [Teams and task forces](Teams-and-task-forces) |
| How animations and particles are set up | [Animations](Animations), [Particle systems](Particle-systems) |
| How terrain tiles and voxels are stored | [Theaters and terrain tiles](Theaters-and-terrain-tiles), [Voxel models](Voxel-models) |

## Planned

- **Data-file mods first.** Mods that change rules, art and maps are the target
  for the first releases.
- **Community engine extensions.** Some improvements from widely used community
  extensions are being added as opt-in options; full compatibility with the
  larger extension projects is a long-term goal, not a promise.
- **Scripting and tools.** Native scripting, a map editor and asset tools are
  planned on top of the engine, after the classic games are complete.

## Principles

- **Faithful by default.** Original behavior stays the baseline; changes are
  explicit and opt-in.
- **Determinism is a requirement.** Anything that affects the simulation must
  behave identically on every machine, so multiplayer and replays stay in sync.
- **Guides follow code.** No API or example is published before a real, tested
  feature exists.
