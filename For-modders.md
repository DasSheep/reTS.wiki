*Last verified against the current engine and release state: 2026-12-24.*

> [!CAUTION]
> **No public authoring surface yet**
>
> Existing mods for Tiberian Sun and Firestorm can be played in the browser. There is no
> desktop build or modding API yet. This page separates what the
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

## Mods made for the original games

The **Mods** page of the browser version takes in a Tiberian Sun or Firestorm mod from an
archive, or downloads a listed one from its author's server (see
[For players](For-players#mods-for-tiberian-sun-and-firestorm)).

- **Vinifera:** the version a mod was built with is recognised. The features of 1.1.0.0 are ported, each with a switch of its own;
  seventeen test matches equal the real Vinifera on every frame.
- **ts-patches:** the changes in a mod's own game program are recognised by reading it, never by running it. Every change that applies to reTS is ported.
- **Skirmish options and missions** set up for a mod's own client are read from its INI files.
- **Not yet:** mods for Red Alert 2 and Yuri's Revenge, Ares, Phobos, RAR archives, and co-op maps of a mod's client.

Few mods have been tried so far. Please report what differs.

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

- **Community engine extensions for Yuri's Revenge,** such as Ares and Phobos.
- **Mods for Modern mode.** Rules in layers and sandboxed WebAssembly scripts work in the
  modern core, but a match started from the game takes no mods yet.
- **Tools.** A map editor and asset tools.

## Principles

- **Faithful by default.** Original behavior stays the baseline; changes are
  explicit and opt-in.
- **Determinism is a requirement.** Anything that affects the simulation must
  behave identically on every machine, so multiplayer and replays stay in sync.
- **Guides follow code.** No API or example is published before a real, tested
  feature exists.
