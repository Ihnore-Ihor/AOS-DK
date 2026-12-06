# AOS-DK: Deficit Kit build report (2026-11-10)

Closes Asset Audit §5, items 1–13. 28 static meshes, built procedurally in 3ds Max 2027, imported into UE 5.7.4 and verified there. **Result: 28/28 PASS.**

## Pipeline
| Step | Artifact |
|---|---|
| Build (pymxs) | `Tools/max_build_DeficitKit.py` → `SourceArt/CustomHero/DeficitKit.max` (saved, dirty flag clear) + `Tools/DeficitKit_spec.json` |
| Export | `Content/AOS_DK_Game/Environment/ModularKit/<Asset>.fbx` (AOS preset: cm, Z-up, smoothing groups, binary; each mesh + its UCX at the origin) |
| Import / author / verify | `Tools/ue_import_DeficitKit.py` (`DK_MODE` import / verify / all, `DK_ONLY` subset) → `/Game/AOS_DK_Game/Environment/ModularKit/` |

Import uses the legacy FBX toggle (`Interchange.FeatureFlags.Import.FBX 0` for the batch, then restored), with `one_convex_hull_per_ucx` and auto-collision off. Each asset is authored with Collision Complexity = Use Simple As Complex, Nanite on (Fallback Relative Error 1.0), `MS_` slots mapped to MIs, sockets taken from the spec JSON (Max → UE: y flipped), and metadata tags `AOS_Kit`, `AOS_AuditItem`, `AOS_CullClass` (Spatial Bible 5.5 class taken from the bounds diagonal).

Verification checks, per asset: LOD0 is valid; Nanite is on; bounds match the Max spec (max error 0.00 cm); convex element count equals UCX count and every hull has ≤ 32 verts (read through `KConvexElem.export_text`, because VertexData is not reflected in 5.7 Python); there are no box, sphere or capsule primitives; the trace flag is SimpleAsComplex; every slot is assigned; all sockets are registered; line-trace probes return the expected hit or miss for both simple and complex queries (for example, the arch and bulkhead openings are clear, the inner corners of the elbows are open, and the rails block). Saved reports: `Saved/DeficitKit_verify_{0,1,2}.json`.

Max-side checks: every primitive is a closed, consistently wound solid; UV ch1 is a flatten unwrap with 0 overlapping faces, rescaled to 1 UV = 200 cm; no visual spike sits more than 14 cm outside the collision (Bible limit: 15).

## Kit
| # | Asset | Size X×Y×Z (cm, Max) | Tris | UCX (verts) | Slots | Sockets |
|---|---|---|---|---|---|---|
| 1 | SM_Pipe_Straight_D20 / D40 / D80 | 400 × 34/58/104 | 1.8k / 3.1k / 4.5k | 1 (32) | PipePaint, Galvanized, SafetyPaint | Flange_A/B |
| 2 | SM_Pipe_Elbow90_D40 / D80 | 129² × 58 / 252² × 104 | 4.0k / 6.1k | 2 (26/26) | PipePaint, Galvanized | Flange_A/B |
| 3 | SM_Pipe_Tee_D40 | 200 × 129 × 58 | 4.2k | 2 (32/32) | PipePaint, Galvanized | Flange_A/B/C |
| 3 | SM_Pipe_Reducer_D80_D40 | 150 × 104 × 104 | 3.6k | 1 (30) | PipePaint, Galvanized | Flange_A/B |
| 4 | SM_Pipe_Hanger_Clamp (D20) / _D40 / _D80 | 12×30×40 / 14×52×60 / 18×95×101 | 1.4–1.7k | 1 (12) | Galvanized, Rubber | Mount |
| 5 | SM_ServerRack_Cabinet + _Door | 80×100×220 / 81×5×189 | 11.2k / 1.8k | 1 (8) + 1 (8) | DarkSteel, Galvanized, Rubber, Status | Status_00..05, Door_Hinge |
| 6 | SM_ServerRack_Mega | 400 × 120 × 600 | 55.2k | 1 (8) | DarkSteel, Galvanized, PipePaint, Status | Light_00..04 |
| 7 | SM_CableTray_Straight | 300 × 40 × 15 | 1.7k | 1 (8) | Galvanized | End_A/B |
| 7 | SM_CableTray_ConduitRun_Straight | 300 × 61 × 36 | 1.0k | 1 (8) | Rubber, DarkSteel | End_A/B |
| 8 | SM_Catwalk_Grating_Module / _OneRail | 200 × 100 × 118 | 2.0k / 1.5k | 3 / 2 (8) | Galvanized, DarkSteel, SafetyPaint | Snap_A/B |
| 8 | SM_Catwalk_Stair_Module | 302 × 100 × 310 | 3.9k | 3 (8/8/12) | Galvanized, DarkSteel, SafetyPaint | Snap_Bottom/Top |
| 9 | SM_Bulkhead_Frame_Door + SM_Bulkhead_Door_Leaf | 49×220×260 / 11×129×212 | 2.5k / 2.0k | 8 (8) + 2 (8) | DarkSteel, Galvanized, Status / Rubber | Leaf_Hinge, Nav_In/Out, Light_Status |
| 10 | SM_Valve_Body_D20 + SM_Valve_Wheel | 50×34×69 / 20×40×40 | 2.6k / 1.1k | 2 (8) + 1 (32) | PipePaint, Galvanized, DarkSteel / SafetyPaint | Flange_A/B, Wheel / Grip |
| 11 | SM_Steel_IBeam_300 / _600 | 300/600 × 30 × 30 | 0.7k / 0.9k | 3 (8) | DarkSteel, Galvanized | End_A/B |
| 12 | SM_Vent_Duct_Straight / _Elbow | 200×68×68 / 134×134×68 | 1.3k / 1.5k | 1 (8) / 2 (16) | Galvanized | Duct_A/B |
| 13 | SM_Concrete_Arch_Brutalist | 80 × 600 × 500 | 0.5k | 10 (8) | Concrete | Nav_In/Out |
| 13 | SM_Stairs_Concrete_Brutalist | 316 × 160 × 150 | 0.7k | 1 (10) | Concrete, Galvanized | Snap_Bottom/Top |

Materials: new MIs of `M_AOS_HeroSurface` in `ModularKit/Materials` (MI_Kit_PipePaint, _DarkSteel, _Galvanized, _SafetyPaint, _Status with emissive Cyan × 6). Two existing materials are reused: `MI_Rubber_Seal` and `MI_Wall_Concrete_Rough_01_D`.

## Pivots and grid
- Pipes, ducts, trays and beams: pivot at the centre of the end-A face (for pipes, the flange face). Runs tile at 400 / 300 / 200 / 300–600.
- Elbows (pipe and duct): R = 1.5·D (duct R 60), plus tangent stubs so that both faces land on the 100 grid (D80: 200).
- Tee: run 200, branch face at Y 100. Reducer: length 150.
- Catwalk: pivot at the deck-top centre, module 200 × 100. The stair rises 200 over 300, and its top tread meets a deck top.
- Racks: pivot at the bottom centre; the front faces Max −Y (= UE +Y).
- Bulkhead and arch: pivot at the floor centre of the opening, on the outer wall plane.
- Movable children (rack door, bulkhead leaf, valve wheel): pivot on their hinge or spin axis, so they attach to the parent socket with zero offset.

## Deviations from the audit table (deliberate)
1. **Openings follow Bible 3.0.2, with passage along +X.** The bulkhead therefore reads 40 × 220 × 260 instead of 220 × 40 × 260, and the arch 80 × 600 × 500 instead of 600 × 80 × 500. Hinge lugs and bolt heads add 9 cm in X on the bulkhead frame.
2. **Cable tray.** The imported `SM_CableTray_Corner` is a 6-conduit bundle (about 57 × 34), not a 40 × 15 tray. The 300 × 40 × 15 ladder tray is built as specified, and `SM_CableTray_ConduitRun_Straight` copies the corner's exact cross-section so that runs actually mate with it. Corner arm faces: X-arm at X 100, centred Y −70.2; Y-arm at Y 100, centred X −71.1.
3. **Elbows use 2 UCX instead of 1**, so the inner corner of the bend stays open (verified by probe).
4. **Tee and reducer** are snapped to the grid (200 / 150) instead of the approximate 160 × 80 × 80 envelope.
5. **Clamp** comes as D20 (spec 30 × 12 × 40, oriented 12 × 30 × 40 because pipes run along X), plus D40 and D80 variants. It hangs from a ceiling plate; rotate it 90° about X to mount it on a wall.
6. **Extra pieces:** rack door, bulkhead leaf, valve body (an inline D20 gate valve that carries SOCKET_Wheel), catwalk one-rail variant, and conduit run.

## Open items
- "No step-up on rails" and the AOS_FallRecovery profile are component settings (Can Character Step Up On = No, collision profile) on placed actors; they cannot be stored in the mesh.
- `SM_PipeFlange_Angled` (from the audit) still reports bounds of about 8600 × 8600 × 2352 at the asset level. The scale fix seems to live on the placed actor only.
- Nothing has been placed in the levels, and the medieval brick arch and castle stairs have not been swapped yet (waiting for confirmation, per CLAUDE.md).
