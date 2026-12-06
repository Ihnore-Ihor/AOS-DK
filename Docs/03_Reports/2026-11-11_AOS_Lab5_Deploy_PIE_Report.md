# AOS-DK Lab 5 — RPR-6 "OOM Reaper": deploy + PIE verification (2026-11-11, final + follow-up + Page Map fix)

Level: `/Game/AOS_DK_Game/Maps/Lvl_FirstPerson` (saved). Engine UE 5.7.4. Raw data: `Saved/Lab5_Reaper_PIE.json` (phase 1), `Saved/Lab5_Followup_PIE.json` (follow-up).
**Phase 1: 25 / 25 PIE checks passed. Follow-up (feet / chase-through-brine / auto-respawn): 6 / 6 passed. RSS Page Map visibility bug: fixed and verified in real PIE (see below).**

## Deliverables
| Task | Artifact | Status |
|---|---|---|
| 1 Blueprints | `Tools/author_lab5_blueprints.py` -> `/Game/AOS_DK_Game/Enemies/Reaper/Blueprints/`: `BP_OOMReaper` (parent AAOS_AIEnemyCharacter, SK_OOMReaper, UAOS_ReaperAnimInstance, `BP_AIWeapon_SigkillPike` on SOCKET_Weapon_Dorsal, AAOS_AIController), `BP_AIObstacle_BrinePool` (box 500x400x120, tint #BD93F9) | done |
| 2 Arena + NavMesh | `Tools/setup_lab5_arena.py`: ~40x40 m submerged arena at Z -9800 near C-01 A-3, `RPR_Arena_NavBounds`, Runtime Generation = Dynamic Modifiers Only, SupportedAgent "Reaper" R140/H280 in `Config/DefaultEngine.ini` | done |
| 3 Deploy | `Tools/deploy_lab5_arena.py` (idempotent): `RPR_A`, `RPR_BrinePool_01`, `RPR_Node_00..03`, folder `Environment/Enemies/Reaper`; Lab 3 Daemons untouched | done |
| 4 PIE suite | `Tools/pie_test_lab5_reaper.py` (start / poll / stop, generator state machine) | 25 / 25 |
| 5 Follow-up suite | `Tools/pie_test_lab5_followup.py` | 6 / 6 |

## Fix applied in phase 1 (approved)
Defect: the lateral skitter never moved the Reaper (`evade: blocked`). `UAOS_EvasionComponent::TrySkitter` swept the capsule on `ECC_WorldStatic`; the level's `WaterBodyOcean` -> `OceanCollisionBoxComponent_1` (WorldStatic = Block, Pawn = Overlap) encloses the whole arena, so each sweep started inside a blocking overlap.

`Source/AOS_DK/Enemies/Reaper/AOS_EvasionComponent.cpp` (`TrySkitter`): `Params.bFindInitialOverlaps = false;` and sweep channel `ECC_WorldStatic` -> `ECC_Pawn` (the flag alone was not sufficient).

Level: duplicate `RecastNavMesh-Default` deleted (only `RecastNavMesh-Reaper` remains), navigation rebuilt, level saved.

## Follow-up changes (2026-11-11)

### 1. Feet contact with the floor
Root cause is the same ocean collision box: `FAOS_ReaperGait` foot ground-trace used a WorldStatic-type line trace that started inside the box and returned an initial-penetration hit, so the targets/body plane were computed from a wrong "ground" and the pads hovered ~150 cm.
`AOS_ReaperGait.cpp` `TraceGround`: trace on `ECC_Pawn` with `bFindInitialOverlaps = false`, reject `bStartPenetrating`, use `Hit.ImpactPoint` (foot bone target = ground + FootHeight 12 cm = pad socket on floor).
Result (14 s sampling, all 6 pad sockets `SOCKET_Foot_L1..R3` vs floor top Z = -9800): hover gap **152-172 cm -> 0.13 cm**.

### 2. Chase tunnel-vision through brine
- New `UAOS_NavFilter_ReaperChase` (`Enemies/Reaper/Hazard/AOS_NavFilter_ReaperChase.h/.cpp`): `AddTravelCostOverride(UAOS_NavArea_Brine, 1.0)`, `AddEnteringCostOverride(UAOS_NavArea_Brine, 0.0)`.
- `UBTTask_AOS_Pursue` calls `MoveToLocation(..., FilterClass = UAOS_NavFilter_ReaperChase)`; patrol / investigate keep the default filter (brine DefaultCost 3). Hazard overlap sensitivity untouched.
- Path query (`find_path_to_location_synchronously`, endpoints on opposite sides of the pool): default filter detours **2943 cm**, chase filter goes through the pool **2400 cm**.
- Live: calm patrol never enters the hazard; live chase: HOSTILE at t~2.0 s, speed 620, enters brine at t~3.2 s (speed ramps to 248 = 620 x 0.4), crosses the pool axis within ~9 cm and only stops at the strike stand-off (~CX+414, past the pool centre). Note: criterion in the test was first set too strict (CX+700) — the game behaviour was right, the threshold was corrected to CX+300.

### 3. Automatic respawn
`AAOS_AIEnemyCharacter`: new UPROPERTYs `bAutoRespawn = true`, `RespawnDelay = 6.0` (category AOS_DK|Reaper|Respawn); `BeginPlay` stores `SpawnTransform`; `Die()` runs the death cleanup and starts the timer (corpse lifespan = max(10, delay+2)); `Respawn()` spawns `GetClass()` (BP_OOMReaper) at the stored transform via `SpawnActorDeferred`, copies `PatrolNodes/HomeRadius/bAutoRespawn/RespawnDelay`, `FinishSpawning`. `BeginPlay` resets 168 HP and 3 decoy charges, new pike, AI controller auto-possessed.
Result (2 consecutive kills): delay **6.0 s**, HP 168/168, charges 3, 1-3 cm from the spawn marker, phase PATROL, exactly 1 alive Reaper, controller + weapon present. Re-confirmed during the Page Map session (killed by a torpedo salvo, new Reaper with 16 pages after ~6 s).

Build: UBT `AOS_DKEditor Win64 Development`, Result: Succeeded (`Saved/ubt_build5.log`). Level saved after PIE ended.

### Follow-up PIE results
| Check | Result |
|---|---|
| F1 feet on floor (6 pads) | PASS (0.13 cm) |
| F2 path: default detours, chase straight | PASS (2943 vs 2400 cm) |
| F2 calm patrol avoids pool | PASS |
| F2 live chase enters brine and crosses | PASS |
| F2 chase filter only in pursuit | PASS |
| F3 auto-respawn x2 | PASS (6.0 s / 168 HP / 3 charges) |

## CRITICAL BUG FIX — RSS Page Map (3D health bar) invisible in PIE (2026-11-11)

Symptom: no health display above the Reaper in normal gameplay. Diagnosis in the code, the assets and in live PIE found **five independent causes** (any one of them hid the bar):

| # | Cause (found) | Fix |
|---|---|---|
| 1 | `UAOS_RSSPageMapComponent::TickComponent` only showed the bar if the player pawn was an `AShellPawn`. A normal PIE start possesses `BP_AdminCharacter`, so the component stayed hidden and the mesh section was **never created** (0 sections, location (0,0,0)). | Visibility now depends only on the player camera + distance (`MaxVisibleDistance` 4000 -> 8000 cm). |
| 2 | Extra gate: hidden while `Shell->IsInLARSCradle()`. The Shell's cradle flag is true after PIE start and returned to true during tests, hiding the bar even next to the Reaper. | Gate removed (distance check only). |
| 3 | Display policy: shown only when hurt / alerted / aimed at within 20 deg. | `bAlwaysVisible` default `false` -> `true` (always on within range). |
| 4 | Material `M_RPR_PageMap` did not exist (fallback to the engine debug `VertexColorMaterial`). | Created `/Game/AOS_DK_Game/Enemies/Reaper/Materials/M_RPR_PageMap`: Unlit, **Two-Sided**, Emissive = VertexColor x `EmissiveIntensity` (1.5). First version had the VertexColor node unconnected (flat dark-blue plate, no grid) — connected and saved. |
| 5 | Follow-up spring (critically damped, semi-implicit Euler) diverged on a long frame (component location ~1e50 -> NaN, invisible). | Fixed sub-steps (<= 1/60 s), dt clamp 0.25 s, snap on first frame / teleport (> 600 cm) / NaN. |

Other changes: `DisplayScale` 3.4 (plate 52 cm -> ~1.8 m; world scale is explicitly set every tick, never 0), `HeightAboveSocket` 100 cm above `SOCKET_UI_Health` (= top of the 135 cm half-height chassis capsule), tick interval 0 (billboard every frame: `MakeFromX(Camera - Location)`), `SetHiddenInGame(false)` + `SetVisibility(true)` in ctor and `BeginPlay`, `SetBoundsScale(4)`, text label X offset 4 cm. Attachment confirmed: parent `CharacterMesh0`, socket `SOCKET_UI_Health` (socket exists). `BP_OOMReaper` inherits `PageMap` (`AOS_RSSPageMapComponent`) with default values — no blank override (`page_material` None -> C++ loads `M_RPR_PageMap`).

Files: `Source/AOS_DK/Enemies/Reaper/UI/AOS_RSSPageMapComponent.h/.cpp`, new asset `M_RPR_PageMap`. Builds: `Saved/ubt_build6.log` ... `ubt_build10.log` (all Succeeded).

Verification in **real PIE** (Shell possessed, flown to the Reaper; screenshots via the viewport high-res screenshot, no capture scripts):
- 4 x 4 grid of lit cyan page prisms + purple readiness border + 3 hex decoy pips + labels `oom_reaper[<PID>]` / `RSS 16/16` clearly visible above the Reaper (`Saved/Screenshots/WindowsEditor/Ris3_final_full.png`).
- Real torpedo salvos from the Attacker drone (`SubDroneBay` primary action): HP 168 -> 140 -> 112 / pages 16 -> 14 -> 11 (run 1) and 168 -> 126 -> 84 / pages 16 -> 12 -> 8 (run 2); each torpedo = 14 HP; pages flash white, eject and go dark bottom-up (`Ris3_final_damaged.png`, 8/16 lit).
- A full-length hold killed the Reaper at once: pages 16 -> 0, new Reaper after ~6 s with 16 pages.

Report `Docs/Звіт_ЛР5_ШІ_Боти_Ігор_Брайченко.docx`: Рис. 3 replaced by `Ris3_final_full.png` and the paragraph above it updated. The original file was open in Word (lock, `~$...` file), so the updated version was saved as `Docs/Звіт_ЛР5_ШІ_Боти_Ігор_Брайченко_Рис3_оновлено.docx` (backup of the old one: `Saved/Report_LR5_backup_before_Ris3.docx`) — close Word and rename it over the original.

## Phase 1 PIE results (25/25)
| Req | Check | Result | Measured |
|---|---|---|---|
| 1 | Mesh SK_OOMReaper, anim UAOS_ReaperAnimInstance, controller AAOS_AIController | PASS | |
| 1 | Pike SM_WPN_SigkillPike on SOCKET_Weapon_Dorsal | PASS | |
| 1 | Daemons + Reaper coexist | PASS | 2 Daemons, 1 Reaper alive |
| 1 | 3D RSS Page Map overhead | PASS (re-verified visually after the fix) | 16 resident pages; visible grid in real PIE |
| 2.1 | Patrol with survey halts | PASS | patrol 170 cm/s, survey 0 cm/s |
| 2.1 | Sprint 620 cm/s on sight | PASS | switches the same tick as HOSTILE |
| 2.2 | Melee = 5 % of core energy | PASS | exactly 5.0 % per strike, spacing ~2.8 s |
| 2.3 | Dodge law P = base(D) x awareness | PASS | 9 m: 0.23, 23 m: 0.15; Monte-Carlo 20000 PASS |
| 2.3 | Forced dodge logged, cavitation decoy | PASS | decoy 80 cm offset, lifetime 1.19 s |
| 2.3 | Lateral skitter 340 cm | PASS | 344 cm (was 0, "blocked") |
| 2.3 | Torpedoes retarget decoy, Reaper unhurt | PASS | min 125 cm, HP delta 0 |
| 2.3 | Forced hold lands | PASS | HP 168 -> 154 |
| 3 | Brine: speed -60 % / sight halved / dodge x0.25 | PASS | 170 -> 68 cm/s; 2600 -> 1300 cm; 0.01 vs 0.21 |
| 3 | Shell immune | PASS | hull damping/energy unchanged |

## Notes
- Suite notes: Attacker drone flies ~800 cm ahead of the Shell; salvo logs read with `FlushLog` + polling; law/brine salvos use `aos.ai.ForceDodge 0`; Reaper re-placed on a clear line before each salvo. Single-torpedo "taps" need the hold to be released ~0.1 s after the ring ammo drops (a 1 s hold fires the whole salvo and kills the Reaper).
- With respawn enabled, tests that kill the Reaper get a new instance after 6 s (`get_all_actors_of_class()[0]` may return a corpse — filter by `is_dead`).
- When the Shell is above the strike reach the Reaper stays in Shadow state at CombatSpeed 120 (x0.4 = 48 cm/s in brine) — expected, not a bug.
- Deviations: Blueprints in `Enemies/Reaper/Blueprints/`; extra `BP_AIWeapon_SigkillPike`; one Reaper deployed (spec suggests two); patrol round-robin over 4 markers (spec 5.4 scoring not implemented); arena has no canopy; HitVolume non-nav-relevant; SupportedAgent "Reaper" added.
