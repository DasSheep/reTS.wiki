*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here (no separate comparison with the original exists for this topic; a few keys below are not yet acted on). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

This page lists the game-wide keys of the rules file: everything that is not a property of one unit, weapon or other type. For each key it gives the built-in default and a short meaning, grouped by topic. Defaults are what the game uses when no file sets the key. The stock rules files often set other values, which are not listed here.

A section that is missing is skipped entirely, and a missing key normally keeps its current value. See [Rules and art loading order](Rules-and-art-loading-order) for layering, and [INI files](INI-files) for value formats.

In the tables, **min** means minutes (900 game frames), **s** seconds (15 frames) and **cells** a decimal number of cells. **unused** means the key is read and then has no effect. "none" means nothing is set.

## Contents

| Section | Topic |
|---|---|
| `[General]` | Economy, buildings, movement, veterancy, ion storm and more |
| `[CombatDamage]` | Warheads and damage |
| `[AudioVisual]` | Effects, sounds, lighting, interface timing |
| `[AI]`, `[IQ]` | Computer player |
| `[MultiplayerDefaults]` | Skirmish and network defaults |
| `[JumpjetControls]`, `[LEVITATION]` | Special movement |
| `[SpecialWeapons]`, `[CrateRules]`, `[Powerups]` | Superweapons and crates |
| Land sections, difficulty, countries, `[SpecialFlags]` | Terrain, handicaps |

## [General]: economy and production

| Key | Default | Meaning |
|---|---|---|
| `BuildSpeed` | 1 | Scales build time. |
| `MultipleFactory` | 1 | Build time factor for extra factories. |
| `MinProductionSpeed` | 0.5 | Slowest build rate on low power. |
| `WallBuildSpeedCoefficient` | 0.5 | Build time factor for walls. |
| `MaximumQueuedObjects` | 5 | Queue length. |
| `BuildupTime` | 0.05 min | Construction animation time. |
| `PlacementDelay` | 0.05 min | Wait before retrying placement. |
| `RefundPercent` | 0.5 | Money returned on sale. |
| `RepairPercent` | 0.25 | Repair price as a share of cost. |
| `RepairStep`, `IRepairStep` | 5, 1 | Hit points per repair tick (vehicles and buildings; infantry). |
| `RepairRate`, `URepairRate`, `IRepairRate` | 0.016 min | Time between repair ticks: buildings, units, infantry. |
| `ReloadRate` | 0.05 min | Ammo reload time at a dock. |
| `HarvesterLoadRate` | 2 | Harvester loading rate. |
| `HarvesterDumpRate` | 0.016 min | Unload time step. |
| `SurvivorRate` | 0.5 | Survivor share from a sold or destroyed building. |
| `SurvivorDivisor` | 100 | Cost per survivor. |
| `EngineerCaptureLevel` | 1 | Health share at which an engineer can capture. The same key is also read into the engineer damage value. There is no separate damage key. |
| `WorstLowPowerBuildRateCoefficient`, `BestLowPowerBuildRateCoefficient` | 0.3, 0.75 | **unused**. |

## [General]: special buildings and units

All default to none or an empty list.

| Keys | Meaning |
|---|---|
| `PrerequisitePower`, `PrerequisiteFactory`, `PrerequisiteBarracks`, `PrerequisiteRadar`, `PrerequisiteTech`, `PrerequisiteGDIFactory`, `PrerequisiteNodFactory` | Buildings that satisfy each prerequisite group. See [Production and prerequisites](Production-and-prerequisites). |
| `GDIPowerPlant`, `GDIPowerTurbine`, `NodRegularPower`, `NodAdvancedPower` | Power buildings the computer uses. |
| `RepairBay`, `WallTower`, `GDIGateOne`, `GDIGateTwo`, `NodGateOne`, `NodGateTwo`, `GDIFirestormGenerator` | Buildings with special handling. |
| `BaseUnit`, `HarvesterUnit`, `PadAircraft` | The construction vehicle, harvesters and aircraft that land on pads. |
| `Engineer`, `Technician`, `Crew`, `Disguise` | Infantry types used for survivors and disguises. |
| `LargeVisceroid`, `SmallVisceroid`, `VeinholeTypeClass` | Creature and veinhole types. |
| `GDIHunterSeeker`, `NodHunterSeeker`, `DropPodWeapon` | Superweapon units and weapon. |
| `Paratrooper`, `Pilot` | **unused**. |

## [General]: movement and terrain

| Key | Default | Meaning |
|---|---|---|
| `FlightLevel` | 500 | Flight height. |
| `TunnelSpeed` | 1 | Speed underground. |
| `TrackedUphill`, `TrackedDownhill`, `WheeledUphill`, `WheeledDownhill` | 1 | Slope speed factors. |
| `CliffBackImpassability` | 0 | Makes cells behind cliffs impassable. |
| `CloseEnough` | 2.5 cells | Distance that counts as arrived. |
| `Stray` | 2 cells | How far a team member may stray. |
| `HoverHeight`, `HoverBob`, `HoverBoost`, `HoverDampen` | 120, 30, 1.3, 0.8 | Hover vehicle motion. |
| `HoverAcceleration`, `HoverBrake` | 0.03 min | Time based speed changes of hover units. |
| `IceCrackingWeight`, `IceBreakingWeight` | 2, 4 | Weights at which ice cracks or breaks. |
| `TreeStrength` | 25 | Hit points of trees. |
| `TreeFlammability` | 0.1 | Chance that a tree catches fire. |
| `CraterLevel` | 4 | Size of meteor craters; 0 turns them off. |
| `VeinholeGrowthRate`, `VeinholeShrinkRate`, `MaxVeinholeGrowth`, `VeinDamage` | 100, 100, 1000, 2 | See [Veins and veinholes](Veins-and-veinholes). |
| `WeedCapacity` | 0 | Weed needed by the waste facility. |
| `VeinholeMonsterStrength`, `TiberiumTransmogrify`, `GrowthRate` | 10000, none, 2 | **unused**. |

## [General]: veterancy, sight and stealth

| Key | Default | Meaning |
|---|---|---|
| `VeteranRatio` | 10 | Value of kills, relative to own cost, per level. |
| `VeteranCombat`, `VeteranSpeed`, `VeteranSight`, `VeteranArmor`, `VeteranROF` | 1 | Bonus factors. |
| `VeteranCap` | 1 | Highest level. See [Veterancy and morale](Veterancy-and-morale). |
| `CloakDelay` | 0 min | Wait before cloaking again. |
| `CloakingStages` | 9 | Steps of the cloak effect. |
| `TiberiumHeal` | 1/60 min | Time between healing ticks on tiberium. |
| `RevealByHeight` | yes | Height affects sight. |
| `RevealTriggerRadius` | 5 | Radius of reveal actions. |
| `LeptonsPerSightIncrease` | 50 | Height for each step of extra sight. |
| `AttackingAircraftSightRange` | 5 | Sight revealed by attacking aircraft. |
| `AircraftFogReveal` | 6 | Fog revealed by aircraft. |
| `BlendedFog` | yes | Fog drawing style. |
| `AllowShroudedSubteranneanMoves` | no | Underground moves into shroud (spelled this way). |
| `CameraRange` | 9 cells | **unused**. |

## [General]: superweapons, ion storm, effects

| Key | Default | Meaning |
|---|---|---|
| `IonStormWarning` | 31 s | Delay before the storm starts. See [Ion storm](Ion-storm). |
| `IonStormWarhead` | none | Lightning warhead. |
| `IonLightningFrequency` | 25 | Lightning chance in each storm frame: ten times the value is compared with a draw of 0 to 1000. See [Ion storm](Ion-storm). |
| `IonLightningRandomness`, `IonLightningDamage` | 75, 500 | Lightning spread and damage. |
| `IonStormDuration` | 20 | **unused**. |
| `ChargeToDrainRatio` | 3 | Firestorm charge compared with drain. |
| `DamageToFirestormDamageCoefficient` | 0.1 | How fast damage drains the wall. |
| `DropPodHeight`, `DropPodSpeed` | 1500, 40 | Drop pod fall. |
| `DropPodAngle` | see note | Fall angle. |
| `DropPodInfantryMinimum`, `DropPodInfantryMaximum` | 3, 5 | Soldiers per drop. |
| `HunterSeekerDetonateProximity`, `HunterSeekerDescendProximity`, `HunterSeekerDescentSpeed`, `HunterSeekerAscentSpeed`, `HunterSeekerEmergeSpeed` | 0 | Hunter seeker flight. |
| `SpotlightMovementRadius`, `SpotlightLocationRadius`, `SpotlightSpeed`, `SpotlightAcceleration`, `SpotlightAngle`, `SpotlightRadius` | 2000, 1000, 0.05, 0.005, 20, 175 | Searchlights. |
| `MissileROTVar` | 0.25 | Random turn-rate variation of missiles. |
| `WindDirection` | none | Wind direction for effects. |
| `ZoomInFactor` | 2 | Zoom factor. |
| `CurleyShuffle` | no | Makes helicopters shift about while attacking. |
| `CrewEscape` | 0.5 | Chance that the crew escapes. |
| `DamageDelay` | 1 min | Interval between periodic damage ticks. |
| `ConditionYellowSparkingProbability`, `ConditionRedSparkingProbability` | 0.01, 0.02 | Sparks on damaged objects. |
| `TalkBubbleTime` | 5 s | How long a talk bubble shows. |
| `ExplosiveVoxelDebris`, `TireVoxelDebris`, `ScrapVoxelDebris`, `BridgeVoxelMax`, `MissileSpeedVar` | empty, none, none, 3, 0.25 | **unused**. |
| `FineDiffControl`, `BaseBias` | no, 1 | **unused**. |

`DropPodAngle` is read in radians, not degrees, and is then limited to between 22.5 and 67.5 degrees. The built-in value of 90 degrees therefore becomes 67.5 as soon as a `[General]` section is read.

## [General]: radar, timing and computer teams

| Key | Default | Meaning |
|---|---|---|
| `FlashFrameTime` | 7 frames | Flash step of selected objects. |
| `RadarCombatFlashTime` | 21 frames | Radar flash on damage. |
| `RadarEventSpeed`, `RadarEventRotationSpeed`, `RadarEventMinRadius`, `RadarEventColorSpeed` | 1, 0.1, 5, 0.05 | Radar event markers. See [Radar and radar events](Radar-and-radar-events). |
| `RadarEventSuppressionDistances`, `RadarEventVisibilityDurations`, `RadarEventDurations` | empty | Per event lists. |
| `MaxWaypointPathLength` | 15 | Longest waypoint path. |
| `GameSpeedBias` | 1 | Overall speed factor. |
| `SeparateAircraft` | no | When yes, helipads do not come with an aircraft. |
| `BaseDefenseDelay` | 0.25 min | Spacing of defence reactions. |
| `SuspendPriority`, `SuspendDelay` | 20, 2 min | Teams suspended when the base is attacked. |
| `TeamDelays`, `AIHateDelays` | empty | Per difficulty delays. |
| `TotalAITeamCap`, `MinimumAIDefensiveTeams`, `MaximumAIDefensiveTeams`, `FillEarliestTeamProbability` | empty | Per difficulty team limits. See [AI triggers](AI-triggers). |
| `UseMinDefenseRule` | yes | Use the minimum defence teams. |
| `DissolveUnfilledTeamDelay` | 5000 | Time before an unfilled team is dropped. |
| `AIAlternateProductionCreditCutoff`, `MultiplayerAICM` | 1000, empty | Computer production and money adjustment. |
| `AIUseTurbineUpgradeProbability` | 1 | Chance to add power turbines. |
| `AIBuildsWalls`, `NodAIBuildsWalls` | yes | Computer builds walls. |
| `AITriggerSuccessWeightDelta`, `AITriggerFailureWeightDelta`, `AITriggerTrackRecordCoefficient` | 1, -1, 1 | AI trigger weight changes. |
| `AIIonCannonConYardValue` and the other `AIIonCannon...Value` keys | empty | Ion cannon target values. The endings are `ConYard`, `WarFactory`, `Power`, `Engineer`, `Thief`, `Harvester`, `MCV`, `APC`, `BaseDefense`, `Plug`, `Helipad`, `Temple`. |
| `MyEffectivenessCoefficientDefault`, `TargetEffectivenessCoefficientDefault`, `TargetSpecialThreatCoefficientDefault`, `TargetStrengthCoefficientDefault`, `TargetDistanceCoefficientDefault` | 0 | Default target weights. See [Targeting and threat](Targeting-and-threat). |
| `DumbMyEffectivenessCoefficient`, `DumbTargetEffectivenessCoefficient`, `DumbTargetSpecialThreatCoefficient`, `DumbTargetStrengthCoefficient`, `DumbTargetDistanceCoefficient` | 0 | A second set of weights. |
| `EnemyHouseThreatBonus` | 0 | Extra threat for the chosen enemy. |

## [CombatDamage]

See [Damage pipeline](Damage-pipeline).

| Key | Default | Meaning |
|---|---|---|
| `MinDamage`, `MaxDamage` | 1, 1000 | Damage limits. |
| `ExpSpread` | 0.5 | Divides the blast radius; a larger value gives a smaller blast. |
| `C4Warhead`, `FlameDamage`, `FlameDamage2`, `IonCannonWarhead`, `FirestormWarhead`, `VeinholeWarhead` | none | Special warheads. |
| `C4Delay` | 0.03 min | C4 fuse. |
| `IonCannonDamage` | 700 | Ion cannon damage. |
| `AtomDamage` | 1000 | Nuclear blast damage. |
| `AmmoCrateDamage` | 100 | Damage of an exploding ammo crate. |
| `TiberiumExplosive` | no | Tiberium can explode. |
| `TiberiumExplosionDamage` | 100 | That damage. |
| `RailgunDamageRadius` | 128 | Width of railgun damage. |
| `SplashList` | empty | Water splash animations. |
| `BridgeStrength` | 1000 | Bridge toughness. See [Bridges](Bridges). |
| `CollapseChance` | 100 | Chance of collapse. |
| `Crush` | 1.5 cells | Distance within which crushing is checked. |
| `BallisticScatter` | 1 cell | Scatter of inaccurate ballistic shots. |
| `Incoming` | 0 | Weapons with a projectile slower than this make targets react to the incoming shot. |
| `FireSupress` | 1 cell | Search size for weapons with `Supress` (spelled this way). |
| `BerzerkAllowed` | no | Cyborgs may go berserk. |
| `PlayerAutoCrush`, `PlayerReturnFire`, `PlayerScatter`, `TreeTargeting` | no | Player unit behaviour. `PlayerAutoCrush` is **unused**. |
| `DefaultFirestormExplosionSystem` | none | Particle effect of the firestorm wall. |
| `DefaultLargeGreySmokeSystem`, `DefaultSmallGreySmokeSystem`, `DefaultSparkSystem`, `DefaultLargeRedSmokeSystem`, `DefaultSmallRedSmokeSystem`, `DefaultDebrisSmokeSystem`, `DefaultFireStreamSystem`, `DefaultTestParticleSystem`, `DefaultRepairParticleSystem` | none | **unused**. |
| `TurboBoost`, `HomingScatter`, `TiberiumStrength`, `Scorches`, `Scorches1` to `Scorches4`, `Craters` | 1.5, 2 cells, 10, empty | **unused**. |

## [AudioVisual]

**Animations.** `BarrelExplode`, `BarrelDebris`, `BarrelParticle`, `Wake`, `FlamingInfantry`, `VeinAttack`, `DropPod`, `Dig`, `IonBlast`, `IonBeam`, `InfantryExplode`, `AtmosphereEntry`, `TreeFire`, `DeadBodies`, `MetallicDebris`, `BridgeExplosions`, `OnFire`, `FirestormActiveAnim`, `FirestormIdleAnim`, `FirestormAirAnim`, `FirestormGroundAnim`, `MoveFlash`, `Parachute`, `BombParachute`, `SmallFire`, `LargeFire`, `DropZoneAnim`, `EMPulseSparkles`, `WebbedInfantry` all default to none. `DropPodPuff` and `Smoke` are **unused**.

**Sounds** (all default to none): `DigSound`, `GateUp`, `GateDown`, `CloakSound`, `SellSound`, `GameClosed`, `IncomingMessage`, `SystemError`, `OptionsChanged`, `GameForming`, `PlayerLeft`, `PlayerJoined`, `CreditTicks` (a list), `CrumbleSound`, `BuildingSlam`, `RadarOn`, `RadarOff`, `ScoldSound`, `TeslaCharge`, `BlowupSound`, `ChuteSound`, `GenericClick`, `GenericBeep`, `BuildingDrop`, `StopSound`, `GuardSound`, `ScatterSound`, `DeploySound`, `LightningSound`, `IceCrackSounds`. `Construction` and `TeslaZap` are **unused**.

**Other values.**

| Key | Default | Meaning |
|---|---|---|
| `ConditionRed`, `ConditionYellow` | 0.5, 0.5 | Health shares for the damaged states. Green is fixed at 1 and is not a key. |
| `Gravity` | 3 | Fall speed for projectiles and debris. |
| `ShroudGrow`, `ShroudRate`, `FogRate` | no, 4 min, 0.05 min | Shroud regrowth and fog. |
| `IceGrowthRate`, `IceSolidifyFrameTime` | 1 min, 500 frames | Ice regrowth. |
| `AmbientChangeRate`, `AmbientChangeStep` | 0.2 min, 0.1 | Light transitions. |
| `ExtraUnitLight`, `ExtraInfantryLight`, `ExtraAircraftLight` | 0 | Extra brightness, 1.0 is normal. |
| `AllyReveal` | yes | Allies share sight. |
| `EnemyHealth` | yes | Show health of enemies. |
| `UnloadingHarvester` | none | Vehicle shown while a harvester unloads. |
| `PoseDir` | north | Facing of idle units. |
| `WaypointAnimationSpeed` | 12 | Waypoint marker animation. |
| `ScrollMultiplier` | 1 | Scroll speed factor. |
| `ShakeScreen` | 400 | Objects stronger than this shake the screen when destroyed. |
| `IdleActionFrequency` | 0.083 min | Spacing of idle animations. |
| `MessageDelay`, `SavourDelay`, `SpeakDelay` | 0.6, 0.03, 2 min | Message display and announcement delays. |
| `TimerWarning` | 2 min | Mission timer warning. |
| `DropZoneRadius` | 4 cells | Drop zone marker radius. |
| `MovieTime`, `NamedCivilians`, `VeinGrowthRate` | 0.25, no, 1 | **unused** in normal play. |

## [AI] and [IQ]

See [Computer opponent](Computer-opponent), [Computer base building](Computer-base-building) and the [IQ switchboard](IQ-switchboard).

| Key | Default | Meaning |
|---|---|---|
| `BuildConst`, `BuildPower`, `BuildRefinery`, `BuildBarracks`, `BuildTech`, `BuildWeapons`, `BuildRadar`, `ConcreteWalls`, `NSGates`, `EWGates` | empty lists | Building types the computer uses for each role. |
| `BuildDefense`, `BuildPDefense`, `BuildAA`, `BuildHelipad` | empty | **unused**. |
| `AttackDelay` | 5 | Multiplier on the random wait before the first attack. |
| `AutocreateTime` | 5 min | **unused**. |
| `PatrolScan` | 0.016 min | Patrol scan interval. |
| `PathDelay` | 0.016 min | Wait before repathing. |
| `BlockagePathDelay` | 60 frames | Wait when blocked. |
| `TiberiumNearScan`, `TiberiumFarScan` | 6, 32 cells | Harvester search ranges. |
| `CreditReserve` | 1000 | Money a computer house needs before it repairs buildings. |
| `AIBaseSpacing` | 1 | Space between buildings. |
| `GDIWallDefense`, `GDIWallDefenseCoefficient`, `NodBaseDefenseCoefficient`, `GDIBaseDefenseCoefficient`, `MaximumBaseDefenseValue`, `ComputerBaseDefenseResponse` | 6, 3, 1, 1, 60, 3 | Base defence planning. |
| `CompEasyBonus`, `Paranoid` | yes | Computer adjustments. |
| `AttackInterval`, `InfantryReserve`, `InfantryBaseMult`, `PowerSurplus`, `BaseSizeAdd`, `PowerEmergency`, `RefineryRatio`, `RefineryLimit`, `BarracksRatio`, `BarracksLimit`, `WarRatio`, `WarLimit`, `DefenseRatio`, `DefenseLimit`, `AARatio`, `AALimit`, `TeslaRatio`, `TeslaLimit`, `HelipadRatio`, `HelipadLimit`, `AirstripRatio`, `AirstripLimit` | 3, 2000, 2, 50, 3, 0.75, 0.16, 4, 0.16, 2, 0.1, 2, 0.5, 40, 0.14, 10, 0.16, 10, 0.12, 5, 0.12, 5 | **unused**. |

`[IQ]` keys set the intelligence level needed for each behaviour: `MaxIQLevels` 5, `SuperWeapons` 4, `Production` 5, `GuardArea` 4, `RepairSell` 3, `AutoCrush` 2, `Scatter` 3, `ContentScan` 4, `Harvester` 3, `SellBack` 2. `Aircraft` (4) is **unused**.

## [MultiplayerDefaults]

See [Skirmish and LAN game options](Skirmish-and-LAN-game-options).

| Key | Default |
|---|---|
| `Money`, `MaxMoney` | 3000, 10000 |
| `UnitCount`, `TechLevel` | 10, 10 |
| `Bases`, `Crates`, `BridgeDestruction` | yes |
| `CaptureTheFlag` | no |
| `ShadowGrow`, `TiberiumGrows` | yes, **unused** |

`[Maximums]` has one key, `Players`, the largest number of players.

## [JumpjetControls] and [LEVITATION]

| Key | Default |
|---|---|
| `TurnRate`, `Speed`, `Climb`, `CruiseHeight` | 3, 30, 5, 400 |
| `Acceleration`, `WobblesPerSecond`, `WobbleDeviation`, `CloakDetectionRadius` | 0.25, 0.25, 40, 0 |

`[LEVITATION]` controls the floating jellyfish. It is only read when a `[General]` section is present.

| Key | Default |
|---|---|
| `Drag`, `Acceleration`, `InitialBoost` | 0.05, 0.5, 1.5 |
| `MaxVelocityWhenHappy`, `MaxVelocityWhenFollowing`, `MaxVelocityWhenPissedOff` | 4, 5, 6.5 |
| `AccelerationProbability`, `AccelerationDuration` | 0.01, 20 |
| `MaxBlockCount`, `PropulsionSoundEffect` | 4, empty |
| `IntentionalDeacceleration`, `IntentionalDriftVelocity`, `ProximityDistance` | 0.15, 0.3, 1.5 |

See [Fly, jumpjet and levitate locomotors](Fly-jumpjet-and-levitate-locomotors).

## [SpecialWeapons], [CrateRules], [Powerups]

`[SpecialWeapons]`: `HSBuilding` (buildings for the hunter seeker) and `NukeWarhead`, both empty by default. `NukeProjectile`, `NukeDown`, `EMPulseWarhead` and `EMPulseProjectile` are **unused**. See [Superweapons](Superweapons).

| `[CrateRules]` key | Default | Meaning |
|---|---|---|
| `CrateMinimum`, `CrateMaximum` | 1, 255 | Crates on the map. |
| `CrateRadius` | 2.5 cells | Area of crate effects. |
| `CrateRegen` | 10 min | Time to replace a crate. |
| `SoloCrateMoney` | 2000 | Money crate in campaigns. |
| `SilverCrate`, `WoodCrate` | heal base, money | Default crate effects. |
| `WoodCrateImg`, `CrateImg`, `HealCrateSound`, `UnitCrateType` | none | Graphics, sound and unit. |
| `FreeMCV` | no | **unused**. |

`WaterCrate` is not read. In `[Powerups]` each line is named after a crate effect and holds `shares,animation,value`, where a value with `%` is divided by 100. When the section exists, an effect without a line gets 0 shares. See [Crates](Crates).

## Land types

The sections `[Clear]`, `[Road]`, `[Water]`, `[Rock]`, `[Wall]`, `[Tiberium]`, `[Beach]`, `[Rough]`, `[Ice]`, `[Railroad]`, `[Tunnel]` and `[Weeds]` each take a speed share for `Foot`, `Track`, `Wheel`, `Hover`, `Winged`, `Float`, `Amphibious` and `Creep`, and a yes/no `Buildable`. Shares are capped at 1.0 and may be written with `%`. See [Movement zones](Movement-zones).

## Difficulty and countries

`[Easy]`, `[Normal]` and `[Difficult]` set handicaps. In these sections, a missing key returns to the fixed value below, not to the value of an earlier layer.

| Key | Value when missing |
|---|---|
| `FirePower`, `Groundspeed`, `Airspeed`, `Armor`, `ROF`, `Cost`, `BuildTime` | 1.0 |
| `RepairDelay` | 0.02 |
| `BuildDelay` | 0.03 (**unused**) |
| `DestroyWalls` | yes. Whether objects of a computer house at this difficulty look for walls to shoot |
| `ContentScan` | no. When yes, the value of a transport as a target includes what it carries (also when the house's IQ reaches `[IQ] ContentScan`). The engine does not apply this yet |
| `BuildSlowdown` | no (**unused**) |

Each country section (listed in `[Houses]`) takes `Suffix`, `Color`, `Prefix` (default `A`), `Side`, the multipliers `Firepower` (note the spelling), `Groundspeed`, `Airspeed`, `Armor`, `ROF`, `Cost`, `BuildTime` (all 1.0), and `Multiplay` (no), `MultiplayPassive` (no), `WallOwner` (yes), `SmartAI` (no).

## [SpecialFlags] in a map

| Key | Default | Read in |
|---|---|---|
| `TiberiumExplosive`, `MCVDeploy`, `InitialVeteran`, `IonStorms`, `Meteorites`, `Visceroids` | no | all games |
| `TiberiumGrows`, `TiberiumSpreads`, `DestroyableBridges` | no, yes, yes | campaign only |
| `FixedAlliance`, `FogOfWar`, `Inert`, `HarvesterImmune` | no | campaign only |

The last two rows are not read from the map in skirmish and network games.

## What the reTS engine does not do yet

The engine does not yet read or apply `EnemyHealth`, `TimerWarning`, `AtomDamage`, `AttackDelay`, `AutocreateTime`, `CaptureTheFlag`, `[Maximums]` `Players`, and the map flags `MCVDeploy`, `IonStorms`, `Meteorites`, `Visceroids` and `FixedAlliance`.

## Red Alert 2 and Yuri's Revenge

The newer games keep many of these sections and rename `[MultiplayerDefaults]` to `[MultiplayerDialogSettings]`. They add, among others, `[Radiation]`, and Yuri's Revenge has further additions. The reTS engine has a separate reader for them. Their keys and defaults are not listed here and whether each value above carries over is not yet confirmed.

## Not covered

* `[Sides]`, `[Colors]`, `[VariableNames]`, `[Movies]` and the type lists.
* Mission control sections (see [Missions](Missions)) and superweapon type sections (see [Superweapons](Superweapons)).
* The exact effect of each value. The linked system pages cover the main ones.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
