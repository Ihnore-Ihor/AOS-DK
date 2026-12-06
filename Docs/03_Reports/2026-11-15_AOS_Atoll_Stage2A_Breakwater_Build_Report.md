# AOS_DK — Pontoon Atoll Stage 2A: Outer Damping Breakwater Ring (BW) build report (2026-11-15)

Scope: 3ds Max modelling, FBX import and level placement only. No C++, no water material edits, no UBT (wave mask and Niagara curtains = Part 2B).

Scripts: `Tools/max_build_Breakwater_Kit.py` (build, export, headless self-test), `Tools/ue_build_Breakwater.py` (modes: materials, import, author, place, verify, capture, save). Spec: `Tools/Breakwater_Kit_spec.json`. Output: `Saved/Breakwater_Verify/` (14 PNG, `breakwater_verify.json`). Source: `SourceArt/Atoll/Breakwater_Kit.max`. FBX + uassets: `Content/AOS_DK_Game/Environment/Atoll/Breakwater/`.

## Live anchor (measured in Lvl_FirstPerson)
- Ring centre C = (-1000, 700, 0) (ChargingZone_Dock; hex-grid origin / berth is (-1000, 820)). Bible S (-60000, 0) is not used.
- 28 city actors; farthest city AABB corner from C: 8 332 cm. TP_Station_A AABB corner: 5 127 cm.
- `KikutakeSlab_Tiles` top traced at Z -18 000 under all 12 anchors. Ocean actor Z = 40 (meshes keep the Bible marks: keel -1 400, deck +1 200).
- Tower A-3 hull, Cluster C-01 and the Reaper Arena sit 208–266 m from the nearest mooring line in the live level, so all 12 anchors use r 24 000 (the Bible shortening of L02 / L03 to r 20 000 is not needed).

## Kit (6 meshes, closed solids, 0 open edges, UE-local: +X along the side, +Y seaward)
| Asset | Size X × Y × Z | Tris | UCX (max verts) | Notes |
|-|-|-|-|-|
| `SM_BW_Node` | 1 680 × 1 600 × 2 960 | 1 472 | 1 (32) | 16-sided caisson -1 400 .. +1 200, fender collar, bollards, chain stopper, fairlead block at Z -600 on +X, beacon to +1 560 |
| `SM_BW_Hull_A` | 4 800 × 1 400 × 3 060 | 5 036 | 3 (12) | hull -1 400 .. +1 200, 2 open hatches 600 × 600 with compressor bays, 2 TLCD U-tubes, air mains, bulwark, beacon |
| `SM_BW_Hull_Short` | 1 600 × 1 400 × 3 160 | 3 400 | 3 (12) | 1 hatch, 2 TLCD U-tubes, 2 gate marker masts |
| `SM_BW_PorousCurtain` | 1 600 × 140 × 2 800 | 836 | 1 (8) | Jarlan module -1 400 .. -4 200, 13 slats, porosity 25 %, concrete ballast beam |
| `SM_Taylor_Pipe` (M-16) | 100 × 1 000 × 50 | 712 | 1 (8) | HDPE pipe on 2 concrete saddles, 10 nozzles, pivot = pipe axis centre, axis Y |
| `SM_Mooring_Link` | 377 × 61 × 61 | 576 | 1 (16) | 343.75 segment of 4 links (bar 18); 64 segments = one line |

Import: legacy FBX importer (`Interchange.FeatureFlags.Import.FBX 0`, restored to 1), all 10 UCX hulls survived, bounds error ≤ 0.004 cm, Nanite on, `CTF_USE_DEFAULT`. Nanite fallback set to the full source mesh (relative error 0): the default auto fallback cut `SM_BW_Hull_A` to 960 triangles and turned the hatch lids into wedges in SceneCapture shots.

Materials: existing `MI_Atoll_*` instances of `M_Atoll_Master` (Corten, Deck, Trim, Pipe, Tin, Hazard, Fender, Yellow, Chassis, Stair, Status, Beacon) + 5 new: `MI_Atoll_Fouled`, `MI_Atoll_Concrete`, `MI_Atoll_HDPE`, `MI_Atoll_Sled`, `MI_Atoll_Chain`.

## Placement (23 actors, tag `AOS_Atoll_Breakwater`, folder `Environment/Atoll/Breakwater/`)
12-gon, apothem 12 000, vertex radius 12 423, side 6 431. Root Static before the ISM is attached; ISM Static, `BlockAll`.
| Actor | Instances | Where |
|-|-|-|
| `Perimeter/BW_Nodes` | 12 | vertices, azimuth 15° + 30°·k |
| `Perimeter/BW_Hulls_A` | 9 | side centres except the gates |
| `Perimeter/BW_Hulls_Short` | 6 | ±1 600 either side of each gate |
| `Perimeter/BW_PorousCurtains` | 33 | 3 per full hull, 1 per short hull |
| `TaylorPipes/BW_TaylorPipes_Gates` | 6 | 2 per gate, Z -1 800, 120 seaward of the curtain plane |
| `TaylorPipes/BW_TaylorPipes_RingBCR` | 70 | 70-gon r 11 000, Z -800 |
| `Mooring/BW_Mooring_Surface` / `_Deep` | 144 / 624 | 12 catenary lines, split at Z -4 500 |
| `ExclusionVolumes/EV_BW_Hold_A_01..09`, `_S_01..06` | 15 | 4 400 (1 300) × 1 200 × 2 300, Z -1 200 .. +1 100, ADD list = [WaterBodyOcean] |

Gates: azimuths 180°, 60°, 300°; mid points (-13000, 700), (5000, 11092), (5000, -9692). Mooring: fairlead at node +880 (r 13 303), Z -600; anchor r 24 000, Z -18 000; straight 20 425, chain 21 446 (5 % slack), monotonic descent.

## Verification: 27 / 27 checks pass
- Gate clear width traced 1 600.0 at Z +6, -700 and -3 000 on all 3 gates.
- Shell-1 sail-out: sphere R245 and Shell box 660 × 280 × 354 from r 9 000 to 17 000 at Z +6 / -400 / -1 200: 0 hits on all 3 gates. Widest passing sphere: R 781.
- Harbour ring r 9 300 open all round (72 sphere chords). Narrowest free harbour between the city AABB and the BC-R pipe ring: 2 618 cm.
- Dive: sphere R245 at Z -4 700 and -6 000 passes under all 12 sides and 12 nodes: 0 hits. Control: Z -3 000 stopped by the curtains, Z -300 by the hulls on all 9 closed sides.
- Overlap: oriented bounding boxes of all 142 node / hull / curtain / pipe instances against every non-breakwater actor (WorldStatic, WorldDynamic, Pawn, PhysicsBody): 0. Chains: sphere R40 along all 12 lines: 0 hits.
- Clearances (wall / mooring lines, cm): city 3 102 / 4 982; TP_Station_A 6 280 / 8 182; LARS_DockArm 8 718 / 10 761; Tower A-3 31 066 / 20 808; Cluster C-01 35 790 / 26 627; Reaper Arena 32 006 / 22 890.
- Dock / teleport actors unmoved, city still 28 actors. Level saved (29 external packages), 0 dirty after.

## Deviations and findings
1. **Exclusion volumes do not cut the ocean surface in 5.7.4.** Test: a lit cube 190 cm under water inside a `WaterBodyExclusionVolume` (ADD list = ocean) renders pixel-identical with and without the volume. The visible compressor bay therefore has a sealed floor at Z +560 and the hull is solid below it (Bible: hold floor -1 000). The 15 volumes are placed per Bible 2.6 and only affect queries / buoyancy / underwater PP inside the hulls.
2. `SM_BW_PorousCurtain` is a 1 600 module, not a 4 800 mesh with a scaled short variant.
3. Gate pipes sit 120 cm seaward of the curtain plane; on the Bible line their 200 cm extensions would run through the curtain ends.
4. A Shell at Z -555 .. -1 045 inside the harbour meets the BC-R pipe ring (Z -800, r 11 000). It passes over it at the surface and under it when diving, as the Bible layout implies.
5. `FallRecovery_X0_Y2` (query-only character trigger, Z -300 .. -20) reaches about 210 cm into the bounding box of the node at azimuth 135°. No collision; left as is.
6. The ocean swell is still unmasked at the wall (several metres in the captures) until Part 2B.
7. No anchor block mesh: the last chain segments lie on the slab top. Data Layers are not assigned; the actors copy the city's `is_spatially_loaded` flag.
8. `Atoll_Kit.max` was open in Max with the save flag set. Its state was copied to `SourceArt/Atoll/Atoll_Kit_unsaved_state_2026-11-15.max` (same size as the saved file) before the scene was replaced; `Atoll_Kit.max` itself was not written.

## Inputs for Part 2B
Mask centre (-1000, 700); R_calm 11 200 / R_full 15 200 keep their Bible meaning around that centre; ring foam radius 11 000; gate azimuths 180° / 60° / 300°, half-angle 0.0667 rad; gate pipe lines at r 12 120, Z -1 800.
