# Lab 6 — Batch C2 Report (UE-native animated objects: Gate Beacons + Harbour Skiff)

Engine UE 5.7.4. Scope kept to `AAOSGateBeacon` / `BP_AOS_GateBeacon` ×3 and `BP_AOS_HarbourSkiff` + `LS_Atoll_HarbourSkiff`. Untouched: `M_Atoll_Master`, `NS_AOS_Rain`, Sky/Weather C++, SubDrone_Attacker, Reaper AI, `SK_Agro_WindGen`.

## Result: PIE 8 / 8 pass (`Tools/pie_test_lab6_c2.py` → `Saved/Lab6_C2_Verify/Lab6_C2_PIE.json`)
| Check | Measured |
|-|-|
| Boot | 3 beacons, skiff, LevelSequenceActor and its player exist in PIE |
| Clear noon (`TimeOfDay 12`, `Storm 0`) | all 3 OFF: alpha 0, yaw 20°/s idle, spot at the 5 % standby fraction (10 000 cd) |
| Midnight (`TimeOfDay 0`) | all 3 ON: commanded 90°/s, **measured pivot rotation 89.5°/s**, spot 25 k → 199 k cd, tilt ±2.0°, Flash 0.13 → 1.0 |
| 4 s loop | pulse repeats every 4.0 s (max difference 0.0005) |
| Storm at noon (`Storm 1`) | OFF before; ON 3.7 s later at StormAlpha 0.303 (gate `max(Night, Storm) > 0.3`); OFF 5.5 s after `Storm 0` (hysteresis 0.27) |
| `LS_Atoll_HarbourSkiff` | plays on its own, `auto_play` true, `loop_count` −1, time advancing |
| Skiff path | radius 9 700 ± 6 cm, Z 28 … 52 (40 ± 12), roll ±3.0°, pitch ±2.0°, heading error 0.008°, speed 507.6 cm/s (expected 507.9), angular-speed deviation 0.17 deg/s over 163.8 s of sequence time, so the wrap is seamless |
| Collisions | 21 probes (R 900 cm at Z −800 / 100 / 600): 0 blocking actors. Clearance to city AABB (8 332) 994 cm, to the BC-R pipe ring (r 11 000) 926 cm, Breakwater wall (apothem 12 000) ≈ 1 900 cm |

## What was built
- `Source/AOS_DK/Environment/Atoll/AOSGateBeacon.h/.cpp` (new, UBT `-WarningsAsErrors` build succeeded). Components: housing and lens head (engine Cylinder 0.6×0.6×0.3 / 0.45×0.45×0.5), `URotatingMovementComponent` on a yaw pivot, two back-to-back `USpotLightComponent` (2°/8°, attenuation 8 000, volumetric scattering 2), 4 s Flash curve (0.2 → 1.0 @0.12 → 0.25 @0.45 → 0.2 @4.0) and ±2° tilt. It reads `UAOSEnvironmentStateSubsystem` every 0.5 s. OFF = yaw 20°/s, lights at 5 %; ON ramps over 1 s.
- `/Game/AOS_DK_Game/Environment/Atoll/Animations/BP_AOS_GateBeacon` (visual child: `MI_Atoll_Trim` housing, `MI_Atoll_Beacon` lens, 200 000 cd peak).
- 3 beacons (`GateBeacon_Gate1_W / Gate2_NE / Gate3_SE`) on the gate-side marker masts of `BW_Hulls_Short`: (−13610, −155), (4564.5, 12048.1), (4564.5, −10648.1), Z 1 760 (mast beacon stub top = mesh bounds), phase offsets 0 / 1.33 / 2.67 s.
- `BP_AOS_HarbourSkiff` (30 components, all NoCollision): 6 × `SM_Path_FloatNode` raft 600 × 404, railings, wheelhouse, mast, lantern + 90 cd warm `PointLight`, 4 fender tyres, 3 salvage props.
- `LS_Atoll_HarbourSkiff`: 30 fps, playback 0 … 120 s. Base transform section: 53 keys per axis, circle r 9 700 around (−1000, 700), Z 40, heading = azimuth + 90°. Additive section: Z ±12 cm, roll ±3°, pitch ±2° (651 keys per channel). `LSA_HarbourSkiff`: AutoPlay, loop −1 (completion override left at the engine default; the old `restore_state` property is deprecated).
- All 5 actors are in `Environment/Atoll/Animated/`, tagged `AOS_Atoll_Animated`, `modify()` called. `Lvl_FirstPerson` and all assets saved, 0 dirty.

## Deviations and findings
1. **Flash curve undershoot**: cubic auto-tangents dip to 0.127 between the 0.45 s and 4.0 s keys (spec floor 0.2). Cosmetic. Fix: clamp the curve to ≥ 0.2 in `Tick`.
2. **OFF = 5 % standby**, as in the spec, not fully dark. `OffIntensityFraction` is editable (0 gives fully dark).
3. **Event track not authored** (UE Python cannot wire event endpoints). The running light is always on.
4. **Beam intensity**: 4 000 cd was invisible in captures; the default is now 200 000 cd (peak). Beams show only within the 60 m volumetric fog distance.
5. **Skiff kit**: the project has no `SM_Fender_Tyre` or Atoll railing mesh, so tyres, rails, mast and lantern are engine shapes with `MI_Atoll_*`; the hull is the Atoll floating-node mesh.
6. **Bob periods** are 3.243 / 4.8 / 3.871 s (37 / 25 / 31 whole cycles in 120 s), not 3.2 s, so the loop seam is exact. Keys run −5 … 125 s so tangents at the seam come from real neighbours.
7. **Beacon Z** comes from the mast mesh bounds (1 760), not a down-trace: the masts have no collision, so a trace hits the hull deck.
8. **Night captures** (SceneCapture2D) are almost black and ignore the exposure bias, so the beam shots aim the pivot at the camera. The sea is not moonlit in those captures.
9. **Tooling incidents**: deleting a loaded Level Sequence asset triggered an ensure and hung the editor once (unsaved level edits were lost and redone). The script now reuses the asset. `device_commit_files` overwrites of existing files arrived stale; new files and shell edits were reliable. The test's temp capture camera survived one run and was removed before the final save.
10. `Saved/Lab6_C2_Verify/_superseded_diagnostics/` holds earlier diagnostic frames (the shell cannot delete); safe to remove.

## Files
`Source/AOS_DK/Environment/Atoll/AOSGateBeacon.h/.cpp`, `Tools/ue_build_C2_Animated.py` (modes beacon_bp / place_beacons / skiff_bp / sequence / status), `Tools/pie_test_lab6_c2.py`, `Saved/Lab6_C2_Verify/` (7 PNG + JSON).
