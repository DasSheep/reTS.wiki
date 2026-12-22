*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

This page lists the keys that the game reads for buildings, vehicles, infantry and aircraft, both from the rules file and from the art file. For each key it gives the kind of value, the built-in default and a short meaning. Defaults are what the game uses when no file sets the key. The values in the stock rules files are often different and are not listed here.

For how values are written see [INI files](INI-files). For which layer wins see [Rules and art loading order](Rules-and-art-loading-order).

## How an object is read

A type is read in layers, each adding to the last: name, then properties shared by every map object, then properties shared by everything a player can build or control, then the keys of its own kind. Art keys are read from the art section named by `Image` (by default the same as the type's ID). Exceptions are noted below.

Some kinds start from different built-in values than the tables show:

| Kind | Built-in value that differs |
|---|---|
| Infantry | `Crushable` yes, `Sensors` yes, `Repairable` no, `RotCount` 8 |
| Vehicles | `RotCount` 32 |
| Aircraft | `MoveToShroud` no, `RotCount` 32 |
| Buildings | `Trainable` no |

In the tables, "cells" means a decimal number of cells and "yes/no" is a switch. "none" means nothing is set. Keys marked **unused** are read and then have no effect in the game.

## All map objects

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Name` | text | the ID | Display name. |
| `Image` | text | the ID | Art section and graphic files to use. |
| `AlphaImage` | file name | none | Alpha mask drawn with the object. See [Blitting, depth and alpha](Blitting-depth-and-alpha). |
| `Strength` | number | 0 | Hit points. |
| `Armor` | `none`, `wood`, `light`, `heavy`, `concrete` | `none` | Armour class. An unknown word gives `none`. |
| `Selectable` | yes/no | yes | Can be selected. |
| `LegalTarget` | yes/no | yes | Can be targeted. |
| `Immune` | yes/no | no | Takes no damage from normal damage. |
| `Insignificant` | yes/no | no | Left out of the player's unit counts and losses. |
| `Crushable` | yes/no | no | Can be crushed by crushers. |
| `CrushSound` | sound | none | Played when crushed. |
| `RadarInvisible` | yes/no | no | **unused**. |
| `HasRadialIndicator` | yes/no | no | Show a range ring. |
| `RadialColor` | `r,g,b` | 0,0,0 | Colour of the ring. |
| `IgnoresFirestorm` | yes/no | no | Passes the firestorm wall. See [Firestorm walls and laser fences](Firestorm-walls-and-laser-fences). |
| `Theater` (art) | yes/no | no | Graphic file has a per-theater extension. |
| `NewTheater` (art) | yes/no | no | Graphic name carries a theater letter. |
| `Voxel` (art) | yes/no | no | Drawn as a [voxel model](Voxel-models). |

One object is special-cased: `HMEC` always has a `Strength` of 1200, whatever the file says.

## Economy, production and tech tree

These apply to all four kinds. See [Production and prerequisites](Production-and-prerequisites).

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Cost` | number | 0 | Price. `GAFSDF`, `GAWALL` and `NAWALL` are always 250 (these three names are case sensitive). |
| `TechLevel` | number | 255 | Level at which it becomes buildable. |
| `Prerequisite` | list | empty | Required buildings, or the groups `POWER`, `FACTORY`, `BARRACKS`, `RADAR`, `TECH`, `GDIFACTORY`, `NODFACTORY`. |
| `Owner` | country list | none | Countries that may own it. |
| `BuildLimit` | number | 2147483647 | How many a player may have. |
| `AllowedToStartInMultiplayer` | yes/no | yes | May be among the free starting units. |
| `DoubleOwned` | yes/no | no | Changes ownership rules in skirmish and network games. |
| `Points` | number | 0 | Score value. |
| `Repairable` | yes/no | yes | Can be repaired. |
| `Crewed` | yes/no | no | Survivors can emerge. See [Death, crews and survivors](Death-crews-and-survivors). |
| `Category` | name | none | AI grouping: `Soldier`, `Civilian`, `VIP` (or `VIP/Agent`), `Recon`, `AFV`, `IFV`, `LRFS`, `Support`, `Transport`, `AirPower`, `AirLift`. Long forms such as `Indirect Fire Support` also work. |
| `Dock` | building list | empty | Buildings it can dock at. |
| `DeploysInto` | building | none | What it becomes when deployed. |
| `UndeploysInto` | vehicle | none | What it becomes when undeployed. |
| `DeployTime` | minutes | 0 | Opening and closing time of the object's doors (factory and transport doors, gates). |
| `Storage` | number | 0 | Tiberium capacity. See [Harvesting and refining](Harvesting-and-refining). |
| `Passengers` | number | 0 | Transport capacity. |

## Combat and targeting

See [Weapons and firing](Weapons-and-firing) and [Targeting and threat](Targeting-and-threat).

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Primary`, `Secondary` | weapon | none | The two weapons. |
| `Elite` | weapon | none | Weapon of an elite unit. |
| `Ammo` | number | -1 | Rounds carried. -1 is unlimited. |
| `ManualReload` | yes/no | no | Ammo does not refill on its own; a dock is used. |
| `NoAutoFire` | yes/no | no | A human player's object does not open fire on its own. Computer players ignore it. |
| `Explodes` | yes/no | no | Explodes when destroyed. `E2` is always yes. |
| `Explosion` | animation list | empty | Animations on destruction. |
| `GuardRange` | cells | 0 | Range to watch; 0 uses weapon range. `GAFSDF`, `GAWALL`, `NAWALL` are forced to 5 cells. |
| `ThreatPosed` | number | 0 | Threat value to the computer. |
| `SpecialThreatValue` | decimal | 0 | Extra threat value. |
| `TypeImmune` | yes/no | no | Immune to damage from the same type owned by the same player. |
| `CollateralDamageCoefficient` | decimal | see below | Scales the blast this object makes when it explodes. See [Death, crews and survivors](Death-crews-and-survivors). |
| `ToProtect` | yes/no | no | Computer owners react when it is threatened. |
| `FireAngle` | binary angle | 8 | Rules key in raw angle steps (256 per turn). An art key of the same name, in degrees, overrides it. |
| `MyEffectivenessCoefficient`, `TargetEffectivenessCoefficient`, `TargetSpecialThreatCoefficient`, `TargetStrengthCoefficient`, `TargetDistanceCoefficient` | decimal | 0 | Target choice weights. A weight that is 0 and not set by the section takes the matching `[General]` default. |
| `ThreatAvoidanceCoefficient` | decimal | 0 | How strongly it avoids threatened areas. |

`CollateralDamageCoefficient` starts at 1.0, or 0.66 for infantry, each time the type is read without the key. It is 0.33 for a cyborg from the second pass on.

## Sight, stealth and radar

See [Shroud and fog of war](Shroud-and-fog-of-war) and [Cloaking, sensors and stealth generators](Cloaking-sensors-and-stealth-generators).

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Sight` | cells (whole) | 0 | Sight radius. |
| `Sensors` | yes/no | no | Detects cloaked objects. |
| `Cloakable` | yes/no | no | Can cloak. |
| `CloakingSpeed` | number | 7 | Speed of the cloak effect. |
| `CloakStop` | yes/no | no | Cloaks only when not moving. |
| `Invisible` | yes/no | no | Hidden from other players; the owner sees it. |
| `RadarVisible` | yes/no | no | Shows on radar. |
| `MoveToShroud` | yes/no | yes | May be ordered into the shroud. |

## Veterancy and healing

See [Veterancy and morale](Veterancy-and-morale).

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Trainable` | yes/no | yes | Can gain veterancy. |
| `VeteranAbilities`, `EliteAbilities` | list | none | From `FASTER`, `STRONGER`, `FIREPOWER`, `SCATTER`, `ROF`, `SIGHT`, `CLOAK`, `TIBERIUM_PROOF`, `VEIN_PROOF`, `SELF_HEAL`, `EXPLODES`, `RADAR_INVISIBLE`, `SENSORS`, `FEARLESS`, `C4`, `TIBERIUM_HEAL`, `GUARD_AREA`, `CRUSHER`. |
| `SelfHealing` | yes/no | no | Repairs itself over time. |
| `TiberiumHeal` | yes/no | no | Heals on tiberium. |
| `ImmuneToVeins` | yes/no | no | Not harmed by [veins](Veins-and-veinholes). |
| `Disableable` | yes/no | yes | **unused**. |

## Movement

See [Locomotors](Locomotors) and [Movement zones](Movement-zones).

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Speed` | 0 to 100 | 0 | Scaled by 256/100 and capped at 255. |
| `ROT` | number | 0 | Turn rate. |
| `Locomotor` | class ID | teleport | Movement method. |
| `MovementZone` | name | `Normal` | `Normal`, `Crusher`, `Destroyer`, `AmphibiousDestroyer`, `AmphibiousCrusher`, `Amphibious`, `Subterannean`, `Infantry`, `InfantryDestroyer`, `Fly`. The misspelled name `Subterannean` also marks the unit as underground-capable. An unknown word gives no movement zone at all, not `Normal`. |
| `FlightLevel` | height | -1 | Flight height; -1 uses the general one. |
| `SlowdownDistance` | distance | 500 | Where braking starts. |
| `AccelerationFactor` | decimal | 0.03 | Acceleration. |
| `DeaccelerationFactor` | decimal | 0.002 | Deceleration (spelled this way). |
| `Accelerates` | yes/no | yes | Uses acceleration at all. |
| `PitchAngle` | degrees | 20 | Nose pitch of flyers. -1 counts as missing. |
| `RollAngle` | degrees | 30 | Banking angle. -1 counts as missing. |
| `PitchSpeed` | decimal | 0.25 | Pitch rate. |
| `Weight` | decimal | 1 | Weight. |
| `PhysicalSize` | decimal | 2 | **unused**. |
| `Crusher` | yes/no | no | Crushes crushable objects. |
| `AutoCrush` | yes/no | no | Crushes on its own. |
| `TiltsWhenCrushes` | yes/no | yes | Rocks when crushing. |
| `IsDropship` | yes/no | no | Uses dropship flight handling. |
| `IsTrain` | yes/no | no | Train behaviour. |
| `WalkRate` | frames | 1 | Frames between steps of the walk animation. |

## Turret, sound, effects and interface

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Turret` | yes/no | no | Has a turret. |
| `TurretSpins` | yes/no | no | Turret keeps spinning. |
| `VoiceSelect`, `VoiceMove`, `VoiceAttack`, `VoiceDie`, `VoiceFeedback` | sound lists | empty | Voice responses. See [Sound effects and mixing](Sound-effects-and-mixing). |
| `AuxSound1`, `AuxSound2` | sound | none | Extra sounds. |
| `Nominal` | yes/no | no | Enemies see its real name instead of "enemy soldier", "enemy vehicle" or "enemy structure". Survivors of this infantry type are also flagged as technicians. |
| `PipScale` | name | none | What the pips show: `Ammo`, `Tiberium`, `Passengers`, `Power`, `Charge`. |
| `HunterSeeker` | yes/no | no | Is a hunter seeker. |
| `LightningRod` | yes/no | no | Draws ion storm lightning. |
| `TargetLaser` | yes/no | no | Shows a targeting line for its owner. |
| `DebrisTypes` | voxel animation list | empty | Debris thrown on death. |
| `DebrisMaximums` | number list | empty | Most of each debris type. |
| `MaxDebris` | number | 0 | Most debris pieces. |
| `NaturalParticleSystem` | particle system | none | Constant particle effect. See [Particle systems](Particle-systems). |
| `NaturalParticleLocation`, `DamageSmokeOffset` | `x,y,z` | 0,0,0 | Effect positions. |
| `DamageParticleSystems` | list | empty | Effects shown when damaged. |
| `ZFudgeCliff`, `ZFudgeColumn`, `ZFudgeTunnel`, `ZFudgeBridge` | number | 10, 5, 10, 0 | Depth adjustments near terrain. |

## Art keys shared by all four kinds

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Cameo` | file name | `XXICON.SHP` | Sidebar icon. |
| `FireAngle` | degrees | from rules | Barrel elevation. |
| `TurretOffset` | number | 0 | Turret shift. |
| `RotCount` | number | 32 for vehicles and aircraft, 8 for infantry | Turret or body facings. Buildings ignore it (32 with a turret, else 1). |
| `Remapable` | yes/no | no | **unused**. |
| `VisibleLoad` | yes/no | no | **unused**. |
| `Normalized` | yes/no | no | Normalises building animation rate. |
| `ShadowIndex` | number | 0 | Which voxel section casts the shadow. |
| `PrimaryFireFLH`, `SecondaryFireFLH` | `forward,lateral,height` | 0,0,0 | Muzzle position. |
| `PBarrelLength`, `PBarrelThickness`, `SBarrelLength`, `SBarrelThickness` | number | 0 | Barrel size used for the muzzle. The elite weapon reuses the primary barrel values and `PrimaryFireFLH`. |
| `TurretNotExportedOnGround` | yes/no | no | Drawing option for the turret. |

## Vehicles

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Harvester`, `Weeder` | yes/no | no | Collects tiberium or veins. Such a unit starts on the harvest mission, others on hunt. |
| `SpeedType` | name | `Track` if `Crusher`, else `Wheel` | `Foot`, `Track`, `Wheel`, `Hover`, `Winged`, `Float`, `Amphibious`, `Creep`. |
| `MovementRestrictedTo` | land type | none | Restrict to one ground type. |
| `DeployToFire` | yes/no | no | Must deploy before firing. |
| `NoMovingFire` | yes/no | no | Cannot fire on the move. |
| `TooBigToFitUnderBridge` | yes/no | no | Cannot pass under [bridges](Bridges). |
| `CrateGoodie` | yes/no | no | Can be given by a [crate](Crates). |
| `CarriesCrate` | yes/no | no | May drop a crate when destroyed, depending on the scenario. |
| `Passive` | yes/no | no | Passive behaviour in movement blocking. |
| `SmallVisceroid`, `LargeVisceroid`, `Jellyfish` | yes/no | no | Creature types. |
| `NonVehicle` | yes/no | no | Not counted as a vehicle. Forced on for visceroids. |
| `IsLimpetDrone`, `IsCoreDefender`, `IsMobileEMP` | yes/no | no | Special unit roles. |
| `MaxCharge`, `StartCharge` | number | 0 | Charge levels. |
| `AltImage` | file name | empty | Second graphic. |
| `IsTilter` | yes/no | yes | **unused**. |
| `HalfDamageSmokeLocation` | `x,y,z` | 0,0,0 | **unused**. |

Vehicle art keys:

| Key | Default | Meaning |
|---|---|---|
| `WalkFrames` | 12 | Walk frames per facing. |
| `FiringFrames` | 0 | Firing frames per facing. |
| `StandingFrames` | 0, or 1 if there are firing frames | Standing frames per facing. |
| `DeathFrames` | 0 | Death animation length. |
| `DeathFrameRate` | 1 (at least 1) | Speed of the death animation. |
| `Facings` | 8, or 1 with no firing frames and no turret | Number of directions. |
| `StartWalkFrame` | 0 | First walk frame. |
| `StartStandFrame` | walk start, or `Facings × WalkFrames` if there are standing frames | First standing frame. |
| `StartFiringFrame` | standing start, or `Facings × (StandingFrames + WalkFrames)` if there are firing frames | First firing frame. |
| `StartDeathFrame` | `Facings × (FiringFrames + WalkFrames + 1)` if there are death frames | First death frame. |
| `MaxDeathCounter` | `StartDeathFrame + DeathFrames` | End of the death run. |
| `FiringSyncFrame1`, `FiringSyncFrame2` | -1 | Firing frames for each shot of a burst. |
| `UseTurretShadow` | no | **unused**. |

The computed frame numbers are worked out once, from the values at that moment, and then kept.

## Infantry

| Key | Value | Default | Meaning |
|---|---|---|---|
| `Pip` | `empty`, `green`, `yellow`, `white`, `red`, `blue` | `green` | Pip colour in a transport. An unknown word gives `green`. |
| `VoiceComment` | sound list | empty | Extra voice. |
| `Cyborg` | yes/no | no | Cyborg behaviour; also shows damage sparks. |
| `Fearless`, `Fraidycat` | yes/no | no | Fear behaviour. |
| `Infiltrate` | yes/no | no | Can enter enemy buildings. |
| `C4`, `Engineer` | yes/no | no | Demolition or engineer. Either one also sets `Infiltrate`. |
| `Civilian` | yes/no | no | Civilian. |
| `TiberiumProof` | yes/no | no | Not harmed by tiberium. |
| `Disguised` | yes/no | no | Appears as the disguise type to other players. |
| `Agent`, `Thief`, `VehicleThief` | yes/no | no | Infiltration roles. |
| `Doggie` | yes/no | no | Dog-like behaviour. |
| `JumpJet` | yes/no | no | Jumpjet trooper. |
| `IsWebImmune` | yes/no | no | Not caught by webs. |

Infantry art keys: `Crawls` (default yes), `FireUp` and `FireProne` (default 0, the frame at which a shot leaves), and `Sequence`, the name of an art section that lists the animations.

Each line in a sequence section has the form `frame,count,jump[,facing]` with the facing one of `N NE E SE S SW W NW`. The lines are `Ready`, `Guard`, `Prone`, `Walk`, `FireUp`, `Down`, `Crawl`, `Up`, `FireProne`, `Idle1`, `Idle2`, `Die1` to `Die5`, `Hover`, `Fly`, `Tumble`, `FireFly` and `Struggle`.

## Aircraft

| Key | Where | Default | Meaning |
|---|---|---|---|
| `Landable` | rules | no | Can land. |
| `Carryall` | rules | no | Can lift vehicles. See [Transports, carryalls and drop pods](Transports-carryalls-and-drop-pods). |
| `Rotors`, `CustomRotor` | art | no | **unused**. |

Infantry move on foot and aircraft are winged by default.

## Buildings

### Construction and placement

See [Building placement and walls](Building-placement-and-walls).

| Key | Default | Meaning |
|---|---|---|
| `Adjacent` | 3 | How far from other buildings it may be placed. |
| `BaseNormal` | yes | Counts for adjacency. `NAFNCE` and `NAPOST` are always no. |
| `PlaceAnywhere` | no | Ignores placement rules. |
| `Bib` | no | Has a bib. |
| `Wall` | no | Is a wall. |
| `ToTile` (rules) | none | Ground tile it turns into. Read from the base rules file only: `FIRESTRM.INI` and map values are ignored. |
| `WaterBound` | no | Must be built on water. |
| `Capturable` | no | Can be captured. |
| `Unsellable` | no | Cannot be sold. See [Repairing, selling and capturing](Repairing-selling-and-capturing). |
| `ExitCoord` | 0,0,0 | Where built units appear. |
| `InvisibleInGame` | no | Forces `Invisible` yes and `RadarVisible` no. |

### Role and function

| Key | Default | Meaning |
|---|---|---|
| `Factory` | none | What it builds: `BuildingType`, `UnitType`, `InfantryType` or `AircraftType`. |
| `ConstructionYard`, `WeaponsFactory`, `GDIBarracks`, `NODBarracks` | no | Base roles. |
| `Refinery`, `Weeder`, `DockUnload`, `FreeUnit` | no, no, no, none | Harvest economy. |
| `Power` | 0 | Positive produces power, negative drains it. See [Power and low power](Power-and-low-power). |
| `Powered`, `TogglePower` | no, yes | Needs power; can be switched off. |
| `Radar` | no | Gives radar. |
| `Helipad`, `UnitRepair`, `UnitReload`, `HoverPad` | no | Service buildings. |
| `Hospital`, `Armory` | no | Healing and veterancy buildings. |
| `SuperWeapon`, `SuperWeapon2` | none | [Superweapons](Superweapons) granted. |
| `NukeSilo`, `ICBMLauncher`, `EMPulseCannon` | no | Superweapon structures. |
| `IsTemple`, `IsPlug` | no | Superweapon plug-in roles. |
| `Upgrades` | 0 | Number of upgrade slots. |
| `PowersUpBuilding`, `PowersUpToLevel` | none, -1 | Upgrade target and level. |
| `CloakGenerator`, `SensorArray`, `CloakRadiusInCells` | no, no, 20 | Stealth and detection fields. |
| `Gate`, `GateCloseDelay` (minutes), `LaserFencePost`, `LaserFence`, `FirestormWall` | no, 0 | Barriers. |
| `SAM`, `TickTank`, `Artillary`, `IsJuggernaut` | no | Defence and deployed-unit behaviour. |
| `IsLimpetMine`, `IsMobileWar`, `IsMobileStealth`, `IsCoreDefender` | no | Special roles. |
| `HasStupidGuardMode` | yes | Uses the simple guard behaviour. |
| `BridgeRepairHut` | no | Repairs a bridge. |
| `HasSpotlight` | no | Has a searchlight. |
| `DeploySound`, `UndeploySound` | none | Stored in the two extra sound slots. |

### Computer player

| Key | Default | Meaning |
|---|---|---|
| `AIBuildThis` | no | The computer may build it. See [Computer base building](Computer-base-building). |
| `IsBaseDefense` | no | Counts as base defence. |
| `IsThreatRatingNode` | no | Takes part in threat rating. |

### Lights, turrets and barrels

See [Lighting and tinting](Lighting-and-tinting).

| Key | Default | Meaning |
|---|---|---|
| `LightVisibility` | 5000 | Light radius. |
| `LightIntensity` | 0 | Brightness added, 1.0 is normal. |
| `LightRedTint`, `LightGreenTint`, `LightBlueTint` | 1000.0 | Tint added. The unset value is a thousand times normal, so set all three when you use a light. |
| `TurretAnim`, `TurretAnimDamaged` | none | Turret graphic. The damaged one defaults to the normal one. |
| `TurretAnimX`, `TurretAnimY`, `TurretAnimZAdjust`, `TurretAnimYSort` | 0 | Turret position and depth. |
| `TurretAnimIsVoxel`, `TurretAnimIsExclusive` | no | Turret drawing options. |
| `BarrelAnimIsVoxel`, `VoxelBarrelFile`, `VoxelBarrelScale` | no, empty, 1.0 | Voxel barrel. |
| `VoxelBarrelOffsetToPitchPivotPoint`, `...RotatePivotPoint`, `...BuildingPivotPoint`, `...BarrelEnd` | 0,0,0 | Barrel pivot points (`VoxelBarrelOffsetTo` plus the ending). |
| `StartFacing`, `StartPitch` | 0, 2 | Initial turret direction and pitch, in steps of 32 angle units (0 to 7). |
| `TurretChargeAnimRate` | 3 | Charge animation rate. |
| `HalfDamageSmokeLocation1`, `HalfDamageSmokeLocation2` | none | **unused**. |

Lighting keys are read through whole numbers, so a fraction can be lost on a later rules layer. See [Rules and art loading order](Rules-and-art-loading-order).

### Building art

Read from the art section unless noted.

| Key | Default | Meaning |
|---|---|---|
| `Foundation` | `1x1` | One of `1x1 2x1 1x2 2x2 2x3 3x2 3x3 3x5 4x2 3x3Refinery 1x3 3x1 4x3 1x4 1x5 2x6 2x5 5x3 4x4 3x4 6x4 0x0`. Unknown gives `1x1`. A value in the art section named by the type ID overrides it unless that value is `1x1`. |
| `Height` | 1 | Height for drawing and combat. |
| `Flat` | no | Drawn as flat. |
| `Image` | own name | Overrides the graphic file name. |
| `Buildup` | none | Construction animation file. |
| `AnimIdle`, `AnimActive`, `AnimAux1`, `AnimAux2` | `0,1,0` | `start,count,rate`. |
| `DoorStages`, `GateStages` | 0, 9 | Animation stages. |
| `DamagedDoor`, `ChargeAnim`, `SiloDamage`, `TerrainPalette` | no | Drawing options. |
| `ToOverlay` | none | Becomes this [overlay](Overlays-smudges-and-terrain-objects). |
| `PrimaryFirePixelOffset` | unset | Screen offset of the muzzle. |
| `NormalZAdjust`, `ZShapePointMove`, `ExtraLight` | 0, 0,0, 0 | Depth and light adjustments. |
| `DemandLoad`, `DemandLoadBuildup`, `FreeBuildup` | no | Memory options. |
| `Recoilless`, `MidPoint`, `SecondaryFirePixelOffset`, `ExtraDamageStage`, `SpecialZOverlayZAdjust` | no, 0, unset, yes, 0 | **unused**. |

Building animation slots are `ActiveAnim`, `ActiveAnimTwo`, `ActiveAnimThree`, `ActiveAnimFour`, `SpecialAnim`, `SpecialAnimTwo`, `SpecialAnimThree`, `ProductionAnim` and `PreProductionAnim`. Each takes an animation name, plus these keys formed by adding to the slot name:

| Suffix | Meaning |
|---|---|
| `Damaged` | Damaged version; defaults to the normal one. |
| `X`, `Y`, `ZAdjust`, `YSort` | Position and depth. |
| `Powered`, `PoweredLight` | Power behaviour. Defaults: `Powered` yes, `PoweredLight` no. Not for the two production slots. |

One quirk: the suffix keys of the `SpecialAnim`, `ProductionAnim` and `PreProductionAnim` slots are read from the art section named by the type ID, not by `Image`. For `ActiveAnim` slots they come from the `Image` section.

For each upgrade number N from 1 to `Upgrades`, the art keys `PowerUpNAnim`, `PowerUpNDamagedAnim`, `PowerUpNLocXX`, `PowerUpNLocYY`, `PowerUpNLocZZ` and `PowerUpNYSort` place the upgrade graphic.

## Red Alert 2 and Yuri's Revenge

The reTS engine has separate readers for the newer games. Armour has eleven classes (`none`, `flak`, `plate`, `light`, `medium`, `heavy`, `wood`, `steel`, `concrete`, `special_1`, `special_2`), and many further keys exist that this page does not list. Which defaults and meanings carry over from above is not yet confirmed.

## Not covered

* Keys of animations, overlays, terrain, smudges, particles and superweapons. See their own pages.
* Country sections (see [General rules keys](General-rules-keys)).
* The exact effect of each behaviour switch. The linked system pages describe the main ones.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
