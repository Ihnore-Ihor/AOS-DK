# AOS-DK — Hero Asset #3: `SM_GIS_BusCoupler` — Technical Specification

Trunk GIS busduct segment for the main conduits D-1 … D-6 that run between the twin spires A-0↓ / A-0↑ and the ring bus (junction band S4, Z −90 000).
Source: *Tower A Spatial Bible* §2.4 (scaled IEC 62271-203) and *Master Overview* §7.2 ("High-Voltage Spire Conduit Bus"). Engine: UE 5.7.4. DCC: 3ds Max 2027. Units: cm.

## 1. Pipeline

| Step | File | Notes |
|-|-|-|
| Build (re-runnable) | `Tools/max_build_SM_GIS_BusCoupler.py` | Procedural pymxs build. Deletes previous `GISB_*` / `UCX_SM_GIS_BusCoupler_*` objects first. Writes the spec JSON and runs the analytic lane, ring-band and collision-coverage checks. |
| Spec data | `Tools/SM_GIS_BusCoupler_spec.json` | Sockets (Max space), lanes, ring band, UCX report, stats. The UE step reads this file. |
| FBX | `Content/AOS_DK_Game/Environment/CustomHero/SM_GIS_BusCoupler.fbx` | AOS preset: cm, Z-up, smoothing groups, no animation. 1 render mesh + 23 UCX (24 nodes). |
| UE import + verify | `Tools/ue_import_SM_GIS_BusCoupler.py` | `GISB_MODE` = `import` / `verify` / `all`. Switches to the **legacy FBX importer** for this import only (`Interchange.FeatureFlags.Import.FBX 0`), then restores the previous value (1). Interchange drops UCX hulls. |

Run in Max: `ns={}; exec(open(r"<proj>\Tools\max_build_SM_GIS_BusCoupler.py", encoding="utf-8").read(), ns); ns["GISB_RESULT"]`. Then export the selection (render mesh + UCX).
Run in UE (`execute_python`): `g={"GISB_MODE":"all"}; exec(open(<proj>/Tools/ue_import_SM_GIS_BusCoupler.py, encoding="utf-8").read(), g); result=g["result"]`.
The import takes longer than the bridge's 15 s timeout because of the Nanite build. Run `import` first, wait about 60 s, then run `verify`.

**Axes.** Max: +X is the busduct axis and traversal direction, +Z is up. Azimuth θ is measured in the YZ plane from +Y toward +Z. UE maps (x, y, z) → (x, −y, z). The pivot is on the busduct axis at mid-length, so segments tile at a 6 000 pitch along X (see the snap sockets).

## 2. Geometry (as built)

| Element | Value |
|-|-|
| Enclosure (cast Al) | OD 8 000, wall 150, ID 7 700. 128 sides |
| Conductor (Cu) | Ø 2 830 = ID / e (ln R/r = 1). Runs the full length. Plug-in contact shields Ø 2 910 × 260 at both ends |
| Annulus | Radial gap 2 435 (class C3) |
| Flanges | OD 8 800 (OD + 800), thickness 120, mating faces at X ±3 000 (segment 6 000). 96 bolts Ø 120 on R 4 200: nut + stud end on each flange's back face. Mating faces stay flat so segments tile |
| Cooling fins | 64 longitudinal fins, 80 × 300 (R 3 990 … 4 300), pitch 392.7 at the OD, X ±2 700. Split around the hatches and the boss, giving 74 fin pieces |
| Support insulator (epoxy) | At mid-segment, on a 26° cone: spoke axis X +600 at the conductor → X −600 at the wall. Corona collar Ø 2 940 × 500 on the conductor at X 350 … 850. **6 spokes** (azimuths 0°, 60° … 300°), 520 × 180, each with 3 sheds, a root boot and a bolted cast-Al foot pad seated in the wall |
| Flow apertures | 6 windows centred at 30°, 90° … 330°. The largest inscribed circle per window is **Ø 2 000** (az 30/150/210/330, centre ρ 2 800) or **Ø 1 984** (az 90/270, centre ρ 2 784) |
| Inspection hatches | 2 × Ø 300 bore, nozzle Ø 400, bolted cover Ø 430 (12 bolts) with handle. Az 0° at X −1 400 and az 180° at X +1 400. Each hatch has a status lamp |
| Pressure-relief boss (RD-16 interface) | 12 o'clock, X 0. Nozzle Ø 2 000 → flange Ø 2 200 (top R 4 330), intact Ø 1 600 disc membrane, retaining ring Ø 1 600 … 1 860, 24 bolts, 2 gussets, 2 status lamps |
| Interior lane beacons | 12 lamps (status emissive) at X ±2 400 on the wall, one per window azimuth |
| Bounds (UE) | Min (−3 000, −4 400, −4 400), max (3 000, 4 400, 4 400). Size 6 000 × 8 800 × 8 800 |
| Render mesh | 623 parts merged. 27 446 verts / 52 416 tris (Max). UV ch1 flattened, 0 overlapping faces. Nanite ON (the LOD0 fallback has 8 633 verts) |

### Navigable space (class C3, Shell-1 with full 6DOF)
Shell-1 (400 × 200 × 200) has a bounding sphere of R 244.9. This covers any orientation.

* **Ring channel** (outside the insulator band X −954 … 874): fully free annulus between R 1 503.9 and R 3 776.0, a radial width of 2 272. The limits are the conductor-prism vertices and the stave inner chords.
* **Insulator crossing:** 6 axial lanes through the windows. Their clear radius is ≥ 992, leaving a **747 cm** margin over Shell-1's sphere.

## 3. Collision — 23 × UCX, simple only

| # | Hull | Verts |
|-|-|-|
| 00–15 | Enclosure staves centred at 22.5°·k, X ±3 000. The inner chord vertices sit on the bore (R 3 850), so the chord apothem is 3 776. The outer apothem is 4 480, which encloses the flanges, fins, nuts, hatches and boss | 8 each |
| 16 | Conductor: 16-gon prism, apothem 1 475. Covers the conductor, corona collar and contact shields | 32 |
| 17–22 | Insulator spokes: one hull per spoke between the windows. It runs from a root rectangle at u 1 350 (inside the conductor) to a tip rectangle at u 3 920 (inside the wall), ±400 tangential | 8 each |

* No auto-generated collision and no complex-as-simple. `CollisionTraceFlag = CTF_USE_DEFAULT`.
* The count matches the bible: 16 enclosure + 1 conductor + 6 insulator.
* The hulls are conservative. Stave chords sit up to 74 cm inside the bore, and the conductor prism is 60 … 89 cm proud of the conductor surface.
* Max analytic coverage check: 0 interior and 0 exterior render vertices fall outside the hulls. Every visible surface is backed by simple collision.

## 4. Sockets (UE space, relative to the pivot)

| Socket | Location | +X axis |
|-|-|-|
| `SOCKET_Nav_Conduit_In` | (−3 000, 0, 2 784) | (1, 0, 0). Front opening, 12 o'clock lane centre |
| `SOCKET_Nav_Conduit_Out` | (3 000, 0, 2 784) | (1, 0, 0). Rear opening, same lane |
| `SOCKET_Arc_Electrode_01` | (345, −1 004, 1 004) | Radial outward (az 45°) |
| `SOCKET_Arc_Electrode_02` | (345, 1 004, 1 004) | Radial outward (az 135°) |
| `SOCKET_Arc_Electrode_03` | (345, 1 004, −1 004) | Radial outward (az 225°) |
| `SOCKET_Arc_Electrode_04` | (345, −1 004, −1 004) | Radial outward (az 315°) |
| `SOCKET_RuptureDisc_Mount` | (0, 0, 4 342) | (0, 0, 1). Mount point for `SM_RuptureDisc_RD16` |
| `SOCKET_Inspection_Hatch_00` | (−1 400, −4 265, 0) | (0, −1, 0) |
| `SOCKET_Inspection_Hatch_01` | (1 400, 4 265, 0) | (0, 1, 0) |
| `SOCKET_Snap_Front` / `_Rear` | (∓3 000, 0, 0) | (∓1, 0, 0). Segment chaining |

The arc electrodes sit on the **triple junction** where the conductor, the epoxy collar's front face and the gas meet (R 1 420, X 345). That is where partial discharge starts in a real GIS spacer. They are placed in the 4 diagonal windows, so arcs cross open water toward the enclosure.

## 5. Materials

| Slot | Material | Params (parent `Materials/M_AOS_HeroSurface`) |
|-|-|-|
| `MS_CastAluminum` | `MI_GIS_CastAluminum` | BaseColor 0.42 / 0.43 / 0.45, Metallic 1, Roughness 0.45 |
| `MS_Conductor` | `MI_GIS_Conductor_Copper` | 0.95 / 0.64 / 0.54, Metallic 1, Roughness 0.15 (polished Cu) |
| `MS_Insulator` | `MI_GIS_Insulator_Epoxy` | 0.55 / 0.50 / 0.38, Metallic 0, Roughness 0.35 |
| `MS_Status` | `MI_GIS_Status_Live` | Emissive Cyan (0, 0.85, 1) × 6 (live state) |

These are placeholder PBR instances without textures.

## 6. Deviations and follow-ups

* **Insulator windows.** The brief asks for large pass-through apertures, so the 6 windows are about Ø 2 000 inscribed. The bible gives 900 × 600. The cone and the 6-hull collision layout follow the bible.
* **Fins.** The bible pitch of 400 gives 62.8 fins around the OD. The build uses 64 (pitch 392.7) to keep 22.5° symmetry with the staves.
* **RD-16 boss** is the intact, blind variant: the wall is not cut. A compartment-entry variant (open wall, stave 04 split around the opening, every 3rd segment) is deferred.
* Gas-tight barrier variant (every 18 000) and the IC-D severed variant are not built.
* Still to do: drive `MS_Status` through CPD / `MF_AOS_ArchSignal`, hook arc VFX (Niagara) to the electrode sockets, and add cast-Al and epoxy texture sets.

## 7. Verification (2026-11-09)

| Check | Result |
|-|-|
| Max analytic: largest inscribed lane radius (6 windows vs all 23 UCX YZ projections) | 999.98 × 4, 992.0 × 2 |
| Max analytic: render vertices inside the lanes / inside the ring band | **0 / 0** |
| Max analytic: render vertices not covered by any UCX (interior / exterior) | **0 / 0** |
| UE asset | Valid, 1 LOD, Nanite enabled |
| UE bounds vs Max bbox (Y flipped) | Δ 0.0 cm |
| UE convex elements | 23 / 23 (0 box / sphere / capsule) |
| UE sockets | 11 / 11 registered |
| UE slots | 4 / 4 assigned |
| Legacy FBX cvar | 0 during import, restored to 1 afterwards |
| Axial Shell-1 box sweep (400 × 200 × 200, roll 0° / 45° / 90°), X −4 500 → 4 500, through each of the 6 lanes | **0 hits (18 sweeps)** |
| Axial sphere sweep R 245 through each lane | **No hit (6)** |
| 36 axial line traces on a ring at R_lane − 2 around each lane | **0 hits (216)** |
| Measured lane clear radius (sphere-sweep bisection) | 999.9 × 4 / 992.0 × 2. Matches the analytic values |
| Complex trace along each lane axis | No hit |
| Ring channel: circumferential sphere-R 245 sweeps (72 segments) at R 1 753 / 2 639 / 3 526, stations X −1 899 and +1 819 | **0 hits (432 segments)** |
| Measured ring band (72 radial traces) | R 1 497.8 … 3 776.1 |
| Control: sphere R lane + 15 along the 12 o'clock lane | Hit, stave #04 |
| Control: line at the spoke azimuth (0°, R 2 600) | Hit, spoke hull #17, X −272 |
| Control: Shell-1 box on spoke 60° | Hit, spoke hull #18 |
| Control: line on the busduct axis | Hit, conductor #16 at X −3 000 |
| Control: line at R 3 820 (inside the bore, within the chord margin) | Hit, stave #04 |

Sweeps ran on a temporary actor spawned at (400 000, 400 000, 150 000) and destroyed afterwards. No actors were left in `Lvl_FirstPerson`.
