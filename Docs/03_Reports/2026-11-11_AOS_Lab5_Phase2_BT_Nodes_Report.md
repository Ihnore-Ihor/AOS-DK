# AOS Lab 5 — Phase 2: Behavior Tree C++ nodes & Blackboard (RPR-6 "OOM Reaper"), 2026-11-11, UE 5.7.4

**Build:** `AOS_DKEditor Win64 Development -WarningsAsErrors` — Succeeded, 36 actions, 0 errors, 0 warnings (`Saved/Phase2Build_strict.log`).
**PIE smoke test:** a C++ `AAOS_AIEnemyCharacter` summoned in `Lvl_FirstPerson` logs `Behavior Tree running (native BT_OOMReaper)`; the Patrol task walked/halted and completed `survey: 5 headings`; no errors or warnings in the log. Combat branches (strike, shadow, evade) are not yet exercised in PIE: no BP_OOMReaper / arena exists yet.

## Files (`Source/AOS_DK/Enemies/Reaper/AI/`)
| Class | Role |
|---|---|
| `UBTService_AOS_ReaperSense` | 10 Hz (+-0.02). Validates the target (Kernel Panic / cradle / gone), Hostile -> Suspicious after 2 s without LOS, Suspicious -> None after 25 s. Speed ladder on every level change: Walk 170 -> Investigate 320 -> Scuttle 620 cm/s (first sight is switched in the same frame by the controller's perception callback). Computes closest hull point, envelope, above-reach, ground point; writes all Blackboard keys. |
| `UBTTask_AOS_PatrolSurvey` | Mode Patrol: next `PatrolNodes` entry (round robin; random reachable point around spawn if none) -> halt -> in-place turn (60 deg/s) through 5 seeded-shuffled headings, mast yaw sweep 40 deg @ 0.8 Hz, look-up +45 deg on alternate headings. Mode Investigate: `InvestigateLocation`, 7 headings at 90 deg/s, +55 deg look-up on every heading, then clears suspicion. Restores movement flags and mast on any exit. |
| `UBTTask_AOS_MeleeStrike` | Commits `AAOS_AIEnemyCharacter::RequestStrike` along arm turret -> closest hull point: 0.45 s telegraph -> 0.18 s swept-sphere thrust (`AAOS_AIWeapon`, one hit/swing, `ApplyPointDamage` 5 % -> `AShellPawn::TakeDamage`) -> 0.60 s recovery. Waits out the 1.5 s cooldown (max 3 s). A started strike is committed (abort lets it finish, spec 5.6). |
| `UBTTask_AOS_Evade` | BT branch for the evasion. The roll, 340 cm skitter, `AAOS_CavitationDecoy` launch and torpedo `Retarget` stay in `UAOS_EvasionComponent` (triggered per salvo by the threat subsystem). The task stops the path, aborts any strike, sets phase Evading and holds until `IsEvading()` clears (1.0 s timeout). |
| `UBTTask_AOS_Pursue` | Chase (Scuttle, fails after 1.5 s without path) and Shadow (`bShadow`, Combat gait, area denial) towards `TargetGroundPoint`. Added because the tree needs movement nodes. |
| `UBTDecorator_AOS_Condition` | One decorator (Bool true / ThreatLevel >= X) on `UBTDecorator_BlackboardBase` with engine observer aborts. |
| `AOSReaperBT::BuildBlackboard / BuildBehaviorTree` | Builds BB + BT natively (the Python API cannot author BT graphs). |

## Controller (`AOS_AIController.h/.cpp`)
`TickBrain`, `PickPatrolPoint`, `Tick`, `OnMoveCompleted` and the native-brain members were removed. `OnPossess` -> `StartBehaviorTree()`: `BehaviorTreeAsset` if assigned, otherwise the native tree; `UseBlackboard`, seeds keys (`SelfActor`, `PatrolNodeIndex = -1`, flags), `RunBehaviorTree`. Perception callback, team attitude and `ShutDown` unchanged. New public API for the service: `ComputeEnvelope`, `ProjectToNavBelow`, `LoseTarget`, `ClearThreat`, `MirrorToBlackboard`, perception-memory getters. Backups of the three changed pre-existing files: `Saved/ClaudePhase2Backup/`.

## Tree (spec 5.1, reduced to the Phase-2 nodes)
```
Selector RPR_Root   [Service ReaperSense 0.10 s]
|- [bIsEvading] (Both)                Evade
|- [ThreatLevel >= Hostile] (Both)    Selector Engage
|     |- [bInStrikeEnvelope] (LowerPriority)  MeleeStrike
|     |- [bTargetAboveReach] (Both)           Pursue (Shadow)
|     `-                                      Pursue (Chase)
|- [ThreatLevel >= Suspicious] (Both) PatrolSurvey (Investigate)
`-                                    PatrolSurvey (Patrol)
```

## Blackboard dictionary (names from spec 4.3 / `AOSReaperBB`)
| Key | Type | Written by |
|---|---|---|
| `SelfActor` | Object | controller (OnPossess) |
| `TargetActor` | Object (AShellPawn) | controller / service |
| `ThreatLevel` (= combat state) | Enum `EAOSThreatLevel` None/Suspicious/Hostile | controller / service |
| `bHasLineOfSight` | Bool | controller / service |
| `TargetDistance` (= distance to target) | Float, arm turret -> hull (cm) | service |
| `TargetGroundPoint` | Vector | service |
| `bInStrikeEnvelope`, `bTargetAboveReach` | Bool | service |
| `LastKnownLocation`, `InvestigateLocation` | Vector | controller |
| `PatrolLocation`, `PatrolNodeIndex` | Vector, Int | PatrolSurvey |
| `bIsEvading`, `bInHazard` | Bool | service |

## Deviations / open items
- Task named `CombatState` / `DistanceToTarget` in the request map to the spec keys `ThreatLevel` / `TargetDistance` (spec is the source of truth).
- Patrol picks round robin; the spec 5.4 staleness-vs-path-cost scoring and the 5.5 coverage scan (`T_seen`) are not implemented. Nav filters (`UAOS_NavFilter_*`) are not used (`nullptr` filter).
- Sight cone uses the character's `GetActorEyesViewPoint`; `UAOS_EvasionComponent::TrySkitter` is unchanged.
- The tree is built at runtime, so it is not visible in the BT editor. Assigning a designer-made `BT_OOMReaper` to `BehaviorTreeAsset` overrides it.
- Next: `BP_OOMReaper`, arena + NavMesh + patrol nodes, then PIE steps 4, 6-9 of the checklist.
