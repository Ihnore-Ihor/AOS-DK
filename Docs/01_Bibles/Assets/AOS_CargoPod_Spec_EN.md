# AOS-DK — Hero Asset #4: `SM_Cargo_Pod_Phys` — Technical Specification

Pressurized heavy salvage cargo pod. It is the 4th custom 3D model (Academic Requirement #2) and the primary movable physics actor for Requirement #3 (underwater pushable / buoyant cargo container).
Source: *Master Overview* §7.2 ("Pressurized Cargo Pod", "pushable cargo containers") and *Tower A Spatial Bible* (Shell-1 = 400 × 200 × 200). Engine: UE 5.7.4. DCC: 3ds Max 2027. Units: cm.
Status as of 2026-11-09: built, exported, imported and verified in UE 5.7.4.

## 1. Pipeline

| Step | File | Notes |
|-|-|-|
| Build (re-runnable) | `Tools/max_build_SM_Cargo_Pod_Phys.py` | Procedural pymxs build. Removes previous `CPOD_*` / `SM_Cargo_Pod_Phys` / `UCX_SM_Cargo_Pod_Phys_*` objects first. If the open scene holds other content it resets only when that scene is saved, otherwise it aborts. Runs the collision-coverage check, writes the spec JSON, **saves `SourceArt/CustomHero/SM_Cargo_Pod_Phys.max` and calls `setSaveRequired false`**. |
| Spec data | `Tools/SM_Cargo_Pod_Phys_spec.json` | Sockets (Max space), the 32 UCX points, stats. The UE step reads this file. |
| FBX | `Content/AOS_DK_Game/Environment/CustomHero/SM_Cargo_Pod_Phys.fbx` | AOS preset: cm, Z-up, smoothing groups, no animation, binary. 1 render mesh + 1 UCX (2 nodes). |
| UE import + verify | `Tools/ue_import_SM_Cargo_Pod_Phys.py` | `CPOD_MODE` = `import` / `verify` / `all`. Switches to the **legacy FBX importer** for this import only (`Interchange.FeatureFlags.Import.FBX 0`), then restores the previous value (1). Interchange drops UCX hulls. |

Run in Max, build + save: `ns={}; exec(open(r"<proj>\Tools\max_build_SM_Cargo_Pod_Phys.py", encoding="utf-8").read(), ns); ns["CPOD_RESULT"]`, then `export_fbx` on the selection (render mesh + UCX).
Run in Max, build + export + save in one call: `ns={"CPOD_EXPORT": True}; exec(...)`.
Run in UE (`execute_python`): `g={"CPOD_MODE":"import"}; exec(open(<proj>/Tools/ue_import_SM_Cargo_Pod_Phys.py, encoding="utf-8").read(), g); result=g["result"]`, then the same call with `"verify"`.

**Axes.** Max: +X is the pod's long axis and **front**, +Z is up. UE maps (x, y, z) → (x, −y, z), so Max +Y is UE −Y (left side when facing +X). The pivot is on the hull axis at mid-length.

**Dirty-flag note.** 3ds Max 2027 marks a freshly built scene as modified again once its UI goes idle after the call returns (a deferred panel refresh), and the FBX exporter does the same. The script therefore (1) leaves the Modify panel and flushes posted messages before each save, and (2) arms a one-shot 1.5 s UI timer that saves the unchanged scene again and clears the flag. Verified: `getSaveRequired()` = false after the call has finished.

## 2. Geometry (as built)

| Element | Value |
|-|-|
| Pressure hull | Octagonal prism, across flats 164 (apothem 82), 4 cm corner bevels, X ±165. Flats face ±Y / ±Z |
| End domes | Faceted octagonal frusta, X 164 → 176.5, apothem 81.5 → 76 → 60 → 30 |
| Structural ribs | 4 at X −128 / −45 / +45 / +128. 16 wide, 7 proud (apothem 89), 45° chamfers both sides |
| Impact bumpers (×2) | Steel octagonal frame X ±176 … ±190 (apothem 86 / 64) with a + cross (10 × 14 bars) and a 30 × 30 hitch block. Rubber impact ring X ±190 … ±200 (apothem 80 / 66). 4 diagonal gussets tie the frame to the dome |
| Tow points | Chrome clevis (2 cheeks 12 × 18 × 5) + Ø 7 pin on a vertical axis at X ±194, recessed 6 cm behind the rubber face |
| Cradle saddles | 2 at X ±105, 24 wide, Y ±74, bottom Z −100. They follow the lower octagon faces |
| Skid runners | 2 at Y ±62 (22 wide), Z −112 … −94, X ±148 flat with sled up-turns to X ±172 |
| Rubber skid pads | Y 53 … 71 (each side), X ±140, Z −118 … −112. Flat contact patch 280 × 18 per runner |
| Pad-eyes (×4) | On the upper diagonal faces at X ±152: doubler 26 × 30 × 4, lug cheek 22 × 7 × 11, forged eye ring R 9 / tube 3.5, chrome D-shackle bow R 8 / tube 2.2 with pin bosses. Eye centres 102 from the axis |
| Recessed valve inspection hatch | +Y face (UE −Y), X −87. Coaming Ø 60 / Ø 46 bore, 6 proud; cover 4.5 below the coaming rim; rubber seal; 12 chrome bolts |
| Pressure-relief valve | On the hatch cover: Ø 11 body, bonnet, stem, Ø 16 handwheel with spokes, Ø 4.8 outlet pipe rising +Z inside the recess, Ø 6.4 nozzle (tip Z +17) |
| Magnetic latching plate | Top flat, centred: painted frame 64 × 52 × 3, chrome strike plate 56 × 40 × 2, 2 emissive status strips |
| Status emissive plate | −Y face (UE +Y), X +87: frame 50 × 30, emissive panel 42 × 22, 4 bolts |
| Bounds (UE) | Min (−200, −98.8, −118), max (200, 89, 89). Size **400 × 187.8 × 207** |
| Render mesh | 102 parts merged. 6 800 verts / 13 252 tris (Max). UV ch1 flattened, 0 overlapping faces. Faceted smoothing (custom solids 15°, primitives keep their own groups). Nanite ON (LOD0 fallback 4 491 verts) |

## 3. Collision — exactly 1 × UCX, simple only

`UCX_SM_Cargo_Pod_Phys_01`: one convex hull, **32 vertices**, 30 faces (60 tris).

| Ring | X | Profile (YZ) |
|-|-|-|
| End | ±200 | Sharp octagon, apothem 88 (covers the rubber ring and the steel frame) |
| Full | ±172 | Upper half of a sharp octagon, apothem 90 (covers the ribs), then straight down to the skid-pad corners (±73, −118) |

* Hull volume 13.12 m³ (full section 3.33 m²). Simple-collision extents: X ±200, Y ±90, Z −118 … +90.
* Tightness: 1 cm over the ribs, 0 at the runner sides, pad bottoms and bumper faces. The underside is one flat 344 × 146 face at Z −118, so the pod sits stably on docks or the seabed and cannot roll on its skids.
* Tapered noses: the bottom rises from Z −118 (X ±172) to −88 (X ±200), so the pod rides over dock edges instead of snagging on them.
* Max coverage check: **0 of the core render vertices** (hull, ribs, domes, bumpers, saddles, runners, pads, hatch coaming, plates) lie outside the hull. Visual-only details — pad-eye lugs, eyes and shackles, the valve and its handwheel — sit outside (3 977 of 4 170 detail vertices).
* No auto-generated collision and no complex-as-simple. `CollisionTraceFlag = CTF_USE_DEFAULT`.

## 4. Sockets (UE space, relative to the pivot)

| Socket | Location | +X axis | Use |
|-|-|-|-|
| `SOCKET_Tow_Front` | (194, 0, 0) | +X | Front clevis pin: tether / winch attach |
| `SOCKET_Tow_Rear` | (−194, 0, 0) | −X | Rear clevis pin |
| `SOCKET_VFX_Leak_00` | (−87, −89, 17) | +Z | Pressure-relief nozzle tip: bubble-leak Niagara |
| `SOCKET_Lift_FL` / `_FR` | (152, ∓72.1, 72.1) | Outward diagonal normal | Front pad-eye centres (crane / LARS hook) |
| `SOCKET_Lift_RL` / `_RR` | (−152, ∓72.1, 72.1) | Outward diagonal normal | Rear pad-eye centres |
| `SOCKET_MagLatch` | (0, 0, 86) | +Z | Magnetic strike plate: salvage retrieval / grab point |

The three required sockets are the tow and VFX sockets. The lift and mag-latch sockets are extras for crane and salvage gameplay.

## 5. Materials

| Slot | MI | Values |
|-|-|-|
| `MS_PaintSteel_Worn` | `MI_CargoPod_PaintSteel_Worn` (new) | Safety orange-yellow, base colour (0.80, 0.30, 0.015) linear, metallic 0.15, roughness 0.62 |
| `MS_HydraulicChrome` | `MI_Hydraulic_Chrome` (shared, not modified) | Metallic 1, roughness 0.08 |
| `MS_RubberSkid` | `MI_Rubber_Seal` (shared, not modified) | Metallic 0, roughness 0.85 |
| `MS_StatusEmissive` | `MI_CargoPod_Status` (new) | Dracula Green (0.08, 0.955, 0.198), intensity 6 |

All MIs are parented to `M_AOS_HeroSurface` (BaseColor / Metallic / Roughness / EmissiveColor / EmissiveIntensity, no textures). "Worn" is a colour and roughness choice; a texture wear mask would need a new parent material.

## 6. Physics data (for Requirement #3)

| Quantity | Value |
|-|-|
| Displaced volume (UCX) | 13.12 m³ → 13 450 kg of seawater (ρ 1.025) |
| Chaos mass, default density | 1 226 kg (UE default density with `RaiseMassToPower` 0.75) |
| Centre of mass (UE) | (0, 0, −17.1): below the hull axis because of the skids. This gives a natural self-righting moment |

Suggested setup for the movable actor (not yet implemented): `Mobility = Movable`, `Simulate Physics = true`, collision on the single convex hull, `MassInKgOverride` chosen for push feel, and a buoyancy force for slightly negative or neutral buoyancy applied at the centre of mass. Tow and lift sockets serve as attach points for constraints or cables.

## 7. Verification (UE 5.7.4, 2026-11-09)

| Check | Result |
|-|-|
| Static Mesh valid | ✅ 1 LOD, LOD0 fallback 4 491 verts |
| Nanite | ✅ enabled |
| Bounds | ✅ (−200, −98.8, −118) … (200, 89, 89). 0.0 cm difference from the Max bbox |
| Simple collision | ✅ **1 convex element**. Box / sphere / capsule / tapered capsule = 0 / 0 / 0 / 0. `CTF_USE_DEFAULT` |
| Sockets | ✅ 8 / 8 registered (3 required + 5 extras), positions match the spec |
| Material slots | ✅ 4 / 4 assigned |
| Importer cvar | ✅ legacy FBX for the import, `Interchange.FeatureFlags.Import.FBX` restored to 1 |
| Skid contact | ✅ Upward traces hit Z −118, normal (0, 0, −1), at both runners and the centreline |
| Pad-eyes visual only | ✅ Simple traces through all 4 eye centres miss. Complex traces hit the eyes at X ±164.5 |
| Valve visual only | ✅ Simple trace misses, complex trace hits the stem at Y −95.5 |
| Shell-1 push probes (400 × 200 × 200 box sweeps) | ✅ Front, rear, side, top and low nose stop at 400 / −400 / 190 / 190 / 400 with clean axial normals (±X, +Y, +Z). Nothing snags |
| Chaos body | ✅ Simulating body created; mass 1 226 kg, CoM Z −17.1 |
| 3ds Max scene | ✅ `SourceArt/CustomHero/SM_Cargo_Pod_Phys.max` saved, `getSaveRequired()` = false |

The Python API does not expose `KConvexElem` vertex data, so the 32-vertex count is checked on the Max side (UCX node = 32 verts, all extreme points of the hull).
