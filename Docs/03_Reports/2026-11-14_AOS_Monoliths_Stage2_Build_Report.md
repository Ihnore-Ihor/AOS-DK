# AOS-DK: Tower A Stage 2 — sector bed, Tower A-3 envelope, 24 monoliths — build report (2026-11-14)

Level: `Lvl_FirstPerson`. Engine: UE 5.7.4. DCC: 3ds Max 2027 (pymxs).
**Status: built, verified (43 / 43 checks, Spire A-0 regression 27 / 27) and saved.** Level went from 477 to 503 actors (+26).

Pipeline (same as Spire A-0): `Tools/max_build_Monoliths_Kit.py` (Max: model + UCX + FBX) → `Tools/Monoliths_Kit_spec.json` (mesh stats + assembly table) → `Tools/ue_build_Monoliths.py` (UE: `materials` / `import` / `place` / `verify` / `capture` / `save`). Max source scene: `SourceArt/Macro/Monoliths_Kit.max`. No geometry is generated in Unreal; UE only imports, instances and checks.

## 1. Kit: 5 meshes modelled in 3ds Max

All are single closed solids (0 open edges in Max; manifold and outward-wound in the offline check), chamfered, 1 unit = 1 cm. FBX + `.uasset` are in `Content/AOS_DK_Game/Environment/Macro/Monoliths/`. Every mesh: Nanite on, fallback relative error 1.0, UCX only (Use Simple Collision As Complex), DF resolution scale 2.0, box UVW 400. Import bounds error vs. spec: 0.0 cm on all five.

| Mesh | What it is | Tris | UCX | Pivot |
|-|-|-|-|-|
| `SM_SectorBed_Tile` | 24 000 × 24 000 × 2 000 bed plate: four 10 800 pads with a 7 200 coffer (200 deep), trenches 1 200 wide × 400 deep on a 12 000 grid | 204 | 21 | centre, bed level |
| `SM_TowerA3_Hull` | Tower A-3 envelope: podium, shaft, east bay, parapet roof, cavity around the C-01 room shells, two through-cuts | 804 | 28 | cluster origin B |
| `SM_Monolith_Square_Seg` | 8 000 × 8 000 × 10 000 shaft module, corner chamfers 400, reveal joints, two recessed panels per face, depth-ring recess | 348 | 1 | top centre |
| `SM_Monolith_Octagon_Seg` | AF 10 000 × 10 000 octagonal shaft module, same articulation | 700 | 1 | top centre |
| `SM_Monolith_Crown` | 6 000 × 6 000 × 17 200 crown: plinth, panelled shaft, cornice, two roof setbacks (−3 500 / −2 000 / −800) | 444 | 9 | bottom centre |

Material slots: `MS_Concrete` → `M_AOS_Concrete_BoxMap` (CPD 13–15 = 0.25 × component scale per axis, i.e. the same 800 cm tiles as Spire A-0), `MS_DepthRing` → `M_AOS_DepthRing`, `MS_DepthRing2` → `MI_AOS_DepthRing_Second`.

Depth ring: a chamfered recess 120 deep carries two flush strips of 120 cm. Strip 1 is centred 3 000 above the module base, strip 2 sits 240 above it. `M_AOS_DepthRing` (new, in the Monoliths folder) is driven by world Z alone, so it needs no per-instance data: Green × 6.0 on every 100 m mark, Cyan on the −500 / −1 000 / −1 500 m marks, and the second strip lights only on those 500 m marks (the "double Cyan" of bible 1.6).

Offline self-test (`python max_build_Monoliths_Kit.py`, numpy + scipy): every UCX convex and ≤ 32 verts; visual surface beyond collision 0.0 cm on all five; no hull collision body and no visible hull face inside any of 25 keep-out boxes (8 room interiors, 8 room shells, SomaLock, TP-B parts and exit lane, Reaper nav bounds and arena column, both cuts); all monolith layout rules.

## 2. What was placed: 26 actors

Tag `AOS_Monoliths_Kit`. All 74 mesh components are Static, `BlockAll`, under a Static root.

| Part | Actors | Outliner folder | Content |
|-|-|-|-|
| `SectorBed_Tiles` | 1 | `Environment/Macro/SectorBed` | ISM, 440 tiles on the Kikutake slab grid, top Z −160 000 |
| `TowerA3_Hull` | 1 | `Environment/Macro/Tower_A3` | static mesh at B (−48 000, 22 000, −9 800) |
| `M-01` … `M-24` | 24 | `Environment/Macro/Monoliths/R1`, `R2`, `R3` | per axis: crown (static mesh) + stalactite (ISM) + stalagmite (ISM, same octagon module rolled 180°) |

Instance totals: 138 stalactite modules, 180 stalagmite modules, 24 crowns, 342 depth rings (270 Green, 72 double Cyan).

### 2.1 Tower A-3 envelope

| Element | Extent (world cm) |
|-|-|
| Podium | X −60 400 … −40 900, Y 19 300 … 28 200, Z −18 000 (slab top) … −9 960 |
| Shaft | X −54 700 … −45 800, Y 19 700 … 27 800, Z −9 960 … −5 000 (roof deck), parapet −4 800 |
| SomaLock portal (west) | Y 20 600 … 23 800, Z −9 800 … −8 450 = the R1 interior section, 1 090 deep, 150 chamfer |
| R6 slot (north) | X −47 800 … −46 300, Z −6 200 … −5 600, 2 400 deep to the R6 north wall, 100 chamfer |
| East bay over R5 / R6 | 300 proud, Y 20 900 … 26 000, Z −6 900 … −5 050, corbelled underside |

The podium is wider than the shaft on purpose: its west wing is a quay under `TP_Station_B` and its east wing is a terrace under the Reaper arena, so both read as parts of the tower instead of floating beside it. The whole R1 west wall and the lock sit at the back of the portal; the slot ends on the R6 north wall.

### 2.2 Monolith axes

Axes are snapped to the 12 000 lattice of slab-tile corners and edge mid-points, so no stalactite covers an oculus. Sizes are across flats (cm).

| ID | Ring | Axis (X, Y) | Azimuth / r | Stalactite | Modules × tip Z | Stalagmite AF | Stalagmite top Z | Gap tip → top | Rings |
|-|-|-|-|-|-|-|-|-|-|
| M-01 | R1 | (60000, 24000) | 22° / 64622 | square 7500 | 7 × −93000 | 11000 | −97000 | 4000 | 15 |
| M-02 | R1 | (60000, −24000) | 338° / 64622 | octagon 7000 | 4 × −63000 | 8000 | −87000 | 24000 | 13 |
| M-03 | R1 | (−12000, 48000) | 104° / 49477 | square 9000 | 6 × −83000 | 12000 | −87000 | 4000 | 15 |
| M-04 | R1 | (−48000, −24000) | 207° / 53665 | octagon 7000 | 7 × −93000 | 10000 | −97000 | 4000 | 15 |
| M-05 | R1 | (12000, −48000) | 284° / 49477 | square 6000 | 3 × −53000 | 9000 | −97000 | 44000 | 11 |
| M-06 | R2 | (120000, 0) | 0° / 120000 | octagon 9000 | 7 × −93000 | 15000 | −97000 | 4000 | 15 |
| M-07 | R2 | (84000, 48000) | 30° / 96747 | square 8000 | 5 × −73000 | 12000 | −87000 | 14000 | 14 |
| M-08 | R2 | (72000, 108000) | 56° / 129799 | square 9000 | 6 × −83000 | 14000 | −87000 | 4000 | 15 |
| M-09 | R2 | (0, 108000) | 90° / 108000 | octagon 7000 | 7 × −93000 | 11000 | −97000 | 4000 | 15 |
| M-10 | R2 | (−60000, 96000) | 122° / 113207 | square 8000 | 6 × −83000 | 13000 | −87000 | 4000 | 15 |
| M-11 | R2 | (−84000, 48000) | 150° / 96747 | octagon 8000 | 3 × −53000 | 12000 | −87000 | 34000 | 12 |
| M-12 | R2 | (−132000, −24000) | 190° / 134164 | square 9000 | 7 × −93000 | 15000 | −97000 | 4000 | 15 |
| M-13 | R2 | (−84000, −48000) | 210° / 96747 | square 7000 | 4 × −63000 | 10000 | −97000 | 34000 | 12 |
| M-14 | R2 | (−60000, −96000) | 238° / 113207 | octagon 9000 | 6 × −83000 | 14000 | −87000 | 4000 | 15 |
| M-15 | R2 | (0, −96000) | 270° / 96000 | square 8000 | 7 × −93000 | 12000 | −97000 | 4000 | 15 |
| M-16 | R2 | (72000, −108000) | 304° / 129799 | square 9000 | 5 × −73000 | 13000 | −87000 | 14000 | 14 |
| M-17 | R2 | (96000, −60000) | 328° / 113207 | octagon 8000 | 6 × −83000 | 12000 | −87000 | 4000 | 15 |
| M-18 | R3 | (180000, 48000) | 15° / 186290 | square 9000 | 7 × −93000 | 15000 | −97000 | 4000 | 15 |
| M-19 | R3 | (96000, 216000) | 66° / 236372 | octagon 9000 | 6 × −83000 | 14000 | −87000 | 4000 | 15 |
| M-20 | R3 | (−72000, 156000) | 115° / 171813 | square 8000 | 4 × −63000 | 13000 | −87000 | 24000 | 13 |
| M-21 | R3 | (−240000, 48000) | 169° / 244752 | square 9000 | 7 × −93000 | 15000 | −97000 | 4000 | 15 |
| M-22 | R3 | (−168000, −132000) | 218° / 213653 | octagon 8000 | 6 × −83000 | 13000 | −87000 | 4000 | 15 |
| M-23 | R3 | (0, −240000) | 270° / 240000 | square 9000 | 5 × −73000 | 14000 | −97000 | 24000 | 13 |
| M-24 | R3 | (144000, −108000) | 323° / 180000 | octagon 9000 | 7 × −93000 | 15000 | −97000 | 4000 | 15 |

Every crown stands on the slab top (−18 000) with its roof steps at −3 500 / −2 000 / −800; every stalactite hangs from the slab underside (−23 000); every stalagmite base is embedded 7 000 in the bed so that its rings land on exact 100 m marks. 16 axes are paired (4 000 between raw shaft ends), 8 have a short stalactite over a free-standing stalagmite.

## 3. Verification (`MONO_MODE = "verify"`, read-only, WorldStatic traces / sweeps / box overlaps): 43 / 43

Full values are in `Saved/Monoliths_Verify/verify_result.json`.

| Group | Check | Result |
|-|-|-|
| Assets | 5 meshes: Nanite, UCX count, bounds, simple-as-complex, slot materials | pass, bounds error 0.0 |
| Actors | 26 tagged actors, folders, 74 components Static / BlockAll | pass |
| Bed | 440 instances; tile collision with `BND_Floor` ignored: pad −160 000, coffer −160 200, trench −160 400 | pass |
| Bed | bed top beside the A-0 plinth −160 000; plinth (bottom −160 500) seated below the lowest tile surface (−160 400) | pass |
| Bed | bed continues outside the containment (tile hit at r 252 000) | pass |
| Hull | bounds = podium footprint × (−18 000 … −4 800); bottom on the slab top | pass |
| Hull | no hull collision in 17 keep-out volumes (8 room interiors, lock, TP-B parts and exit lane, Reaper nav bounds and arena column, both cuts); control overlap inside the west wall does see the hull | pass |
| SomaLock entry | TP-B ExitPoint → lock `SOCKET_Nav_In`: Shell sphere R 245, Shell box 400 × 200 × 200, swarm sphere R 400 | 0 hits |
| SomaLock entry | `SOCKET_Nav_In` → `SOCKET_Nav_Out` through the lens: identical with the hull present and ignored | 0 hits both |
| SomaLock entry | line of sight from the station runs through the lock into R1; beside it lands on the R1 west wall (X −53 600) | pass |
| SomaLock entry | Shell sphere along the 4 corners of the portal section | 0 hull hits (south corners end on the lock's own door pocket) |
| TP station B | PortalFrame / ShaftMesh / EntranceTrigger volumes free of Stage 2 collision | pass |
| TP station B | quay deck −9 960: 810 below the ExitPoint, 355 below the transit shaft; approaches from above, west, south, north | 0 Stage 2 hits |
| R6 north exit | slot swept from open water to the R6 wall: Shell sphere, Shell box, 1 400 × 500 gauge | 0 hits |
| R6 north exit | slot ends on `SHELL_R6_WallN_00` at Y 25 400; control line 300 beside the slot hits the hull face | pass |
| C-01 interior | 5 Shell sweeps through R1, R2, R5, R6: identical with the hull present and ignored | pass |
| Reaper arena | no Stage 2 collision in `RPR_Arena_NavBounds` or in the column from the floor to the surface | pass |
| Reaper arena | east face 100 west of the nav bounds, terrace 10 below them, bay face flush with the floor edge (0 overhang) | pass |
| Reaper arena | 20 W–E crossings at 4 heights, 15 descents, entries from E / S / N / above | 0 Stage 2 hits |
| Reaper NavMesh | 2 401 sample points on a 100 cm grid vs. the baseline taken before the build | 1 083 = 1 083 on the mesh, 0 cells changed |
| Monoliths | 24 axes, meshes and instance counts, Z marks (≤ 0.05 cm), lattice positions, plan sizes | 24 / 24 |
| Monoliths | rings R1 5 / R2 12 / R3 7 inside their radius bands; tips −50 000 … −98 000; stalagmite tops −82 000 … −98 000 | pass |
| Monoliths | all 342 ring recesses on 100 m marks | pass |
| Monoliths | facade collision at the expected half-width (M-01 square, M-06 octagon; stalactite, stalagmite, crown) | 0.0 cm |
| Monoliths | junction gap of M-01: Shell and R 1 950 sphere cross, R 2 050 does not | pass |
| Monoliths | each crown on the slab top, each stalactite under solid slab, part bounds overlap no pre-existing actor | 24 / 24 |
| Rules | min surface gap monolith–monolith 21 494 (≥ 15 000); monolith – A-3 podium 24 311; to the az 180° radial 15 882 (≥ 6 000) | pass |
| Zero overlap | 25 Stage 2 actors vs. 33 Spire A-0 / Kikutake slab / D-1 actors | 0 overlaps |
| Zero overlap | bed plate vs. Spire A-0: only the plinth, which is designed to be embedded 500 | pass |
| Zero overlap | D-1 terminus open (Shell sweep from 300 m east into the conduit); nearest monolith surface to D-1 13 647 | 0 hits |
| Zero overlap | monoliths vs. everything else in the level | 0 overlaps |

Regression: `ue_build_SpireA0_Megastructure.py` in `verify` mode still passes 27 / 27 after the save.

Screenshots: `Saved/Monoliths_Verify/01…15_*.png` (SceneCapture2D in the editor; fog and the underwater post-process off, three temporary shadowless directional lights, removed afterwards). Max renders of each mesh and of the hull UCX set: `Saved/Monoliths_Max/`. These show form, joins and ring colours, not the in-game look: with the ocean fog on, nothing beyond about 230 m is visible.

## 4. Decisions and deviations

- **Roof level.** The C-01 ceilings top out at −5 200, so a hull roof at exactly −5 200 would be coplanar with them. The roof deck is at −5 000 and the parapet at −4 800.
- **Podium wings.** The quay under TP-B and the terrace under the arena were not in the brief. The terrace top is at −9 960, 10 cm below the Reaper nav bounds and 60 cm below the arena floor slab; the NavMesh is unchanged.
- **R6 slot width.** The slot exposes 1 500 of the 2 000 cm of the R6 north wall (X −47 800 … −46 300). The east 500 stay covered: the slot has to stay inside the flat of the north face, and that flat ends at X −46 100 because the east face stops 100 short of the Reaper nav bounds.
- **East face.** Below the bay the east face is at X −45 800. R5 and R6 reach X −45 600, so the bay covers them with a skin only 100 thick, ending flush with the arena floor edge.
- **`BND_Floor` sits above the bed relief.** That existing blocking volume has its top at −160 000, so inside the containment the Shell is stopped 200 cm above the coffer floors and 400 cm above the trench floors. Outside it the tile's own collision is exact. `BND_Floor` was not touched.
- **Junction gap is 4 000, not the IC-P 1 200.** One module carries one ring, and both shaft ends are quantised to it. 4 000 between raw ends leaves room for two IC-P collars of 1 400 plus the 1 200 gap, the same scheme as on A-0.
- **Crown ring.** Bible 1.6 says the Photic layer has no markers; the brief asked for a ring recess on every module, so each crown has one Green ring at −100 m.
- **Gap-count code not built.** Bible 1.6 encodes the depth as a number of 300 cm gaps in the strip. The strips are continuous; depth is told by Green vs. double Cyan only.
- **Module height.** Shaft modules are 10 000 tall (one ring each), above the 6 400 guide of bible 3.0.4; DF resolution scale 2.0 is set, as on Spire A-0.
- **Positions.** The 12 000 lattice moved several axes from their nominal azimuth / radius (M-03 and M-05 ended at r 49 477). All ring bands and spacing rules still hold.
- **Assumptions.** S-2, S-5 and X-4 do not exist yet; a 9 000 square footprint was assumed for each (M-02 clears S-2 by 15 016 under that assumption). The guardian route was taken to be the az 180° radial (D-4 / V-3); the Guardian Kinematics document was not available.

## 5. Open items and findings

- **Existing Spire actors are Movable.** `KikutakeSlab_Tiles` and `S4_RingBus` have a Movable root and a Movable ISM component (a bare Actor's default root). The new script sets the root Static first; the two Spire actors were left as they are.
- Not built: IC-P collars and discs, data-stream lines, crown windows, Data Layers / HLOD / `Grid_Mega`. The 24 axis actors each span the whole column, which the future one-actor-per-Data-Layer rule will not accept; the assembly table carries per-instance Z, so regrouping is a re-run.
- Future C-01 exits (R4 collector, R3 tectonic breach, the DispatchWindow itself) will each need their own cut; only the lock portal and the R6 slot exist.
- Not run in PIE. All checks are editor-world traces and overlaps.
- 3ds Max now has `Monoliths_Kit.max` open. The Spire scene that was open had its save flag set; a copy of that state was written to `SourceArt/Macro/SpireA0_Kit_unsaved_state_2026-11-14.max` before the reset, and `SpireA0_Kit.max` itself was not touched. The new scene uses the Scanline renderer (set for the mesh renders).
