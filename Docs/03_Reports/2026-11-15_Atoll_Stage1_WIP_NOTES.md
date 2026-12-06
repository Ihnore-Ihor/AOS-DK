# Atoll Stage 1 — work-in-progress notes (saved 2026-11-15)

Nothing has been run in 3ds Max or changed in Unreal. The level, `PlayerStart_0` and the open Max scene (`Monoliths_Kit.max`) are untouched.

## What is saved

| File | State |
|-|-|
| `Tools/max_build_Atoll_Kit.py` | Geometry core, 18 mesh builders, layout and assembly table, LARS arm envelope maths, spec writer, Max layer (`build`, `export`). Runs headless; never run in Max. |
| `atoll_builder_stats.py` | Prints verts, tris, open edges, UCX count and bounds per mesh. |
| `atoll_preview_meshes.py` | Matplotlib preview of chosen meshes: `python atoll_preview_meshes.py out.png SM_A,SM_B 25:-60 [ucx] [cols]`. |
| `atoll_preview_layout.py` | Draws the plan (`layout_plan.png`) and prints instance counts. |
| `layout_plan.png`, `preview_*.png` | Last renders of the plan and the meshes. |

The helpers load the kit from `Tools/`; set `ATOLL_KIT` to point elsewhere.

## Still to do

1. Offline self-test block in the kit script (layout rules, arm envelope against the dock hulls, LaunchCam sight lines).
2. Run `build()` and `export()` in Max: FBX to `Content/AOS_DK_Game/Environment/Atoll/Kit/`, scene to `SourceArt/Atoll/Atoll_Kit.max`.
3. `Tools/ue_build_Atoll_City.py`: materials, import, place, move `PlayerStart_0`, verify, capture, save.
4. Report.

## Measured in the live level (read-only)

- `BP_AdminCharacter`: capsule R 34 / half-height 96, MaxStepHeight 45, walkable angle 44.77°.
- Water surface Z 40. Tower A peak roof at Z −1 430 under the site; four pillars reach Z −369.
- `LARS_DockArm` instance: reach 1 020, hold Z 500, release Z −300, retract −80 / +300, stow −60 / Z 500. Collar at Z 110.
- `TP_Station_A`: the portal ring tops out at Z +150 over X −1 700 … −700, Y −1 750 … −950, with a door pocket west to X −2 507. The entrance trigger is X −1 450 … −550, Y −669 … −169, Z −900 … 0. The shaft runs south to Y −4 200 with its top at Z +5.
- The source folder is `Source/AOS_DK/Systems/Dock/LARS/`, not `Systems/LARS/`.
- Stray actors over the water, not mine and not touched: `SM_Cube10` (physics cube at Z 210) and `LARS_TestCam_TEMP`.

## Design decisions

- **Grid.** Pointy-top hexes, 1 000 across flats: X = −1000 + 1000·(q + r/2), Y = 820 + 866.03·r. Cell (0, 0) is the Moonpool, centred on the Shell drop zone.
- **Lane.** The strip X −1 500 … −500 south of the pool has no pontoon and nothing submerged. Cells over the Station A frame and shaft are also left as water, so the atoll is a horseshoe open to the south.
- **`SM_LARS_Base_Deck`.** W cell plus the SW cell clipped at X −1 230. Deck top is the arm mount Z (+80). Caissons stop at X −1 500; the boarding edge is a 30 cm cantilever with its underside at +50, above the water. `DisembarkPoint` sits 130 inside the edge.
- **`SM_LARS_Moonpool`.** Three welded hex cells (NW, NE, E) around the open pool, 240 deep. A closed 800 × 800 well as in the Bible would block both the arm and the swim-out, so the pool is open to the south and west.
- **Arterials.** `SM_Path_Main` is 400 × 1 200 with its top at +120. Junction plates (`SM_Path_Hub`, 800 across flats) sit on every second cell, so one deck fits exactly between two hubs with no overlap. One deck runs from hub J-W over the pier to the pool edge as the boarding gangway; its tip overhangs the pool by 100.
- **Favela stacking.** `SM_Favela_Tier_B` has the room on +X, a covered porch on −X, the stair on the −Y strip and the roof plus balcony on +Y. Each tier is stacked rotated 180°, so the next stair stands on the balcony below and the porch links one stair top to the next stair base. `SM_Path_Rope` bridges span the 500 light wells between porch edges.
- **Districts.** Market west, R&D south-west beside the Station A portal, Agro east and south-east with three beach cells, Favelas north. Three canals are crossed by `SM_Path_Wobbly` pairs on a floating node.
- **`PlayerStart_0` target.** Hub J-E at (1000, 820, 218), yaw 180, facing the pool and the arm.
- **Extra meshes beyond the mandate list.** `SM_Path_Hub`, `SM_Path_FloatNode`, `SM_Agro_VatGlass`.

## Deviations from the Bible so far

- M-09 is a three-cell horseshoe, not a single cell with a well.
- M-03 is the 400 wide variant only; junctions use the hub plate.
- M-11 drops 60, not 100, because the test level's water is at +40.
- M-13 canopy and M-15 rotor are static geometry in one mesh each.
- Extraction hubs are four stacked M-14 without a capital (top +1 680).

## Current counts from the layout

43 M-01, 15 M-02, 3 M-11, 12 hubs, 13 arterial decks, 16 favela stacks (51 tier units), 16 rope bridges, 7 tents, 9 server desks, 8 vats, 3 wind generators, 3 extraction hubs.
