# AOS-DK — Environment Asset Audit & Max Deficit (2026-11-10)

**Engine:** UE 5.7.4 | **Scope:** `/Game/AOS_DK_Game/Environment`, `/Game/Fab`, `/Game/LevelPrototyping`, `/Game/RawArt`, `/Game/Scene_UnfinishedBuilding`, `/Game/Imported`
**Method:** Asset Registry metadata only (tags, paths, referencers); no bulk `load_asset`. Deletion rule: an asset was deleted only if every referencer was inside the delete set (iterative prune), and never inside a protected zone.

## 1. Protected, untouched
`Content/RawArt/` (6 source files: 4 FBX, `.max`, generator `.py`), `Environment/CustomHero/*` (SM_GIS_BusCoupler, SM_Breach_SomaLock, SM_Cargo_Pod_Phys, SK_LARS_RoboticArm), `Fab/Submarine/*` (SM_Submarine, used by BP_Shell / BP_Submarine), all of `LevelPrototyping/` (0 deletions), Lab 3 gameplay content outside the audited folders.

## 2. Purged: 255 assets, about 1.9 GB freed
Disk after: Scene_UnfinishedBuilding 3.1 GB to 1.5 GB, Fab 612 MB to 353 MB. All files were tracked in git (LFS), so every deletion is recoverable with `git checkout`. Nothing has been committed.

| Group | Count | Why |
|---|---|---|
| Scene_UB `VisualFramework/DemoRoom` (display frames, podiums, tag bars, shadow boxes, splitters, tiles, trims, UELogo 112k tris, QuixelLogo, 3 demo BPs, demo DT/enums/structs, demo materials) | about 120 incl. materials and textures | Quixel showroom filler; not PBR dressing; unreferenced by the game |
| Scene_UB demo map `Industrial_UnfinishedBuilding` | 1 | Unreferenced demo level |
| Scene_UB `Assets/Custom/Ind_Unf_*` (Ceiling, FloorPlane x2, Pillar, StairBase x2, Wall x3, WindowFrame x3, Window, GlowPlane) | 14 meshes + materials | Flat 2-to-40-tri box blockouts; duplicate SM_Cube/SM_Plane. Kept: SM_Ind_Unf_Wire and SM_Ind_Unf_WindowGlass_01 (placed in Lvl_FirstPerson) |
| Scene_UB Megascans: Cardboard_Flattened_02/04/05, Pile_Debris_Concrete_M_05, Pile_Debris_Gravel_M_01, Pile_Concrete_M_05, Pile_Rubble_Gravel_Patch_01 | 7 meshes (about 730 MB) | Thematically wrong (paper) or flat decal-like piles with 100–230 MB uassets; duplicates of kept M_01 pile |
| Scene_UB Megascans: Block_Cinder_Chipped_03, Beams Rough_02/03, Worn_01/03, Pillar_Round_Concrete_01 | 6 meshes (about 420 MB) | Redundant variants (21k-tri duplicate of a 2.7k block; 4 of 6 near-identical beams; duplicate round pillar) |
| Fab Megascans: Mossy_Grass (8), Wooden_Planks surface (4), Broken_Concrete_Slab tl1gdgyhw and tmjgderjw (2 x 5-6) | about 30 incl. textures | Organic grass and wood clash with brutalist; the two slabs duplicate kept Scene_UB debris and the placed Fab slab |
| Environment/Generated `Boolean_55C45039`, `Boolean_713803C5` | 2 | Unreferenced 38-tri boolean leftovers, same bounds as the floor slabs |

Kept back by the safety check: SM_Ind_Unf_WindowGlass_01, MI_Glass, M_Glass (the first is placed in Lvl_FirstPerson).

## 3. Surviving inventory by archetype (meshes; all registry-verified)
**Primitive/blockout (LevelPrototyping):** Cube, ChamferCube, Ramp (wedge), Cylinder, QuarterCylinder, QuarterCylinderOuter, Plane, Door, DoorFrame_Corner/Edge, CircularBand/Glow, TargetBase.
**Slabs:** SM_Concrete_Floor_Level1/2 (6275x3700x100), Boolean_533238AB (placed).
**Columns:** Pillar_Concrete_Round_01, Pillar_Round_Concrete_02, Pillar_Square_Concrete_Stained_01.
**Stairs:** Stairs_Concrete_Worn_01 (placed), Castle_Stairs scjuQ / scfdy (placed; style flagged below).
**Beams:** Beams_Ceiling_Concrete_Rough_01, Worn_02.
**Drum/barrel:** Container_Drum_Metal_Worn_02.
**Pallet:** Pallet_Wood_Worn_01.
**Container:** SM_UsedContainer_Shell / Panel_A / Panel_B (new, 2.65 x 6.6 x 2.7 m, PBR).
**Masonry/rubble:** Cinder_Block_Chipped_02, Debris_Concrete_Broken_01–06, Debris_Concrete_S_01–03, Pile_Concrete_M_01, Broken_Concrete_Slab_tl0mbbihw (placed), Storeage_Sack_Debris_M_01.
**Cables/electrical:** Electrical_Wiring_Set (50k tris, 7070x210x4320), Damaged_Wire_Spool, Power_Cable, Radio_Equipment_Cable, SM_Ind_Unf_Wire (placed), SM_CableTray_Corner / Bracket (new).
**Pipe fitting:** SM_PipeFlange_Angled (new, 87x88x24 cm after scale fix).
**Lighting/openings:** Light_Ceiling_Metal_Hanging_02, WindowGlass_01, Brick_Ruin_Door_Arch (placed).
**Mooring:** Wooden_Bollard (placed).
**Hero/Lab 3:** BusCoupler, SomaLock, CargoPod, LARS arm (skeletal), Submarine; RawArt SubDrone/MicroTorpedo sources.

### Requirement #1 (13+ distinct geometric shapes): PASSED
Strict count of distinct, in-style, PBR-or-primitive shapes: box, chamfer box, wedge ramp, cylinder, quarter-cylinder (x2), slab, round column, square column, stair flight, beam, drum, pallet, shipping container, cinder block, rubble chunk, sack, cable run, cable-tray corner, pipe flange, hanging lamp, arch, bollard. That is 22 without counting hero assets; well above 13.
Style flags (kept because placed in the level): Castle_Stairs x2 and Brick_Ruin_Door_Arch are medieval/brick and clash with the brutalist look; consider replacing with Max-built stairs and a concrete arch.

## 4. Auto-procure result
- **Imported from the raw stash in `/Game/Imported`:** shipping container, cable-tray corner, pipe flange. Rejected after import and deleted: server_rack.glb (split into 12 untextured fragments), ventilation_duct.glb (wrong scale, untextured).
- **Poly Haven (CC0): not downloadable from this session.** `api.polyhaven.com` is readable but `dl.polyhaven.org` / `polyhaven.com` are refused by the egress allowlist, and the computer's shell has no network. IDs found: `modular_industrial_pipes_01`, `modular_pipes`, `Barrel_01/02`, `barrel_03`. If these domains are allowed (Settings > Capabilities), pipes and barrels can be fetched and imported on a re-run.
- `/Game/Imported` also holds 731 MB of raw `.blend`/`.glb`/texture files that UE does not see as assets. Not touched. Licenses of the GLBs are unverified (not all are necessarily CC0).
- The `Imported` uassets that used to sit under `Environment/Imported` are gone from the registry and nothing in the maps references them (no new broken references).

## 5. 3ds Max deficit (build in 3ds Max, units cm, conventions from Spatial Bible 3.0.2: `UBX_`/`UCX_` <= 32 verts, `SOCKET_<Name>`, `MS_<Slot>`, Nanite on, UV ch1 flat, 50 cm snap)
| # | Asset | Size X x Y x Z (cm) | Function | Notes |
|---|---|---|---|---|
| 1 | `SM_Pipe_Straight_{D20,D40,D80}` | L 400 x Ø 20/40/80, wall 2–4 | Modular conduit runs, cooling lines | Flanged ends; pivot at end A; tiles at 400 |
| 2 | `SM_Pipe_Elbow90_{D40,D80}` | R = 1.5 x D | Corners for runs | Matches flange of #1; 1 UCX |
| 3 | `SM_Pipe_Tee_D40`, `SM_Pipe_Reducer_D80_D40` | 160 x 80 x 80 | Branching, size change | Share flange spec |
| 4 | `SM_Pipe_Hanger_Clamp` | 30 x 12 x 40 | Fixes pipes to wall/ceiling | Instanced (ISM) |
| 5 | `SM_ServerRack_Cabinet` | 80 x 100 x 220 | Core of the "supercomputer" set dressing | Separate door, 42U slots, SOCKET_Status_00..05 (emissive LEDs, MS_Status) |
| 6 | `SM_ServerRack_Mega` | 400 x 120 x 600 | Tower A hero wall | Cull class 400 (Bible 5.5) |
| 7 | `SM_CableTray_Straight` | 300 x 40 x 15 | Cable runs with #CableTray_Corner | Pivot at end; 1 UBX |
| 8 | `SM_Catwalk_Grating_Module` | 200 x 100 x 8 + handrail 110 | Walkable gantry, no step-up on rails | 2 variants + stair module; AOS_FallRecovery compatible |
| 9 | `SM_Bulkhead_Frame_Door` | 220 x 40 x 260 (opening 100 x 200) | Modular watertight bulkhead | Leaf separate (AOS_ArchMovable) |
| 10 | `SM_Valve_Wheel` | Ø 40 x 20 | Interactive prop for terminal/chmod puzzles | Rotating child; socket on stem |
| 11 | `SM_Steel_IBeam_{300,600}` | 300/600 x 30 x 30 | Gantry/roof skeleton | Complements the 2 concrete beams |
| 12 | `SM_Vent_Duct_Straight/Elbow` | 200 x 60 x 60 | Ventilation | Replaces the rejected GLB |
| 13 | `SM_Concrete_Arch_Brutalist` and `SM_Stairs_Concrete_Brutalist` | 600 x 80 x 500 / 316 x 160 x 150 | Replace the medieval brick arch and castle stairs | Optional but recommended for style |
