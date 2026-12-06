# AOS\_TowerA\_Spatial\_Bible — Tower A “User Interface”

Engine: UE 5.7.4 (no upgrade). Units: 1 UU = 1 cm. Axes: +X — east, +Y — north, +Z — up. All dimensions are in cm unless stated otherwise; metres are given in parentheses.
Sources of truth (take priority over the report): `Ocean Optics Setup Lvl\_FirstPerson.md` (optics, depth controller, marine snow), `Lab3 HUD Enemies Energy.md` (energy, HUD, demons, collisions), `Subdrone attacker setup.md` (drone formation), `game development.txt` (concept, terminal architecture).

## 0\. Deviations from the “Tower A Location Architectural Report”

|Report item|Decision in this document|Reason|
|-|-|-|
|Absorption R 0.0033 / G 0.0016 / B 0.0011; Kd ≈ 0.528 m⁻¹|Not applied. The values from Ocean Optics apply: SLW Absorption 1/(0.0039, 0.0008, 0.00065) cm⁻¹; PP Absorption (0.030, 0.0092, 0.0075) m⁻¹, Fog 0.0002 cm⁻¹; Kd\_PAR 0.0725 m⁻¹|The project values are already configured and verified in PIE. All visibility distances below are derived from them|
|Loading Range 600–800 m|200–320 m depending on the grid (item 1.5)|Fog transmittance τ = e^(−0.02·d): 1 % at 230 m, 0.1 % at 345 m. Geometry beyond 350 m underwater yields not a single pixel|
|Marine Snow on Niagara|Remains `AAOSMarineSnowField` (ProceduralMesh + WPO, 1 draw call)|Already implemented, 0 CPU per particle|
|SimplygonHLODRemeshingBuilder|Built-in HLOD: Instancing + Approximated Mesh|Simplygon requires a separate licence|
|Substrate / Mean Free Path|Not used|Water — SingleLayerWater + PP material, already configured|
|“10×10×16 km”|10×10×16 km — the shell of the entire cluster (Towers A, B, C, Generator). Tower A occupies the upper 1.6 km|Matches the configured 1.6 km column (EHF falloff 0.001, depth controller down to 1600 m)|

\---

## 1\. Macro-topology and coordinate grid

### 1.1 Cluster shell

|Parameter|Value (cm)|Value (m)|
|-|-|-|
|X, Y|−500 000 … +500 000|10 × 10 km|
|Z (top, spires above water)|+20 000|+200|
|Z = 0|waterline, plane of `WaterBodyOcean`|0|
|Z (cluster bottom, Generator Hall)|−1 600 000|−16 000|
|Tower A|0 … −160 000|0 … −1 600|
|Tower B (reserve)|−160 000 … −600 000|−1 600 … −6 000|
|Tower C (reserve)|−600 000 … −1 550 000|−6 000 … −15 500|
|Generator Hall (reserve)|−1 550 000 … −1 600 000|−15 500 … −16 000|

The boundaries of Towers B and C are a reserve. This document does not specify them.

### 1.2 Large World Coordinates

|Parameter|Value|
|-|-|
|LWC|Always enabled in 5.7 (double transforms, tile-relative positions on the GPU). There is no separate toggle|
|float32 precision at the edge of Tower A (\|x\| = 500 000)|ULP 0.031 cm|
|Precision on the diagonal (707 107)|ULP 0.0625 cm|
|Precision at the cluster bottom (1 600 000)|ULP 0.125 cm|
|World Settings → Enable World Origin Rebasing|**false** (incompatible with World Partition)|
|World Settings → KillZ|−1 650 000 (cluster world); −175 000 (separate Tower A test level)|
|World Settings → Enable World Bounds Checks|true|
|Materials|Tiling and `frac` — from `Camera Relative World Position` or local coordinates. Do not use `frac(AbsoluteWorldPosition / small period)`|
|Niagara|Systems near the camera — Local Space. World systems — standard Niagara LWC positions|
|Marine snow|Unchanged: the wrap is already computed relative to the camera (Box 4000)|

Conclusion: at distances up to 16 km neither precision nor rebasing is needed. There are no separate LWC settings.

### 1.3 Vertical zoning of Tower A

The axis stack (of a vertical tower) consists of three parts: **Crown** (above the Slab, roof underwater), **Stalactite** (hangs beneath the Slab), **Stalagmite** (grows from the sector floor). The stalactite and stalagmite of the same axis meet in the junction band.

|Layer|Z, cm|Z, m|Content|Light zone (`AAOSOceanDepthController`)|
|-|-|-|-|-|
|S0 Surface|+20 000 … 0|+200 … 0|Pontoon Atoll, Mainframe Socket, mast spires|Surface|
|S1 Crowns|0 … −18 000|0 … −180|Flooded upper city (“Digital Illusion”), roofs at −8 … −35 m, Socket shaft|Epipelagic 0–40 / mesopelagic 40–150|
|S2 Kikutake Slab|−18 000 … −23 000|−180 … −230|Hollow caisson mega-slab (item 2.3)|Bathypelagic (sun = 0)|
|S3 Stalactites|−23 000 … −86 000|−230 … −860|Inverted towers, clusters C-02, C-03|Bathypelagic|
|S4 Junction band|−82 000 … −98 000|−820 … −980|Meeting of stalactites and stalagmites, main junction A-0 at −885 … −915 m, ring bus, GIS busducts|Bathypelagic|
|S5 Stalagmites|−94 000 … −160 000|−940 … −1 600|Ascending pylons|Bathypelagic|
|S6 Transition to Tower B|−155 000 … −170 000|−1 550 … −1 700|Sector floor (Bus Plate), 3 shafts TB-1…TB-3|Bathypelagic (extend the controller below 1600 m)|

Key marks:

|Event|Z, cm|
|-|-|
|Crown roofs|−800 … −3 500|
|Top of the Slab / bottom of the Slab|−18 000 / −23 000|
|Main junction: bottom of disc A-0↓ / top of disc A-0↑|−88 500 / −91 500 (gap 3 000)|
|Ring bus and busduct axes D-1…D-6|−90 000|
|Junctions of paired axes (IC-P)|−82 000 … −98 000|
|Floor of sector A / boundary of Tower B|−160 000|

### 1.4 Planned layout

30 towers = 2 mega-towers (axis A-0) + 4 explorable + 24 background monoliths (80 %).

|Ring|r, cm|Number of axes|Composition|
|-|-|-|-|
|R0|0|1|A-0 (mega-pair A-0↓ / A-0↑)|
|R1|40 000 … 70 000|9|explorable A-3, S-2, S-5, X-4; monoliths M-01 … M-05|
|R2|90 000 … 150 000|12|monoliths M-06 … M-17|
|R3|150 000 … 300 000|7|monoliths M-18 … M-24 (Slab edge r = 300 000)|
|Horizon|150 000 … 500 000|18 spires|masts above water only, HLOD|

|Axis|(X, Y), cm|Role|Cluster|Cluster Z, cm|
|-|-|-|-|-|
|A-0|(0, 0)|mega-pair, junction|C-04 `/dev/bus`|−88 500 … −91 500 + D-1|
|A-3|(−48 000, 22 000)|crown, housing|C-01 `/home/a03`|−9 800 … −5 200|
|S-2|(35 000, −30 000)|stalactite, utilities|C-02 `/var/s2`|−36 000 … −32 000|
|S-5|(20 000, 40 000)|stalactite, system|C-03 `/sys/s5`|−83 000 … −78 000|
|X-4|(−20 000, −55 000)|evacuation lift / Mount Point|C-05 `/mnt/x4`|−42 000 … −39 000|
|Socket|(−60 000, 0)|dock shaft Ø 6 000, 0 … −26 500|—|—|

Monolith placement rules:

* Distance between surfaces — ≥ 15 000.
* From the guardian's route axis — ≥ 6 000 (AOS\_Guardian\_Kinematics, item 2.1).
* Stalactite: square or octagon, 6 000 … 9 000 in plan, tip at −50 000 … −98 000.
* Stalagmite: Ø 8 000 … 15 000.
* Crown: 4 000 × 4 000 … 8 000 × 6 000, roof −800 … −3 500.

Horizon spires: lattice masts Ø 600 … 1 200, height above water 2 500 … 12 000. Obstruction lights — Red, 0.5 Hz.

### 1.5 World Partition (Runtime Spatial Hash)

Loading Range calculation: LR ≥ D\_vis + v\_max · t\_stream.

* v\_max = 2 000 cm/s: afterburner ×1.8 of the cruise speed ≈ 1 100 cm/s. Verify against `BP\_Shell`.
* t\_stream = 3 s, hence a margin of 6 000.
* An actor in a cell is guaranteed to be loaded if it is closer than LR (the cell containing it intersects the circle).

|Runtime Grid|Cell Size|Loading Range|D\_vis (justification)|What is in the grid|HLOD Layer|
|-|-|-|-|-|-|
|`Grid\_Mega`|102 400|64 000|silhouette 230 m + module size|modules A-0, Slab, busducts, monoliths|`HL\_A\_Instanced`|
|`Grid\_Arch`|25 600|32 000|230 m (τ\_fog 1 %) + 60 m|facade modules, breaches, crowns|`HL\_A\_Instanced`|
|`Grid\_Interior`|12 800|20 000|115 m (τ\_fog 10 %) + 60 m|walls and props of interiors, doors|—|
|`Grid\_Props`|12 800|12 800|60 m (prop culling ≤ 60 m)|small props, algae|—|
|`Grid\_Gameplay`|12 800|25 600|demon AggroRadius 18 m + spawner route|spawners, terminals, pneumatic-post hatches, semaphores|—|

|HLOD Layer|Layer Type|Cell Size|Loading Range|Purpose|
|-|-|-|-|-|
|`HL\_A\_Instanced`|Instancing|51 200|64 000|Emissive monolith markers at 230–640 m in the lightless zone. Material `MI\_HLOD\_EmissiveOnly` (albedo 0, emissive only)|
|`HL\_A\_Spires`|Approximated Mesh|204 800|600 000|Spires and crowns above water, visible from the Atoll. Ray Tracing Far Field enabled|

Not spatially loaded (Always Loaded):

* `AOS\_OceanDepthController`, `AAOSMarineSnowField`, `WaterBodyOcean`;
* the guardian and its routes;
* the pneumatic-post registry (item 4.5);
* `UTerminalWorldSubsystem` (this is a subsystem, not an actor).

**Vertical streaming via Runtime Data Layers.** The Spatial Hash is two-dimensional: a cell loads the entire 1.6 km vertical column. Therefore the content is divided into layers by depth.

|Data Layer (Runtime)|Z, cm|Overlap|
|-|-|-|
|`DL\_A0\_Surface`|+20 000 … −4 500|1 000|
|`DL\_A1\_Crowns`|−3 500 … −19 000|1 000|
|`DL\_A2\_Deck`|−17 000 … −24 000|1 000|
|`DL\_A3\_StalactiteHi`|−23 000 … −56 000|2 000|
|`DL\_A4\_StalactiteLo`|−54 000 … −86 000|2 000|
|`DL\_A5\_Junction`|−82 000 … −98 000|2 000|
|`DL\_A6\_StalagmiteHi`|−96 000 … −128 000|2 000|
|`DL\_A7\_StalagmiteLo`|−126 000 … −160 000|2 000|
|`DL\_A8\_TransitionB`|−156 000 … −170 000|—|
|`DL\_A\_Global`|entire column|Always Loaded|

Control: `UAOSDepthStreamingSubsystem : UWorldSubsystem` (`Source/AOS\_DK/Environment/Streaming/`). Ticks at 4 Hz and reads the Z of the view target camera. Sets the state via `UDataLayerManager::SetDataLayerInstanceRuntimeState`.

|Distance from camera Z to the layer boundary|State|
|-|-|
|≤ 25 000 (D\_vis + margin)|Activated|
|25 000 … 50 000|Loaded|
|> 50 000|Unloaded|
|Hysteresis|3 000|

Asset rule: no actor crosses more than one layer. Mega-towers are assembled from modules no taller than 6 400 (see the DF rule, item 3.0.4). A module's layer is determined by the Z of the centre of its bounds.

### 1.6 Background monoliths: three layers by depth and Jerlov II fog

Pixel signal underwater (Ocean Optics, item 0): `Out = lerp(FogColor, SceneColor · T\_rgb, F)`, where T = e^(−a·d), a = (0.030, 0.0092, 0.0075) m⁻¹, F = e^(−0.02·d). The signal multiplier is T·F:

|d, m|T·F (R)|T·F (G)|T·F (B)|F|Conclusion|
|-|-|-|-|-|-|
|10|0.607|0.747|0.760|0.819|Full colour|
|20|0.368|0.558|0.577|0.670||
|35|0.174|0.360|0.382|0.497|Legibility limit for Red / Orange / Pink|
|60|0.050|0.173|0.192|0.301|Prop culling limit|
|115|0.0032|0.035|0.042|0.100|Limit of the “legible” layer|
|150|0.00055|0.0125|0.016|0.050||
|230|0.00001|0.0012|0.0018|0.010|Silhouette limit|
|350|≈0|0.00004|0.00007|0.0009|Nothing|

If `MaxDepth` in `MI\_UnderwaterPostProcess\_AOS` is < 35 000, absorption does not grow beyond it and the limits shift. Check the value in the MI.

**Layers by depth** (monolith appearance):

|Layer|Z|Lighting|Facade material|Emissive (CPD, item 3.0.3)|
|-|-|-|-|-|
|I Photic|0 … −15 000|Sun (LF caustics), Sky × e^(−0.0725·z)|`MI\_Concrete\_BoardFormed` full (detail normal, AO)|Windows Yellow 2.0, ≤ 10 % of windows. No markers|
|II Upper bathypelagic|−15 000 … −90 000|No sun. Shell headlights (2 × 5 200 lm), emissive|No detail normal on HLOD. Roughness 0.85|Data-stream lines Cyan 4.0 (vertical strips 60 cm, pitch 2 400). Depth rings Green 6.0|
|III Lower bathypelagic|−90 000 … −160 000|Emissive and headlights only|Same as II|Lines Purple 4.0 (shift toward the Tower C palette). Depth rings Green 6.0|

**Depth rings** (reference for the Depth-Compass):

* A horizontal emissive strip of 120 cm around the perimeter of every monolith at every 10 000 along Z.
* The number of strip gaps (length 300) = hundreds of metres: −300 m → 3 gaps.
* Every 50 000 — a double Cyan strip.
* Implementation: kit module `SM\_Kit\_DepthBand\_\*` without light.

**Layers by distance** (apply in all zones):

|Band|d|Geometry|What is legible|
|-|-|-|-|
|A Legible|0 … 11 500|Nanite in full, Lumen surface cache, DF, props per table 5.5|Texture, colour up to 35 m|
|B Silhouette|11 500 … 23 000|The same Nanite meshes (`Grid\_Arch`), props culled|Shape; Cyan/Green emissive|
|C Phantom|23 000 … 64 000|`HL\_A\_Instanced`, `MI\_HLOD\_EmissiveOnly`|Emissive ≥ 4 only in the lightless zone (fog background there ≈ 0)|
|> 64 000 underwater|—|nothing|—|

Signal colour rule: Red / Orange / Pink / Yellow — only for objects that the player must read from ≤ 35 m. Signals for > 35 m — only Cyan / Green / Purple. The exception is the FogExempt stencil (item 5.4), reserved for the guardian.

\---

## 2\. Two central mega-towers and the energy junction

### 2.1 A-0↓ — inverted skyscraper

|Parameter|Value|
|-|-|
|Attachment|Underside of the Slab, Z −23 000. Capital flare 26 000 (across flats), height 6 000|
|Shaft|Octagon: 18 000 across flats at Z −29 000, linear taper to 12 000 at Z −86 000|
|Length from the Slab to the bottom of the disc|65 500 (655 m)|
|Lower collar|Z −86 000 … −88 500, Ø 16 000. Contains disc IC-M (thickness 1 200)|
|Inner core|Vertical bus shaft Ø 6 000. Access — through the collar chambers (RD-20)|
|Facade|Caisson modules 800 × 900 (width × floor height). Caisson depth 240|
|Modularity|Shaft segment 6 400 tall, 8 faces. Each segment is a separate Packed Level Actor in its own Data Layer|

### 2.2 A-0↑ — ascending skyscraper

|Parameter|Value|
|-|-|
|Base|Sector floor, Z −160 000. Plinth Ø 30 000 × 3 000|
|Shaft|Cylinder (Kikutake pylon) Ø 22 000 at Z −157 000, tapering to Ø 14 000 at Z −94 000. At Z −135 000 Ø ≈ 18 970|
|Height to the top of the disc|68 500 (685 m)|
|Upper collar|Z −94 000 … −91 500, Ø 16 000. Contains disc IC-M|
|Guardian vent shaft V-3|Azimuth 180°, Z −135 000. Entrance 6 000 × 6 000, depth 30 000|
|Modularity|Ring segments 6 400 tall, 16 sectors of 22.5°|

### 2.3 Kikutake Slab (void slab, Matsui)

|Element|Value|
|-|-|
|Boundaries|Disc r ≤ 300 000, top Z −18 000, bottom Z −23 000|
|Upper / lower chord|Concrete 800 / 800|
|Hollow core|3 400 tall. Ribs 600 thick, grid 2 400. Cell 1 800 × 1 800 × 3 400 (class C3, item 3.0.1)|
|Oculi (through)|Ø 4 000 on a 24 000 grid|
|Player passages|Oculi + breaches in the chords (type 1)|
|Collision|Chords — UBX per 2 400 × 2 400 module. Ribs — one UBX per rib|

### 2.4 GIS busducts (scaled IEC 62271-203)

Single-phase coaxial scheme: a conductor at the centre of a metal enclosure. A ratio of enclosure radius to conductor radius equal to e (ln(R/r) = 1) minimises the field strength at the conductor; the rule is preserved under scaling. An annular space remains between the conductor and the enclosure, through which one can swim.

|Type|Enclosure OD|Wall|ID|Conductor Ø = ID / e|Radial gap of the annulus|Class|
|-|-|-|-|-|-|-|
|Trunk D-1 … D-6|8 000 (80 m)|150|7 700|2 830|2 435|C3|
|Feeder F|5 000 (50 m)|120|4 760|1 750|1 505|C3|
|Ring bus|torus, major axis r 20 000, cross-section OD 8 000|150|7 700|2 830|2 435|C3|

|Element|Trunk|Feeder|
|-|-|-|
|Segment between flanges|6 000|6 000|
|Flange|OD + 800, thickness 120, 96 bolts Ø 120|OD + 600, thickness 100, 64 bolts Ø 100|
|Support insulator (non-hermetic), every 6 000|Cone, 6 windows 900 × 600|Cone, 4 windows 700 × 500|
|Gas-tight barrier, every 18 000 (compartment)|No windows; every third destroyed, breach ≥ 600 × 400|Same|
|Cooling fins on the outside|80 × 300, pitch 400|60 × 200, pitch 400|
|Inspection hatches|Ø 300, 2 per segment|Ø 200|

Routing:

* D-1 … D-6 radially from the ring bus (r 24 000) to the monolith axes at r 60 000 … 120 000, azimuths 0°, 60°, …, 300°.
* D-1 (azimuth 0°) — explorable (C-04).
* D-4 (azimuth 180°) — guardian route zone GS-02.
* Segment collision: enclosure — 16 UCX rivets (22.5°); conductor — 1 UCX (16-sided prism); insulator — 6 UCX (between the windows).

### 2.5 Rupture Discs — entrances into compartments

Lore: burst pressure P\_burst = 1.35 · P\_work (range 1.2–1.5). The discs were ruptured outward by the hydrostatic pressure of the Hydro-Synthesizer.

|Type|Ø nominal|Where|Thickness (Al)|Retaining ring|Petals|Curl radius|Free opening Ø ≈ 0.78·D|Petal protrusion outward ≈ 0.30·D|
|-|-|-|-|-|-|-|-|-|
|RD-10|1 000|feeders, entrance to C-02|20|100|6|120|780|300|
|RD-16|1 600|trunks D-\*, one per compartment (at 12 o'clock)|30|120|6|190|1 250|480|
|RD-20|2 000|collar chambers of A-0↓ (6 pcs, entrance to C-04)|40|150|6|240|1 560|600|

Calculation of the free opening — verify with a sphere sweep of Ø 490 along the disc axis.

|Parameter|RD-10|RD-16|RD-20|
|-|-|-|-|
|Collision (UCX)|6 petals + 12 holder segments = 18|18|18|
|Hazard edges (`AOS\_HazardTrigger`, thin boxes 30 × 30 along the edges)|6|6|6|
|Edge damage|1.5 % of energy, cooldown 1.0 s, via `ApplyPointDamage`|same|same|
|Sockets|`SOCKET\_VFX\_Bubbles\_00` (gas pocket), `SOCKET\_VFX\_Spark\_00..02` (arcs along live edges), `SOCKET\_Nav\_Center`|same|same|
|Asset|`SM\_RuptureDisc\_RD10`|`SM\_RuptureDisc\_RD16`|`SM\_RuptureDisc\_RD20`|

### 2.6 Inductive couplings (contact gaps)

|Type|Disc Ø|Disc thickness|Gap (along Z or along the axis)|Span class|Where|
|-|-|-|-|-|-|
|IC-M main|16 000|1 200|3 000|C3 (flat slot)|A-0↓ / A-0↑, Z −88 500 … −91 500|
|IC-P paired|9 000|800|1 200|C2|junctions of other axes, Z −82 000 … −98 000|
|IC-D bus break|9 000 (OD + 1 000)|600|800|C2 (flat span only)|severed D-\* segments|
|IC-S service|3 000|300|450|C0 (Shell straight)|inside C-04|

Coils: 3 concentric rings (phases A/B/C) at r = 0.35 R, 0.60 R, 0.85 R. Each ring — 36 segments of 10° (ISM, PerInstanceCustomData).

Field between the discs (`AAOSInductiveCoupler : AActor`, `Source/AOS\_DK/Environment/Junction/`):

|Parameter|Value|
|-|-|
|Volume|Cylinder of the disc radius R, height = gap. Check — analytic (r, z) in local space, 10 Hz, when the Shell is closer than R + 2 000|
|EMI throughout the volume|HUD interference, EMI profile, intensity 0.4 (the same API as in AOS\_Guardian\_Kinematics, item 3.4). Energy drain 0.3 %/s (new `EMI` consumer in `UShellEnergyComponent`)|
|Rotating field|Hot sector 60°, angle θ\_hot(t) = 2π·t / 6 s, deterministic|
|Arc|Only in the hot sector, one per 0.8 s. Position — hash (arc index)|
|Arc telegraph|0.6 s: CPD flash of segments Cyan → Foreground, intensity 3 → 8|
|Arc lifetime / damage|0.25 s / 6 % (`ApplyPointDamage`, as with the demon)|
|Visual indicator|Hot-sector segments Cyan 8, the rest Cyan 3|
|Disc collision|1 UCX (32-sided disc, convex). Coil segments — NoCollision|

\---

## 3\. Catalogue of breaches

### 3.0 General rules

#### 3.0.1 Navigation classes (Shell-1 + swarm)

Shell body: Box 400 × 200 × 200, half-diagonal √(200² + 100² + 100²) = 245, hence the sphere for any orientation — Ø 490.

Swarm envelope in the Shell frame (from `DroneBay`: FormationCenter (300, 0, 0), Radius 370, Arc 56°, Height 95; CombatOffset (780, 150, 10); drone radius assumed 50):

* X: −200 … +830
* Y: ±224
* Z: −100 … +145

|Class|Min. clear cross-section (W × H)|Shell|Swarm|Application|
|-|-|-|-|-|
|C0 Squeeze|300 × 300 (Ø 300), length ≤ 1 200|Straight only, margin 50|Phasing (`ClipGoalToShell` + watchdog `AOS\_DK\|Unstuck`)|Secrets, capsules, IC-S|
|C1 Transit|500 × 500 (Ø 500)|Any orientation|No phasing if the Shell is centred|Doors between rooms|
|C2 Maneuver|800 × 600|Yaw turn in place|Full formation and Deployed|Corridors|
|C3 Combat|≥ 2 000 × 1 200 × 2 000|Free|Free|Halls with demons (AggroRadius 1 800)|
|Vertical shaft|Ø ≥ 600|—|—|Wells, lift shafts|

Verification of any breach — sweep test: `SweepSingleByChannel`, sphere Ø 490 (C1+) or box 400 × 200 × 200 (C0) along `SOCKET\_Nav\_In → SOCKET\_Nav\_Out`, WorldStatic channel. Utility: `UAOSDKLevelValidationLibrary::ValidateBreachClearance` (editor-only, `Core/Tools`).

#### 3.0.2 Export from 3ds Max 2027

|Parameter|Value|
|-|-|
|System Unit / Display Unit|Centimeters / Centimeters|
|FBX|Preset `AOS\_DK` (cm, Z-up) via `mcp\_\_3dsmax\_\_export\_fbx`|
|Pivot|Centre of the clear opening on the outer plane of the wall. +X — direction of passage inward|
|Kit grid|Pitch 400 horizontally (= Shell length), 450 vertically (human storey), 1 800 (mega-storey)|
|Mesh size|≤ 6 400 in any dimension (see 3.0.4)|
|Collision|`UBX\_<Mesh>\_NN` (box), `UCP\_<Mesh>\_NN` (capsule), `USP\_<Mesh>\_NN`, `UCX\_<Mesh>\_NN` (convex, ≤ 32 vertices). Collision Complexity = Use Simple Collision As Complex|
|Sockets|Dummy helper `SOCKET\_<Name>`, linked to the mesh. The socket's X axis is the emission direction|
|Material slots|Names `MS\_<Name>`, order fixed (see the cards)|
|Nanite|Enabled. Fallback Relative Error 1.0. Lightmap UVs are not needed (Lumen)|
|Visual spikes beyond the collision envelope|≤ 15 cm (less than the visible Shell penetration)|

#### 3.0.3 Custom Primitive Data of the architecture (`MF\_AOS\_ArchSignal`)

The layout is aligned with the demon (0–3 colour, 4 intensity, 5 flash). For ISM / HISM the same indices are used — via `PerInstanceCustomData`; NumCustomDataFloats = 10. Static Switch `bPerInstance` in the function.

|Index|Parameter|Range|
|-|-|-|
|0–2|Glow RGB (linear)|palette below|
|3|ErrorBlend (lerp to Red)|0…1|
|4|GlowIntensity|0…8 (≤ 8, otherwise ACES washes out to white; brightness — via bloom)|
|5|Flash (event, written by C++)|0…1|
|6|PulseHz|0…4|
|7|PulsePhase|0…1|
|8|SignalMode|0 steady, 1 sine, 2 chase, 3 error-flicker (hash)|
|9|ChaseSpeed, m/s / FlickerRate, Hz|0…10|

Dracula, sRGB → linear (values for CPD 0–2):

|Colour|Hex|Linear R, G, B|
|-|-|-|
|Red|#FF5555|1.0000, 0.0908, 0.0908|
|Orange|#FFB86C|1.0000, 0.4793, 0.1500|
|Yellow|#F1FA8C|0.8796, 0.9560, 0.2623|
|Green|#50FA7B|0.0802, 0.9560, 0.1981|
|Cyan|#8BE9FD|0.2582, 0.8148, 0.9823|
|Purple|#BD93F9|0.5089, 0.2918, 0.9473|
|Pink|#FF79C6|1.0000, 0.1912, 0.5647|
|Foreground|#F8F8F2|0.9387, 0.9387, 0.8879|
|Background|#282A36|0.0212, 0.0232, 0.0369|

#### 3.0.4 Collision profiles

|Profile|Object Type|Block|Overlap|Ignore|Application|
|-|-|-|-|-|-|
|`BlockAll` (standard)|WorldStatic|all|—|—|All static architecture. **`BlockAllDynamic` is forbidden on architecture** — the drone sweep goes only against WorldStatic (Lab3, item 11.4)|
|`AOS\_ArchMovable`|WorldStatic (with Mobility Movable)|all|—|—|Jammed leaves, fan rotors, hatch irises|
|`AOS\_HazardTrigger`|WorldDynamic, Query Only|—|Pawn|the rest|Membrane edges, coupling fields (check-start trigger)|
|`AOS\_SoftFoliage`|WorldDynamic, Query Only|Visibility, WorldDynamic (torpedo sweep)|Pawn|WorldStatic, Camera, PhysicsBody|Cable algae|
|`NoCollision`|—|—|—|—|Rebar < 10 cm, glass shards, cables < Ø 30, LEDs, holograms|

DF: `r.GenerateMeshDistanceFields=True` (already enabled). Meshes ≤ 6 400 at `r.DistanceFields.MaxPerMeshResolution` 256 give a voxel ≤ 25 cm, sufficient for Lumen and DF foam. Larger modules — Distance Field Resolution Scale 2.0 (no higher).

### 3.1 Type 1 — Tectonic fault in concrete (`SM\_Breach\_Tectonic\_A/B/C`)

|Parameter|Value|
|-|-|
|Clear navigation cross-section (min.)|600 × 400. Class C0+: Shell straight, margin 200 / 100|
|Opening dimensions in the mesh (W × H × D)|900 × 650 × 400. Pylon wall 400, spall cone outward up to 600|
|Rebar|2 layers, grid 20, Ø 3.2 (visual scale). Bars protrude 20…80, only beyond the collision envelope|
|Collision|UCX × 10 (lintel 3, sill 3, jambs 2 + 2), UCP × 4 (rebar bundles, R 15, along the edges). Total 14|
|Collision envelope|Coincides with the 600 × 400 outline. Visual spikes up to 15 cm inward|
|Sockets|`SOCKET\_VFX\_Silt\_00..02` (silt jets, downward), `SOCKET\_VFX\_Bubbles\_00..01` (trapped gas), `SOCKET\_VFX\_Glitch\_00` (seam), `SOCKET\_Nav\_In`, `SOCKET\_Nav\_Out`, `SOCKET\_Nav\_Center`, `SOCKET\_Snap\_L/R`|
|Slots|`MS\_Concrete` → `MI\_Concrete\_BoardFormed`; `MS\_Fracture` → `MI\_Concrete\_Fracture`; `MS\_Rebar` → `MI\_Rebar\_Rust`; `MS\_Seam` → `MI\_GlitchSeam` (`MF\_AOS\_ArchSignal`)|
|CPD (seam)|Purple (0.5089, 0.2918, 0.9473), ErrorBlend 0, Intensity 1.5, PulseHz 0.15, Mode 1|
|Gameplay|Hidden passage: no beacon, no light. The seam colour is legible at ≤ 35 m|
|Variants|A — horizontal, B — vertical (400 × 600), C — angled (axis 30° to the wall plane)|

### 3.2 Type 2 — Deformed armoured lock, SOMA-type (`SM\_Breach\_SomaLock`)

|Parameter|Value|
|-|-|
|Tunnel chamber|Inner Ø 820, length 600 between frames|
|Frames (entry / exit)|OD 1 200, thickness 120, through-bore Ø 820|
|Leaf|Titanium disc Ø 860 × 80, sliding (into a wall pocket). Jammed at 60 % of travel (offset 516)|
|Clear cross-section|Inscribed circle of the free lens Ø ≈ 500 (−410 … +86 along the slide axis); lens height at the centre ≈ 750. Class C1|
|Full mesh dimensions (W × H × D)|1 200 × 1 200 × 840 + pocket 900 × 900 × 100|
|Hydraulics|2 actuators: cylinder Ø 45, rod Ø 22, stroke 520. One bent, one ruptured|
|Collision|UCX × 12 (tunnel rivets every 30°, length 840), UCX × 1 (leaf, 32-sided disc), UCP × 2 (actuators). Total 15. The leaf is a separate `AOS\_ArchMovable` component (for a future terminal)|
|Sockets|`SOCKET\_VFX\_Spark\_00/01` (hose ends), `SOCKET\_VFX\_Bubbles\_00/01` (fluid leak → `M\_FX\_Vapor`, dark), `SOCKET\_Light\_Status\_00..05` (lamps on the frame), `SOCKET\_Terminal\_Mount`, `SOCKET\_Nav\_In`, `SOCKET\_Nav\_Out`|
|Slots|`MS\_Armor` → `MI\_Titanium\_Armor\_Worn`; `MS\_Hydraulic` → `MI\_Hydraulic\_Chrome`; `MS\_Seal` → `MI\_Rubber\_Seal`; `MS\_Status` → `MI\_Lock\_Status`|
|CPD (status)|Jammed: Red, Mode 3, FlickerRate 7, Intensity 6. After the route is unlocked: Cyan, Mode 0, Intensity 4|
|Terminal|`UTerminalDeviceComponent`: DeviceID `/dev/lock\_<cluster>\_<n>`; VirtualFiles `state=jammed`, `locked=false`, `pressure=1.35`. LinkedRooms = {outer zone, entry room}|
|Role|Transit between Directory Tree nodes (`cd`)|

### 3.3 Type 3 — Breached dispatch-room window (`SM\_Breach\_DispatchWindow`)

|Parameter|Value|
|-|-|
|Facade module|Caisson 800 × 900 (facade pitch), depth 240|
|Nominal window opening|640 × 440|
|Clear cross-section|550 × 350 (frame bent inward). Class C0+: Shell straight, margin 175 / 75|
|Glass|Laminated 12. Remnants along the perimeter protrude 20…60 beyond the envelope. Opaque dielectric material (no Masked and no Translucent)|
|Behind the window|Console-sill, height 120, at 150 from the glass plane|
|Collision|UBX × 4 (sill, lintel, 2 jambs), UCX × 4 (bent frame wedges). Total 8. Glass — NoCollision (≤ 15 cm beyond the envelope)|
|Sockets|`SOCKET\_VFX\_Spark\_00` (severed neon tube), `SOCKET\_VFX\_Bubbles\_00`, `SOCKET\_Light\_Neon\_00..07` (strip along the frame), `SOCKET\_Beacon\_Ext` (exterior beacon), `SOCKET\_Nav\_Center`|
|Slots|`MS\_Facade` → `MI\_Facade\_Waffle`; `MS\_Frame` → `MI\_Steel\_Frame\_Bent`; `MS\_Glass` → `MI\_Glass\_Armored\_Opaque`; `MS\_Neon` → `MI\_Neon\_Status`|
|CPD|Neon: Cyan, Intensity 4, PulseHz 0.5, Mode 1. Damaged segments: ErrorBlend 1, Mode 3, Intensity 6. Beacon: Cyan, Intensity 8, Mode 0 (legible up to 115–150 m)|
|Role|Main entry / exit of logical zones, visible from afar|

### 3.4 Type 4 — Ventilation-cable collector (`SM\_Collector\_Straight`, `SM\_Collector\_FanHousing\_A/B`)

|Parameter|Value|
|-|-|
|Shaft cross-section|Outer 1 040 × 840, wall 120, clear 800 × 600. Class C2|
|Straight segment|Length 1 200|
|Fan segment|Expansion 1 600 × 1 600 × 600. Rotor Ø 1 500, hub Ø 300, 6 blade sockets (chord 260, thickness 40)|
|Rotor variants|A — 2 blades; B — 3 blades at 120° (gap at r 450: 942 − 260 = 682 ≥ 490). A variant with 4+ blades is forbidden|
|Optical fibre|Bundles Ø 30 (visual), trunk Ø 60 (with collision). Severed ends glow|
|Collision (straight)|UBX × 4 (floor, ceiling, 2 walls)|
|Collision (fan)|UCX × 8 (housing ring), UCX × 1 (hub), UBX × 2–3 (blades), UBX × 4 (expansion walls). Total ≤ 16. Trunk cables: UCP × 2|
|Sockets|`SOCKET\_VFX\_Spark\_00..02` (fibre ends), `SOCKET\_VFX\_Bubbles\_00`, `SOCKET\_VFX\_Current\_00` (current 30 cm/s, `M\_FX\_Vapor`), `SOCKET\_Algae\_00..07` (algae anchors), `SOCKET\_Nav\_In`, `SOCKET\_Nav\_Out`|
|Slots|`MS\_Duct` → `MI\_Duct\_Galvanized`; `MS\_Fan` → `MI\_Fan\_Composite`; `MS\_Fiber` → `MI\_Fiber\_Bundle`; algae — a separate mesh `SM\_CableAlgae\_Clump`|
|CPD|Fibre: Pink, Intensity 3, Mode 2, ChaseSpeed 2. Algae (per-instance): Green, Intensity 2.5, Mode 1, PulseHz 0.2, phase = instance hash|
|Cable algae|HISM, clump 300 × 300 × 400, profile `AOS\_SoftFoliage`, WPO ≤ 25 (item 5.3). Contact: Shell thrust × 0.45 for 3.0 s (refreshed on overlap). Torpedo hit → instance removal + `NS\_TorpedoHit` burst|
|Role|Alternative tunnel; use of the Attacker drone|

\---

## 4\. Internal topology of the clusters

### 4.1 Standards for openings and corridors

|Code|Clear cross-section|Class|Construction|Collision|
|-|-|-|-|-|
|D-S|300 × 300|C0|Breach / ruptured partition, depth ≤ 1 200|UBX × 4|
|D-T|500 × 500|C1|Hermetic door, 2 leaves of 250 each, niche 80|UBX × 4 frame; leaves `AOS\_ArchMovable`|
|D-M|600 × 600|C1+|Hermetic door, 2 leaves of 300 each|same|
|K-1|800 × 600|C2|Corridor. Straight ≤ 3 600 without widening. Corners — chamfer 45° ≥ 300 or a 900 × 900 junction|UBX per 1 200 section|
|K-2|600 × 500|C1|Service corridor, straight runs only|same|
|V-1|Ø 600 … 800|C1|Vertical shaft / well|UCX × 12|

Each hermetic door (D-T, D-M) is an actor `BP\_AOS\_HermeticDoor` with `UTerminalDeviceComponent`:

* DeviceID `/dev/door\_<cluster>\_<a><b>`;
* VirtualFiles `locked`, `state`;
* `LinkedRooms = {RoomID\_a, RoomID\_b}` — registration in both rooms via `UTerminalWorldSubsystem`.

Each room is an `AAOSRoomVolume` (Box) with the fields:

* RoomID (FName);
* DirectoryPath (FString) — for the Directory Tree, `pwd`;
* bExplored;
* LootMarkers.

### 4.2 Catalogue of room types (housing + infrastructure)

|Type|Min. interior dimensions (W × D × H)|Human scale inside|Key props (dimensions)|Path|
|-|-|-|-|-|
|Residential capsule K-Cap|360 × 760 × 310 (exterior 400 × 800 × 350)|yes|Bed niche 200 × 90 × 120, desk 120 × 60 × 75, sanitary unit 120 × 120 × 230, wardrobe 60 × 120 × 220|`/home/<n>/k<floor>-<n>` (“file”)|
|Capsule atrium|2 000 × 2 000 × 4 500 (10 floors of 450)|galleries 150, handrails 110|200 capsules (ISM, PLA)|`/home/<n>/capsules`|
|Lobby / post room|2 400 × 3 200 × 1 350|yes|Reception 400 × 120 × 110, mailboxes 30 × 40 × 30, 6 lift shafts 300 × 300, pneumatic-post hatch|`/home/<n>/lobby`|
|Recreation hall|4 000 × 2 800 × 1 350|yes|Pool 2 500 × 1 250 × 300, stands 4 rows × 90, hydroponic racks 120 × 600 × 400|`/home/<n>/rec`|
|Utility node|2 400 × 1 600 × 900|yes|Kitchen islands 240 × 120 × 95, washing machines 60 × 60 × 85 (24 pcs), filtration tanks Ø 200 × 450|`/var/<n>/…`|
|Server node|3 200 × 2 400 × 900|partially|Racks 60 × 120 × 220, rows with a 600 aisle, trays on top of the racks|`/sys/<n>/node`|
|Server canyon (mega)|6 000 × 2 400 × 2 400|no|Mega-racks 240 × 300 × 1 200, aisle 600|`/sys/<n>/canyon`|
|Dispatch room|2 000 × 1 200 × 600|yes|Desks 160 × 80 (Taylor matrix, row pitch 240), console terminal|`/sys/<n>/dispatch`|
|Operators' barracks|2 400 × 1 600 × 600|yes|Bunk beds 200 × 90 × 180, lockers|`/home/<n>/barracks`|

### 4.3 Reference cluster C-01 `/home/a03` (axis A-3, crown)

Cluster origin B: (−48 000, 22 000, −9 800). Floor heights — from B. Light zone — mesopelagic (sun attenuated, caustics).

|RoomID|Path|Interior dimensions (W × D × H)|Floor|Contents|Light (real / with shadow)|Hatch|
|-|-|-|-|-|-|-|
|A03\_R1|`/home/a03/lobby`|2 400 × 3 200 × 1 350|B + 0|Reception, mail wall, 6 lift shafts (closed), benches|6 / 1|PH-A03 (wall)|
|A03\_R2|`/home/a03/capsules`|2 000 × 2 000 × 4 500, free void 1 700 × 1 700|B + 0|200 capsules; 12 with a ruptured facade (opening 360 × 310); 3 with loot: K04-2, K07-4, K09-1|4 / 1 + CPD capsule windows|—|
|A03\_R3|`/home/a03/rec`|4 000 × 2 800 × 1 350|B + 900|Pool (accessible to the Shell), stands, hydroponics with bioluminescent algae (Green)|5 / 1|—|
|A03\_R4|`/var/a03/canteen`|2 400 × 1 600 × 900|B + 0|Kitchen-canteen, laundry, filtration tanks|4 / 1|—|
|A03\_R5|`/sys/a03/node`|3 200 × 2 400 × 900|B + 3 600|4 rows of 12 racks each, aisles 600, 640 free above the racks|3 / 1 + LEDs (ISM CPD)|—|
|A03\_R6|`/sys/a03/dispatch`|2 000 × 1 200 × 600|B + 3 600|8 desks, terminal T-A03|3 / 1|—|

Link graph:

|Link|Opening|Class|Note|
|-|-|-|-|
|Outside → R1|`SM\_Breach\_SomaLock`|C1|Main entrance (`cd /home/a03`)|
|R1 → R2|D-M 600 × 600|C1+|Broken glass screen of the atrium|
|R1 → R4|K-1 800 × 600, length 2 400|C2|Service corridor|
|R2 → R3|D-T 500 × 500, atrium floor 3|C1||
|R2 → R4|D-S 300 × 300|C0|A pair of capsules K01-5 + a kitchen storeroom with a ruptured partition (secret)|
|R2 → R5|D-M 600 × 600, atrium floor 9|C1+|Door `/dev/door\_a03\_25`, `locked=true` (puzzle)|
|R5 → R6|D-T 500 × 500|C1||
|R6 → outside|`SM\_Breach\_DispatchWindow`|C0+|Exit shortcut to the Socket shaft|
|R4 → outside|`SM\_Collector\_\*`, length 4 800|C2|Cable algae|
|R3 → outside|`SM\_Breach\_Tectonic\_B`|C0+|Secret|

Terminal T-A03 (`ATerminalActor`, RoomID A03\_R6) sees the following devices:

* `/dev/lock\_a03\_main`;
* `/dev/door\_a03\_25` (LinkedRooms A03\_R2, A03\_R5);
* `/dev/door\_a03\_56`;
* `/dev/swap\_a03`.

### 4.4 Cluster templates C-02 … C-05

|Cluster|Axis, Z (cm)|Rooms|Composition|Entry|OS puzzle theme|
|-|-|-|-|-|-|
|C-02 `/var/s2`|S-2, −36 000 … −32 000|4|Canteen hall 3 200 × 2 400 × 900, laundry, repair workshop, post room (hatch)|RD-10 in feeder F-2|Mutex (semaphore on a piston)|
|C-03 `/sys/s5`|S-5, −83 000 … −78 000|5|Server canyon 6 000 × 2 400 × 2 400, refrigeration station, dispatch room, operators' barracks, archive|`SM\_Collector\_\*`|Page Fault (Data Block from the archive)|
|C-04 `/dev/bus`|A-0, −88 500 … −91 500 + D-1|4|Gap IC-M, compartment D-1/1, compartment D-1/2, service gallery with the crew quarters of the duty shift|RD-20 (collar chamber)|Zombie / Orphan (parent console)|
|C-05 `/mnt/x4`|X-4, −42 000 … −39 000|3|Evacuation lift hall, waiting room, technical room|`SM\_Breach\_SomaLock`|Mount Point (fast travel)|

Each cluster has ≥ 1 residential or utility module: capsules, barracks, crew quarters, canteen.

### 4.5 Pneumatic-post hatch (Paging / Swapping)

|Parameter|Value|
|-|-|
|Class|`AAOSPneumoHatch : AActor`, `Source/AOS\_DK/Systems/Pneumo/`|
|Inner pipe diameter|150|
|Flange (brass / patinated copper)|OD 230, protrusion 40, sleeve into the wall 120|
|Iris|8 petals, thickness 4. Opening 1.2 s, closing 1.0 s|
|Status ring|OD 260, emissive `MF\_AOS\_ArchSignal`|
|Approach niche|300 × 300 × 60|
|Mounting|Wall (horizontal axis) or floor (axis +Z). Centre ≥ 350 from floor, ceiling, side walls|
|Approach zone|Free C1 volume 500 × 500 × 800 in front of the flange|
|Shell in the pipe|Impossible (Ø 150 < 200). Stop grille at depth 40 (UBX, `BlockAll`)|
|Collision|Flange — UCX × 8. Iris closed — UCX × 1 (disc), disabled on opening|
|Components|`SM\_PneumoHatch` (Nanite), `ISM\_IrisLeaves` (8, `AOS\_ArchMovable`), `USphereComponent ServiceZone` r 600 (Overlap Pawn), `USceneComponent DroneDock` (+140 along the axis), `USceneComponent DroneLaunch` (−200 along the axis), `UNiagaraComponent Suction`, `UTerminalDeviceComponent`|
|VFS|DeviceID `/dev/swap\_<cluster>`; VirtualFiles: `state` (idle\|uplink\|downlink\|holding), `pages` (number of blocks of the last uplink), `drone` (none\|<id>), `queue`|

CPD of the status ring:

|State|Colour|Mode|
|-|-|-|
|idle|Cyan 3|Mode 0|
|uplink|Comment-Blue (0.1221, 0.1683, 0.3712) 6|Mode 2|
|holding (drone waiting)|Orange 6|Mode 1, 1 Hz|
|error|Red|Mode 3|

**Swap-out → swap-in cycle:**

|Step|Duration|Event / drone state (concept, section 3.1)|
|-|-|-|
|1. Shell in ServiceZone, speed < 150 cm/s, interaction `E`|—|UI for selecting the drone and cargo (Data Blocks)|
|2. Iris opens|1.2 s|`state=uplink`. Suction current (below)|
|3. Drone: formation → DroneDock → DroneLaunch|2.0 + 0.8 s|Drone hides; 🔵 Blue (Detached)|
|4. Iris closes|1.0 s||
|5. Uplink|T\_up = 30 s + 2 s × N\_blocks, ≤ 90 s|Drone unavailable|
|6. Return hatch selection|—|The record nearest to the Shell in `UAOSPneumoNetworkSubsystem` (straight-line distance)|
|7. Downlink|1.2 + 2.0 s|Drone spawns at DroneDock; 🟠 Orange (Idle); HUD log `swap: <ID> returned at /dev/swap\_<n> — <distance> m`; marker in the Directory Tree|
|8. Shell in the ServiceZone of that hatch|auto|Re-attach → 🟡 Ready / 🟢 Running|

**Suction current** (only while the iris is open):

* Cone 60° from the axis, r ≤ 800.
* Shell acceleration toward the axis: a = 150 · (1 − r/800)² cm/s².
* The gyro-stabiliser compensates roll.
* Niagara `Suction`: `M\_FX\_Vapor` particles from r 800 into the pipe, speed 200 cm/s.

**Registry:** `UAOSPneumoNetworkSubsystem : UWorldSubsystem` stores data that does not depend on streaming: `FPneumoHatchRecord {DeviceID, Location, Axis, DataLayer}`. Records are baked by an editor utility, so the return hatch is selected even when its actor is unloaded. The drone spawns as soon as the actor loads.

**Placement rules:**

* ≥ 1 hatch per cluster.
* Between hatches along the critical path — ≤ 25 000.
* A hatch is not placed in D-S / C0 zones.

\---

## 5\. Performance budget and UE5 settings

### 5.1 Frame budget

Target: 60 fps, 1080p, TSR 67 %, reference GPU of the RTX 3060 / RX 6600 class (verify against the defence machine).

|Pass|GPU, ms|Note|
|-|-|-|
|Nanite (VisBuffer + BasePass)|3.0|For reference: BasePass is currently 0.39 ms at a 10.5 ms frame|
|Lumen (scene + gather + reflections)|4.5|Underwater distance limits (5.4)|
|VSM|1.8|Shadows are cast only by moving architecture with `Rigid`|
|SingleLayerWater + Translucency|1.2|≤ 6 holograms in frame|
|Volumetric Fog|0.6|Distance 6 000 (Ocean Optics)|
|Post Process (underwater PP, TSR, bloom)|2.0||
|Niagara|0.6|Marine snow is not included (counted as a mesh in PrePass)|
|HUD / Slate|0.3||
|Reserve|2.6||
|**Total**|**16.6**||

|CPU (Game Thread)|ms|
|-|-|
|Shell + DroneBay + torpedoes|0.6|
|Demons (≤ 6 active)|0.5|
|Guardian|0.25|
|Streaming subsystem + rooms + pneumatic network|0.1|
|Remainder (Blueprints, UI)|≤ 3.0|
|**Total**|**≤ 8.0**|

|Per-room limit|Value|
|-|-|
|Local lights|≤ 8|
|Shadow-casting lights (Movable, VSM)|≤ 2|
|Attenuation Radius|≤ 1 500|
|Non-Nanite draw calls|≤ 300|
|Niagara systems|≤ 6|
|Particles per system|≤ 2 000|

### 5.2 DefaultEngine.ini

```ini
\[/Script/Engine.RendererSettings]
r.Nanite.ProjectEnabled=True
r.DynamicGlobalIlluminationMethod=1
r.ReflectionMethod=1
r.GenerateMeshDistanceFields=True
r.Shadow.Virtual.Enable=1
; WPO is evaluated only for components with bEvaluateWorldPositionOffset=true
r.OptimizedWPO=True
; Custom Depth with Stencil: Breakpoint pause + FogExempt (5.4)
r.CustomDepth=3
; Lumen Far Field — only for views from the Atoll toward the spires (HL\_A\_Spires).
; Requires hardware RT. Without HWRT remove the three lines below:
; distant silhouettes above the water will be covered by HLOD + DF.
r.RayTracing=True
r.Lumen.HardwareRayTracing=True
r.LumenScene.FarField=1
r.LumenScene.FarField.MaxTraceDistance=600000

\[SystemSettings]
wp.Runtime.HLOD=1
r.Nanite.Streaming.StreamingPoolSize=1024
```

```ini
; DefaultScalability.ini
\[ViewDistanceQuality@0]
r.ViewDistanceScale=0.6
\[ViewDistanceQuality@1]
r.ViewDistanceScale=0.8
\[ViewDistanceQuality@2]
r.ViewDistanceScale=1.0
\[ViewDistanceQuality@3]
r.ViewDistanceScale=1.0
```

Verify the presence of each variable in 5.7.4 with the command `help <cvar>` in the editor console (reference `DumpConsoleCommands`).

### 5.3 Nanite / WPO / transparency policy

|Category|Nanite|WPO|Masked / PDO|Cast Shadow|Additional|
|-|-|-|-|-|-|
|Architecture, breaches, Slab, GIS|yes|**forbidden**|**forbidden**|yes (Static)|Openings and grilles — as geometry, not Opacity Mask|
|Moving architecture (leaves, rotors, irises)|yes|no|no|yes|Movable; Shadow Cache Invalidation Behavior = Rigid|
|Cable algae, bioluminescent algae|yes|yes, ≤ 25 cm|no|**no**|`bEvaluateWorldPositionOffset` = true; World Position Offset Disable Distance = 3 000; Max World Position Offset Displacement = 25|
|Rack LEDs, capsule windows|yes (ISM)|no|no|no|Colour only via PerInstanceCustomData|
|Holograms (“Digital Illusion”)|no|allowed|Translucent Additive Unlit|no|≤ 6 in frame. In open water — Output Depth and Velocity = true, otherwise the underwater PP fogs them by the background depth|
|Guardian|yes (ISM)|no|no|no|AOS\_Guardian\_Kinematics|

Control: View Mode → Nanite Visualization → Overdraw and Raster Mode. Software raster on architecture = asset error.

### 5.4 Lumen and Custom Stencil underwater

Add to `WaterBodyOcean → Underwater Post Process Settings` (in addition to the already set Priority 10, White Temp 5000 K, Auto Exposure):

|Parameter|Value|Justification|
|-|-|-|
|Lumen Scene View Distance|30 000|1 % transmittance at 230 m; the Lumen scene is not needed beyond|
|Lumen Max Trace Distance|20 000||
|Lumen Scene Detail|1.0||

Distribution of Custom Stencil bits (8 bits):

|Bit / value|Purpose|
|-|-|
|bit 0 (1)|Breakpoint: enemies (red wireframe)|
|bit 1 (2)|Breakpoint: interactive (green wireframe)|
|bit 2–6|reserve|
|bit 7 (128)|FogExempt: guardian emissive (AOS\_Guardian\_Kinematics, item 3.2)|

Components write their own bit via the Custom Depth Stencil Write Mask (`ERSM\_1`, `ERSM\_2`, `ERSM\_128`), so that the bits are not overwritten.

### 5.5 Cull Distance Volume (interior and exterior props)

One `CullDistanceVolume` per layer's Data Layer. Size — diameter of the bounds.

|Size ≤|Cull Distance|τ\_fog at the limit|Examples|
|-|-|-|-|
|25|2 500|0.61|Dishes, buttons, plaques, small debris|
|60|4 500|0.41|Chairs, monitors, mailboxes, washing machines|
|150|8 000|0.20|Tables, beds, tanks, consoles|
|400|14 000|0.06|Racks, kitchen islands, hydroponic racks|
|1 000|23 000|0.01|Fans, mega-racks, capsules|
|> 1 000|0 (do not cull)|—|Architecture (controlled by WP)|

|Light|Max Draw Distance|Max Distance Fade Range|
|-|-|-|
|Interior point / spot lights|4 000|1 000|
|Shadow-casting lights|3 000|800|
|Beacons (emissive meshes, not lights)|controlled by WP (`Grid\_Arch`)|—|

### 5.6 Acceptance criteria

|Check|Criterion|
|-|-|
|`stat unit` in C-01 (R2, view of the atrium)|GPU ≤ 16.6 ms, Game ≤ 8 ms|
|`stat gpu`|Lumen ≤ 4.5, VSM ≤ 1.8|
|`wp.Runtime.ToggleDrawRuntimeHash2D`|No hitches > 30 ms during afterburner along D-1|
|`ValidateBreachClearance`|100 % of C0 / C1 breaches pass the sweep|
|Transition between Data Layers (−180 → −230 m through an oculus)|No visible geometry pop-in closer than 230 m|
|Nanite Raster Mode|Architecture — 0 % software raster|


