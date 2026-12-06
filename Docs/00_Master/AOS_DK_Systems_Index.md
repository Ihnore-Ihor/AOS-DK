# AOS-DK — Systems Index (class → spec → report)

**Last verified:** 2026-12-06, by a targeted search of `Source/AOS_DK/` (85 headers). Paths are relative to `Docs/`.
**Use:** find which C++ class implements a system, which document specifies it, and which report proves it was built and verified. For the game concept see [`AOS_DK_Master_Overview.md`](AOS_DK_Master_Overview.md).

Abbreviations — **Lab3** = `01_Bibles/AOS_DK_Lab3_EN.md` · **Ocean** = `01_Bibles/AOS_DK_Ocean_Optics_Setup_EN.md` · **Sub** = `01_Bibles/AOS_Subdrone_attacker_setup_EN.md` · **Tower** = `01_Bibles/AOS_TowerA_Spatial_Bible_EN.md` · **Urban** = `01_Bibles/AOS_PontoonHub_Urban_Bible_EN.md` · **Lab5** = `02_Specs/AOS_Lab5_AI_Bots_Specification_EN.md` · **Lab6** = `02_Specs/AOS_Lab6_Animations_Specification_EN.md`. Reports are in `03_Reports/` and are given by short name (date prefix omitted where the name is unique; see the folder listing).

## 1. Submarine, HUD, energy, weapons

| Class | Role | Spec | Report |
|---|---|---|---|
| `AShellPawn` | Shell-1 6DOF pawn | Lab3 | Lab3 Interactables, FluidPhysics Refactor |
| `UShellEnergyComponent` | Energy as health/resource, Kernel Panic | Lab3 §2, §12 | — (Lab3 is the record) |
| `UPlayerSubmarineHUDWidget`, 8× `UAOSHud*` elements, `UAOSHudElement`, `FAOSHudPainter` | C++ Slate cockpit HUD | Lab3 §3, §12–14 | Headlights_Interact_Teleport |
| `AMicroTorpedo` | Proximity-fuse torpedo | Lab3 §4 | Projectile_Visibility_FirstShot |
| `UTorpedoReloadPolicy`, `UTorpedoReloadPolicy_DockResupply` | Reload and dock resupply rules | Lab3, Sub | — |
| `ASubDroneBase`, `ASubDrone_Attacker`, `USubDroneBayComponent` | Drone base, Attacker, bay | Sub | Projectile_Visibility_FirstShot |
| `UAOSFluidPhysicsComponent` | Fluid forces (vehicle and Newtonian modes) | Ocean, Urban | FluidPhysics_Refactor |
| `UAOSDKFxAuthoringLibrary`, `UAOSDKUIAuthoringLibrary` | Editor/authoring helpers | Lab3 | — |

## 2. Threats and AI

| Class | Role | Spec | Report |
|---|---|---|---|
| `AAOS_EnemyDaemon`, `AAOS_EnemySpawner`, `UEnemyHealthBarWidget` | Daemon FSM (no Behavior Tree by design) | Lab3 §5, §11 | — |
| `AAOS_AIController`, `AAOS_AIEnemyCharacter`, `UAOS_ReaperAnimInstance` | OOM Reaper RPR-6 | Lab5 | Lab5_Reaper_Pike_DCC_Build |
| `UBTDecorator_AOS_Condition`, `UBTService_AOS_ReaperSense`, `UBTTask_AOS_Evade`, `…MeleeStrike`, `…PatrolSurvey`, `…Pursue` | Native Behavior Tree nodes | Lab5 | Lab5_Phase2_BT_Nodes |
| `AAOS_AIWeapon` | Sigkill Pike | Lab5 | Lab5_Reaper_Pike_DCC_Build |
| `UAOS_EvasionComponent`, `AAOS_CavitationDecoy`, `UAOS_CombatThreatSubsystem` | Evasion, skitter, decoy, threat bookkeeping | Lab5 | Reaper_Evasion_Diagnostic |
| `UAOS_BrineVolumeComponent`, `UAOS_RSSPageMapComponent`, `AAOS_AIObstacleTrigger` | Brine pools, 3D health bar, obstacle trigger | Lab5 | Lab5_Deploy_PIE |

## 3. Interactables and pickups

| Class | Role | Spec | Report |
|---|---|---|---|
| `AAOSPickupBase`, `AAOSPickup_EnergyCell`, `AAOSPickup_TorpedoMagazine` | Salvage pickups | Lab3 | Lab3_Interactables |
| `AAOSPhysicsProp` | Cargo pods, buoyant drums | `01_Bibles/Assets/AOS_CargoPod_Spec_EN.md` | Lab3_Interactables |
| `AAOSStaticObstacle`, `AAOSCableTangle` | Bulkhead, cable-tangle hazard | Lab3 | Lab3_Interactables |
| `AAOSTeleportStation` | Two-way transit stations ETS-A ↔ ETS-B | Tower, Urban | Lab4_TransitShafts, Headlights_Interact_Teleport |

## 4. Surface, LARS, terminal, player

| Class | Role | Spec | Report |
|---|---|---|---|
| `ALARSDockArm`, `ULARSArmAnimInstance` | LARS launch/recovery arm | `01_Bibles/Assets/AOS_LARS_RoboticArm_Rig_EN.md`, Urban | LARS_DockSequence |
| `AShellDock`, `AShellChargingZone` | Dock and charging | Urban | LARS_DockSequence |
| `AAOSFallRecoveryVolume`, `UAOSSafeGroundTracker` | Return to last safe deck pose after a water fall | Urban §4.5 | none dedicated (Breakwater report mentions the volume) |
| `AAdminCharacter`, `AAdminPlayerController` | On-foot Admin | Urban | Favela_Tier_B_Stair_Landing_Fix (PIE walk) |
| `ATerminalActor`, `UTerminalDeviceComponent`, `UManSaveSubsystem` | Terminal actor, `/dev/` device nodes, man-page save | CLAUDE.md (3-layer plan) | — |

## 5. Atoll, sky, weather, animation (Lab 6)

| Class | Role | Spec | Report |
|---|---|---|---|
| `UAOSAtollSettings` | Atoll tuning settings | Urban | Atoll_Stage2_City_Build |
| `UAOSAtollGerstnerWaves` | Wave mask / surface rocking | Urban, Ocean | Atoll_Stage2B_CalmLagoon |
| `AAOSDampingPerimeter` | Breakwater damping | Urban | Atoll_Stage2A_Breakwater_Build |
| `AAOSMarineSnowField`, `AAOSOceanDepthController` | Marine snow, depth optics | Ocean | Atoll_Stage2B_CalmLagoon |
| `UAOSEnvironmentStateSubsystem`, `AAOSDayNightCycle` (12 min / 24 h), `AAOSWeatherDirector` (FSM) | Sky and weather core | Lab6 | Lab6_B_ShortReport, Lab6_EnvPolish_ShortReport |
| (materials, `NS_AOS_Rain`, `M_Atoll_Master`) | Rain, night response, wetness | Lab6 | Lab6_C1_ShortReport |
| `AAOSGateBeacon` ×3 | Gate beacons | Lab6 | Lab6_C2_Animated_Objects |
| `AAOSWindGenerator`, `UAOSWindGenAnimInstance` | Wind turbines (7/7 PIE) | Lab6 §4.1 | Lab6_D_ShortReport |
| `BP_AOS_HarbourSkiff` + `LS_Atoll_HarbourSkiff` | Harbour skiff — Blueprint and level sequence, **not C++** | Lab6 | Lab6_C2_Animated_Objects |
| (fixes) | Night, rain shadow, shadow/moon | Lab6 | Lab6_NightFix, Lab6_RainShadowFix, Lab6_ShadowMoonFix |

## 6. Level builds (script-driven, no dedicated classes)

| Build | Verification | Report |
|---|---|---|
| Deficit Kit (28 meshes) | 28/28 | DeficitKit_Build |
| Cluster C-01 `/home/a03` | rooms R1–R6, 19 portals | C01_Home_A03_Build |
| Spire A-0 + Kikutake slab + S4 ring bus | 27/27 (re-run in the Monoliths report) | SpireA0_Build — **header status is stale** ("not yet run in the editor") |
| Monoliths / Tower A Stage 2 | 43/43 | Monoliths_Stage2_Build |
| Atoll city | 45/45 | Atoll_Stage2_City_Build |
| Breakwater | 27/27 | Atoll_Stage2A_Breakwater_Build |
| Favela Tier B stair fix | 45/45 + PIE walk | Favela_Tier_B_Stair_Landing_Fix |
| Calm Lagoon | built; perf budgets not measured, E_Upwelling not authored | Atoll_Stage2B_CalmLagoon |

## 7. Planned — not present in `Source/` on 2026-12-06

`UTerminalWorldSubsystem`, `UAOSDKLevelValidationLibrary`, `AAOSLARSStation`, `UAOSHeaveCompensatorComponent`, `UAOSDepthStreamingSubsystem`, `AAOSPneumoHatch`, `AAOSInductiveCoupler`, `AAOSRoomVolume` (TriggerBoxes tagged `AOS_RoomVolume` are used instead), `BP_AOS_HermeticDoor`. Details and nearest existing substitutes: Master Overview §8. Also planned: the `AOS_Guardian_Kinematics.md` document and drones 2–8.

## Maintenance
Add a row when a class lands; move a name out of §7 when it is implemented. Re-verify with a targeted grep of `Source/AOS_DK/` (never a root-level search).
