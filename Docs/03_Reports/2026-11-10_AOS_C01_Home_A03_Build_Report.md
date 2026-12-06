# AOS-DK: Cluster C-01 `/home/a03` build report (2026-11-10)

Level: `Lvl_FirstPerson`. Engine: UE 5.7.4. Script: `Tools/setup_cluster_a03.py` (`C01_MODE` = assets / swap / build / verify / save / all). Verification dump: `Saved/C01_verify.json`.
**Result: PASS (0 fails, 0 context warnings). Level saved (119 external actor packages).**

## 1. Legacy style swap (mesh swapped in place)
The actor, its folder and its Outliner position are kept. The original mesh and transform are stored in the tags `AOS_LegacyMesh=` and `AOS_LegacyXform=`, so each swap can be reverted.

| Actor (old label) | Old | New | Fit |
|-|-|-|-|
| Stairs2 (Surface/Environment) | Castle_Stairs scjuQ | SM_Stairs_Concrete_Brutalist | yaw −90; rise detected along −Y; scale 1.233 / 1.539 / 2.051 |
| scfdy_tier_2 (Surface/Environment/Surface_Floor) | Castle_Stairs scfdy | SM_Stairs_Concrete_Brutalist | yaw 0; rise detected along +X; scale 1.438 / 2.075 / 1.105 |
| SM_vczkbbc_tier_2 (TowerA/1lvl_Peak/…/Decorative) | Brick_Ruin_Door_Arch | SM_Concrete_Arch_Brutalist | roll 90 (keeps the lying orientation of the old arch); scale 1.119 / 1.139 / 1.296 |

Each replacement fills the old world AABB exactly (0.0 cm error). The stair rise direction was found with top-down traces on the old flights. Remaining legacy meshes in the level: 0.

## 2. Topology
Origin B = `ANC_A3_home_a03` (−48 000, 22 000, −9 800), which matches §4.3. **Plan offset −3 000 X** (Z 0, so every floor stays at B + the §4.3 value). Reason: the legacy `TowerA_Wall` (a generated 16-gon tube with complex BlockAll collision, inner face at r ≈ 49 000, outer face at r ≈ 50 100) passes 3 km east of B. Without the offset it cut through R4, R5 and R6. With the offset the footprint (x −5 600…2 400, y −1 500…5 000 from B) is centred closer to the A-3 axis and keeps ≥ 500 cm from the outer face of the wall.

| Room | Path | Interior (cm) | Floor |
|-|-|-|-|
| A03_R1 | /home/a03/lobby | 2400 × 3200 × 1350 | B+0 |
| A03_R2 | /home/a03/capsules | 2000 × 2000 × 4500 | B+0 |
| A03_R3 | /home/a03/rec | 4000 × 2800 × 1350 | B+900 |
| A03_R4 | /var/a03/canteen | 1600 × 2400 × 900 (rotated 90°) | B+0 |
| A03_R5 | /sys/a03/node | 3200 × 2400 × 900 | B+3600 |
| A03_R6 | /sys/a03/dispatch | 2000 × 1200 × 600 | B+3600 |

Shells are 86 boxes from `SM_AOS_ShellBox` (a Nanite copy of SM_Cube with Use Simple As Complex). Walls and slabs are 100 thick and were produced by box subtraction (structure − air − pieces already placed), so the pieces do not overlap and no faces are coplanar. Material: the new `M_AOS_Concrete_BoxMap` (UV box-mapped in cluster-local cm from CPD 10–15, 1 UV = 200 cm, so scaled boxes do not stretch the texture), with three MIs: Wall, Floor, Ceiling. Collision: BlockAll, Static.

| Link | Kit | Clear, measured (spec) |
|-|-|-|
| Outside → R1 | SM_Breach_SomaLock, pivot B+(−2910, 38, 650), yaw 0; exit frame 10 cm proud of the inner wall face | lens Ø 496 (C1) |
| R1 → R2 D-M | SM_Concrete_Arch_Brutalist ×1.75 | 699 × 796 (600 × 600) |
| R1 → R4 K-1 | shell 870 × 640 + 3 I-beam ribs (SM_Steel_IBeam_600) | 810 × 609 (800 × 600) |
| R2 → R3 D-T, atrium floor 3 | SM_Bulkhead_Frame_Door ×(2.5, 6, 2.75) | 600 × 549 (500 × 500) |
| R2 → R4 D-S, secret | raw tunnel, 500 long | 318 × 314 (300 × 300) |
| R2 → R5 D-M, atrium floor 9, `/dev/door_a03_25` locked | arch ×1.75 | 699 × 791 (600 × 600) |
| R5 → R6 D-T, `/dev/door_a03_56` | I-beam portal frame on both wall faces (an arch or bulkhead does not fit under R6's 600 ceiling) | 517 × 509 (500 × 500) |

Portals carry tags: `AOS_Link`, `AOS_Opening`, `AOS_Class`, `AOS_DeviceID`, `AOS_LinkedRooms`, `AOS_Locked`/`AOS_State`.
Volumes: `AAOSRoomVolume` does not exist in Source, so each room has a TriggerBox (extent = interior) tagged `AOS_RoomVolume`, `AOS_RoomID=…`, `AOS_DirectoryPath=…`, `AOS_Cluster=C-01`.
Outliner: Rooms 86, Portals 19, Volumes 6.

## 3. Verification (WorldStatic object sweeps; the water query volumes are excluded because they overlap Pawn)
- Shell-1 box 400 × 200 × 200 **and** sphere R245, route Outside → SomaLock → R1 → R2 (rise to floor 9) → R5 → R6: **no hit on any leg**. SomaLock socket sweep Nav_In → Nav_Out (box and sphere): no hit.
- Additional links K-1, R2→R3 and D-S (box): no hit.
- Controls (all expected to hit, all hit): sphere R256 in the lens hits the SomaLock; a box offset into a pier hits the arch; a box through a solid wall hits the R1 east wall; a box above the lintel hits the D-T header; a box offset in K-1 hits a rib jamb.
- No room interior and no cluster actor overlaps foreign static geometry, TowerA_Wall included.

## 4. Open items
- **TowerA_Wall:** the cluster now sits entirely *outside* this legacy boundary, which blocks from the inside. For in-game access from the current play space, the boundary must be moved or removed (the Bible puts A-3 at r 528 m, ring R1; the macro BND containment is at r 1 500 m). Not changed, because it needs confirmation.
- Not built (outside the shell/portal scope): door leaves / `BP_AOS_HermeticDoor` (the openings are physically open; lock state is in tags only), SomaLock movable leaf, exits R6 → DispatchWindow, R4 → Collector and R3 → Tectonic_B, atrium galleries and 200 capsules, PH-A03 hatch, room lights (§4.3 light budget), props.
- The box-map material has not been reviewed visually (a viewport screenshot could not be captured from the bridge). The normal map is softened to 0.6 because the cube's tangent basis does not follow the box-map UVs.
