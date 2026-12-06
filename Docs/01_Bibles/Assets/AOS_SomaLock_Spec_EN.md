# AOS-DK — Hero Asset #2: `SM_Breach_SomaLock` — Technical Specification

Deformed SOMA-type armoured lock. Breach Type 2 and fast-travel shaft entry (`/mnt/x4`, C-05; main entry of C-01 `/home/a03`).
Source: *Tower A Spatial Bible* §3.2. Engine: UE 5.7.4. DCC: 3ds Max 2027. Units: cm.

## 1. Pipeline

| Step | File | Notes |
|-|-|-|
| Build (re-runnable) | `Tools/max_build_SM_Breach_SomaLock.py` | Procedural pymxs build. Deletes previous `SOMA_*` / `UCX_SM_Breach_SomaLock_*` objects first. Writes the spec JSON and runs analytic clearance checks. |
| Spec data | `Tools/SM_Breach_SomaLock_spec.json` | Sockets (Max space), lens, UCX report, stats. Consumed by the UE step. |
| FBX | `Content/AOS_DK_Game/Environment/CustomHero/SM_Breach_SomaLock.fbx` | AOS preset: cm, Z-up, smoothing groups, no animation. 1 render mesh + 18 UCX. |
| UE import + verify | `Tools/ue_import_SM_Breach_SomaLock.py` | `SOMA_MODE` = `import` / `verify` / `all`. Forces the **legacy FBX importer** for this task only (cvar `Interchange.FeatureFlags.Import.FBX` 0, then restored). Interchange ignored `FbxImportUI` and dropped the UCX hulls. |

Run in Max: `ns={}; exec(open(r"<proj>\Tools\max_build_SM_Breach_SomaLock.py").read(), ns); ns["SOMA_RESULT"]`. Then export the selection (render mesh + UCX).
Run in UE (`execute_python`): `g={"SOMA_MODE":"all"}; exec(open(<proj>/Tools/ue_import_SM_Breach_SomaLock.py).read(), g); result=g["result"]`.

**Axes.** Max: +X is the traversal axis (entry at −X), +Y is the slide direction (pocket side), +Z is up. UE maps (x, y, z) → (x, −y, z), so in UE the pocket is on **−Y** and the free lens on **+Y**. The pivot is the tunnel axis at mid-length.

## 2. Geometry (as built)

| Element | Value |
|-|-|
| Frames (entry / exit) | OD 1 200, thickness 120, bore Ø 820. Outer faces at X ∓420. 36 × M-hex bolts R 565 + 24 × R 470 per face. Several entry bolts sheared |
| Chamber | Length 600 between frames. Shell R 415…480, recessed 5 cm behind the bore. 3 hoop stiffeners (R 530). 12 radial gussets; the 75° gusset is buckled (hull stress) |
| Pressure seals | Rubber tori R 425 / r 12 on both frame faces (inner edge R 413). Interior seam seals R 411. Leaf face seals R 398. Wiper strips at the pocket mouth |
| Leaf | Titanium disc Ø 860 × 80, X −510…−430 (10 cm seal gap to the frame face). **Jammed at 60 % travel**: centre offset 516 along the slide axis. Radial ribs, bolt ring and leading-edge armour band on the visible sector |
| Door pocket | 900 × 900 housing (Y 440…1 320, Z ±450), depth 125 (100 slot + armour). 3 vertical ribs, bolted flange bands, rear end plate, hydraulic manifold, stencil plate. **Upper mouth lip buckled** into the leaf path; it clashes with the top lug, which is the visual cause of the jam |
| Guide rails | Top and bottom, Z ±438…470, Y −60…405, bolted |
| Actuators | 2 × cylinder Ø 45 / rod Ø 22, axis plane X −600, Z ±300. Rear trunnion on the pocket face, rod clevis on leaf lugs (Y 370). **Top: bent.** Barrel kinked about 8° at a cracked collar, rod buckled with a knuckle. **Bottom: ruptured.** Barrel torn at Y ≈ 910 (petals, exposed piston), front barrel displaced, 2 blown hoses dangling |
| Status light bar | Arc on the entry frame face, R 545, 102°…168° (upper-left). 6 lamps with emissive lenses and hoods |
| Terminal plate | 100 × 80 bolted plate on the entry frame (lower-left, 225°), mount pad, port LED, conduit, junction box |
| Bounds (UE) | Min (−711, −1 345, −600), max (432, 600, 609). Size 1 143 × 1 945 × 1 209 |
| Render mesh | 268 parts merged. 18 830 verts / 36 636 tris (Max). UV ch1 flattened, 0 overlapping faces. Nanite ON |

### Clear passage (class C1)
The free lens is the bore circle (R 410) minus the leaf circle (R 430 at +516). Its **inscribed circle is Ø 496**, centred at Max Y −162 / UE Y **+162**, Z 0. The lens height at that centre is 753.
Shell-1 (400 × 200 × 200) travelling along X needs a section half-diagonal of 141 cm. That leaves a **107 cm** margin to the lens boundary on every side.

## 3. Collision — 18 × UCX, simple only

| # | Hull | Verts |
|-|-|-|
| 00–11 | Tunnel staves every 30°, X −420…420. Inner chord tangent to R 410 (apothem), outer chord encloses the OD | 8 each |
| 12 | Leaf: 16-gon prism circumscribing R 430, with an edge tangent facing the lens | 32 |
| 13 | Door pocket + mouth lip + lugs (Y 345…1 345) | 8 |
| 14–15 | Guide rails, top and bottom | 8 each |
| 16 | Top (bent) actuator housing | 8 |
| 17 | Bottom (ruptured) actuator housing | 8 |

* No auto-generated collision and no complex-as-simple: `CollisionTraceFlag = CTF_USE_DEFAULT`.
* Small dressing (hoses, light bar, terminal plate, bolts) has no collision. All of it sits outside the bore.
* The leaf is baked into this static, jammed variant. The bible's separate `AOS_ArchMovable` leaf component is **deferred** until the terminal-driven unlock is implemented.
* This build adds hulls #13–15 to the bible's count of 15 (pocket and rails). The actuators use UCX boxes instead of UCP.

## 4. Sockets (UE space, relative to the pivot)

| Socket | Location | +X axis |
|-|-|-|
| `SOCKET_Nav_In` | (−900, 162, 0) | (1, 0, 0) |
| `SOCKET_Nav_Out` | (700, 162, 0) | (1, 0, 0) |
| `SOCKET_Terminal_Mount` | (−441, 364, −364) | (−1, 0, 0), facing out of the plate |
| `SOCKET_VFX_Spark_00` | (−706, −858, −485) | (−0.23, 0.61, −0.76), blown hose #1 end (ruptured cylinder) |
| `SOCKET_VFX_Spark_01` | (−699, −1 020, −226) | (−0.36, 0.89, −0.27), blown hose #2 end |
| `SOCKET_VFX_Bubbles_00` | (−600, −890, −300) | (0, 0, 1), rupture gap → `M_FX_Vapor` (dark) |
| `SOCKET_VFX_Bubbles_01` | (−600, −980, 330) | (0, 0, 1), bent-cylinder collar crack |
| `SOCKET_Light_Status_00…05` | X −468 on the R 545 arc: (164, 520), (260, 479), (347, 421), (421, 347), (479, 260), (520, 164) | (−1, 0, 0) |

Bible naming is used, so the single "Spark" socket is `SOCKET_VFX_Spark_00` / `_01`.

## 5. Materials

| Slot | Material | Params (parent `Materials/M_AOS_HeroSurface`) |
|-|-|-|
| `MS_Armor` | `MI_Titanium_Armor_Worn` | BaseColor 0.18 / 0.19 / 0.20, Metallic 1, Roughness 0.52 |
| `MS_Hydraulic` | `MI_Hydraulic_Chrome` | 0.80 grey, Metallic 1, Roughness 0.08 |
| `MS_Seal` | `MI_Rubber_Seal` | 0.012 black, Metallic 0, Roughness 0.85 |
| `MS_Status` | `MI_Lock_Status` | Emissive Red (1, 0.02, 0.01) × 6 (jammed state) |

These are placeholder PBR instances, without textures. Still to do: drive `MS_Status` through CPD / `MF_AOS_ArchSignal` (Jammed: Red, Mode 3, Flicker 7, Intensity 6 → Unlocked: Cyan, Mode 0, Intensity 4) and add a worn-titanium texture set.

## 6. Verification (2026-11-09)

| Check | Result |
|-|-|
| Max analytic: render verts vs lens circle | min distance 248.0 = R (tangent at the bore, by design) |
| Max analytic: every UCX YZ projection vs lens | ≥ 0.0 cm (stave 06 and leaf hull are tangent). Max hull = 32 verts |
| UE asset | valid, 1 LOD, Nanite enabled |
| UE bounds vs Max bbox (Y flipped) | Δ 0.0 cm |
| UE convex elements | 18 (0 box / sphyl / sphere) |
| UE sockets | 13 / 13 registered |
| UE slots | 4 / 4 assigned |
| Simple sweep: Shell-1 box 400 × 200 × 200 along the lens axis (X −1 500 → 1 300) | **No hit** |
| Simple sweep: sphere R 240 along the lens axis | **No hit** |
| 72 line traces on a R 245 ring around the lens axis | **0 hits** |
| Measured clear radius (72 radial traces), leaf plane / mid-tunnel | **248.0 / 248.0** |
| Control: sphere R 256 (larger than the lens) | hit on the leaf hull (#12), as expected |
| Control: Shell-1 box offset into the leaf side | hit on the pocket hull (#13) |
| Control: line through the frame (Z 500) | hit on stave #03 at X −420 |
| Complex trace along the lens axis | No hit |

Sweeps ran on a temporary actor spawned at (400 000, 400 000, 150 000) and destroyed afterwards. No actors were left in `Lvl_FirstPerson`.
