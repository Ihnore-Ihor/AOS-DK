# AOS-DK: Spire A-0 + Kikutake Slab + S4 Ring Bus build report (2026-11-13)

Level: `Lvl_FirstPerson`. Engine: UE 5.7.4. Script: `Tools/build_spire_a0.py` (`SPIRE_MODE` = probe / assets / place / verify / save / all).
**Status: the script is written and has passed offline validation (29/29 checks). It has NOT been run in the editor yet,** because the UE MCP bridge (the link to the computer) was down for this session. The in-editor build, the trace verification and the level save are still pending.

## 1. What the script builds
29 unique Nanite meshes go into `/Game/AOS_DK_Game/Environment/Macro/Spire_A0/`. 204 actors go into the Outliner folder `Environment/Macro/Spire_A0/Geometry`, all tagged `AOS_SpireA0`.

| Part | Z (cm) | Build |
|-|-|-|
| Kikutake slab (2.3) | −18 000 … −23 000, r ≤ 300 000 | 2 400 cells: chords 800 / 800, half-ribs 300, hollow core 1 800 × 1 800 × 3 400. There are 469 oculi (Ø 4 000 on the 24 000 grid, each with a liner r 2 000–2 300). The rim is a solid retention belt r 296 400–300 000 (320 segments). Instance counts: 46 560 cells + 1 876 oculus quadrants + 320 belt segments, in 148 ISM tile actors of 48 000 × 48 000 |
| A-0↓ (2.1) | −23 000 … −88 500 | Capital flare AF 26 000 → 18 000 (6 000), then 9 octagonal shaft segments AF 18 000 → 12 000 (8 × 6 400 + 5 800). Bus-shaft bore AF 6 000 runs through. Collar Ø 16 000 (−86 000 … −87 300), IC-M disc 1 200 (−87 300 … −88 500) |
| A-0↑ (2.2) | −160 000 … −91 500 | Plinth Ø 30 000 × 3 000, then 10 pylon segments (48-gon) with a linear taper from Ø 22 000 at −160 000 to Ø 14 000 at −94 000. This gives Ø 18 970 at −135 000, which matches the bible. Collar (−94 000 … −92 700), IC-M disc (−92 700 … −91 500) |
| V-3 | az 180°, Z −138 000 … −132 000 | 6 000 × 6 000 entrance to x −1 000, then a 6 000 × 6 000 vertical drop through the pylon and plinth to the bed. That is 25 000 cm inside A-0↑ + 5 000 below = the bible's depth of 30 000 |
| S4 ring bus (2.4) | r 20 000, Z −90 000 | 30 GIS modules (11.25°): enclosure OD 8 000 / wall 150, conductor Ø 2 830, flanges OD 8 800. One D-1 junction chamber (±11.25°, x 15 000 … 24 000) with the port face at x 24 000 |

Collision is BlockAll (WorldStatic, Static mobility), using simple collision as complex. All of it is box elements: the slab cells use exact boxes, and the facades and bores use face-shell boxes. The exception is the junction chamber, which uses complex as simple because it has 3 bore openings. Distance Field Resolution Scale is 2.0 on modules larger than 6 400 (bible 3.0.4). Materials are found by name: `MI_A03_Concrete_Wall` / `_Floor` for concrete and `MI_GIS_CastAluminum` / `_Conductor_Copper` for the ring and discs. The CPD 10–15 feed for the box-map material is read from the C-01 actors already in the level. If the layout can't be detected, the script falls back and reports a warning; the `SPIRE_CPD` global overrides it.

## 2. Offline validation (`python build_spire_a0.py --selftest`)
- All 29 meshes are closed solids with outward normals. Every spire and slab module is ≤ 6 400 tall.
- Visual surface not covered by collision: at most 13.7 cm (oculus arc; bible limit 15). Collision sticking out past the visual: at most 35.5 cm (V-3 mouth corners). Facade rays: 0.0 cm error over 480 rays.
- A-0↓ stack, disc → capital: 0.000 cm gaps. Capital top = slab bottom = −23 000. Length 65 500.
- A-0↑ stack, bed → disc: 0.000 cm gaps. Roots at −160 000. Height 68 500.
- S4 gap = 3 000.0 cm (−91 500 … −88 500), clear for the Shell sphere (R 245). You can reach it over the ring bus from 8 azimuths.
- Ring bus 12 o'clock lane → junction → D-1 port: clear, min clearance 1 131 cm. Port face centre = (24 000, 0, −90 000), offset **0.000 cm**.
- V-3 entrance and drop: clear (min 2 981 cm). Oculus pass-through: clear. Socket shaft well at (−60 000, 0): open, clear r 3 394. The A-0↓ bus shaft is clear from the slab down to the disc.
- The mock-editor run of probe / assets / place / verify raised no errors. It made 204 actors and 48 756 instances.

## 3. Interpretations / deviations
- The bible (2.1, 2.2) beats the shorthand in the brief: the capital flare and the plinth are included, and the A-0↑ taper is anchored at −160 000 to match the bible's Ø 18 970 check value.
- The D-1 tie-in is a junction chamber, not a bare torus. A torus at r 20 000 / OD 8 000 only touches the D-1 face at a single point, so it can't connect seamlessly.
- V-3 is 6 000 × 6 000 throughout, with no deeper connection to a bus core. A-0↑ is solid apart from V-3.
- No oculus is placed within 9 000 of the A-3, S-2, S-5 and X-4 axes, or within 16 500 of A-0. The Socket shaft (Ø 6 000) gets a stepped well.
- The slab core cells are sealed for now. They can be entered once type-1 breaches exist.

## 4. Run order (when the bridge is back)
1. `probe`: check the API, materials, CPD layout, D-1 start and anchors.
2. `assets`: Nanite builds take longer than the 15 s timeout. Optionally batch with `SPIRE_ONLY`. Progress goes to `Saved/SpireA0_assets_progress.json`.
3. `place`
4. `verify`: traces / sweeps, D-1 offset, bed probe, foreign overlaps.
5. `save`

The reports are saved to `Saved/SpireA0_<mode>.json`.

## 5. Open items
- Expect intersections with the legacy `TowerA_Wall` (r ≈ 49 000–50 100) and with anything else crossing the slab band. `verify` lists these but does not modify them.
- Data Layers / HLOD (bible 1.5) are not assigned. Facade caissons, RD-20 collar chambers, IC-M coils and emissive depth rings are not built.
- Two API paths are unconfirmed in 5.7.4 until `probe` runs: StaticMeshDescription → `build_from_static_mesh_descriptions`, and adding ISM components through SubobjectDataSubsystem.
