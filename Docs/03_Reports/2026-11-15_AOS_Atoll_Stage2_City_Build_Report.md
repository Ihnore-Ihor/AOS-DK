# AOS_DK — Pontoon Atoll Stage 2: city build report (2026-11-15)

Script: `Tools/ue_build_Atoll_City.py` (modes: materials, import, place, verify, nav, navreport, capture, save). Spec: `Tools/Atoll_Kit_spec.json`. Output: `Saved/Atoll_Verify/` (12 PNG, `atoll_verify.json`, `atoll_nav.json`, `playerstart_before.json`).

## Result
- 18 FBX imported to `/Game/AOS_DK_Game/Environment/Atoll/Kit/` with the legacy importer (`Interchange.FeatureFlags.Import.FBX 0` during import, restored to 1). All 56 UCX hulls survived (per-mesh counts = spec). Bounds match the spec to 0.005 cm (no Y mirror).
- `CollisionTraceFlag = CTF_USE_DEFAULT`. Nanite on for 17 opaque meshes, off for the glass mesh. The glass mesh is `SM_Agro_VatGlass` in the spec and FBX (the brief called it `SM_Agro_AlgaeVatGlass`).
- Materials in `/Game/AOS_DK_Game/Environment/Atoll/Materials/`: `M_Atoll_Master` (BaseColor / Metallic / Roughness / EmissiveColor / EmissiveIntensity, Nanite usage), `M_Atoll_Glass` (Translucent + Thin Translucent, two-sided; project runs Substrate), 31 slot MIs from the `SLOT_CAT` palette in `max_build_Atoll_Kit.py`, 5 container variants (Sky, Rust, Teal, Ochre, Lab).
- City: 28 actors (226 instances) under `Environment/Atoll/City/...`, tag `AOS_Atoll_City`, all Static, `BlockAll` (glass wall: `NoCollision`, as in the spec). Groups with 2+ instances are one ISM actor; single instances are static mesh actors. Instance transforms match the spec (max error < 0.05 cm).
- `SafeGround`: actor tag on every group with `safe_ground = true` in the spec (pontoons, hubs, main decks, beach, LARS deck and Moonpool). Component tag `SafeGround` also on stairs, bridges and container roofs (Wobbly, FloatNodes, Rope, Favela tiers/boxes, market container, lab sheds), whose actors the spec leaves untagged.
- `PlayerStart_0`: (1012.7, 0, 302, yaw -180) -> (1000, 820, 218, yaw 180) on Hub J-E. Deck top Z 120, capsule bottom 2 cm above it.
- 5 dock/teleport actors untouched (same transforms). Verify: 45 / 45 checks pass.

## Navigation (flood fill from PlayerStart_0, 20 cm lattice, capsule R34, MaxStepHeight 45)
144 693 reachable floor nodes, Z 20 .. 1480. Reached: 85 / 85 spec route waypoints, 16 / 16 favela stacks up to their top tier, 32 / 32 rope-bridge ends, 7 / 7 tents, 9 / 9 desks, 8 / 8 vats, 3 / 3 wind generators, 3 / 3 beach cells, 4 / 4 ground-level lab sheds, 3 / 3 mast bases, LARS pier (gangway tip, DisembarkPoint, arm plinth) and the Moonpool deck cells.

## Dock interference
- 18 collision components of the 5 dock/teleport actors tested against the city: 0 blocking overlaps (0.25 cm skin). `LARS_DockArm.Pedestal` rests exactly on the LARS deck top (Z 80.0 on both): contact, no penetration.
- Query-only volumes `DockTrigger` and `ChargeVolume` overlap `LARS_Base_Deck`, `LARS_Moonpool` and `Path_Main`; they are triggers and block nothing.
- LARS arm: 97-pose cycle (6 boxes + carried Shell box) 0 hits. Shell lowering at (-1000, 820), Z 500 -> -300 (+600 below): clear.
- Swim path pool -> lane -> dive -> TP_Station_A_SurfaceSocket (-1000, -1380, -450): Shell mesh box clear; free half-width 229.7 cm either side of X -1000 (Z 6 and -150).

## Findings for the Max side
1. A conservative R245 sphere at exactly X -1000 clips the LARS pier corner (pier clipped at X -1230); free sphere-centre range is X -980 .. -750. The real `BP_Shell` collision (box 140 x 616 x 132) and the spec Shell box (280 wide) are clear. The Stage 1 note "lane X -1500 .. -500 has nothing submerged" is not true of the pier SW cell (X -1500 .. -1230).
2. Favela stairs (strip 100, ramp 41 deg) are enterable only from the ramp base: the side wall of the ramp is a ~50 cm vertical face. The two `D4 stack climb` polylines in the spec cut diagonally across it, so they are not walkable as drawn; the stairs themselves are.
3. Pontoons leave a 6 cm seam between neighbouring hexes (bounds 994 on 1000 grid). Characters cross it; thin line traces do not.
4. UE reports Nanite-fallback triangle counts below the source counts (e.g. Pontoon_Hex_A 1388 vs 3568); not an import loss.
