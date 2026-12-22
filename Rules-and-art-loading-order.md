*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A game's final settings are the result of several INI files applied one after another, plus the map itself. This page lists which files are read and in what order, how a later layer overrides an earlier one, and when object types come into existence. For how a single file is parsed see [INI files](INI-files). For how the files are found inside the game folder and its archives see [Content loading](Content-loading).

## Once, when the game starts

The game first reads a set of files that it keeps for the whole session.

1. Sounds: `SOUND01.INI` when Firestorm is installed, otherwise `SOUND.INI`.
2. Music: `THEME.INI`, with `THEME01.INI` merged on top when Firestorm is installed. See [Music and speech](Music-and-speech).
3. Rules files. The original looks for files named `RULE*.INI` and shows a choice dialog if it finds more than one. The reTS engine lets the host pick.
4. `ART.INI` (and `ARTFS.INI` for its movie list), then `FIRESTRM.INI` if Firestorm is installed.
5. Colour schemes, the movie lists, `[AudioVisual]` and the multiplayer defaults are read early so the menus can use them.
6. `LANGRULE.INI`, if present. If its checksum is missing or wrong, the original fails to start (see [INI files](INI-files#the-language-rules-file-and-its-checksum)).
7. `AI.INI`, then `AIFS.INI` if Firestorm is installed.

## Each time a scenario loads

Every mission or skirmish starts from a clean slate. All object, weapon, warhead, house and particle types from the last game are destroyed, and the art file is read again.

1. `ART.INI` is loaded again. If Firestorm is enabled, `ARTFS.INI` is merged into it, key by key.
2. `[Maximums]` is read from the rules file.
3. The base rules, `RULES.INI`, are applied.
4. `LANGRULE.INI` is applied, if present.
5. `FIRESTRM.INI` is applied, if Firestorm is enabled.
6. `LANGFS.INI` is applied, if present.
7. `[VariableNames]` is read from `RULES.INI`.
8. The map file itself is applied as one more rules layer.
9. The rest of the map is loaded: houses, teams, scripts, task forces, triggers, tags, AI triggers, the terrain and the objects placed on it.
10. In campaign games only, a file named after the map with the extension `.INI` is applied as a further rules layer, after the objects are already on the map.
11. In campaign games, the mission text file `MISSION.INI` (or `MISSION1.INI` and so on for an expansion) is merged in for the mission name and briefing.

The team types in step 9 come from `AI.INI`, then `AIFS.INI`, then the map, so the map can add to them.

In a skirmish with a hidden launch switch set, the original also applies `TMCJ4F.INI` as a rules layer. The reTS engine does not do this.

Whether Firestorm is enabled depends on the kind of game. A campaign mission uses its `RequiredAddOn` value in `[Basic]`. Skirmish and network games use the choice made in the menu.

```mermaid
flowchart LR
  A[ART.INI + ARTFS.INI] --> B[RULES.INI]
  B --> C[LANGRULE.INI]
  C --> D[FIRESTRM.INI]
  D --> E[LANGFS.INI]
  E --> F[map file]
  F --> G[map-named INI, campaign only]
```

## What a layer can override

A layer is applied to the settings already in memory. Each section reader runs only if the section is in the file, and each key changes something only if the key is there. A missing key normally keeps the current value. An empty value counts as missing.

A map can therefore override nearly any rules key, including unit statistics and `[General]` values. It cannot override art keys, because art keys are always read from the art database, not from the rules layer.

An art key is only picked up during a pass in which the object's own section is read. So a unit, building or other object type that no rules layer has a section for does not get its art settings either. Animations are the exception: they are read straight from the art database.

### Where a later layer does not simply keep the old value

| Value | What happens in a later layer that has the section but not the key |
|---|---|
| `Verses` in a warhead | Reset to 100% for every armour. See [Warhead rules](Warhead-rules). |
| `IonLightningFrequency` | The fraction of the old value is dropped (2.5 becomes 2). |
| `ExtraUnitLight`, `ExtraInfantryLight`, `ExtraAircraftLight` and the building `LightIntensity` and tint values | The fraction of the old value is dropped (0.5 becomes 0, 1.5 becomes 1.0). |
| `Splits` on a projectile | Takes the value of `Airburst`. |
| `CollateralDamageCoefficient` | Set again from the object's kind. |
| Difficulty values | Reset to fixed defaults. |

The reTS engine reproduces these.

## Order inside one layer

One layer is processed in this order in the original:

1. Colour schemes (`[Colors]`).
2. The type lists: countries, sides, overlays, superweapons, warheads, smudges, terrain, buildings, vehicles, aircraft, infantry, animations, voxel animations, particles, particle systems.
3. `[JumpjetControls]`, multiplayer defaults, `[AI]`, crate power-ups, land types, `[IQ]`.
4. `[General]`.
5. The object sections.
6. Difficulty sections, `[CrateRules]`, `[CombatDamage]`, `[AudioVisual]`, `[SpecialWeapons]`, tiberium.

The object sections are read kind by kind: countries, superweapons, animations (from art), buildings, aircraft, vehicles, infantry, weapons, projectiles, warheads, then terrain, smudges, overlays, particles, particle systems, voxel animations and mission control sections.

A `[SpecialWeapons]` section also makes the game read every warhead a second time.

## When types come into being

A type exists as soon as its name is first mentioned, in one of two ways:

* It is listed in a type list such as `[BuildingTypes]`, `[VehicleTypes]` or `[InfantryTypes]`. The list entries are read in order.
* Another key names it, for example `Primary=`, `Warhead=`, `Projectile=`, `DeploysInto=` or `Crew=`. Most such keys create the type if it does not exist yet.

The properties come from the section with the same name, spelled as the type was first mentioned. Two consequences follow:

1. A type created by a key that is read after its kind has already been processed gets its properties only on the next layer. With `RULES.INI`, `FIRESTRM.INI` and a map there are usually several layers, but a type introduced only at the very end may stay at its built-in defaults.
2. A name in the list with no section gives a type with built-in defaults.

The reTS engine differs here: some keys that name a unit or building (for example `FreeUnit`, `DeploysInto`, `UndeploysInto`, `Dock`, `Crew`, `Engineer` and `Technician`) drop an unknown name instead of creating a type.

The order of creation also gives each type its index number, which is why list order matters for things like [Trigger actions](Trigger-actions) that refer to types by number.

## Red Alert 2 and Yuri's Revenge

The newer games use the same layered idea with their own file names. Yuri's Revenge reads `RULESMD.INI`, `ARTMD.INI`, `AIMD.INI` and `SOUNDMD.INI` in place of `RULES.INI` and so on. Red Alert 2 uses the names without `MD`. After the base rules comes `LANGRULE.INI` as a language layer, then, outside the campaign, the chosen game mode's own rules file, then the map. The reTS engine applies the layers in that order, but only checks that the language file has a checksum block, not that it is correct. The rest of the newer games' order is not yet confirmed.

## Not covered

* The keys themselves. See [General rules keys](General-rules-keys), [Object type keys](Object-type-keys) and [Weapon, projectile and warhead keys](Weapon-projectile-and-warhead-keys).
* How network games compare rules files between players.
* Files used only by the map editor.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
