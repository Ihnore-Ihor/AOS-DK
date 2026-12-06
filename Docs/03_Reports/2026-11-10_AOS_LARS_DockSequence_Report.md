# AOS-DK: LARS dock arm — Shell-1 hold, launch and recovery (2026-11-10)

UE 5.7.4. C++ built with UBT (`Saved/LARSBuild*.bat`, last build `LARSBuild4`, Result: Succeeded). Level `Lvl_FirstPerson` saved.
Backups of the touched sources: `Saved/ClaudeBackup_LARS/` (before the arm) and `Saved/ClaudeBackup_LARS_cam/` (before the camera / collision pass).
PIE: `Tools/setup_lars_dock_sequence.py` **31/31 checks pass** (v2 test, `Saved/LARS_PIE.json`). Frames: `Saved/Screenshots/LARS_cinematic_collision_PIE.jpg`.

## 1. Placement (solved against the stroke-safe envelope)

| Item | Value |
|-|-|
| Actor | `LARS_DockArm` (`ALARSDockArm`), on Floor2 (pier deck, Z 80) at (−1669, 50), yaw 49.02° → faces the berth |
| Pedestal | Ø300 × 30 plinth (`M_LARS_SteelWorn`), collar at Z 110 |
| Berth | Shell centre (−1000, 820), heading −90 (unchanged); reach yaw-axis → Shell 1020 |
| Hold (in air) | Shell centre Z **500**: keel 420 (1 m over the analytic crest bound A∑ 320; 3.8 m over the 40 cm visual mean) |
| Release / capture | Shell centre Z **−300**: hull, sail and mast below the waterline and under the pier slab (bottom −32) |
| Retract / stow | reach −80 / rise +300 after release; parked at reach −60, Z 500, jaws 10° |
| LaunchCam | (−400, −500, 950) on the mast above the east pier block, FOV 70 |
| DisembarkPoint | (−1360, 420), yaw 48° → the pilot steps out facing the cradle |

Reach window: offline 2-link sweep with shoulder −12…60°, elbow −105…18°, cylinder overlap ≥ 25 → 990–1040 cm keeps hold, release, retract, stow and every straight-line path between them inside the envelope. The mount is diagonal because the pier is only 5 m wide; a straight-on mount would overhang the deck edge.

Joint angles (shoulder / elbow / wrist pitch, roll −139° for the −90 heading): hold 43.3 / −46.7 / −86.6, release −1.9 / −45.7 / −42.4, retract 27.7 / −76.7 / −41.0, stow 50.2 / −59.3 / −81.0.

## 2. Rig evaluation — `ABP_LARS_RoboticArm`

- `ULARSArmAnimInstance` + `FLARSArmAnimInstanceProxy::Evaluate` (native, worker thread). The ABP is parented to it; its graph is bypassed.
- Ref pose → FK on Base_Yaw (Z), Shoulder/Elbow/Wrist pitch (Y), Wrist_Roll (X), Jaw_L/R (Z, opposite signs: L −yaw opens, R +yaw opens).
- **Piston Aim pairs** after FK, in component space: each barrel/rod gets the minimal rotation that carries its bind-pose cylinder axis onto the current trunnion↔eye line (barrel → rod eye, rod → barrel trunnion).
- Measured over the whole PIE run: barrel axis error, rod axis error and barrel–rod coaxial error all **0.00°**. Minimum telescope overlap **35.9 cm**.
- Mesh tick: `AlwaysTickPoseAndRefreshBones`, no URO. The Shell rides on a socket while the pilot is in the cockpit and the arm is off-screen.
- Control Rig was not used. The native proxy gives the same FK + Aim deterministically, needs no graph authoring through Python, and is unit-testable from PIE.

## 3. Sequencer (`ALARSDockArm`)

Cartesian targets (reach, world Z, jaw) are interpolated with smootherstep. Every frame a planar IK solves the pose (elbow-up branch, wrist held vertical so the hull stays level).

| Phase | Motion | Camera |
|-|-|-|
| [F] on foot | — | Admin view → LaunchCam, 1.5 s ease-in-out; the Shell is possessed at the end of the blend without stealing the view (`bAutoManageActiveCameraTarget` off for the possess) |
| Lowering | Z 500 → −300 at 140 cm/s (5.7 s), jaws −9° | LaunchCam, tracking lerp(elbow, Shell, 0.6) |
| Releasing | jaws → +30° in 1.2 s; hull let go at 35 % | LaunchCam |
| Retracting | gripper up + in, 1.6 s | LaunchCam → cockpit `FPCamera`, 1.4 s; **HUD + 6DOF the frame the view lands** |
| Stowing → Stowed | arm parks above the water | cockpit |
| [F] from the Shell → Aligning | Shell glides kinematically to the capture transform | cockpit HUD collapsed, cockpit → LaunchCam, 1.5 s |
| Approaching → Engaging → Clamping → Lifting | open jaws down, seat, close, lift −300 → 500 | LaunchCam |
| Holding | `AShellDock::HandleLARSRecoveryComplete` → `DisembarkPilot` | LaunchCam → on-foot Admin camera (dock's 1 s blend), then possess |

Events: `OnShellLaunched`, `OnShellRecovered`, `OnPhaseChanged`. Diagnostics: `GetPistonStates`, `GetJawGap`, `GetHoldTransform`, `GetCaptureTransform`, `SolveArmIK`, `IsCinematicActive`. `SplashFX` (optional) is empty, because the project has no splash Niagara system yet.

### Cockpit HUD timing
- The HUD widget is pre-built (collapsed) on possession while in the cradle (`AShellPawn::EnsureCockpitHUD`), so there is no create/AddToViewport hitch at cockpit entry.
- The arm counts the cockpit blend on the camera manager's clock. It calls `GrantPilotControl()` (`ShowCockpitHUD` → `BindToShell` → `ResetTransientState`) in the frame where less than half a frame of blend is left, which is the frame the camera lands.
- `APlayerCameraManager::GetViewTarget()` returns the pending target mid-blend, so it can't be used to detect the landing.
- The terminal log keeps its existing per-character typing effect.

## 4. Pawn collision (`ALARSDockArm`)

Simplified blocking shapes are attached to the bones; no Physics Asset was generated. Dimensions come from `Tools/max_build_SK_LARS_RoboticArm.py`.

| Shape | Bone | Blocks |
|-|-|-|
| CollarCollision (hidden Ø250 × 60 cylinder) | mesh root | Pawn, PhysicsBody |
| TurretCollision 248 × 196 × 136, ClevisCollision 140 × 144 × 145 | Base_Yaw | Pawn, PhysicsBody |
| BoomCollision 615 × 108 × 110 | Shoulder_Pitch | Pawn, PhysicsBody |
| ForearmCollision 573 × 90 × 76, TailLeverCollision | Elbow_Pitch | Pawn, PhysicsBody |
| ShoulderCyl / ElbowCyl capsules (R 22 / 20) | piston barrels (+X along the cylinder) | Pawn, PhysicsBody |
| GripperCollision 160 × 300 × 148, JawL/R 200 × 42 × 140 | Wrist_Roll, Jaw_L/R | Pawn only (never shoves the carried hull) |

- Object type is WorldDynamic. All channels are ignored except the ones listed, so Visibility traces (interact focus, HUD aim, lamp probes) are unaffected.
- `CanCharacterStepUpOn = No`. The pedestal is BlockAll.

## 5. Integration

- **`AShellPawn`:**
  - `EnterLARSCradle` / `LeaveLARSCradle` / `GrantPilotControl` / `IsInLARSCradle`.
  - New: `SetCockpitHUDVisible` and `EnsureCockpitHUD`.
  - An on-foot [F] on the hanging Shell is forwarded to the dock.
- **`AShellDock`:**
  - Board → `LARSArm->BeginCinematic` → possess after the blend → `BeginLaunch()`.
  - [F] from the Shell → `BeginRecovery()`.
  - `LARS BUSY` prompt while a sequence runs.
  - Kernel Panic → `SnapToHold`.
- **Level instance:** `DockTrigger` extent Z 400.

## 6. PIE v2 (`LARS_MODE=start/poll/stop`, real Enhanced Input injection)

| Check | Result |
|-|-|
| Admin-capsule sweeps into collar, turret, clevis, boom, forearm, tail lever and both cylinders are stopped by the arm | pass (8/8) |
| Gripper / jaws block the Pawn profile (they hang inside the berth's character BlockingVolume8, so tested by a Pawn-profile capsule trace) | pass (3/3) |
| Walking into the turret (input held at the yaw axis for 3.5 s): stops 158.5 cm from the axis, speed 0.0 | pass |
| [F] → LaunchCam reached in 1.47 s; launch blend peak/mean speed 1.94, max step 2.4 % | pass |
| Lowering: 348/348 frames on LaunchCam, view target arm, HUD hidden, Shell ≤ 14° off-axis | pass |
| Cockpit blend starts in Retracting with the jaws fully open (gap 429) and the hull released | pass |
| LaunchCam → cockpit 1.35 s, peak/mean 1.95; **HUD visible in the same frame the camera lands** (frame 1066 / 1066, t + 1.35 s) | pass |
| 6DOF live in the cockpit (astern thrust moves the Shell) | pass |
| Dock [F]: one press, focus BP_ShellDock; HUD collapsed 2 frames after the press; recovery blend 1.47 s, peak/mean 1.95 | pass |
| Recovery: 725/725 frames on LaunchCam (Approach → Lift), Shell ≤ 15.5° off-axis; lifted back to Z 500 | pass |
| LaunchCam → on-foot Admin, peak/mean 1.27; Admin walking on the pier | pass |
| Second launch + Kernel Panic → Shell back in the cradle | pass |
| Pistons coaxial whole run; overlap ≥ 25 | pass (0.00°, 35.9 cm) |

Timings: launch [F] → cockpit + HUD ≈ 10.9 s (1.5 blend + 5.7 lower + 1.2 jaw + 1.4 blend). Recovery [F] → on foot ≈ 17 s.

## Notes / open items

- After the release the Shell rises about 0.8 m in 1.6 s under the locked neutral-buoyancy branch (existing fluid model, unchanged).
- C++ defaults are `HoldWorldZ` 420 / `StowWorldZ` 460. The level instance uses 500 / 500 (set by the setup script).
- The Floor3 finger deck is only 40 cm above the mean water. A passing visual Gerstner crest can put the on-foot camera under the surface for a moment (seen in one PIE frame with the Admin standing at Z 178). This is environment, not the arm.
- If a physics-ragdoll or per-poly collision is needed later, a real Physics Asset can replace the bone shapes. The sockets and bone names stay the same.
- `Saved/LARSBuild*.bat`: tasklist output goes to a file and is checked with `findstr`. The old `tasklist | find` pipe hung when launched detached from the editor.
