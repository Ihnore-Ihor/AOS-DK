# AOS\_PontoonHub\_Urban\_Bible — Pontoon Atoll «Motherboard City» (User Space)

Engine: UE 5.7.4 (no update). 1 UU = 1 cm. Axes: +X — east, +Y — north, +Z — up. All dimensions are in cm, with meters in parentheses.
Sources of truth (take priority over the «Urban Plan of the Pontoon Atoll»): `AOS\_TowerA\_Spatial\_Bible.md` (Socket coordinates, Data Layers, collision profiles, CPD, 3ds Max export), `Ocean Optics Setup Lvl\_FirstPerson.md` (water, PP, `DA\_OceanWaves\_AOS`, marine snow), `Lab3 HUD Enemies Energy.md` (`AShellPawn`, `AShellDock`, `AShellChargingZone`, energy, Kernel Panic), `Subdrone attacker setup.md` (swarm envelope), `game development.txt` (Core Loop, Possess, 6DOF).

## 0\. Deviations from the «Urban Plan»

|Plan item|Decision|Reason|
|-|-|-|
|Hex pontoon «10 × 10 m»|Pointy-top hex: 1 000 between faces (X) × 1 155 between vertices (Y)|Exact grid with no gaps; area 86.6 m²|
|M-03 4 × 8 × 0.5 m|400/600 × 1 200 × 100 (deck 40)|Channel span 1 000 + 2 × 100 supports; step 40 ≤ MaxStepHeight 45|
|M-06 4 × 4 × 3.5 m|400 × 600 × 350|Stairs (strip 100) and balcony (strip 100) — within the module's overall dimensions|
|M-07 1 × 5 × 2 m|140 × 500 × 200, clear passage 120|Character capsule (item 4.1)|
|M-08 12 × 12 × 15 m|A-frame 160 × 1 420 × 2 520, top +2 730|The crane must dominate the favela roofs (+1 600)|
|M-09 8 × 8 × 1 m|Hex 1 000 × 1 155 × 240 with a 800 × 800 well|The well is integrated into the pontoon; rails — a separate mesh|
|M-14 1 × 1 × 4 m|260 × 260 × 400|Pneumatic-post hatch per Spatial Bible 4.5: flange OD 230, status ring 260|
|M-10 «transparent vat»|Opaque emissive liquid (Nanite) + Thin Translucent wall (non-Nanite)|Nanite does not support transparency|
|Luminescent decals of M-03|Built-in emissive strips (geometry)|Decal emissive does not get into Lumen GI|
|Niagara Fluids (voxel 2D/3D)|GPU sprites + analytic foam in the water material|Grid simulation 2–4 ms GPU per system; the effect is needed only as a seam mask|
|«ExclusionVolume + GetWaveAttenuationFactor as a single mask»|Calm is provided by the `GetWaveAttenuationFactor` mask (CPU) + `MF\_AOS\_AtollWaveMask` (GPU). `AWaterBodyExclusionVolume` cuts out water only in the dry holds of the perimeter|Exclusion Volume does not damp waves, but removes the water body from the volume (item 2.6)|
|FFT/JONSWAP generation|No change: 16 Gerstner waves `DA\_OceanWaves\_AOS`, wrapped in a mask class|The waves are already tuned and synchronized with the snow|
|FAR > 20 (Kowloon)|FAR ≈ 4: maximum 4 tiers, roof ≤ +1 600|The landmark crane (+2 730) must read above the favelas|
|Socket 3 000 m²|Quay 2 199 + LARS pier 364 + lagoon water 2 827|Lagoon radius = shaft radius 3 000|
|Area 15 000 m²|15 208 m² of pedestrian area|Total of table 1.4|
|Chain mooring (catenary)|Semi-taut: 12 lines, 5 % slack|Depth 174 m to the Plate; a classic catenary puts the anchors at r > 500 m — inside the crowns of A-3|
|Socket shaft «0 … −26 500» (Spatial Bible 1.4)|Shaft rim at Z −600; the upper 600 — free water under the pontoons|Otherwise the quay pontoons (bottom −120 … −420) would intersect the rim. **Incorporate into the Spatial Bible**|

\---

## 1\. Master plan and zone coordinates

### 1.1 Hub coordinate system

|Parameter|Value|
|-|-|
|Socket shaft axis S|(−60 000, 0, 0)|
|Polar coordinates|r = distance in the XY plane from S; φ — azimuth from +X counterclockwise (90° = north)|
|World coordinates from polar|X = −60 000 + r·cos φ; Y = r·sin φ|
|Hex grid (axial q, r)|Cell center: X = −60 000 + 1 000·(q + r/2); Y = 866.03·r|
|Cell (0, 0)|M-09 Moonpool (well center = S)|
|Direction from S to the center of cluster A-0 (0, 0)|φ = 0° (east). The skyline spires read from the east|
|Cluster C-01 (axis A-3) from S|r 25 060, φ 61.4° (crown underwater, roof −9 800 … −5 200)|

### 1.2 Radial structure

|Ring|r, cm|Contents|Water state|
|-|-|-|-|
|L Lagoon (Moonpool)|0 … 3 000|Water above the Ø 6 000 shaft; LARS pier (cells q −1, −2 at r = 0) and M-09 in the center|A = 0 (mirror)|
|Q Quay|3 000 … 4 000|Ring MG-0, LARS node, Drop-off at r 3 000|—|
|C City|4 000 … 7 500|4 districts in sectors, canals along the sector boundaries|—|
|H Outer harbor|7 500 … 11 300|Boat moorings, bubble line BC-R at r 11 000|A = 0|
|BW Breakwater ring|11 300 … 12 925|12-gon: 9 full hulls, 3 gates, 12 node caissons|A 0 … 0.44 (under the hulls)|
|T Transition band|11 200 … 15 200|Amplitude mask smoothstep|A 0 … 1|
|O Open ocean|> 15 200|Full spectrum of `DA\_OceanWaves\_AOS`|A = 1|
|M Mooring field|12 423 … 24 000|12 lines to the Plate (Z −18 000)|underwater|

### 1.3 Elevation marks (Z, absolute)

|Mark|Z|Note|
|-|-|-|
|Socket shaft bottom|−26 500|Spatial Bible|
|Mooring anchors (top of the Plate)|−18 000||
|Bottom of the BW porous curtains|−4 200||
|Shell R release point (hull center)|−2 130|21.3 m, 380 below the end of the rails|
|Taylor pipes in the gates (M-16)|−1 800||
|End of the Cursor rails|−1 650||
|BW hull keels|−1 400||
|Taylor pipes of the BC-R ring (M-16)|−800||
|Socket shaft rim|−600|Change to the Spatial Bible|
|Bottom of the Biorock reef (M-02)|−420||
|Bottom of the M-01 pontoons|−120||
|Floor of the dry BW holds|−1 000|Cut out by Exclusion Volume|
|Water surface|0|Spatial Bible; in the test `Lvl\_FirstPerson` — 40|
|Boat berths (floating fingers)|+30||
|D1 — pontoon deck (M-01, M-02, M-09 edge)|+80|Favela alleys, agro decks|
|D2 — arterials, market square, LARS deck|+120|Top of M-03|
|Top of the LARS cradle|+180|Shell center in the dock +280|
|Tier T1 (roof of the first M-06)|+430||
|Tier T2|+780||
|Tier T3|+1 130||
|Tier T4 (roof of the M-05 cap)|+1 430|Roofline; clutter (antennas, barrels) ≤ +1 600|
|BW hull deck|+1 200|Blocks the view of the wave seam (item 2.7)|
|Top of the M-15 wind turbines|+1 080||
|Top of the pneumatic-post towers (Extraction Hub, 4 × M-14 + capital)|+1 780||
|Top of the Server Spire (Decryptor Spire)|+2 200||
|A-frame: sheave at θ = ±30° / θ = 0° / top of the block|+2 348 / +2 670 / +2 730|Highest point of the Hub|

### 1.4 Districts per Lynch (Districts)

District boundaries in the city are sectors of ring C (r 4 000 … 7 500). The center is the centroid of the annular sector.

|District|φ, °|r, cm|Center (X, Y)|AABB X|AABB Y|AABB Z|Area, m²|
|-|-|-|-|-|-|-|-|
|D0 Mainframe Socket|0 … 360|0 … 4 000|(−60 000, 0)|−64 000 … −56 000|−4 000 … 4 000|−2 230 … +2 730|2 199 quay + 364 pier (+2 827 water)|
|D1 Salvage Market|150 … 210|4 000 … 7 500|(−65 660, 0)|−67 500 … −63 464|−3 750 … 3 750|−120 … +600|2 107|
|D2 R\&D Sector|210 … 285|4 000 … 7 500|(−62 110, −5 094)|−66 495 … −58 059|−7 500 … −2 000|−120 … +2 200|2 634|
|D3 Agro-Sector|285 … 15|4 000 … 7 500|(−55 378, −2 668)|−58 965 … −52 500|−7 244 … 1 941|−420 … +1 080|3 161|
|D4 Flotsam Favelas|15 … 150|4 000 … 7 500|(−59 393, 4 609)|−66 495 … −52 756|1 035 … 7 500|−420 … +1 780|4 742|
|**Total**|||||||**15 208**|

District signatures (what the player reads as the «environment»):

|District|Floor|Height profile|Light day / night (Dracula, CPD)|Sound signature|
|-|-|-|-|-|
|D0|Steel +120, tyre fenders along the Drop-off|Open water + A-frame|White floodlights; status Cyan 3 / Orange 6|Winches, hydraulics|
|D1|Steel +120 (square), tents|Low (≤ +600), open square Ø 2 400|Parachute silk; lanterns Orange 2.5|Crowd, haggling|
|D2|Steel +120, clean lines|Halls up to +1 280, spire +2 200|LED Green 3 (Mode 3); holograms Cyan/Purple|Hum of fans|
|D3|Sand, deck +80|Flat (≤ +240) + wind turbines|Vats Cyan 0.5 / 4.0; markings Yellow|Wind, surf|
|D4|Deck +80, alleys 150–250|4 tiers, light wells|Windows Orange 2.5, signs Pink 3|Domestic life, dripping|

### 1.5 Lynch elements — coordinates

|Element|ID|Coordinates (X, Y, Z) / bounds|Description|
|-|-|-|-|
|Path|MG-0|18-gon, apothem 3 403, width 600, Z +120|Ring quay|
|Path|MG-1|φ 180°, r 3 703 … 7 500, width 600|Market → harbor|
|Path|MG-2 / MG-3 / MG-4|φ 247.5° / 330° / 82.5°, r 3 703 … node, width 400|Spokes R\&D / Agro / Favelas|
|Edge (outer)|BW|r 11 300 … 12 925, deck +1 200|Wall of tankers + bubble line|
|Edge (inner)|Drop-off|circle r 3 000, Z +80, no handrails (except the LARS pier)|Tyre fenders `SM\_Fender\_Tyre` (ISM), spacing 150|
|Edge (canals)|K-150 / K-210 / K-285 / K-15|rays φ = 150°, 210°, 285°, 15°, r 4 600 … 7 500, width 1 000|District boundaries|
|Node|N0 LARS node|(−62 400, +520, +120)|Gangway to the cradle, terminal T-LARS|
|Node|N1 Debris Market|(−65 700, 0, +120), square R 1 200|Intersection of MG-1 with the ring of tents|
|Node|N2 R\&D Lobby|(−61 990, −4 804, +120)|M-12 stands, development NPCs|
|Node|N3 RO Station|(−55 323, −2 700, +80)|Desalinator, vats M-10|
|Node|N4 Favela Well|(−59 243, 5 750, +80)|Through cavity 600 × 600 across 4 tiers|
|Node|J1 … J4|J1 (−63 500, 0); J2 (−61 339, −3 234); J3 (−56 969, −1 750); J4 (−59 543, 3 470), Z +120|Intersections of MG-0 with the spokes|
|Landmark|LM-1 Apex Crane|Hinge (−61 200, 0, +270), top +2 730|Main landmark|
|Landmark|LM-2 Decryptor Spire|(−62 526, −6 098), top +2 200|Lattice mast Ø 600, emissive Green 6|
|Landmark|LM-3 Extraction Hubs|EH-1 (−55 251, 3 985); EH-2 (−63 556, 5 079); EH-3 (−63 214, −3 830), top +1 780|Neon pneumatic-post towers, Purple 6 chase|

Height hierarchy (landmark rule): LM-1 +2 730 > LM-2 +2 200 > LM-3 +1 780 > favela roofs ≤ +1 600 > wind turbines +1 080 > tents +600. Check: from every pedestrian point (eye +245 above D1, +285 above D2) within a radius of 1 200 there is a direct ray to at least one LM. Utility: `UAOSDKLevelValidationLibrary::ValidateLandmarkSight` (editor-only, `Core/Tools`): 300 × 300 grid over `SafeGround`, line trace on Visibility to the `SOCKET\_Landmark\_Top` sockets of the three LMs.

### 1.6 Hex cell assignment rules

|Condition (cell center, polar r, φ)|Module|
|-|-|
|r < 3 000|Water, except (−1, 0), (−2, 0) — M-01 pier under `SM\_LARS\_Base`; (0, 0) — M-09|
|3 000 ≤ r < 4 000|M-01 (quay)|
|4 000 ≤ r < 7 500|M-01, district by φ (table 1.4)|
|r ≥ 4 600 and distance to the canal ray ≤ 500|Water (canal)|
|r ≥ 6 800 and the outer neighbor is water|M-02 (Biorock) instead of M-01|
|D3, r ≥ 6 500, φ 300 … 360|M-11 (beach, slope outward)|
|r ≥ 7 500|Harbor water|
|3 000 ≤ r < 4 500|M-02 forbidden (clearance to the shaft rim −600)|

Quantity estimate: ≈ 158 cells, of which ≈ 40 are M-02 and 12 are M-11.

### 1.7 Link with Tower A

|Rule|Value|
|-|-|
|Keep-out under the Atoll|Cylinder r ≤ 16 000 from S, Z 0 … −2 000: no Tower A geometry, except the shaft rim|
|Monoliths of ring R1|Surface ≥ 15 000 from the shaft wall and ≥ 4 000 from the mooring lines|
|Crown A-3|Clearance ≥ 2 000 to lines L02 (45°) and L03 (75°) — verify against the actual contour|
|Data Layer|The entire Atoll — `DL\_A0\_Surface` (+20 000 … −4 500). Chains: the part with Z ≥ −4 500 — `DL\_A0\_Surface`, the rest — `DL\_A1\_Crowns` (separate actors)|
|Exit C-01 R6|DispatchWindow remains a shortcut into the Socket shaft|

\---

## 2\. Marine engineering of damping

### 2.1 Design sea state (lore → numbers)

|Parameter|Value|
|-|-|
|Spectrum|JONSWAP, γ = 3.3 (approximation — 16 Gerstner waves `DA\_OceanWaves\_AOS`)|
|Design swell period T\_p / height H\_s|8 s / 300|
|Wavelength L = 1.56·T²|9 984 (≈ 100 m); c₀ = 1 249 cm/s|
|BW hull: B/L|1 400 / 9 984 = 0.14 → K\_t ≈ 0.85 (the hulls themselves barely damp swell)|
|Porous curtains (Jarlan) under the hulls|Height 2 800 (−1 400 … −4 200), porosity 25 %, combined K\_t hull + curtain ≈ 0.45|
|Taylor barrier: blocking counter-current U = c₀/4|312 cm/s|
|Free-air flow q = U³ / (1.46³·g)|1.0 m²/s per meter of pipe (gates); 0.1 m²/s (ring, maintenance)|
|Total flow / compressor power|129 m³/s / ≈ 13 MW (isothermal compression to −18 m). Lore: heat recovery from Core cooling|
|Target K\_t in the harbor|≤ 0.1 → in the game A = 0|
|TLCD in the BW hulls|2 U-tubes per hull, liquid column length 2 000, natural frequency 0.157 Hz (T 6.4 s). Visual tanks on the deck only|
|Biorock|Cathode — M-02 frame; anodes — Ti mesh; 3–6 V DC (minimum 1.23 V); accretion of aragonite + brucite 1–2 cm/year|

### 2.2 BW perimeter geometry

A regular 12-gon with apothem 12 000 (circumscribed circle radius 12 423, side 6 431). Sides are centered at φ = 0°, 30°, …, 330°; vertices at φ = 15° + 30°·k.

|Element|Asset|Dimensions (length × width × height)|Z|Quantity / placement|
|-|-|-|-|-|
|Node caisson|`SM\_BW\_Node`|Ø 1 600 × 2 600|−1 400 … +1 200|12, at the vertices (r 12 423)|
|Full hull|`SM\_BW\_Hull\_A`|4 800 × 1 400 × 2 600|−1 400 … +1 200|9, at the center of the sides (all except the gates)|
|Short hull|`SM\_BW\_Hull\_Short`|1 600 × 1 400 × 2 600|−1 400 … +1 200|6, 2 per side with a gate|
|Gate|—|Span 1 600, axis at the center of the side|—|3: φ 180° (main fairway), 60°, 300°|
|Porous curtain|`SM\_BW\_PorousCurtain`|4 800 × 40 × 2 800 (short ones — 1 600)|−1 400 … −4 200|Under each hull|
|Taylor pipes of the gates|M-16 × 2|2 000 (200 extension under the hulls each)|−1 800|3 lines|
|Taylor pipes of the BC-R ring|M-16 × 70 (ISM)|70-gon, chord 987|−800, r 11 000|1 ring|

Inner face of the hulls: r 11 300 (middle) … 11 552 (ends). Outer: 12 700 … 12 925.

Perimeter collision: hull — UBX × 3 (sides + deck), profile `BlockAll`; curtain — UBX 20 thick (Shell passes only below −4 200); caisson — UCX 16-sided prism.

Mooring (semi-taut, chain Ø 12 visually):

|Parameter|Value|
|-|-|
|Lines|12, from each node caisson; azimuths 15° + 30°·k|
|Fairlead|r 12 423, Z −600|
|Anchor|r 24 000, Z −18 000; L02 (45°) and L03 (75°) — r 20 000 (clearance to A-3 ≈ 7 300–8 100)|
|Length / slack|22 000 / 5 % (straight 20 900)|
|Mesh|ISM `SM\_Mooring\_Link` along the sagging curve, 64 samples per line|
|Collision|UCP R 40 every 1 000 (22 per line), `BlockAll`|

### 2.3 Amplitude mask (a workaround for the absence of wave-breaking physics)

```
d = length(P.xy − S.xy)
A(d) = smoothstep(R\_calm, R\_full, d)        // 0 at d ≤ R\_calm, 1 at d ≥ R\_full
R\_calm = 11 200,  R\_full = 15 200,  S = (−60 000, 0)
```

|d|A|Where|
|-|-|-|
|≤ 11 200|0.000|Lagoon, city, harbor|
|11 300 / 11 552|0.002 / 0.022|Inner face of BW (middle / end)|
|12 700 / 12 925|0.316 / 0.443|Outer face of BW|
|≥ 15 200|1.000|Open ocean|

The mask multiplies only the amplitude (height, Gerstner horizontal displacement, normal). Wavelengths and phases are unchanged, hence the steepness in the transition band only decreases. Condition: total amplitude of the 16 waves ≤ 3 000 (at the outer face 0.316 · 3 000 = 948 < freeboard 1 200).

**CPU (water queries, Shell buoyancy, depth controller):**

|Parameter|Value|
|-|-|
|Class|`UAOSAtollGerstnerWaves : UGerstnerWaterWaves`, `UCLASS(EditInlineNew)`, `Source/AOS\_DK/Environment/Ocean/`|
|Override|`virtual float GetWaveAttenuationFactor(const FVector\& InPosition, float InWaterDepth, float InTargetWaveMaskDepth) const override` → `Super(...) \* AOSAtoll::WaveScale(InPosition)` (declared in `UWaterWavesBase`, `WaterWaves.h`)|
|Parameters|`UAOSAtollSettings : UDeveloperSettings` (Config=Game): `Center` (−60 000, 0), `RCalm` 11 200, `RFull` 15 200, `RingFoamR` 11 000, `Gates` {180°, 60°, 300°}|
|Hook-up|`DA\_OceanWaves\_AOS` → Water Waves → class `AOS Atoll Gerstner Waves`; copy the generator and the 16 waves 1 : 1|
|Build.cs|Module `Water` (already required by the depth controller)|
|Consumers that receive the mask automatically|`TryQueryWaterInfoClosestToWorldLocation(… IncludeWaves)` → `AAOSOceanDepthController`, `AAOSMarineSnowField` (field visibility), buoyancy and «jumping out» of `AShellPawn`|

**GPU (surface rendering):**

|Parameter|Value|
|-|-|
|Materials|Copies of the plugin `Water\_Material` and `Water\_Underside` → `M\_Water\_Ocean\_AOS`, `M\_Water\_Underside\_AOS` (`Content/AOS\_DK\_Game/Environment/Ocean/Materials/`). Re-parent `MI\_Water\_Ocean\_AOS`, keep the Jerlov II values|
|Function|`MF\_AOS\_AtollWaveMask`: input Absolute World Position (LWC) → `LWC Subtract` of the center → `length(xy)` → A; outputs: `WaveScale`, `FoamAdd`|
|Insertion|WPO of waves × A; wave normal = lerp((0, 0, 1), N\_wave, A). The same in `M\_Water\_Underside\_AOS` (view from below from the lagoon)|
|Snow|`M\_MarineSnow\_AOS`: VS sum of 16 waves × A (the same MF)|
|MPC|`MPC\_AOS\_Atoll`: `AtollCenter` (−60 000, 0, 0, 0), `Radii` (11 200, 15 200, 11 000, 120), `Gate0..2` (cos φ, sin φ, half-angle 0.0667 rad, strength), `PlayerPos`, `NightFactor`|
|Synchronization|`AAOSDampingPerimeter : AActor` (Always Loaded) writes `UAOSAtollSettings` into the MPC instance in BeginPlay; in the editor it compares with the MPC defaults and emits a `Warning` upon a discrepancy > 1 cm|

### 2.4 Analytic foam in the water material (`FoamAdd`)

```
ringFoam = (1 − smoothstep(0, 120, |d − 11 000|)) · saturate(1.4·Noise(xy/250 + t·(0.25, 0.1)) − 0.2) · 0.55
gateFoam\_i = (1 − smoothstep(0.7·α, α, |Δφ\_i|)) · (1 − smoothstep(0, 400, |d − 12 000|)) · 0.9,  α = 0.0667 rad (800 / 12 000)
Foam = max(FoamBase, ringFoam, gateFoam\_0..2)
```

Cost: ≈ 28 pixel instructions, no textures except noise.

### 2.5 Niagara — Taylor barrier

`NS\_AOS\_TaylorCurtain\_Gate` — 3 instances (one per gate), World Space, GPU, fixed bounds 2 400 × 800 × 2 400. Pivot on the gate axis, Z 0, local +X — radially outward.

|Emitter|Render|Spawn|Lifetime, s|Shape / motion|Size|Material|Max particles|
|-|-|-|-|-|-|-|-|
|E\_PlumeBubbles|Sprite (camera)|650/s|2.5–4.0|Box 60 × 2 000 × 1 800 (Z −1 800 … 0); +Z 80–120 cm/s, lateral noise ±15; kill at Z > −5|0.5–2.5|`M\_FX\_Bubble` (Translucent, Unlit)|2 000|
|E\_SurfaceBoil|Sprite, Facing +Z|90/s|3.5–5.0|Line 150 × 2 000, Z +3; velocity ±(40–70) along local X (two surface currents), Drag 0.3|80 → 260|`M\_FX\_FoamPatch\_AOS` (Translucent, Surface ForwardShading, Depth Fade 30, Sort Priority 1); color Foreground, α 0.85 → 0|450|
|E\_Upwelling|Mesh `SM\_FX\_BoilDome` (Ø 100 × 25, 64 triangles)|14/s|1.6|Z 0 → +15 → 0; scale 0.6 → 1.8|—|`M\_FX\_BoilDome` (DefaultLit, roughness 0.05)|25|
|E\_Spray|Sprite|Burst 30 every 1.4–2.6 s|0.6–1.0|+Z 250–450, ±60 horizontally, gravity −980|10–35|`M\_FX\_Spray`|60|

`NS\_AOS\_TaylorCurtain\_Ring` — 1 instance at S, Z +3.

|Emitter|Spawn|Lifetime, s|Shape|Size|Max|
|-|-|-|-|-|-|
|E\_RingBoil|240/s|4|Shape Location → Ring, R 11 000, ±30 cm/s radially|60 → 200|960|
|E\_RingBubblesNear|300/s|3|Arc ±15° around `User.CameraAzimuth` (written by `AAOSDampingPerimeter`, 10 Hz), Z −800 … 0|0.5–2.0|900|

|Scalability parameter|Value|
|-|-|
|Cull Distance of systems|20 000 (gates), 0 (ring — always)|
|Total GPU particles|≤ 8 400|
|GPU, target|≤ 0.25 ms total|

### 2.6 `AWaterBodyExclusionVolume` in the perimeter

Exclusion Volume removes the water body (surface rendering, buoyancy, queries) within the volume. It does not damp waves. In the Atoll it makes the holds of the BW hulls dry: each hull has 2 open hatches 600 × 600, through which the compressor halls of the Taylor system are visible.

|Volume|Shape (brush)|Size|Z|Quantity|
|-|-|-|-|-|
|`EV\_BW\_Hold\_A\_NN`|Box, aligned to the hull|4 400 × 1 200 × 2 300|−1 200 … +1 100|9|
|`EV\_BW\_Hold\_S\_NN`|Box|1 300 × 1 200 × 2 300|−1 200 … +1 100|6|

Settings: Exclusion Mode — «Add Water Bodies List To Exclusion», list = {`WaterBodyOcean`}. Verify the field names in Details of 5.7.4 (item 7).

**Rejected alternative:** cut out the core of the Atoll with an Exclusion Volume + a separate waveless `WaterBodyLake`. The descent of the Shell through the 265 m shaft would cross the boundary of two water bodies and two underwater PPs, and `AAOSOceanDepthController` and the snow would have to be switched between bodies. A mask on a single `WaterBodyOcean` gives the same flat water without these breaks.

### 2.7 Geometric concealment of the seam

|Viewpoint|Ray across the BW deck edge (+1 200)|Hidden water|
|-|-|-|
|Eye on D2, r 7 500 (+285)|Over the inner face — rising|The entire transition band|
|Favela roof T4, r 7 500 (+1 430)|Across the outer face (12 700)|r 12 700 … 39 800|
|Gate (span 1 600)|Direct view|Covered by `gateFoam` + `NS\_AOS\_TaylorCurtain\_Gate`|

Conclusion: the seam is visible only through the 3 gates. That is exactly where the full Niagara system stands.

\---

## 3\. LARS engineering and the dock state machine

### 3.1 Key points (world coordinates)

|Point|X|Y|Z|
|-|-|-|-|
|Well center W (M-09)|−60 000|0|+120|
|A-frame hinge axis P|−61 200|±600|+270|
|Sheave axis, θ = −30° (above the cradle)|−62 400|0|+2 348|
|Sheave axis, θ = 0°|−61 200|0|+2 670|
|Sheave axis, θ = +30° (above the well)|−60 000|0|+2 348|
|Shell center in dock C|−62 400|0|+280|
|Hydraulic cylinder supports|−62 500|±650|+320|
|Winch house|−62 900|−450|+250|
|`BoardingZone` (center, half-extents)|−62 400|+520|+245; (200, 170, 125)|
|Terminal T-LARS|−63 000|+620|+120|
|Character parking / disembarkation|−62 900|+550|+120|
|Cursor in parking (center)|−60 000|0|−30|
|Cursor at the end of the rails (center)|−60 000|0|−1 430|
|Release point R (Shell center)|−60 000|0|−2 130|
|Capture zone on ascent (center, half-extents)|−60 000|0|−2 250; (450, 450, 300)|

Shell orientation at all LARS stages: yaw 0° (nose +X), pitch 0, roll 0.

### 3.2 A-frame (portal) and luffing kinematics

|Parameter|Value|
|-|-|
|Leg length (hinge axis → sheave axis)|2 400|
|Legs|2 box-section 60 × 60, axes at Y ±500 (clear gap 940 > Docking Head 300)|
|Luff angle θ|−30° (above the cradle) … +30° (above the well); 0° — vertical|
|Sheave|Ø 120, rope exit = axis − 60|
|Sheave position|X = −61 200 + 2 400·sin θ; Z = +270 + 2 400·cos θ|
|Luffing hydraulic cylinders|2, at Y ±650 (outside the legs); support (−62 500, +320), lug on the leg 1 400 from the hinge|
|Cylinder length|1 308 (θ −30°) / 1 874 (0°) / 2 313 (+30°)|
|Cylinder|Barrel Ø 40, rod Ø 25, closed length 1 300, stroke 1 050 (maximum 2 350)|
|Cylinder visualization|Barrel — from the support socket, rod — from the lug; every frame `FRotationMatrix::MakeFromX(B − A)`, barrel of fixed length, rod slides|

### 3.3 Suspension, Docking Head, Cursor, rails

|Element|Value|
|-|-|
|Rope|Mesh `SM\_LARS\_Rope` (Ø 4, length 100, Z scale = length / 100), NoCollision. No Cable Component|
|Winch drum|Capacity ≥ 4 500; maximum rope payout 4 168 (at point R)|
|Docking Head (DH)|300 × 300 × 150; grip — `SOCKET\_LiftPoint` of the Shell (0, 0, +100)|
|Rope length when lifting from the cradle|1 758|
|Cursor|Frame 560 × 560 × 300, DH sockets inside, guide shoes with a 20 gap|
|Rails|4 angle, 100 × 100, Z +120 … −1 650 (length 1 770), in the corners of the 800 × 800 well|
|Clear gap between the rails|600 × 600 (Shell 400 × 200 → clearance 100 / 200)|
|Rail shaft (`SM\_LARS\_CursorTrunk`)|Overall dimensions 1 000 × 1 000 × 1 770, truss with 8 diagonal braces|
|Cursor travel|1 400 (center −30 → −1 430)|
|Lowering on the umbilical after the rails|600 (Shell center −1 530 → −2 130), Shell 380 below the end of the rails|
|Splash Zone|Z +100 … −500 (Shell center): `NS\_LARS\_SplashEntry` when the bottom and the roof of the hull cross Z 0|

### 3.4 Motion profiles (trapezoid, t = d/v + v/a)

|Motion|Distance|v\_max|a|Time, s|
|-|-|-|-|-|
|Hoist from the cradle (HoistClear)|300|150 cm/s|150 cm/s²|3.0|
|Luff (Luff)|60°|20 °/s|20 °/s²|4.0|
|Lowering into the well (LowerToWell)|710|180|120|5.4|
|Cursor travel (Rail)|1 400|250|125|7.6|
|Umbilical (Umbilical)|600|200|200|4.0|

Speed-up `IA\_LARS\_Skip` (holding Space ≥ 0.3 s): v × 3, a × 9 — the time of each motion ÷ 3. `bFastLaunchAfterFirst = true`: from the second descent the multiplier is 2 by default.

### 3.5 Active Heave Compensation (AHC)

The deck is stationary (A = 0), so AHC is cosmetics and lore: the virtual MRU signal is compensated by the winch, while the Shell remains stationary.

|Parameter|Value|
|-|-|
|Component|`UAOSHeaveCompensatorComponent : UActorComponent`, fixed 60 Hz substep|
|Virtual MRU|d(t) = 4·sin(2π·0.11·t) + 1.5·sin(2π·0.37·t + 1.1), cm|
|Controller (velocity form)|v\_cmd = Kp·e + Ki·∫e + Kd·ė; Kp 8 s⁻¹, Ki 2 s⁻², Kd 0.15|
|Limits|\|v\_cmd\| ≤ 40 cm/s; \|a\| ≤ 300 cm/s²; integrator ±10 cm·s|
|Residual|≤ 0.5 cm RMS (not reflected in the DH position)|
|Output|Drum rotation; winch sound pitch 0.8 + 0.4·\|v\_cmd\|/40; rope hum|
|Active in states|LowerToWell, RailDescent, UmbilicalLower, AutoAlign, UmbilicalHoist, UnmateLift|

### 3.6 Station class

`AAOSLARSStation : AShellDock`, `Source/AOS\_DK/Systems/LARS/AOSLARSStation.h/.cpp`. Inheritance preserves `RecoverShell()`, `DisembarkPoint`, `ParkingPoint` (Lab3).

|Component|Class|Profile / Mobility|Note|
|-|-|-|-|
|Base|`UStaticMeshComponent` (`SM\_LARS\_Base`)|`BlockAll`, Static|Deck, pedestals, cradle, winch house|
|AFramePivot|`USceneComponent`|Movable|Rotation about Y by θ|
|AFrame|`UStaticMeshComponent` (`SM\_LARS\_AFrame`)|`AOS\_ArchMovable`|Shadow Cache Invalidation = Rigid|
|RamBarrel\_L/R, RamRod\_L/R|`UStaticMeshComponent`|NoCollision, Movable||
|Rope|`UStaticMeshComponent`|NoCollision|Z scale every frame during motion|
|DockingHead|`UStaticMeshComponent`|`AOS\_ArchMovable`||
|Cursor|`UStaticMeshComponent` (`SM\_LARS\_Cursor`)|`AOS\_ArchMovable`||
|BoardingZone|`UBoxComponent`|Overlap Pawn||
|RecoveryZone|`UBoxComponent`|Overlap Pawn||
|LaunchCam\_A/B/C|`UCineCameraComponent`|—|One active; `bFindCameraComponentWhenViewTarget`|
|HeaveComp|`UAOSHeaveCompensatorComponent`|—||
|Terminal|`UTerminalDeviceComponent`|—|item 3.10|
|SplashFX, UmbilicalFX|`UNiagaraComponent`|—|`NS\_LARS\_SplashEntry`, `NS\_LARS\_UmbilicalSpark`|
|WinchAudio|`UAudioComponent`|—||

Shell: add to `AShellPawn` a `USceneComponent LiftPoint` (0, 0, +100) and `UmbilicalPoint` (−60, 0, +100). Center `AShellChargingZone` (560 × 460 × 600) at point C.

Cameras (Field of View):

|Camera|Position|Target|FOV|States|
|-|-|-|-|-|
|A (deck)|(−64 200, +2 600, +1 100)|(−61 200, 0, +1 400)|70|Boarding … LuffOut, LuffIn … Disembark|
|B (well)|(−58 900, +1 300, +900)|(−60 000, 0, 0)|60|LowerToWell, MateCursor, UnmateLift|
|C (underwater)|(−58 700, −1 400, −1 200)|(−60 000, 0, −1 600)|75|RailDescent … Handover, CaptureArmed … RailAscent|

### 3.7 State machine `ELARSState`

Descent:

|#|State|Entry|Actions|Duration|Exit|
|-|-|-|-|-|-|
|0|Docked|Level start / Disembark / `RecoverShell`|θ −30°, rope 1 758, DH on the Shell, cursor in parking. Charging from `AShellChargingZone`. Status Cyan 3, Mode 0|—|`E` in BoardingZone and energy ≥ 20 % (otherwise log `lars: core < 20% — charging`)|
|1|Boarding||Character → parking, hide; `Possess(Shell)`; Shell controls locked; IMC: remove the character IMC, add `IMC\_LARS` (priority 1); ViewTarget → station (Cam A), blend 1.0 s, Cubic; Shell HUD on|1.0|Timer|
|2|Preflight||Log `lars: preflight ok`; status Orange 6, Mode 1, 1 Hz; start of the winch sound|1.5|Timer|
|3|HoistClear||Rope −300|3.0|End of profile|
|4|LuffOut||θ −30° → +30°, cylinders|4.0|End of profile|
|5|LowerToWell||Rope +710; AHC; Cam B; Splash FX|5.4|Shell center −130|
|6|MateCursor||DH captured by the cursor; cursor Orange → Green; log `lars: cursor mated`|1.0|Timer|
|7|RailDescent||Cursor + DH + Shell −1 400, rope synchronously; AHC; Cam C|7.6|Cursor −1 430|
|8|UmbilicalLower||DH detaches from the cursor, rope +600; AHC|4.0|Shell center −2 130|
|9|Release||t 0: DH lock opened, `DetachFromActor(KeepWorld)`; t 0.4: umbilical disconnection (FX); t 0.8: DH −300 up to the cursor; log `lars: depth 21.3 m — release`|1.2|Timer|
|10|Handover||Unlock controls; linear and angular velocity = 0; neutral ballast; IMC: remove `IMC\_LARS`, add `IMC\_Submarine`; ViewTarget → Shell, blend 1.0 s; drones — after 0.5 s (Shell roof −2 030 < −1 850); log `lars: handover — 6DOF online`|1.0|Timer|
|11|Free||DH mated with the cursor at the end of the rails (awaiting ascent); θ +30°; status Cyan 3|—|Shell in RecoveryZone|

Ascent:

|#|State|Actions|Duration|Exit|
|-|-|-|-|-|
|12|CaptureArmed|Hint `E — dock` (console prompt manager)|—|`E`, \|v\| < 120 cm/s, not Kernel Panic|
|13|AutoAlign|Controls locked; drones — into the sockets (dock behavior); `IMC\_LARS`; Cam C. Critically damped spring ω\_n 2.5 rad/s to pose R; DH descends 600 to meet it|≤ 4.0|\|Δp\| < 5 cm and \|Δrot\| < 1°, or timeout → snap|
|14|Latch|DH lock, umbilical|0.8|Timer|
|15|UmbilicalHoist|Rope −600, mating with the cursor|4.0||
|16|RailAscent|Cursor +1 400|7.6||
|17|UnmateLift|DH off the cursor; rope −710; water-exit FX|5.4||
|18|LuffIn|θ +30° → −30°|4.0||
|19|LowerToCradle|Rope +300; charging start|3.0||
|20|Disembark|`UnPossess`; `AAdminCharacter` at `DisembarkPoint`, Possess; character IMC; ViewTarget → character, 0.6 s|1.0|→ Docked|

Total: descent 29.7 s (with Skip 13.7 s), ascent ≈ 34 s (with Skip ≈ 15 s).

Interruption: `IA\_LARS\_Abort` (Backspace) is allowed in states 2–5 — profile reversal to Docked. Esc remains the pause (pause freezes the profiles). In states ≠ Free, damage from Shell collisions (Lab3) is ignored.

Kernel Panic (Lab3): `AAOSLARSStation::RecoverShell()` calls `Super::RecoverShell()` (ParkingPoint = C), then forcibly sets the Docked state: θ −30°, rope 1 758, DH locked, cursor in parking.

### 3.8 Control mode switching

|Aspect|Character (FPS)|LARS (states 1–10, 12–20)|Shell 6DOF (Free)|
|-|-|-|-|
|Possess|`AAdminCharacter`|`AShellPawn`|`AShellPawn`|
|IMC|Character IMC|`IMC\_LARS` (Look, `IA\_LARS\_Skip`, `IA\_LARS\_Abort`)|`IMC\_Submarine`|
|ViewTarget|Character|`AAOSLARSStation` (Cam A/B/C)|Shell|
|Shell motion|—|Disabled; if the root simulates physics — `SetSimulatePhysics(false)`; position — `SetWorldLocation(sweep = false)` from DH|Enabled, Tower A drag preset (Standard / Precision)|
|Buoyancy / «jumping out»|—|Disabled|Enabled|
|Energy|—|No consumption|Lab3|
|Drones|—|In the sockets (hidden)|DroneBay formation|

### 3.9 Status lights (CPD, `MF\_AOS\_ArchSignal`)

|State|Color|Intensity|Mode|
|-|-|-|-|
|Docked / Free|Cyan|3|0|
|Motion (2–10, 13–19)|Orange|6|1, 1 Hz|
|DH lock closed / open|Green 4 / Cyan 4||0|
|Abort / error|Red|6|3, 7 Hz|
|A-frame obstruction lights|Red|6|1, 0.5 Hz|

### 3.10 Terminal VFS

`UTerminalDeviceComponent`: DeviceID `/dev/lars\_socket`; VirtualFiles: `state` (name of `ELARSState`), `theta` (°), `payout` (cm), `latch` (locked|open), `cursor` (park|rail|end), `ahc` (on|off). Terminal T-LARS sees `/dev/lars\_socket` and `/dev/swap\_hub\_00`.

\---

## 4\. Pedestrian graph

### 4.1 Character parameters (verify in `BP\_AdminCharacter`)

|Parameter|Accepted|Rule|
|-|-|-|
|Capsule R / half-height|≤ 45 / 96|Clear passage ≥ 2R + 30. If R > 45 — widen M-07 to 2R + 30|
|MaxStepHeight|45|Level differences ≤ 40 (D1 → D2)|
|Walkable Floor Angle|44.765°|Steepest ramp 41.2° (M-06 stairs)|
|Headroom|≥ 220|Under canopies, balconies, bridges|

### 4.2 Path classes

|Class|Module|Clear width|Surface|Max slope|Handrails|Collision|PhysMat|
|-|-|-|-|-|-|-|-|
|MG arterial|M-03 (A600, A400, B400, R600)|600 (MG-0, MG-1) / 400|D2 +120|1 : 12 (4.8°)|Only on spans over water (B), 110|UBX deck; UBX × 2 handrails 5 × 1 200 × 110|`PM\_Steel\_Deck`|
|SC secondary|M-04 + `SM\_Path\_FloatNode`|150|D1 +80|1 : 8 (7.1°); WPO deflection ≤ 8|None|UBX 150 × 600 × 10 (flat)|`PM\_Tin`|
|SU suspended|M-07|120|Tiers T1–T4|Sag 30 → ≤ 6.8°|Ropes 110 + invisible walls|UBX × 2 (two halves) + UBX × 2 walls `AOS\_InvisibleWall`|`PM\_WoodPlank`|
|VS vertical|M-06 (stair strip)|100|D1 → T1 → T2 → T3|41.2°|110|UCX ramp|`PM\_Steel\_Grating`|
|AL alley|M-01 deck|150 … 250|D1 +80|0|—|M-01 collision|`PM\_Steel\_Deck`|

Ramp D1 ↔ D2: level difference 40, the M-03 edge is chamfered 40 × 40 (the character's step-up). Separate ramps are not needed.

### 4.3 Nodes and edges

|Edge|Class|From → to|Length|
|-|-|-|-|
|MG-0|MG 600|J1 → J2 → J3 → J4 → J1|4 123 / 5 040 / 6 872 / 5 956 (ring 21 600, 18 × M-03 R600 with end faces at 10°)|
|MG-1a / MG-1b|MG 600|J1 → N1 / N1 → berth H1 (−67 500, 0)|2 200 / 1 800|
|LARS|MG 600|J1 → N0 (deck `SM\_LARS\_Base`)|1 200|
|MG-2|MG 400|J2 → N2 → base of LM-2|1 700 + 1 400|
|MG-3|MG 400|J3 → N3 → beach (−53 938, −3 500)|1 900 + 1 600|
|MG-4|MG 400|J4 → N4 (main street of the favelas)|2 300|
|SC-01 … SC-08|SC|Crossings of canals K-150, K-210, K-285, K-15 at r 5 300 and 6 900|1 200 each (2 × M-04 + floating node)|
|SU|SU|Favela roofs T1–T4 above light wells 300 … 500|500 each, ≤ 40 pcs.|
|AL|AL|Favela alleys from MG-4 and SC|Network, dead ends ≤ 2 400|

Connectivity rule: every district is reachable from N0 by arterials (MG) only. Canals are crossed only by SC; there are no MG crossings over canals.

### 4.4 Favela tiering

|Stack|Composition (bottom to top)|Roofs|
|-|-|-|
|S1 (vertical)|M-06 → M-06 → M-06 → M-05 cap|+430, +780, +1 130, +1 430|
|S1-L (observation)|M-06 × 4|+430, +780, +1 130, +1 480|
|S2 (low)|M-05 → M-06|+380, +730|

|Rule|Value|
|-|-|
|Overhang of M-06 over M-05|≤ 150 per side, brackets in the mesh|
|Light well|Cavity 300 × 300 … 600 × 600 all the way through to D1; ≥ 1 per 400 m² of favelas (≥ 12 pcs.)|
|M-07|Connects roofs with a height difference ≤ 50 (slope ≤ 5.7°); 1 bridge per well per tier|
|Climb per tier|M-06 stair strip. The M-05 cap has no stairs: the T4 roofs (+1 430) are reachable only by an M-07 bridge from the roof of S1-L (+1 480). ≥ 1 S1-L stack per 1 500 m² of favelas|

### 4.5 Boundaries, falling into water, profiles

|Mechanism|Specification|
|-|-|
|Drop-off (r 3 000), city edges, canals|No handrails (edge legibility), except the LARS pier and the M-03B spans|
|Falling into water|`AAOSFallRecoveryVolume` (Box, profile `AOS\_FallRecovery`): lagoon 6 000 × 6 000, 8 harbor segments, 4 canals; Z −300 … −40. Overlap `AAdminCharacter` → Fade Out 0.4 s → teleport to a safe point → Fade In 0.6 s. No damage|
|Safe point|`UAOSSafeGroundTracker` on the character: every 0.5 s, if the character stands on a component with the `SafeGround` tag (M-01, M-02, M-03, M-11, LARS Base), it writes the position to a ring buffer (8 entries)|
|New collision profiles|`AOS\_InvisibleWall`: WorldStatic, Block Pawn, Ignore everything else. `AOS\_FallRecovery`: WorldDynamic, Query Only, Overlap Pawn|
|Can Character Step Up On|No — handrails, counters, M-10 sides, walls|

\---

## 5\. Catalog of modules M-01 … M-16

Export, collision and socket naming — Spatial Bible 3.0.2 (`UBX\_`, `UCX\_` ≤ 32 vertices, `SOCKET\_<Name>`, socket X axis — outward, `MS\_<Slot>`, Nanite enabled, Use Simple Collision As Complex). Hub kit grid: hex 1 000 / 866; small modules — step 50. Walls of residential modules ≥ 20 (Lumen, item 6.3).

### 5.1 Geometry and collision

|ID|Asset|Dimensions X × Y × Z|Pivot|Collision|Mobility / Nanite / WPO|
|-|-|-|-|-|-|
|M-01|`SM\_Pontoon\_Hex\_A`|1 000 × 1 155 × 200|Center of the deck top|UCX × 1 (hexagonal prism, 12 vertices)|Static / yes / no|
|M-02|`SM\_Pontoon\_Hex\_Biorock`|1 000 × 1 155 × 500|As M-01 (reef bottom −500)|UCX × 1 (hull) + UCX × 3 (reef blocks)|Static / yes / no|
|M-03|`SM\_Path\_Main\_A600 / A400 / B400 / R600`|600 or 400 × 1 200 × 100|Center of the deck top|UBX deck (40); B: + UBX × 2 handrails|Static / yes / no|
|M-04|`SM\_Path\_Wobbly`|150 × 600 × 30|Center of the deck top|UBX 150 × 600 × 10|Static / yes / yes, ≤ 8|
|M-05|`SM\_Favela\_Box\_A`|300 × 400 × 300|Center of the bottom|UBX × 8 (walls with a 90 × 200 door opening, floor, roof)|Static / yes / no|
|M-06|`SM\_Favela\_Tier\_B`|400 × 600 × 350|Center of the bottom of the 400 × 400 core|UBX × 9 (walls, floor, roof, balcony, handrail) + UCX × 1 (stair ramp)|Static / yes / no|
|M-07|`SM\_Path\_Rope`|140 × 500 × 200|Center of end A at deck level|UBX × 2 (deck) + UBX × 2 (walls)|Static / yes / yes, ≤ 5|
|M-08|`SM\_LARS\_AFrame` (+ `SM\_LARS\_Base`, cylinders, DH, rope)|Frame 160 × 1 420 × 2 520; base 2 600 × 1 400 × 300|Frame — hinge axis; base — center of the deck|Frame: UBX × 3 + UCX of the block; base: UBX × 6|Frame Movable (`AOS\_ArchMovable`), base Static / yes / no|
|M-09|`SM\_LARS\_Moonpool` (+ `SM\_LARS\_CursorTrunk`, `SM\_LARS\_Cursor`)|1 000 × 1 155 × 240; shaft 1 000 × 1 000 × 1 770; cursor 560 × 560 × 300|Center of the well, top of the deck|Deck UCX × 4 (hex minus square); well walls UBX × 4; fenders UBX × 4; rails UBX × 4; braces UBX × 8|Static; cursor Movable / yes / no|
|M-10|`SM\_Agro\_AlgaeVat` (+ `SM\_Agro\_VatGlass`)|Ø 500 × 150|Center of the bottom|UCX × 1 (16-sided prism)|Static / yes (glass — no) / no|
|M-11|`SM\_Agro\_Beach`|1 000 × 1 155 × 300|As M-01; sand 0 (inner edge) → −100 (outer, +X)|UCX × 1 (sloped hex prism, 5.7°)|Static / yes / no|
|M-12|`SM\_RnD\_ServerDesk`|200 × 100 × 200|Center of the bottom|UBX × 2 (case, tabletop)|Static / yes; LED — ISM / no|
|M-13|`SM\_Market\_TentFrame` + `SK\_Market\_Tent`|400 × 400 × 300|Center of the bottom|Frame UCP × 4 (R 5) + UBX counter 300 × 60 × 100; tent — NoCollision|Frame Static Nanite; tent — Skeletal, Chaos Cloth|
|M-14|`SM\_Pneumo\_Mast`|260 × 260 × 400|Center of the bottom|UCX × 8 (octagon) + UCX iris disc (disabled upon opening)|Static; iris Movable / yes / no|
|M-15|`SM\_Agro\_WindGen\_Tower` + `SM\_Agro\_WindGen\_Rotor`|200 × 200 × 1 000; rotor Ø 180|Center of the bottom|UCP R 20 × 900 + UBX base 200 × 200 × 30; rotor — NoCollision|Tower Static; rotor Movable (`URotatingMovementComponent`, Roll 120 °/s)|
|M-16|`SM\_Taylor\_Pipe`|100 × 1 000 × 50|Center of the pipe axis|UCP × 1 (R 25, L 1 000)|Static / yes (ISM on the ring) / no|

### 5.2 Sockets

|ID|Snap / mounting|Functional|
|-|-|-|
|M-01|`SOCKET\_Snap\_E0..E5` (face midpoints, r 500, φ 0°, 60° … 300°); `SOCKET\_Mount\_C` (center), `SOCKET\_Mount\_00..05` (r 300, φ 30° + 60°·k)|`SOCKET\_Moor\_00..05` (vertices, bollards)|
|M-02|As M-01|`SOCKET\_Anode\_00..02`, `SOCKET\_VFX\_Bubbles\_00` (electrolysis gas)|
|M-03|`SOCKET\_Snap\_N/S` (ends ±600), `SOCKET\_Snap\_E/W` (sides)|`SOCKET\_Light\_Line\_00..05` (strips), `SOCKET\_Bollard\_00..03`|
|M-04|`SOCKET\_Snap\_N/S` (±300), `SOCKET\_Float\_Mid`|—|
|M-05|`SOCKET\_Stack\_Top` (Z 300), `SOCKET\_Stack\_Bottom`, `SOCKET\_Bridge\_N/S/E/W` (roof edge)|`SOCKET\_Door\_00`, `SOCKET\_Light\_Window\_00..03`, `SOCKET\_Cable\_00..03`, `SOCKET\_Sign\_00`|
|M-06|As M-05 (`SOCKET\_Stack\_Top` at Z 350)|`SOCKET\_Plant\_00..03` (hydroponics ISM), `SOCKET\_Stair\_Base`, `SOCKET\_Stair\_Top`, `SOCKET\_Light\_Window\_00..03`|
|M-07|`SOCKET\_Snap\_A/B` (ends) → `SOCKET\_Bridge\_\*` of M-05/M-06|`SOCKET\_Lantern\_00`|
|M-08|Base: `SOCKET\_Pivot\_L/R`, `SOCKET\_Ram\_L/R\_Base`, `SOCKET\_Cradle`, `SOCKET\_Terminal\_Mount`, `SOCKET\_CharacterPark`, `SOCKET\_Disembark`. Frame: `SOCKET\_Sheave`, `SOCKET\_Ram\_L/R\_Top`, `SOCKET\_Landmark\_Top`|`SOCKET\_Light\_Obstr\_00/01`, `SOCKET\_Light\_Work\_00..03`|
|M-09|`SOCKET\_Snap\_E0..E5`|`SOCKET\_Well\_Center`, `SOCKET\_Cursor\_Park`, `SOCKET\_Rail\_End`, `SOCKET\_Release`, `SOCKET\_VFX\_Splash\_00`, `SOCKET\_Light\_Well\_00..03`|
|M-10|`SOCKET\_Mount\_C`|`SOCKET\_Pipe\_In/Out` (RO brine line), `SOCKET\_Light\_00`|
|M-11|As M-01|`SOCKET\_Decal\_Salt\_00..03`|
|M-12|`SOCKET\_Mount\_C`|`SOCKET\_Terminal\_Mount`, `SOCKET\_NPC\_Stand` (+X 100), `SOCKET\_LED\_00..23`|
|M-13|`SOCKET\_Mount\_C`|`SOCKET\_Shelf\_00..05`, `SOCKET\_Vendor`, `SOCKET\_Light\_Lantern\_00/01`|
|M-14|`SOCKET\_Stack\_Top` (Z 400)|`SOCKET\_Hatch` (Z 120, +X), `SOCKET\_Light\_Ring`, `SOCKET\_Landmark\_Top` (on the topmost one in the stack)|
|M-15|`SOCKET\_Mount\_C`|`SOCKET\_Rotor` (Z 900), `SOCKET\_Light\_Obstr`|
|M-16|`SOCKET\_Snap\_N/S` (±500)|`SOCKET\_Emit\_00..09` (spacing 100, axis +Z)|

### 5.3 Material layers and signals

|ID|Slots (`MS\_` → MI)|CPD / notes|
|-|-|-|
|M-01|`MS\_Floaters` → `MI\_Plastic\_Barrel\_Blue\_Worn`; `MS\_Mesh` → `MI\_Steel\_Corten\_Rust`; `MS\_Deck` → `MI\_Deck\_SteelPlate\_Rust`|Grates — by geometry (Masked forbidden)|
|M-02|+ `MS\_Biorock` → `MI\_Biorock\_Aragonite` (white porous, detail normal); `MS\_Anode` → `MI\_Titanium\_Anode`|Anodes: Cyan 0.6, Mode 1, 0.1 Hz|
|M-03|`MS\_Deck` → `MI\_Deck\_Patchwork\_Steel`; `MS\_Rail` → `MI\_Steel\_Pipe\_Painted`; `MS\_Lumi` → `MI\_LumiPaint\_Algae`|Yellow 0.3 by day / 1.5 at night (× `NightFactor`), Mode 0|
|M-04|`MS\_Sheet` → `MI\_Tin\_Patchwork\_Rust`; `MS\_Pipe` → `MI\_Pipe\_Galvanized\_Rust`|WPO: deflection 8·sin(π·u)·saturate(1 − d\_player/300); WPO Disable Distance 2 000; Shadow Cache Invalidation = Static|
|M-05|`MS\_Shell` → `MI\_Container\_Corrugated\_Rust`; `MS\_Window` → `MI\_Window\_Warm`; `MS\_Door` → `MI\_Door\_Scrap`; `MS\_Trim` → `MI\_Steel\_Trim`|Windows: Orange 2.5 × NightFactor, Mode 1, 0.05 Hz, phase = instance hash|
|M-06|`MS\_Shell` → `MI\_Container\_Corrugated\_Painted`; `MS\_Window`; `MS\_Stair` → `MI\_Steel\_Grating`; `MS\_Trim`|Plants — a separate ISM `SM\_Hydro\_Plant` (WPO ≤ 5, no shadow)|
|M-07|`MS\_Plank` → `MI\_Wood\_Plank\_Salt`; `MS\_Rope` → `MI\_Rope\_Hemp`|WPO sway ≤ 5; Shadow Cache Invalidation = Static|
|M-08|`MS\_Steel` → `MI\_Steel\_Painted\_Yellow\_Worn`; `MS\_Hydraulic` → `MI\_Hydraulic\_Chrome`; `MS\_Hazard` → `MI\_HazardStripe`; `MS\_Lights` → `MI\_Lamp\_Status`|Table 3.9|
|M-09|`MS\_Deck`; `MS\_Fender` → `MI\_Rubber\_Fender`; `MS\_Rail` → `MI\_Steel\_Rail\_Galv`; `MS\_Status` → `MI\_Lock\_Status`|Well lights Cyan 4, Mode 2, ChaseSpeed 1 (down the corners)|
|M-10|`MS\_Frame` → `MI\_Steel\_Pipe\_Rust`; `MS\_Liquid` → `MI\_AlgaeLiquid`; glass → `MI\_Glass\_Vat\_ThinTranslucent`|Liquid Cyan 0.5 by day / 4.0 at night, Mode 1, 0.08 Hz; Flash = 1 on Pawn overlap r 250 (`AAOSAlgaeVat`), decay 1.5 s (*Pyrocystis*)|
|M-11|`MS\_Sand` → `MI\_Megascans\_Sand\_Wet` (wet below Z +10); `MS\_Pontoon`|Decals `MI\_Decal\_SaltCrust` (DBuffer). Surf foam — DF Foam Distance 200 (Ocean Optics)|
|M-12|`MS\_Chassis` → `MI\_Server\_Chassis\_Salvaged`; `MS\_PCB` → `MI\_PCB\_Green`; `MS\_Screen` → `MI\_CRT\_Screen`|LED: Green 3, Mode 3, FlickerRate 4 (PerInstanceCustomData)|
|M-13|`MS\_Canopy` → `MI\_ParachuteSilk` (Two Sided Foliage); `MS\_Frame` → `MI\_Steel\_Pipe\_Rust`; `MS\_Counter` → `MI\_Wood\_Pallet`|Cloth: mass 0.04 kg/m², wind `WindDirectionalSource` 600 cm/s, gusts ±40 %|
|M-14|`MS\_Body` → `MI\_Brass\_Patina`; `MS\_Neon` → `MI\_Neon\_Status`; `MS\_Iris` → `MI\_Titanium\_Armor\_Worn`|Neon Purple 6, Mode 2, ChaseSpeed 1.5; ring — states of Spatial Bible 4.5. VFS `/dev/swap\_hub\_<n>`|
|M-15|`MS\_Tower` → `MI\_Steel\_Lattice\_Rust`; `MS\_Rotor` → `MI\_Propeller\_Bronze`|Obstruction light Red 6, 0.5 Hz; Shadow Cache Invalidation (rotor) = Rigid|
|M-16|`MS\_Pipe` → `MI\_Pipe\_HDPE\_Black\_Biofouled`; `MS\_Sled` → `MI\_Concrete\_Weight`|The Niagara emitter is bound to the line, not to the sockets (sockets are for authoring)|

### 5.4 Assets outside the catalog

`SM\_BW\_Node`, `SM\_BW\_Hull\_A`, `SM\_BW\_Hull\_Short`, `SM\_BW\_PorousCurtain`, `SM\_Mooring\_Link`, `SM\_LARS\_Rope`, `SM\_LARS\_DockingHead`, `SM\_LARS\_RamBarrel`, `SM\_LARS\_RamRod`, `SM\_Path\_FloatNode` (200 × 200 × 120, UCX, SafeGround), `SM\_Fender\_Tyre`, `SM\_FX\_BoilDome`, `SM\_Hydro\_Plant`.

\---

## 6\. Performance budget

### 6.1 Frame in the Hub

The target is the same as for Tower A: 60 fps, 1080p, TSR 67 %, RTX 3060-class GPU.

|Pass|GPU, ms|
|-|-|
|Nanite (VisBuffer + BasePass)|3.2|
|Lumen (GI + reflections)|4.8|
|VSM (sun over the favelas)|2.2|
|SingleLayerWater + translucency (M-10 glass, foam)|1.4|
|Niagara|0.5|
|Volumetric Fog (AirFog preset)|0.4|
|Post Process|1.8|
|HUD|0.2|
|Reserve|2.1|
|**Total**|**16.6**|

|CPU (Game Thread)|ms|
|-|-|
|Character + interactions|0.3|
|Chaos Cloth (≤ 6 tents)|0.6|
|NPC (static vendors, ≤ 12)|0.5|
|LARS + AHC + wave mask|0.1|
|The rest|≤ 3.0|
|**Total**|**≤ 4.5**|

### 6.2 Lumen (`PPV\_Atoll`, Bounded, Priority 5, Blend Radius 2 000; volume r ≤ 15 500, Z −500 … +6 000)

The ocean's underwater PP has Priority 10 and wins underwater.

|Parameter|`PPV\_Atoll`|`PPV\_FavelaWells` (Priority 6, Blend 500, at the wells)|
|-|-|-|
|Lumen Scene Lighting Quality|1.0|1.0|
|Lumen Scene Detail|1.5 (small favela modules get into the scene)|1.5|
|Lumen Scene View Distance|20 000|20 000|
|Max Trace Distance|12 000|6 000|
|Final Gather Quality|1.0|1.5|
|Skylight Leaking|0.03|0.08 (no black alleys)|
|Reflections Method / Quality|Lumen / 1.0|Lumen / 1.0|
|Max Roughness To Trace|0.4|0.4|

### 6.3 Mesh rules for Lumen and DF

|Rule|Value|
|-|-|
|Wall thickness of M-05, M-06, BW hulls|≥ 20 (otherwise light leaks through the walls in the wells)|
|Distance Field Resolution Scale|2.0: M-05, M-06, M-07, M-13 (frame); 1.0: the rest|
|R\&D holograms|≤ 6 in frame (Spatial Bible 5.3)|
|Small items ≤ 25 cm|Cast Shadow = off|
|Architecture|Shadow Cache Invalidation Behavior = Static; moving parts — Rigid|

### 6.4 Cull Distance (`CDV\_Atoll`, one per `DL\_A0\_Surface`, bounds r ≤ 15 500)

|Layer|Size ≤|Cull Distance|Implementation|Examples|
|-|-|-|-|-|
|CD-1 Micro|25|2 500|Non-Nanite HISM, dither-fade 1 800 → 2 500|Fruits, bottles, cans, PCBs on shelves, bolts|
|CD-2 Small|60|4 500|Nanite ISM|Chairs, buckets, lanterns, crates|
|CD-3 Medium|150|8 000|Nanite|Barrels, counters, nets, tanks|
|CD-4 Large|400|15 000|Nanite|Stalls, cisterns, boats|
|CD-5 Modular|1 000|25 000|Nanite|M-10, M-12, M-13 (frame)|
|Architecture|> 1 000|0|Managed by WP|M-01 … M-09, M-11, BW|

Overrides by tags (the component's `Desired Max Draw Distance`):

|Tag|Max Draw Distance|
|-|-|
|`Prop\_FavelaInterior` (inside M-05/M-06)|3 000|
|`Prop\_Laundry` (WPO fabric)|4 000; WPO Disable Distance 2 000|
|`Prop\_Cable` Ø < 5|3 000|
|`Prop\_Lamp\_Emissive` (night silhouettes)|15 000|

### 6.5 Lighting

|Zone|Local lights|Shadowed|Attenuation|Max Draw / Fade|
|-|-|-|-|-|
|Favela stack (Packed Level Actor)|≤ 2 point|0|≤ 600|3 000 / 800|
|Market square N1|≤ 10|0|≤ 800|6 000 / 1 500|
|R\&D hall|≤ 8|≤ 1|≤ 1 200|4 000 / 1 000|
|LARS|4 Spot floodlights|2 (VSM)|3 000|8 000 / 2 000|
|Agro (M-10 vats)|1 per vat, only at night (`NightFactor` > 0.5)|0|300|3 000 / 800|
|Globally in frame|—|≤ 4 local + sun|—|—|

### 6.6 Niagara, Cloth, WPO

|System|Limit|
|-|-|
|Niagara: Taylor curtain|≤ 8 400 GPU particles (item 2.5)|
|Niagara: LARS (splash, umbilical)|≤ 400, only in states 5, 9, 17|
|Marine snow|Hidden above water (no change)|
|Chaos Cloth M-13|LOD0 with cloth up to Screen Size 0.35 (≈ 2 500 cm); LOD1 — WPO flutter ≤ 10; ≤ 6 simulations at a time|
|M-15 rotors|Rotating Movement is disabled beyond 8 000 (Tick Interval 0, `SetComponentTickEnabled`)|
|WPO on Nanite|Only M-04, M-07, plants, laundry, LOD1 of tents; all with WPO Disable Distance|

### 6.7 World Partition, HLOD

|Grid / layer|Cell Size|Loading Range|Contents|
|-|-|-|-|
|`Grid\_Atoll`|25 600|40 000|Pontoons, M-03 … M-16, BW, LARS, CD-5 props|
|`Grid\_AtollProps`|6 400|16 000|CD-1 … CD-4 props (≥ the largest Cull 15 000)|
|`HL\_Atoll\_Far`|51 200 (Approximated Mesh)|400 000|Atoll silhouette for a Shell that surfaces far away; Ray Tracing Far Field enabled|
|Always Loaded|—|—|`AAOSDampingPerimeter`, `AAOSLARSStation`, `NS\_AOS\_TaylorCurtain\_Ring`|

Favelas — Packed Level Actors (per stack), ≤ 6 400 in any dimension (DF rule of Spatial Bible 3.0.4).

### 6.8 Acceptance criteria

|Check|Criterion|
|-|-|
|`stat unit` at N1 (view of the crane) and at T4 of the favelas|GPU ≤ 16.6 ms, Game ≤ 8 ms|
|`stat gpu`|Lumen ≤ 4.8, VSM ≤ 2.2, Niagara ≤ 0.5|
|Water query at (−60 000, 0) and (−51 000, 0) with `IncludeWaves`, 600 frames|\|ΔZ\| ≤ 0.1 cm|
|Water query at r 16 000|Amplitude = amplitude of `DA\_OceanWaves\_AOS` without the mask (± 1 %)|
|GPU vs CPU mask (snow near the surface in the lagoon)|No particles in the air above the water|
|View of the gates from J1, J3, J4|The seam is not visible behind the foam / Niagara|
|Full LARS cycle (descent → ascent) × 10|0 jams, 0 Shell collisions with the rails, Shell at R ± 1 cm|
|Kernel Panic in RailDescent and in Free|Shell in the cradle, state Docked, character at `DisembarkPoint`|
|`ValidateLandmarkSight`|100 % of SafeGround points see ≥ 1 LM|
|Falling into water from each edge|Return ≤ 1.0 s, point on SafeGround|
|Nanite Raster Mode|Architecture — 0 % software raster|

\---

## 7\. Verify in 5.7.4 before implementation

|#|What|How|
|-|-|-|
|1|Signature and `virtual` in `UWaterWavesBase::GetWaveAttenuationFactor(const FVector\&, float, float)` and the override in `UGerstnerWaterWaves`|`Engine/Plugins/Experimental/Water/Source/Runtime/Public/WaterWaves.h`, `GerstnerWaterWaves.h`|
|2|Whether `UGerstnerWaterWaves` has `EditInlineNew` and is not `final`|The same header|
|3|Where in `Water\_Material` the wave displacement is added (wave function node) to insert `MF\_AOS\_AtollWaveMask`|Open the material copy, find the WPO output|
|4|Field names of `AWaterBodyExclusionVolume` (exclusion mode, body list)|Details panel|
|5|Whether `AShellDock` is not `final` and `RecoverShell()` is virtual|`Systems/Dock/ShellDock.h`|
|6|Mechanism for locking the controls and physics of `AShellPawn` (method names)|`Submarine/ShellPawn.h`|
|7|Capsule radius and MaxStepHeight of `AAdminCharacter`|Class Defaults|
|8|Socket shaft rim at −600|Synchronize with `AOS\_TowerA\_Spatial\_Bible.md` 1.4|
