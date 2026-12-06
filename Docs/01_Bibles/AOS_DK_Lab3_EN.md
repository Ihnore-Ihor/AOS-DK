# AOS_DK — Lab No. 3: Shell Energy, Kernel Panic, Cockpit HUD, Daemons, Spawner, 3D Gauge

Status as of 2026-11-04: C++ built (UE 5.7.4, no warnings), all assets created and saved, level `Lvl_FirstPerson` extended. PIE check passed: boarding → HUD, charging in the dock, damage + glitch, daemon attacks (lunge and EMP), torpedo hits → explosion → respawn, Kernel Panic → return to the dock as the on-foot character with a base charge of 40 %.

---

## 1. What and where

| Layer | Files (Source/AOS_DK/…) | Purpose |
|---|---|---|
| Palette | `Core/UI/AOSDraculaPalette.h` | 11 Dracula colors (sRGB → linear), the single source of UI colors |
| Vector HUD framework | `Core/UI/HUD/AOSHudPainter.*`, `AOSHudElement.*`, `AOSHudTypes.h` | UWidget + Slate leaf `SAOSHudSurface`: all geometry is drawn in C++ (lines, meshes, text), no textures |
| Energy | `Submarine/Energy/ShellEnergyComponent.*` | Energy = health + resource; consumers (%/s), charge sources, damage, `OnSubmarineEnergyDepleted` |
| Shell | `Submarine/ShellPawn.*` (extended) | Boost, drain, lights (cockpit + 2 headlights), control lock, flicker, post-process glitch, hit Niagara, Kernel Panic sequence |
| Dock | `Systems/Dock/ShellDock.*` (extended), `Systems/Dock/ShellChargingZone.*` | `RecoverShell()`: pilot → onto the dock on foot, Shell → to the parking spot; fast-charge zone |
| HUD | `Submarine/HUD/PlayerSubmarineHUDWidget.*` + 8 `Hud*.*` elements | Data hub + battery, navigation, crosshair, honeycomb, log, cockpit frame, glitch, Kernel Panic panel |
| Enemy | `Enemies/Daemon/AOS_EnemyDaemon.*`, `DaemonGeometry.*` | Procedural model, deterministic FSM, spline route, attacks, death |
| Spawner | `Enemies/Spawning/AOS_EnemySpawner.*` | Sector, active-enemy limit, interval, spline route (3 modes) |
| 3D gauge | `Enemies/UI/EnemyHealthBarWidget.*` | UUserWidget, NativePaint, Green→Yellow→Orange→Red gradient |
| Editor helper | `Core/Tools/AOSDKUIAuthoringLibrary.*` | Builds the WBP_SubmarineHUD tree (Canvas + elements) |

New C++: ≈ 6,000 lines + ≈ 790 lines in ShellPawn/ShellDock. Blueprints contain not a single logic node — only property values, UMG layout, meshes/materials/Niagara. The share of C++ in the logic is ≈ 100 % (the requirement of ≥ 60 % is met with a large margin).

**Prohibited AI was not used:** there is no BehaviorTree, Blackboard, AIController, NavMesh, EQS, or AIPerception. `AAOS_EnemyDaemon` is an `AActor` (not a Pawn), so an AIController cannot even be created for it; target detection is an ordinary distance check + line trace.

Content (Content/AOS_DK_Game/…):

- `Submarine/UI/WBP_SubmarineHUD`, `Submarine/FX/NS_ShellHitDischarge`
- `Enemies/Daemon/BP_EnemyDaemon`, `Materials/M_EnemyDaemon_Hull`, `MI_EnemyDaemon_Hull`, `M_EnemyDaemon_Glow`, `FX/NS_DaemonExplosion`, `NS_DaemonCharge`, `NS_DaemonPulse`
- `Enemies/Spawning/BP_EnemySpawner`, `Enemies/UI/WBP_EnemyHealthBar`
- `Systems/Dock/Blueprints/BP_ShellChargingZone`
- `Core/FX/Materials/M_FX_Spark` (additive sparks for all the new Niagara systems)
- `Core/Input/Actions/IA_Sub_Boost` (Left Ctrl, added to `IMC_Submarine`)
- Modified: `BP_Shell` (HUDWidgetClass, HullHitFX, HullHitSecondaryFX, BoostAction), `AOS_DK.uproject` (ProceduralMeshComponent plugin), `AOS_DK.Build.cs` (ProceduralMeshComponent, editor-only UMGEditor)
- On the level: `ChargingZone_Dock`, `EnemySpawner_WestWater` (Lunge/Pulse alternating), `EnemySpawner_EastWater` (Pulse/Lunge)

Authoring scripts: `Saved/Lab3/lab3_assets.py` (materials, Niagara, WBP, BP), `Saved/Lab3/build_daemon.ps1` (building without an open editor).

---

## 2. Energy, charging, death

**Units:** everything is in % of MaxEnergy (100). 8.5 %/s = full charge in ≈ 11.8 s.

| Consumer (ShellPawn → Energy) | Value | When |
|---|---|---|
| Propulsion | 0.2 %/s × thrust × stick deflection | W/S/A/D |
| Boost (Left Ctrl) | +0.9 %/s × thrust, thrust × 1.8 | boost |
| Ballast | 0.08 %/s × \|ballast\| | Space/Shift |
| Drones | 0.05 %/s × DeployBlend + 0.5 %/s × SpinAlpha | Deployed / Attacker spin-up-fire |

With no load, the balance = 0 → a neutral "— 0.0%/s" in muted Foreground. An unoccupied Shell consumes nothing.

**Charging:** `AShellChargingZone` (box 560×460×600) registers itself as a charge source on overlap (and scans initial overlaps — the submarine starts at the parking spot). Ramp 0.6 s, so the indicator smoothly reaches "▲ +8.5%/s" in green. Log: `dock: charge cycle active +8.5%/s`, `dock: core charged 100%`, `dock: charge cycle closed`. The zone's beacon light pulses while charging is in progress.

**Kernel Panic (Energy ≤ 0):**

1. `UShellEnergyComponent::OnSubmarineEnergyDepleted` → `AShellPawn::HandleEnergyDepleted`.
2. Engines, ballast, gyro, boost, and interaction are locked, drones are recalled, LMB is released; the hull slowly sinks (45 cm/s²).
3. The headlights and cockpit flicker in an emergency pattern (deterministic hash pattern), go out after 1.8 s; after that only the cockpit's red strobe remains.
4. HUD: red glitch, red frame, the panel `[FATAL] KERNEL PANIC: CORE DEPLETED / System halted. Emergency surface recovery initiated...` with text typing and a progress bar; camera: chromatic aberration + grain.
5. After 2.5 s — Fade Out 0.9 s → `AShellDock::RecoverShell`: the pilot is detached, placed at `DisembarkPoint`, the controller possesses `AAdminCharacter` (Walking); Shell is teleported to the parking spot (the pose saved in the dock's BeginPlay, or `ParkingPoint`), velocities are zeroed, energy = 40 %, the lights are off (an empty vessel). Fade In 1.1 s.

Tuning: `BP_Shell → AOS_DK|Energy|Recovery` (PanicHoldTime, RecoveryFadeOut/In, RecoveryEnergyFraction, HaltedSinkAcceleration, EmergencyLightDecayTime), `BP_Shell → Energy` (MaxEnergy, ChargeRampTime, DrainWhileCharging, bInvulnerable for debugging).

---

## 3. HUD (Task 4) — architecture

`UPlayerSubmarineHUDWidget` (UUserWidget) is the "hub": every frame it reads Shell telemetry (energy, balance, depth, heading, pitch, FOV), once every 1/30 s it performs an aim line trace (`DroneBay->ComputeAim`), polls the drones, and is subscribed to energy events. It draws nothing itself — it passes the data to the elements.

The elements are `UWidget`s with their own Slate leaf (`UAOSHudElement`): they are in the UMG palette under the **AOS_DK HUD** category, are drawn by C++ code (`FAOSHudPainter`), and scale uniformly from their DesignSize, so lines stay thin and crisp at any resolution/DPI. Each primitive has its own Slate layer (draw order = order in the code).

It is created once at the first boarding (pool), then only `SetVisibility`; HitTestInvisible — it does not capture the mouse; ZOrder −10 (other widgets are on top).

### Colors (Dracula)

| Element | Color | Why |
|---|---|---|
| Battery fill | Yellow `#F1FA8C` → Orange `#FFB86C` (< 50 %) → Red `#FF5555` (< 25 %), pulse < 12 % | highest brightness contrast against the blue-green water column |
| Energy recovery | Green `#50FA7B` (▲ arrow, fill tint, charge "waves") | the generally accepted "plus" |
| Load | Orange `#FFB86C` (▼) | a warning without alarm |
| Neutral balance | Foreground `#F8F8F2` @ 55 % | muted light |
| Compass, cardinal directions, log line sources | Cyan `#8BE9FD` | navigation accent |
| Pitch | Purple `#BD93F9` | |
| Attacker honeycomb | Purple `#BD93F9`; low ammo — Orange pulse; resupply — Red | the module's own accent |
| Drone state LED | Yellow — Ready, Green — Running, Orange — Waiting (dock) | process-state metaphor from the concept |
| Target lock | Pink `#FF79C6` | not confused with the red "damage" |
| Log | Background `#282A36` @ 80 % plates, a left stripe in the severity color | |
| Cockpit frame | Background, darkened to near black; the edge — thin Cyan/Pink lines (chromatic "glass edge") | |
| Kernel Panic | Red on Background | |

### Adaptivity

- Canvas anchors (corners/center) + UMG DPI scaling → identical layout in 16:9, 21:9, 4:3, from 720p to 4K.
- The cockpit frame and the glitch stretch across the whole screen, the corner radius = 17 % of the height, the width = by aspect ratio.
- Compass: arc = camera FOV × 1.25 (`CompassArcPerFOV`); or `bCompassMatchesCameraFOV = true` — the arc exactly equals the angles the tape occupies on screen (the marks coincide with the world at any FOV).

---

## 4. Guide: assembling WBP_SubmarineHUD in UMG

The ready asset already lives at `Submarine/UI/WBP_SubmarineHUD` (its tree was built by `UAOSDKUIAuthoringLibrary::BuildSubmarineHudLayout` with the same parameters). To assemble it manually (or to verify it):

1. Content Browser → `Content/AOS_DK_Game/Submarine/UI` → RMB → *User Interface → Widget Blueprint* → in the parent class selection window specify **PlayerSubmarineHUDWidget** → name it `WBP_SubmarineHUD`.
2. Designer → Palette → drag a **Canvas Panel** as the root (name `CockpitCanvas`).
3. Palette → the **AOS_DK HUD** category → add the elements. **The names must match exactly** (BindWidgetOptional):

| Name | Class | Anchors | Alignment | Position (X, Y) | Size (X, Y) | ZOrder |
|---|---|---|---|---|---|---|
| CockpitFrame | AOS HUD Cockpit Frame | Fill (0,0 – 1,1) | 0, 0 | offsets 0 | — | 0 |
| BatteryGauge | AOS HUD Battery Gauge | Top-Left (0,0) | 0, 0 | 64, 52 | 260, 170 | 10 |
| NavigationTape | AOS HUD Navigation Tape | Top-Center (0.5,0) | 0.5, 0 | 0, 30 | 480, 104 | 10 |
| DroneHoneycomb | AOS HUD Drone Honeycomb | Top-Right (1,0) | 1, 0 | −64, 48 | 270, 180 | 10 |
| Crosshair | AOS HUD Crosshair | Center (0.5,0.5) | 0.5, 0.5 | 0, 0 | 200, 90 | 10 |
| TerminalLog | AOS HUD Terminal Log | Bottom-Left (0,1) | 0, 1 | 60, −56 | 560, 210 | 10 |
| GlitchOverlay | AOS HUD Glitch Overlay | Fill | 0, 0 | offsets 0 | — | 40 |
| KernelPanicPanel | AOS HUD Kernel Panic Panel | Center | 0.5, 0.5 | 0, −30 | 1000, 240 | 50 |

4. For each element: Visibility = *Not Hit-Testable (Self & All Children)*.
5. Style (Details → AOS_DK|HUD|Style): fonts by default SpaceMono Regular/Bold from `Core/UI/Fonts`; the colors are already set from the Dracula palette — change them only if needed. Battery: `SegmentCount` (10), `FillSmoothing`, Low/Critical thresholds. Honeycomb: `CellRadius`, `WarningPulseHz`. Log: `MaxLines`, `HoldTime`, `FadeTime`, `CharsPerSecond`. Kernel Panic panel: `bPreviewInDesigner` — show it in the designer.
6. In the designer the elements show "demo values" from the sketch (35 %, −0.2 %/s, 102 M, 12/18 [03], two log lines) — the layout is visible without running the game.
7. No Graph is needed (all the logic is in C++). Compile → Save.
8. `BP_Shell` → Class Defaults → `AOS_DK|HUD → HUD Widget Class = WBP_SubmarineHUD`. If the field is empty, C++ will create the same layout automatically.

Smooth battery: the fill is a single solid convex polygon (the hull, clipped by the `y ≥ level` level), the level is interpolated exponentially (`FillSmoothing`); the 10 divisions are separate thin lines on top (dark over the fill, barely visible over the empty glass), so the blocks never switch on/off in jumps. The percentage is inside the hull; the text color smoothly becomes dark when the fill covers it.

Honeycomb: "12/18" is the ring, "[03]" is the full magazines in reserve (`Reserve / RingCapacity`), the ticks at the bottom are one per ring slot. Each tick is animated separately: when fired it becomes thinner and fades (`TickFadeSpeed`), during spin-up the next torpedo narrows and glows Pink ("preparing"). Reserve < 1 magazine → Orange pulse + `attacker: low ammo` in the log.

---

## 5. The enemy AAOS_EnemyDaemon (Tasks 1, 2, 3, 5)

**Model (procedural, C++ `DaemonGeometry`):** an 80-face icosphere made of separate raised plates (the core glow is visible through the seams), a lens eye (+X), two segmented gyroscopic rings (the outer face is the hull, the inner face is a glowing strip), 4 cable tentacles (tubes rebuilt every frame by a traveling sine wave — "swimming"). Materials are driven by Custom Primitive Data: 0–3 GlowColor, 4 GlowIntensity, 5 HitFlash (no MID).

**Deterministic FSM:**

| State | Movement | Exit |
|---|---|---|
| Patrol | a "carrot" on the spline `PatrolLookAhead` ahead; speed = `VInterpTo(Velocity, Desired, Dt, WaterResponsiveness)`; sweep movement with sliding along walls; rotation `RInterpTo` + roll from lateral acceleration | Shell ≤ AggroRadius and visible → Engage |
| Engage | a hold point at a distance from the hull, a slow circle around Shell (direction — from PID) | distance to the hull ≤ AttackRange, nose on the target, cooldown → Telegraph |
| Telegraph (0.95 s) | Lunge: pull back; Pulse: hover. Color Orange → Pink → Red, brightness ×7, rings spin up, tentacles spread, shaking and swelling, Niagara `NS_DaemonCharge`, chevrons on the health gauge | Lunge → Strike; Pulse → `NS_DaemonPulse` discharge, damage within the `PulseRadius` radius → Recover |
| Strike | a lunge at `LungeSpeed` with target lead; contact with the hull → damage, rebound | Recover |
| Recover (1.5 s) | braking in the water | Engage / Return |
| Return | to the nearest route point | Patrol |

Damage to Shell: a fixed `AttackDamage = 8` % via `UGameplayStatics::ApplyPointDamage` → `AShellPawn::TakeDamage` → energy; the point of impact is the nearest hull collision point (`GetClosestPointOnCollision`) → `NS_ShellHitDischarge` (attached to the hull) appears there + `NS_TorpedoHit` bubbles; HUD glitch; log `shell: damage 8%`.

Health: 100; an Attacker torpedo = 14 (≈ 8 hits). A hit → a white material flash; shooting a patrolling daemon provokes it. HP ≤ 0 → collision is disabled, `NS_DaemonExplosion` + bubbles, the model is hidden, a light flash, log `daemon[4100]: terminated (SIGKILL)`, `OnDaemonDestroyed` → spawner, the actor is deleted (LifeSpan 0.8 s).

Collision: a QueryOnly sphere, blocks WorldStatic (walls), WorldDynamic (torpedo sweeps, other daemons), Visibility (crosshair); Pawn/PhysicsBody — Overlap (never pushes Shell).

---

## 6. Guide: patrol route

**Via the spawner (recommended):** select `BP_EnemySpawner` on the level → `AOS_DK|Spawner|Route → Route Mode`:

- **Generated Ring** — a closed ring of radius `PatrolRadius` with a vertical wave `RingVerticalWave`, `RingPointCount` points (this is how `EnemySpawner_WestWater`/`EastWater` are set up).
- **Edited Spline** — the `PatrolSpline` component is visible in the viewport: select it, drag the points, Alt+drag — a new point, RMB on a point → type (Curve/Linear). The spline is closed automatically; if there are fewer than 3 points, a 6×6 m square is created as a starting template.
- **Patrol Points** — the `PatrolPoints` array with 3D widgets (diamonds in the viewport; coordinates are local to the spawner).

Other: `EnemyClass` (BP_EnemyDaemon), `MaxActiveEnemies`, `SpawnInterval`, `InitialDelay`, `TotalSpawnBudget` (0 = infinite), `ActivationRadius`, `DefaultAttackMode`, `bAlternateAttackModes`. Daemons are distributed evenly along the route (deterministically by sequence number).

**A standalone daemon without a spawner:** drag `BP_EnemyDaemon` onto the level → `AOS_DK|Daemon|Patrol`:

- `PatrolRouteActor` — any actor with a SplineComponent (for example, a regular empty Actor + Spline), or
- `PatrolPoints` (local 3D widgets, joined into a closed spline at launch), or nothing — a circle of `DefaultPatrolRadius`.

Movement tuning: `PatrolSpeed`, `PatrolLookAhead`, `WaterResponsiveness` (less = heavier water), `TurnSpeed`, `MaxBankAngle`, `SurfaceClearance`. Combat: `AggroRadius` (1800 on the BP), `DisengageRadius` (3200), `LeashRadius` (4200), `AttackRange`, `TelegraphTime`, `LungeSpeed`, `PulseRadius`, `RecoverTime`, `AttackCooldown`, `AttackDamage`.

---

## 7. Guide: charging zone in the dock

1. Place Actors → `BP_ShellChargingZone` (or `Systems/Dock/Blueprints`) → place it so that the `ChargeVolume` box covers the parking spot and a few meters below it (on the level: `ChargingZone_Dock` at (−1000, 700, 0), Yaw −90, Extent 560×460×600).
2. Details: `Charge Rate Percent Per Second` (8.5 ⇒ ≈ 12 s; 6.7–12.5 ⇒ 15–8 s), `bRequirePilot` (charge only with a pilot), beacon parameters.
3. There can be any number of such zones (deep-sea "sockets"): the energy takes the strongest source.
4. The parking spot for respawn: `BP_ShellDock → bUseParkingPoint` = false — Shell's pose at level start; true — the `ParkingPoint` component (movable in the viewport).

---

## 8. Guide: 3D widget above the enemy

`BP_EnemyDaemon` already has a **HealthBar** component (UWidgetComponent), which C++ configures in BeginPlay:

1. `AOS_DK|Daemon|HealthBar → Health Bar Widget Class` = `WBP_EnemyHealthBar` (a descendant of `UEnemyHealthBarWidget`; without it the native class is used — it is also fully drawn).
2. `Health Bar Height` (125 cm above the center), `Health Bar Visible Distance` (65 m), `bAlwaysShowHealthBar`, `bHideHealthBarWhenOccluded`.
3. Space: by default **Screen** (always facing the camera, constant pixel size, does not sink into the underwater fog). `bWorldSpaceHealthBar = true` → World + a C++ billboard (rotated toward the camera every frame).
4. Draw Size 180×46, Pivot (0.5, 1). The gauge is visible only to the Shell pilot and not through walls (trace at 5 Hz).
5. Style in `WBP_EnemyHealthBar → Class Defaults`: Full/Mid/Low/Critical Color (Green/Yellow/Orange/Red), `CriticalThreshold`, fonts. The gauge: a thin strip with 10 divisions, a "ghost" of the damage taken, the number "85%", the process name `daemon[PID]` (Pink during combat), red chevrons during the attack telegraph.

---

## 9. Controls and debugging

| Action | Key |
|---|---|
| Boost | Left Ctrl (new IA_Sub_Boost) |
| Drone: formation ↔ combat position | R |
| Attack | LMB (only in Deployed) |

Debugging: `BP_Shell → Energy → bInvulnerable`; in PIE — Python `unreal.GameplayStatics.apply_damage(shell, 100, …)` triggers Kernel Panic.

---

## 10. Known caveats

- The level's underwater post-process (`MI_UnderWater_PostProcess_Volume_Custom`, After Tonemapping) strongly absorbs color: farther than ≈ 6 m the daemons are seen as cyan silhouettes, the telegraph colors (Orange/Pink/Red) are readable closer. Above water the model glows purple (verified via SceneCapture). The attack cues are duplicated on the 3D health gauge (chevrons) — the fog does not hide them. If needed, reduce the absorption in the underwater post-process MI.
- `MaterialEditingLibrary.delete_all_material_expressions` on a material already used in the scene crashes the editor (engine, `!IsRooted`) — which is why RimStrength was moved into `MI_EnemyDaemon_Hull`.
- The warning `LoadErrors … VIW111A2WIQMZH3X1HEN9C` at startup is an old reference in the dock actor from the "fix dock" commit, unrelated to this work.

---

## 11. Fixes after gameplay tests (round 2)

### 11.1 Torpedoes miss the daemons

**Causes.**
- The daemon's collision (a sphere of 91 cm) was smaller than the visible model: the halo ≈ 102 cm, the tentacles extend ≈ 2.6 m behind the core. The procedural mesh has no collision, so it was impossible to hit the tail.
- The proximity detonation was discrete and measured the distance only to the aim point, not to the enemy's body. A close fly-by past the daemon, when the crosshair was on the background, did not detonate.
- While `ArmingTime` was running, no sweep was performed at all, so at point-blank range the torpedo flew through the target.
- "Spawned inside" hits (`bStartPenetrating`) were ignored for all actors except the aim target.

**Fixes.**
- `AAOS_EnemyDaemon` received two query-only volumes fitted to the model: `HitVolume` (a sphere `1.9·R + 8`, ≈ 107 cm) and `TailHitVolume` (a capsule along the tentacles). Both block only WorldDynamic and Visibility, and do not affect movement. The sizes are recalculated in `BuildModel()`. The tag `AOS.FuseTarget` was added.
- `AMicroTorpedo::Tick`:
  - the direct sweep runs from the first frame;
  - a continuous proximity sweep (`SweepMultiByObjectType`, radius `ProximityFuseRadius = 55`) tracks the collision of any fuse target, enabled after `ArmingTime`;
  - it detonates earlier of the two hits;
  - "spawned inside" is ignored only for non-targets.

**Result in PIE.** A static daemon at 12 m, the crosshair on it, the editor in the background ≈ 3 fps: **79 hits out of 80 shots**. A deliberate fly-by at 1.4 m from the center (past `HitVolume`): ≈ 80 % of detonations by the proximity fuse.

### 11.2 The drone gets stuck in geometry

**Cause.** On contact, the movement performed a single slide. In a concave corner or under a slab perpendicular to the movement direction, it gave zero. In addition, the goal (a formation slot) could lie behind a wall.

**Fixes** (`ASubDroneBase`, category `AOS_DK|Unstuck`):
- `ClipGoalToShell`: a sweep Shell → slot clips the goal at the first obstacle, so the drone does not press into the rock.
- A watchdog that enables phasing:
  - *stuck*: the sweep is blocked and less than 35 % of the planned step has been covered for longer than 0.5 s;
  - *lost*: the drone is farther than `LeashRadius`, and the path to the slot is closed for longer than 1.5 s.
- Phasing: the drone moves without collision at a speed ≤ `PhaseSpeed` and checks for an exit every 0.08 s (a free position + a clear path, or already near the goal). After `MaxPhaseTime` = 2.5 s, `RescueTeleport` triggers to the nearest free point near Shell.
- Events for the BP visuals: `BP_OnPhaseShift`, `BP_OnRescueTeleport`. Log: `LogSubDrone`.

**Result in PIE.** Shell above the concrete slab `Ceiling`, the drone under it. The drone detected that it was stuck, passed through the slab by phasing, and returned to Shell without the player approaching. In the log: `stuck -> phasing through geometry` → `free water again`.

### 11.3 Red Kernel Panic on repeated boarding

**Cause.** The HUD widget is pooled and hidden in the middle of the panic. Hidden widgets do not tick, so `PanicAlpha` and the panel alpha stayed equal to 1. `HandleEnergyRestored` did not arrive: the HUD was unbound from Shell before the energy was restored. The camera post-process (fringe/grain) was not reset either.

**Fixes.**
- `UAOSHudElement::ResetHud()` (virtual): each element instantly snaps to its current state without animation.
- `UPlayerSubmarineHUDWidget::ResetTransientState()` is called in `BindToShell` and `HandleEnergyRestored`: the glitch, panic, crosshair, log, and drone slots appear already in the state of the current frame.
- `AShellPawn::ResetCameraPostProcess()` is called at boarding and in `FinishRecovery`.

**Result in PIE.** The first frame after repeated boarding is clean: no red tint, panels, or glitch.

### 11.4 A level caveat

10 `Floor*` blocks have the profile `BlockAllDynamic` (WorldDynamic). The drone's movement sweeps only WorldStatic, so the drone floats through these blocks, while torpedoes detonate on them. If the drone should avoid them, switch these actors to `BlockAll` (the level was not changed).

---

## 12. HUD & Mechanics Polish v2

### 12.1 Energy balance (`UShellEnergyComponent`, `AShellPawn`)

| System | Drain | Where it is set |
|---|---|---|
| Ordinary movement: thrust, ballast, turns, gyro | **0** | — (the `Propulsion`/`Ballast` consumers were removed) |
| Boost (Left Ctrl) | up to 1.5 %/s, proportional to the actual forward thrust | `AShellPawn::BoostDrainPerSec` |
| Drone in Deployed (link + stabilization) | 0.05 %/s | `DroneDeployedDrainPerSec` |
| Drone: Spin-up / Attack (pulse systems) | up to 0.8 %/s | `DroneCombatDrainPerSec` |
| Manual reload (RMB) | 1.5 % one-time | `ASubDrone_Attacker::ReloadEnergyCost` |

`TryConsumeEnergy(Percent, Consumer)` atomically deducts a one-time cost only if the core remains alive after payment (a purchase never triggers Kernel Panic). If there is not enough energy, the reload is blocked, and `reload denied - core power low` goes to the log.

### 12.2 Ammunition and reload (`ASubDrone_Attacker`, `USubDroneBayComponent`)

- `IA_Sub_DroneReload` (Digital Bool) → **RMB** in `IMC_Submarine`. The action is assigned in `BP_Shell → DroneBay → Drone Reload Action`.
- How it works: `Bay::RequestReload` → `ASubDroneBase::CanStartReload()` → payment from the core → `StartReload()`. The next magazine is magnetically fed from the reserve into the ring (0.035 s per torpedo). While the reload is in progress, firing is blocked. The result is seen by the HUD and BP via `OnReloadRequested`.
- There is no magical regeneration: the `TimedRegen` policy was removed, automatic ring refill in the field is disabled. The supply can be replenished in only two ways:
  - by landing in the submarine's socket (with an empty ring and reserve the drone docks by itself, `bAutoDockWhenEmpty`);
  - by parking the submarine in the dock (`AShellChargingZone::bRearmDrones` → `Bay::SetServiceStationLinked`).
- Reserve: `ReserveMagazines = 6` magazines × 18 = 108 torpedoes (was 54). Together with the ring that is 126 torpedoes, i.e. 7 magazines.

### 12.3 HUD

**Battery.** The arc battery is concentric with the rim and the angular vignette of the cockpit. The widget is stretched over the whole HUD, like the frame, and the hub copies the corner geometry from `UAOSHudCockpitFrame`.
- 10 concentric bands of 10 % each. The active band becomes thinner along with the remainder of its step.
- The percentage sits in a clean rectangular cutout: `AOSHudMath::SubtractRect` precisely clips the bands, and nothing is drawn behind the digits.

**The drone honeycomb** distinguishes states both by color and by motion:

| State | Color | Motion |
|---|---|---|
| Formation | Purple | a thin calm outline |
| Deployed | Green | a bold steady outline |
| Attack | Pink | flicker, a spark on the ring band |
| LowAmmo (less than 1 magazine in reserve) | Orange | slow pulsation |
| Depleted | Red | sharp blinking, red tone |
| Service (docking / refueling) | Cyan | a scanner runs along the perimeter |

**Value window and magazine bands.**
- A horizontal plate `18/18 [06]` is cut out of the honeycomb: the inner outline is clipped via `SegmentOutsideRect`.
- Below it are strictly horizontal magazine bands. The top band is the ring: it becomes thinner with each torpedo, and when the ring is empty, it goes out and pulses orange with the hint `RMB`. Below — one band per reserve magazine: a partially spent one is thinner, empty capacity is shown by thin lines.

**Terminal log.**
- The gyro-stabilizer no longer writes through `AddOnScreenDebugMessage`. Its lines go to the cockpit terminal via `AShellPawn::PushTerminalLog` → `UPlayerSubmarineHUDWidget::PushLog`: `gyro: stabilizer engaged - aligning, tilt 25.0 deg`, `gyro: horizon locked - stabilizer idle`, `gyro: no water contact - stabilizer off`.
- The line plate is now black semi-transparent.

### 12.4 Changed assets (backups: `Saved/Lab3/backup_v2_assets`)
- `IA_Sub_DroneReload` (new)
- `IMC_Submarine`: RMB added
- `BP_Shell`: `DroneReloadAction`
- `WBP_SubmarineHUD`: the `BatteryGauge` slot → anchors 0,0,1,1

### 12.5 Verification in PIE
- **Movement.** While moving, the drain is 0.00 %/s. Deployed — 0.05 %/s, firing — 0.8 %/s.
- **Reload.** Ring 0/18 → RMB → 18/18, reserve 108 → 90, core −1.5 %.
- **No regeneration.** An empty ring does not recover by itself.
- **No energy.** At 1.2 % of the core the reload is blocked, no energy is deducted.
- **Depletion.** After 7 magazines — Depleted, then landing in the socket (Service) and replenishment.
- **Dock.** Near the dock the ring and reserve are replenished automatically.
- **Gyro.** Both stabilizer lines appear in the cockpit log.
- **Build.** No warnings.

---

## 13. Geometry v3: horizontal battery, 32 × 8 ammunition, honeycomb without a cutout

### 13.1 Battery (`UAOSHudBatteryGauge`, `AOSHudMath`)
- **Outline.** The upper and lower boundaries are strictly horizontal (`Top` / `Bottom`, Y = const). The left edge is an outer arc of radius `R_rim − RimClearance`, the right edge is an inner arc of radius `R_outer − BandWidth`. Both arcs are concentric with the cockpit rim, i.e. the block is a horizontal slice of the angular ring.
- **New function.** `AOSHudMath::CircleLeftX(Centre, R, Y)` returns the X of the left half of the circle at height Y. It is safe outside the circle's bounds, so NaN does not occur.
- **Bands.** 10 horizontal bands from bottom to top, each bounded on the left and right by the arcs. The band is cut into thin horizontal trapezoids, because it is not convex due to the concave right arc. Each trapezoid is precisely clipped by the cutout `SubtractRect`. The active band becomes thinner downward.
- **The `95%` window.** It is centered in the free gap between the arcs across all rows of the cutout, because the block is tilted along with the corner.
- **Parameters.** `RimClearance 12`, `BandWidth 96`, `TopRatio 0.8`, `BottomOffset 24`, `StripeGap 2.2`, `PercentFontSize 20`.

### 13.2 Ammunition (`ASubDrone_Attacker`, `UTorpedoReloadPolicy_DockResupply`)

| Parameter | Was | Now |
|---|---|---|
| `RingSlotCount` (magazine) | 18 | **32** |
| `ReserveMagazines` | 6 | **7** (8 magazines in total, **256** torpedoes) |
| `ReloadRoundInterval` | 0.035 s | 0.022 s (RMB ≈ 0.7 s) |
| `DockedRingRefillInterval` | 0.04 s | 0.025 s |
| `SecondsPerTorpedo` (socket) | 0.03 s | 0.015 s (224 torpedoes ≈ 3.4 s) |
| `DockResupplyTimeout` | 6 s | 8 s |

`USubDroneBayComponent` has no ammunition constants of its own: the gateway `RequestMunitionResupply` passes any quantity the drone requests.

### 13.3 Honeycomb (`UAOSHudDroneHoneycomb`)
- **Bands.** The cutout plate was removed. Exactly 8 horizontal bands (1 ring + 7 reserve) are evenly distributed over the full height of the hexagon, from the top to the bottom edge. The width of each band is fitted to the hexagon.
- **Band colors.** The bands are light, white with a status tint (`MagazineTint`). The top band is the ring: it becomes thinner with each of the 32 torpedoes, and from the generator's heat it is tinted orange.
- **Labels.** `ATK`, `32/32`, `[07]` are printed over the bands via `FAOSHudPainter::TextOutlined`: dark ink with a crisp dark Slate outline. If the bands behind the line are spent, the ink becomes light, and the outline remains. Warnings (Orange / Red) keep their color.

### 13.4 Verification in PIE
- **Counters.** The full ammunition shows `32/32 [07]` and 8 bands. After 14 shots — `18/32`, the top band is thinner.
- **RMB reload.** Core −1.5 %. The ring became 32/32, the reserve decreased from 224 to 210: `[07]` is shown, the bottom band is filled to 18/32.
- **Build.** No warnings.

---

## 14. HUD Visual Fixes v4

### 14.1 Battery: the upper boundary under the rim
- **Upper boundary.** `Top = EdgeInset + RimClearance + TopGap`, i.e. approximately 23 units from the screen edge at `RimClearance 10` and `TopGap 6`. The upper horizontal line lies directly beneath the cockpit's upper rim.
- **Right edge.** The smaller concentric arc physically does not reach the upper rim: the inner circle ends at `C.y − Rᵢ`. Therefore the right edge is now the same rim arc, shifted to the right by `BlockWidth` (104). Both edges have the cockpit's corner radius, and all horizontal bands are of the same length.
- **The `NN%` window.** It automatically takes the place where the free gap between the edges is widest (the edges are steep at the bottom and gentle under the rim). With equal conditions, the height closest to `ApertureHeightRatio` (0.62) is chosen.

### 14.2 Honeycomb: band clipping and the active magazine
- **Band clipping.** New functions `AOSHudMath::InsetHexagonRadius` (a hexagon with walls offset by `BarPadding`) and `AOSHudMath::HorizontalSlice` (a horizontal slice of a convex polygon). Each band is a slice of the inner hexagon. So it is an isosceles trapezoid (or a piece of the hexagon on the middle row), whose ends run parallel to the walls with an equal inset of 3.5.
- **Active magazine (the top band):**
  - the status accent color, heating up to orange;
  - a 2-layer neon glow that pulses in the Attack state;
  - a thin frame around the full slot of the band. The frame remains when the ring is empty, and then pulses orange together with the hint `RMB`.

### 14.3 Text
The labels `ATK ●`, `32/32`, and `[07]` are assembled into one compact block on a dark "pill" `AOSHudMath::RoundedRect` (Dracula Background, alpha 0.82) with a thin frame in the status color. The width of the block is fixed according to the widest possible strings, so it does not jitter when the counters change.
- `ATK` — the status color;
- `32/32` — white bold (14 pt), and in the "ring empty" and Depleted states — Orange or Red;
- `[07]` — light; the hints `RMB` / `LOAD` — on the same line.

The bands are visible above the block, under it, and at the sides.

### 14.4 Verification in PIE
- **Battery.** At 98 % and 72 % the upper boundary sits under the rim.
- **Honeycomb.** Three states verified: `32/32 [06]` with the active band's frame, Attack `14/32` (the band is thinner, with a glow), and `0/32` (an orange frame and `RMB`).
- **Build.** No warnings.
