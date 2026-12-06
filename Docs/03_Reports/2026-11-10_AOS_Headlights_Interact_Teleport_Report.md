# AOS-DK: headlight glare, [F] reticle interaction and rapid-test transit layout (2026-11-10)

UE 5.7.4. C++ built with UBT (`Saved/GlareInteractBuild.bat`, Result: Succeeded). Level saved. Backups of every touched source are in `Saved/ClaudeBackup_F_interact/` and `Saved/ClaudeBackup_align/`.

## 1. Headlight whiteout

### Measurements
I ran a PIE probe (`Saved/ClaudeExport/optics_probe.py`). It pins the Shell, waits for eye adaptation, takes a `shot`, and measures the luminance stats. I also used `ShowFlag.VisualizeHDR` to read the actual exposure.

| Case (headlights on, horizontal) | Clipped px (>0.9) before | After |
|-|-|-|
| Open water 30 / 90 / 250 m | 0 % | 0 % |
| Server room R5, wall 1 m | 34 % | 0 % |
| R5, wall 2 / 4 / 8 m | 35 / 0 / 0 % (white discs) | 0 % (p95 0.64–0.72) |
| C-01 SomaLock, 4 m | 15 % | 0 % (p95 0.61) |

- **Open water never clipped.** The whiteout only happens when a surface is in front of the lamps. In Tower A that is almost always a horizontal view: walls, doors and the lock.
- **Marine snow:** the Henyey-Greenstein convention is correct (`ct = dot(propagation, to-eye)`). The lamps sit next to the camera, so flakes in the beam are back-scattered (phase ≈ 0.005). Turning the snow off made no difference.
- **Volumetric fog:** g = 0.75. The backscatter toward the camera is small. Turning volumetric fog off made no difference. Lamp volumetric scattering 0.5 vs 1.4 also made no difference.
- **Auto-exposure was not clamped.** Raising Max EV from 6 to 14 changed nothing. Scaling the lamps to 5 % also changed almost nothing, because the AE compensated.
- **VisualizeHDR at R5:** the wall in ambient light sits at about EV −3, and the beam spot at about EV +9 to +10. That is a bimodal histogram spanning about 12 stops. The histogram metering (10–90 %, bias +1) averaged it and exposed at EV 1.6, which put the beam spot about 7 stops over: two white discs.

### Root cause
Two things combine:
- **Inverse-square near field.** With 5200 lm lamps 0.5–4 m from a surface, illuminance grows as 1/d² while the rest of the frame stays at the aphotic ambient.
- **Metering on black water.** The underwater auto-exposure metered on the dark water (Low 10 %, bias +1), not on the lit subject.

The hard 13°/27° cone made it worse by turning the hot spot into a sharp-edged disc.

### Fix
- **`AShellPawn`: proximity auto-dimming** (like an ROV lamp auto-iris).
  - Two 30 Hz sphere probes (R 30 cm, Visibility channel) run along the beam axes.
  - Lamp power = clamp((d / `BeamFullPowerDistance` 12 m)², `MinBeamDimming` 0.05, 1). This keeps the illuminance on the surface the beams hit constant inside 12 m.
  - The level is smoothed in log space (`BeamDimmingSpeed` 5). Measured lamp output: 260 lm at a wall 1–2 m away, 484 lm at 4 m, 2134 lm at 8 m, 5200 lm in open water.
- **Beam profile:** inner 6°, outer 36°, source radius 6 cm. This gives a soft flood without a hard disc edge and lights more of the room for navigation.
- **`AOSOceanDepthController`: underwater metering.**
  - `ExposureLowPercentUnderwater` = 60 and `ExposureHighPercentUnderwater` = 98, so the AE meters the lit subject, not the empty black water.
  - `ExposureBiasUnderwater` = 0.5 (was the engine default +1).
  - These are applied together with the existing Min/Max EV. Open-water brightness is unchanged (mean 0.034 vs 0.035).
- **Unchanged:** fog, marine snow, lamp intensity in open water and volumetric scattering. Their role was ruled out by the measurements.

## 2. [F] reticle interaction

- **`IInteractable` gets a new function:** `GetInteractPrompt(Instigator, OutAction, bOutAvailable)` (BlueprintNativeEvent; an empty action falls back to "INTERACT").
- **`AShellPawn` interaction focus (30 Hz, `InteractRange` 800 cm).** Nearest candidate wins:
  1. A Visibility line trace from the camera. Walls occlude; terminals and docks that block Visibility are direct hits.
  2. A WorldDynamic object sweep (R 25 cm) up to the occluder, which finds the pickup focus spheres. These spheres block no trace channel, so they never steal the drone aim.
  3. A fallback to the controller's overlap interactable (dock / disembark).
- **[F]:** `HandleInteract` re-queries the focus on the press, calls `Execute_Interact(Focus, Shell)`, and otherwise falls back to `PC->TryInteract()`.
- **`AAOSPickupBase`:** now implements `IInteractable`, and the overlap auto-collect is removed.
  - `Interact` calls `TryCollect`, which plays the chime and VFX, applies the delta and destroys the actor (unchanged).
  - New virtuals: `CanApplyPickup` and `GetSalvageLabel`.
  - Energy cell: "SALVAGE ENERGY (+25%)". Torpedo canister: "SALVAGE AMMO (+32)". Either one shows "FULL" when it cannot be applied.
- **`ShellDock`:** prompts "DISEMBARK" / "BOARD SHELL".
- **HUD (`UAOSHudCrosshair`, `PlayerSubmarineHUDWidget::TickAim`):**
  - The prompt is drawn under the reticle as `[F] <ACTION>`: bold SpaceMono 12, outlined, Dracula Cyan `#8BE9FD`. The brackets get a cyan tint and do not glide.
  - `[F] FULL` is drawn in Foreground at alpha 0.4.
  - An enemy lock keeps Pink: the brackets glide apart, show "LOCK n M", and a new 56×3 health bar (`GetHealthFraction`) appears. A lock suppresses the prompt, so the two never mix.

PIE (`Tools/pie_test_interact.py`, a real `IA_Interact` press via Enhanced Input injection): **8/8 pass.**
- Energy cell at core 60 %: prompt shown, then 85 % and the actor is gone.
- Core 100 %: `FULL`, the press is refused, and the cell stays.
- Torpedo canister, reserve 224/224: `FULL`. With reserve capacity +2 rings: `SALVAGE AMMO (+32)`, then the reserve goes to 256 and the actor is gone.
- Shell parked inside a cell's sphere for 1.5 s with no press: not collected.

### 2a. Legacy top-left typing hint: on foot only (follow-up)

The widget is `W_InteractHint` ("> RUN CONTEXT_INTERACT.EXE [F]", typed in at the top left). `BP_AdminPlayerController` (`HintWidgetClass`) drives it through `ShowHint` / `OnHintStateChanged`. `BP_Dock` and `W_DockHint` also reference it, but nothing uses them, and they are not in the level.

**Fix (`AAdminPlayerController`):**
- New `IsOnFoot()` (BlueprintPure): true only while the possessed pawn is an `AAdminCharacter`.
- `ShowHint()` is the single choke point; C++ focus changes, Blueprints and the dock flow all go through it. When the player is not on foot, it calls `SuppressHint()` instead, which erases the hint (`OnHintStateChanged(false)`) and sets the widget to Collapsed.
- `OnPossess` suppresses the hint when the player boards the Shell. Back on foot, it restores the widget to its initial Hidden state and re-shows it if something is still in focus.
- The controller's interactable tracking is unchanged; the Shell's reticle focus still uses it as a fallback.

PIE (`Tools/pie_test_hint_filter.py`): **4/4 pass.**
- On foot at the dock: the hint is rendered (HitTestInvisible).
- In the Shell at the berth: the hint is collapsed.
- An explicit `ShowHint()` call while in the Shell: still collapsed.
- Back on foot: rendered again.

## 3. Transit stations

- **`EAOSTransitDirection::Forward` (new, horizontal):** the mouth faces −X and the shaft runs along +X. The frame is level. The ExitPoint faces out of the mouth, so the Shell leaves pushed outward at 500 cm/s.
- **`deploy_teleport_stations.py` auto-orients from the level:**
  - **A:** 22 m ahead of the parked `BP_Shell`, along its heading. Lens at (−1000, −1380, −450), yaw −90. The frame rim breaks the surface. Trigger half-width 450, so the trigger reaches the waterline.
  - **B:** on the `PRT_SomaLock_Main` lens axis, mouth facing the lock. Lens at (−57002, 22200, −9150), yaw 180. The exit point is 8.7 m from the lock's entry face.
  - **Verify:** links work both ways. Exit, coast and approach sweeps are clear. The frame and shaft overlap no level geometry. The controls hit the frame and the shaft seal. The rim is in the start view (0.2° off the view axis, line of sight clear). The trigger face is 7.9 m from the Shell's nose. The sweeps now ignore character-only BlockingVolumes and the parked Shell.
- **PIE (`Tools/pie_test_teleport_rapid.py`)** flies the Shell with injected pilot input (W, yaw/pitch, ballast). It has to dive under the pier slab (Floor2) just ahead of the berth.
  - Station A intake starts **2.53 s** after throttle-up. The test spends about 0.6 s on a yaw-calibration flick first, so about **3.1 s** from possession.
  - Arrival at B 4.51 s after throttle-up: 4.1 m from the lock face, within 6 cm of its axis, facing it.
  - B→A also works: the Shell arrives facing the berth.

### 3a. Shaft ↔ gate opening (final, supersedes the lens-axis alignment)

**Measured on the assets** (frame-local cm):
- The gate's physical opening is the round tunnel **bore**: 64 radial traces against the frame collision at X −300 / 0 / 200 / 380 give centre (Y 0.0, Z 0.0) and clear radius 410.9; complex traces agree (≈408).
- The exit face is at X 420.
- The shaft's outer wall is R 370 (inner R 330).
- The navigable lens is the inscribed circle of the bore minus the jammed leaf. It is the circle at Y +162, R 248, and it is NOT the opening the player sees.

**Defect:**
- The tube had been centred on the lens: frame-local (420, **162**, 0). Its axis was 162 cm off the centre of the round hole, so from the mouth side it visibly missed the passage.
- The horns of the opening, between the tube and the leaf, showed open water.
- A ring gap (R 370 against the bore's R 410) was also left.

**Fix:**
- **C++ (`AAOSTeleportStation`), new layout properties:**
  - `FrameBoreCenter` (frame-mesh Y/Z of the bore; 0, 0).
  - `FrameBoreRadius` (410).
  - `ShaftOuterRadius` (370).
- **C++ `ApplyLayout`:**
  - places the shaft at `A·FrameBackFace + AxisQ·(BoreCenter − LensOffset)` with the frame's rotation;
  - scales the shaft radially by `FrameBoreRadius / ShaftOuterRadius`, so its outer wall meets the bore edge flush;
  - keeps the actor origin, trigger, exit and intake on the lens axis (the Shell's traversal path).
- **`deploy_teleport_stations.py`:**
  - **Measures** the bore (`measure_bore`), the tube outer radius (`measure_shaft_outer`) and the exit face (`measure_exit_face`, flange-ring traces) and writes them onto each station. No offsets are hard-coded.
  - `check_alignment` now verifies:
    - the shaft axis is on the bore centre with zero tilt;
    - the mouth is flush;
    - the outer wall equals the bore radius;
    - the inner wall is concentric with the bore at three depths and eight angles;
    - the bore-axis and lens-axis traces reach the end seal;
    - a fat probe down the bore axis and a Shell-sized probe (R 141) down the lens axis touch nothing.

**Result (A and B identical, level saved):**

| Component | Relative to | Location (cm) | Rotation P/Y/R | Scale |
|-|-|-|-|-|
| ShaftMesh | Frame | (420.0, 0.0, 0.0) = bore centre on the exit face | 0/0/0 | (1, 1.1105, 1.1105) |
| ShaftMesh | Actor | (420.0, −162.0, 0.0) | 0/0/0 | (1, 1.1105, 1.1105) |
| PortalFrame | Actor | (0.0, −162.0, 0.0) | 0/0/0 | 1 |

- **Fit at the mouth:** mouth gap 0.0 cm. Tube outer radius at the mouth 410.9, equal to the bore. Inner radius 366.5 about the bore axis at every sample.
- **Bore-axis trace** (through the visible opening): the first hit is the ShaftMesh end seal at X 2818. Nothing clips.
- **Lens-axis trace:** also reaches the seal at X 2818.
- **Probes:** the R 336 probe down the bore axis and the R 141 Shell probe down the lens axis hit nothing.
- **Viewport check:** the tube now fills the round opening concentrically, and no water is visible around it.
- All other verify checks pass.

## Notes / open items
- `Tools/pie_test_teleport.py` (Lab 4) still has the old vertical-station coordinates hard-coded. Use `pie_test_teleport_rapid.py` instead.
- When a pilot first takes the helm, the Shell settles below the surface. Flying full-throttle out of the berth while it sinks pitches the nose down. This is existing flight-model behaviour and was not changed.
- With pitch −20° at the SomaLock, the bright light-blue sea area outside the cluster is still bright (present with the headlights off too). It is not headlight related.
- `BP_Dock` and `W_DockHint` are unreferenced legacy assets. They are not touched.
- The unsaved deletion of `Map_Border` that was in the editor was saved, at the user's request.
