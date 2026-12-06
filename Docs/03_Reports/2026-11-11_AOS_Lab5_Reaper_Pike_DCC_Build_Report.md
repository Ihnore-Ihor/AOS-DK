# AOS_Lab5 — SK_OOMReaper + SM_WPN_SigkillPike: DCC Build & Verification (2026-11-11)

Engine UE 5.7.4 · DCC 3ds Max 2027 · 1 UU = 1 cm · Z-up · authored scale 1.0 · forward = +X (Max), L = Max +Y = UE left.

## Pipeline (all re-runnable)

| Step | File |
|---|---|
| Max build + .max save + FBX | `Tools/max_build_SM_WPN_SigkillPike.py`, `Tools/max_build_SK_OOMReaper.py` |
| Rig / socket data for UE | `Tools/SK_OOMReaper_rig.json`, `Tools/SM_WPN_SigkillPike_spec.json` |
| UE import (legacy FBX importer) + sockets + verify | `Tools/ue_import_lab5_reaper_assets.py` (`LAB5_MODE` = import / verify / all) |
| Scenes | `SourceArt/Enemies/SK_OOMReaper.max`, `SourceArt/Enemies/SM_WPN_SigkillPike.max` |
| FBX | `Content/AOS_DK_Game/Enemies/Reaper/SK_OOMReaper.fbx`, `.../SM_WPN_SigkillPike.fbx` |
| UE assets | `/Game/AOS_DK_Game/Enemies/Reaper/Meshes/`: `SK_OOMReaper`, `SKEL_OOMReaper`, `PA_OOMReaper`, `SM_WPN_SigkillPike` |

Run: `ns={}; exec(open(r"<proj>\Tools\max_build_*.py", encoding="utf-8").read(), ns)` (add `RPR_EXPORT`/`PIKE_EXPORT` = False for build only).
Import: `g={"LAB5_MODE":"all"}; exec(open(<proj>/Tools/ue_import_lab5_reaper_assets.py).read(), g); result=g["result"]`.
The importer sets `Interchange.FeatureFlags.Import.FBX 0` for the task only (UCX hulls survive) and restores the cvar.

## SK_OOMReaper — results

| Check | Target | Measured |
|---|---|---|
| Length × width × height (stance) | 420 × 280 × 180 | 420.0 × 279.5 × 180.0 (UE bounds) |
| Bones | 36 | 36, none missing/extra, parents match the rig (max error 0.0 cm) |
| Bind pose | main axes world-aligned | Root/Body/Mast/Arm/Jaw/Tail_Drum rotation = identity in UE |
| Skinning | rigid, 1 influence/vertex | 0 vertices with ≠ 1 weight (Max); every bone with geometry moves its own vertices |
| Triangles / vertices / parts | ≤ 45 000 LOD0 | 20 016 tris, 10 504 verts, 248 parts |
| UV | UV0 non-overlapping, UV1 copy | 0 overlapping faces |
| Material slots | 4 fixed order | `MS_CastMetal`, `MS_RubberSeal`, `MS_HazardPaint`, `MS_StatusEmissive` |
| Sockets (9) | Weapon_Dorsal, UI_Health, Decoy_Launcher + 6 feet | all present; world positions match the rig |

Bones: `Root_Bone > Body_Bone > {Mast_Yaw > Mast_Pitch > Mast_Head; Arm_Yaw > Arm_Pitch1 > Arm_Pitch2 > Arm_Wrist; Jaw_L; Jaw_R; Tail_Drum; Leg_<L|R><1|2|3>_{Coxa>Femur>Tibia>Foot}}`.
Legs: +X along the segment, Z up in the leg's vertical plane (coxa yaw = local Z), Y = leg-plane normal (femur/tibia pitch = local Y).

## SM_WPN_SigkillPike — results

| Check | Target | Measured |
|---|---|---|
| Overall length / head width / height | 288 / 30 / 22 | 287.97 / 29.89 / 24.0 (conduit clips add 2 cm below; head = 22) |
| Mount collar / grip section | Ø12 / Ø8 | Ø12 rims; grip = 8 × 8 flats (clamp flats 2 cm deep); shaft Ø9 |
| UCX hulls | 4, ≤ 32 verts, no complex-as-simple | 4 convex elements; 24 / 8 / 8 / 8 verts (source); trace flag = *Use Simple As Complex* per spec §2.2.4 |
| Sockets | Mount_Base, Arc_Tip_L/R, Strike_Trace_Start/End | all 5 present; trace segment X 170 → 262 |
| Material slots | 3 | `MS_HardenedAlloy`, `MS_PowerCoil`, `MS_AccentEmissive` |
| Triangles | ≤ 6 000 | 4 764 |

UCX: `_00` collar prism (butt + collar + capacitor), `_01` tapered shaft box (shaft, brackets, coil, insulator collar), `_02`/`_03` prong boxes. ~92 % of render vertices lie inside the hull union (the rest is hoses, clips, coil windows).

## Deviations from the spec text (task brief won)

1. Names: `SK_OOMReaper` (spec: `SK_Enemy_OOMReaper`), bone/socket names from the brief (`Root_Bone`, `Leg_L1_Coxa`, `SOCKET_Weapon_Dorsal`, …).
2. Envelope 4.2 × 2.8 × 1.8 m (spec: 3.8 m leg span, 2.65 m mast). Leg segments rescaled: femur ≈ 75, tibia ≈ 140 cm. **C++ IK constants (110 / 140) and capsule (R120/HH135) must follow these numbers.**
3. The brief's chain has 33 bones; 3 extra bones reach 36: `Jaw_L_Bone`, `Jaw_R_Bone` (from the spec) and `Tail_Drum_Bone` (new, spins the OOM drum). The spec's `arm_turret`/`arm_wrist_roll` split is replaced by the brief's `Arm_Yaw`/`Arm_Wrist` pair.
4. The dorsal arm sits on the left of the back (Y +42) so the stowed arm clears the centre mast. The wrist clamp grips the pike's 8 × 8 grip section between the Ø12 collar rims.
5. `SOCKET_Weapon_Dorsal` is on `Arm_Wrist_Bone` (spec: wrist_roll). Spec sockets not in the brief (`SOCKET_Sensor`, `SOCKET_FX_Core`, `SOCKET_Decoy_L/R`) are not authored.
6. Mast-base boot and arm conduits are rigid (1 influence), not blended as in spec §2.1.6.
7. Assets are imported into `Enemies/Reaper/Meshes/` (spec §3.3 layout); FBX sources stay in `Enemies/Reaper/`.

## Open items

- Material instances (`MI_RPR_*`, `MI_WPN_*`), LOD1–3 generation and a Physics Asset tune-up (capsules on legs) are not done; `PA_OOMReaper` is the auto-generated asset.
- KConvexElem vertex data is not readable from UE Python; per-hull vertex counts were verified at source (Max) and the convex-element count in UE.
- Preview: `Claude outputs/SK_OOMReaper_preview.png`.
