# SK_LARS_RoboticArm — Hero Asset #1 Rig Spec (UE 5.7.4 / 3ds Max 2027)

**Asset:** `/Game/AOS_DK_Game/Environment/CustomHero/SK_LARS_RoboticArm` (+ `_Skeleton`, `M_LARS_SteelWorn`, `M_LARS_HydraulicChrome`, `M_LARS_HazardStripes`)
**Source:** `SourceArt/CustomHero/SK_LARS_RoboticArm.max` · FBX `Content/AOS_DK_Game/Environment/CustomHero/SK_LARS_RoboticArm.fbx`
**Rebuild:** `Tools/max_build_SK_LARS_RoboticArm.py` (Max, re-runnable) → writes `Tools/SK_LARS_RoboticArm_rig.json` → `Tools/ue_import_SK_LARS_RoboticArm.py` (UE import + sockets)

## Geometry
| Item | Value |
|---|---|
| Bind pose | Arm fully extended along +X, jaws closed |
| Bounds (UE) | X −178…1 505, Y ±152, Z 0…360 (16.83 m long) |
| Reach (yaw axis →) | capture centre 14.45 m · jaw tips 15.05 m |
| Mount collar | Ø250 plate + Ø216 ring, 24 bolts, hazard band |
| Boom / forearm | 620 / 520 pivot-to-pivot; box girders with flanges, ribs, hose runs |
| Gripper | Palm 224 wide; jaw pads at \|Y\| 104 → 208 clear for Shell-1 (200 wide); claw lips at \|Y\| 92 hook below the hull equator |
| Mesh | 195 chamfered parts → 14 814 verts / 28 852 tris (UE LOD0 27 907 render verts), 3 sections, Nanite on |
| UV0 (Max ch 1) | Flatten unwrap, 0 overlapping faces |

## Skeleton (12 bones, rigid skin: exactly 1 influence per vertex)
| Bone | Parent | UE bind pos (cm) | Drive axis |
|---|---|---|---|
| Root_Bone | — | 0, 0, 0 | static collar |
| Base_Yaw_Bone | Root | 0, 0, 60 | local Z (yaw) |
| Shoulder_Pitch_Bone | Base_Yaw | 50, 0, 250 | local Y (pitch) |
| Elbow_Pitch_Bone | Shoulder | 670, 0, 250 | local Y |
| Wrist_Pitch_Bone | Elbow | 1 190, 0, 250 | local Y |
| Wrist_Roll_Bone | Wrist_Pitch | 1 250, 0, 250 | local X (roll) — end-effector |
| Jaw_L_Bone | Wrist_Roll | 1 325, −132, 250 | local Z |
| Jaw_R_Bone | Wrist_Roll | 1 325, +132, 250 | local Z |
| Shoulder_Cyl_Barrel_Bone | Base_Yaw | 120, 0, 110 | Aim +X → Shoulder_Cyl_Rod_Bone |
| Shoulder_Cyl_Rod_Bone | Shoulder | 360, 0, 175 | Aim +X → Shoulder_Cyl_Barrel_Bone |
| Elbow_Cyl_Barrel_Bone | Shoulder | 390, 0, 324 | Aim +X → Elbow_Cyl_Rod_Bone |
| Elbow_Cyl_Rod_Bone | Elbow | 640, 0, 340 | Aim +X → Elbow_Cyl_Barrel_Bone |

All main joints have **identity rotation** in bind pose (world-aligned), so FK values map 1:1 to Rotator channels.

- **Verified signs (UE):** FRotator pitch + raises a link. Jaw_L opens with **−yaw** and Jaw_R with **+yaw**. With the wrist pointing down, Wrist_Roll ρ turns the payload by **+ρ** yaw (ρ = heading − mesh yaw − base yaw).
- **Pistons:** each pair is a barrel/rod telescope, driven by Aim after the FK solve (see Runtime).

**Estimated stroke-safe limits** (barrel/rod overlap ≥ 30 cm): Shoulder −12°…+55°, Elbow (fold down) ≈ −100°…+18°. Wrist pitch and roll are rotary actuators with no stroke limit.

## Sockets (mesh sockets, derived from geometry)
| Socket | Bone | Local loc | Local rot (R,P,Y) | Meaning |
|---|---|---|---|---|
| SOCKET_Submarine_Mount | Wrist_Roll_Bone | 195, 0, 0 | 0, 90, 0 | Shell-1 centre between the closed jaw pads: pad face + 100. Socket X = Shell forward, socket Z = Shell up (toward the palm), so Shell top / `SOCKET_LiftPoint` (0,0,+100) sits on the capture pad |
| SOCKET_Cable_Feed | Base_Yaw_Bone | −55, 0, 172 | 0, 90, 0 | Umbilical gland on the turret deck behind the shoulder, +X = cable exit |
| SOCKET_Hydraulic_Leak | Elbow_Cyl_Barrel_Bone | 211, 0, 0 | 0, 0, 0 | Rod-gland seal of the elbow cylinder, +X = spray along the rod |

## Runtime (2026-11-10)
- `ABP_LARS_RoboticArm`: parent `ULARSArmAnimInstance`, native proxy evaluation.
  - FK first, then the 4 piston Aims (minimal rotation from the bind cylinder axis to the trunnion↔eye line).
  - PIE: 0.00° axis / coaxial error, min overlap 35.9 cm.
- `ALARSDockArm` (`LARS_DockArm` in `Lvl_FirstPerson`) runs the hold / launch / recovery sequence with planar IK, and owns the cinematic `LaunchCam`.
- **Collision:** bone-attached blocking shapes on `ALARSDockArm`, not a Physics Asset:
  - collar cylinder;
  - turret + clevis boxes (Base_Yaw);
  - boom (Shoulder);
  - forearm + tail lever (Elbow);
  - 2 cylinder capsules (barrel bones);
  - gripper (Wrist_Roll) and jaws (Jaw_L/R).
  - All block Pawn. Structural parts also block PhysicsBody; gripper and jaws block Pawn only.
- Details: `03_Reports/2026-11-10_AOS_LARS_DockSequence_Report.md` (was `AOS_LARS_DockSequence_Report_2026-11-10.md` before the 2026-12-06 reorganisation).

## Open items
- Materials are imported placeholders (flat PBR colours). The hazard material should use object-space or position-based stripes, because the flatten UV charts are not stripe-aligned.
- No Physics Asset (Interchange generated none). Character collision is covered by the bone shapes; create one only if ragdoll / per-body physics is needed.
- A Control Rig asset (`CR_LARS_RoboticArm`) is not built. The procedural ABP covers FK + Aim + jaws; add a CR only if hand-keyed Sequencer shots are needed.
