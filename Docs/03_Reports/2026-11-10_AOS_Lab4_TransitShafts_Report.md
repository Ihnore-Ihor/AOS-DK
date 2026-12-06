# AOS-DK Lab 4 — Evacuation Transit Shafts (two-way teleport): build report (2026-11-10, UE 5.7.4)

Level `Lvl_FirstPerson`. **Static verification: PASS (0 fails). PIE two-way test: all checks pass. Level saved, nothing dirty.**
Dumps: `Saved/Teleport_verify.json`, `Saved/Teleport_PIE.json`. Build logs: `Saved/TeleportBuild.log` (UBT AOS_DKEditor Win64 Development: Succeeded, UHT -WarningsAsErrors, 0 warnings).

## 1. Code
NEW `Source/AOS_DK/Gameplay/Teleport/AOSTeleportStation.h/.cpp` — `AAOSTeleportStation : AActor`
- Components: `SceneRoot`, `PortalFrame` (SM, BlockAll), `ShaftMesh` (SM, BlockAll), `EntranceTrigger` (Box, QueryOnly, WorldDynamic; overlaps Pawn / PhysicsBody / Vehicle only — Shell root is a PhysicsBody box), `ExitPoint` (Scene), `EntryArrow` / `ExitArrow` (editor-only), `MouthLight` (Cyan, 60 cd, r 1800).
- `EAOSTransitDirection EntryDirection` {Down, Up} = kinematic alignment vector; `GetEntryVector()`, `GetExitVelocity()` (= −entry × ExitSpeed).
- `TSoftObjectPtr<AAOSTeleportStation> LinkedStation`, `StationName`.
- Sequence: overlap → `BeginTransit` → `SetBlockControls(true)`, physics off → **Intake 1.2 s** (cubic Hermite from the carried entry velocity to the lens axis, 1000 cm/s; nose slerps onto the axis) + log `transit: decompression seal locked — routing to <Dest>` → `StartCameraFade(0,1,0.8,Black,false,true)`, glide on in the shaft → after 0.8 s `SetActorLocationAndRotation(ExitPoint)`, physics on, v = 500 cm/s outward → `StartCameraFade(1,0,0.8,Black,false,false)` → `SetBlockControls(false)` → log `transit: arrived at <Dest> — 6DOF restored`.
- Anti-loop: `ApplyArrivalCooldown(3.0)` on the destination **before** the warp; overlaps inside the window are refused (`CooldownRejectCount`). ExitPoint is 300 cm outside the trigger.
- Refusals: no link / halted core / not player-manned / already blocked. Abort path restores physics, controls and fade.
- Auto-layout (`bAutoLayout`): origin = lens centre; frame lens axis on the entry vector (`FrameLensOffset` 0,162,0; front face 711, back face 432); trigger 500 deep × 600 × 600 in front of the mouth; exit at 1511 from the origin.
- Telemetry: `DepartureCount`, `ArrivalCount`, `CooldownRejectCount`, `GetPhase()`, `GetCooldownRemaining()`, static `GetLocalPlayerFadeAmount()`; every terminal line is mirrored to `LogAOSTransit` (`[terminal] transit: …`).

MOD `Submarine/ShellPawn.h/.cpp`: NEW `SetBlockControls(bool)` / `AreControlsBlocked()` — gates thrust, rotation, ballast, gyro, boost, interact; zeroes inputs, recalls drones, locks AdminPC interact. `UpdateHydrodynamics` skips a non-simulating body (kinematic intake). MOD `SubDroneBayComponent.cpp`: toggle / attack / reload ignored while blocked. Backups `Saved/*.preteleport.bak`.

## 2. Assets (`/Game/AOS_DK_Game/Gameplay/Teleport/`)
- `BP_TeleportStation` (parent AOSTeleportStation): PortalFrame = `SM_Breach_SomaLock` with the status slot → `MI_Transit_Status_Cyan`; ShaftMesh = `SM_AOS_TransitShaft`; sounds.
- `Meshes/SM_AOS_TransitShaft` — procedural (`Tools/gen_teleport_assets.py` → `SourceArt/Teleport`): open tube L 2400, R 330/370, 6 rib rings, sealed far end, 4 emissive guide strips + 4 guide rings; complex-as-simple collision, no Nanite.
- `Materials/MI_Transit_Status_Cyan`, `MI_Transit_Guide_Cyan` (M_AOS_HeroSurface, Dracula Cyan 8BE9FD). `Audio/SW_Transit_Departure` (2.0 s), `SW_Transit_Arrival` (1.4 s), synthesised.

## 3. Deployment (`Tools/deploy_teleport_stations.py`, `TS_MODE` assets/blueprint/deploy/verify/save/all; idempotent)
Folder `Environment/Teleport`, tags `AOS_Teleport`, `AOS_StationID=ETS-A/B`, `AOS_Zone=`, `AOS_Anchor=`, `AOS_Lab=4`.
| Station | Origin (lens) | Entry | Mouth / trigger Z | Exit point, v |
|-|-|-|-|-|
| TP_Station_A_SurfaceSocket "Surface Socket [ETS-A]" | (−58200, 0, −2511), yaw 180, r 18 m from the Socket axis | Down | mouth −1800, trigger −1800…−1300 | (−58200, 0, −1000), +500 Z |
| TP_Station_B_TowerA_C01 "Tower A C-01 SomaLock [ETS-B]" | (−58000, 22038, −8039), yaw 0, 32 m west of PRT_SomaLock_Main | Up | mouth −8750, trigger −9250…−8750 | (−58000, 22038, −9550), −500 Z |
A ↔ B linked mutually. Separation: origins 227 m, exits 236 m linear, 85.5 m vertical between exits.
Why A is not at Z −600: the exit throws the Shell 500 cm/s upward (coasts ≈3.3 m); with the mouth at −1800 it settles at ≈−7 m and never breaches the swell.

## 4. Verification
Static: link both ways, trigger QueryOnly / WorldDynamic / overlap Pawn+PhysicsBody+Vehicle, ignore WorldStatic+Visibility; exit outside the trigger with a 200 cm Shell margin; frame Nav_In/Nav_Out on the entry axis (0.0 cm off); Shell box at exit, 400 cm coast (box + sphere R245) and 15 m axis approach — no hit. Controls hit: sphere into the frame body → PortalFrame; axis sweep through the lens → ShaftMesh seal (lens + tube are clear).
PIE (`Tools/pie_test_teleport.py`, slate post-tick driver, 33 fps):
- A→B: Shell swims into A (269 cm/s at the trigger) → locked + kinematic for the whole 2.01 s; nose −90°; deepest −3405 in the shaft; fade 0→1.0 then 1→0 in 0.8 s; arrives (−58000, 22038, −9550), v −500 Z (−471 one frame later), controls restored.
- Anti-loop: pushed into B's trigger 0.4 s after arrival (cooldown 2.57 s left) → refused, reject count 1, no transit.
- B→A after the cooldown: rises in (186 cm/s) → 2.00 s → arrives (−58200, 0, −1000), v +500 Z; 1.6 s later at −745, level, unblocked, fade 0. A's cooldown was 1.39 s left at that point.
- Output log shows both terminal lines for each leg with the exact text.

## 5. Notes / open items
- The stations and the shaft have not been reviewed in the viewport (no screenshot from the bridge).
- Drones are recalled at transit start; they fly back to the bay, so after a warp they have 230 m to cover.
- Unrelated to Lab 4: the Lab 3 control `legacy_TowerA_Wall_would_block_route` (re-spawned legacy wall) now returns no hit; all 15 Lab 3 routes stay clear.
- Build when the editor is running: a .bat started from editor Python dies with the editor (job object). Start it through WMI (`Invoke-CimMethod Win32_Process Create`) → `Saved/TeleportBuild.bat` waits for UnrealEditor.exe to exit, then runs UBT.
