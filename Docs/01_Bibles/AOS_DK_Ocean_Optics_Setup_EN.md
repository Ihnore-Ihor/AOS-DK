# AOS_DK: Ocean Optics and Underwater Lighting (Lvl_FirstPerson, UE 5.7.4)

Sources of constants: "UE5 Ocean Optics and Rendering", "Ocean Wave and Buoyancy Physics in UE5".

Applied by the script `Tools/aos_ocean_setup.py` (idempotent, `DRY_RUN = True` only shows the changes).

Engine: 1 UU = 1 cm → C_UE = C_phys × 0.01.

## 0. What was found in the engine graphs (Water plugin 5.7)

| Material | Formula (from the graph's T3D export) |
|---|---|
| Water_Material (SLW) | AbsorptionCoefficients = 1 / (Absorption.rgb × Absorption.a) [1/cm]; ScatteringCoefficients = Scattering.rgb × Scattering.a / 1000 |
| M_UnderWater_PostProcess_Volume | T = exp(−min(SceneDepth, MaxDepth) × Absorption.rgb / Absorption.a); Fog = exp(−d × Fog); Out = lerp(FogAmbient·a + FogScatter·a·Phase, SceneColor·T, Fog) |
| Water_Underside | TIR mask = saturate((CriticalAngleDot − dot(N,V)) / Width) |
| BeachFoam | contact foam = 1 − saturate(DistanceToNearestSurface / Foam Distance) × depth-mask × texture |

Reason for "colors disappear after 6 m": the default PP Absorption (25, 5, 2, a=7500) = 0.333 m⁻¹ in red → red at 6 m = 13.5 %, at 15 m = 0.7 %.

`MI_UnderWater_PostProcess_Volume_Custom` lies in the engine plugin (Program Files) and is not used in the level. `MI_UnderwaterPostProcess_AOS` is assigned to WaterBodyOcean, and that is the one that was configured.

## 1. Water surface: MI_Water_Ocean_AOS (Jerlov II)

| Parameter | Was | Now | Rationale |
|---|---|---|---|
| Absorption (rgb, a) | 285.7, 2222.2, 5000, 1 (Jerlov I) | 256.41, 1250, 1538.46, 1 | 1/(0.0039, 0.0008, 0.00065) cm⁻¹ |
| Scattering (rgb, a) | 0.05, 0.15, 0.25, 1 | 0.12, 0.28, 0.35, 1 | ×1/1000 → (0.00012, 0.00028, 0.00035) |
| Anisotropy (PhaseG) | 0.75 | 0.70 | Jerlov II |
| Water Specular / Fresnel Specular | 0.255 / 0.225 | 0.255 / 0.255 | F0 = ((1.333−1)/(1.333+1))² = 0.0204; 0.0204/0.08 |
| Water Roughness / Fresnel Roughness | 0.02 | 0.02 | 0.01–0.03 |
| Refraction | 1.333 | 1.333 | refractive index of seawater |
| Critical Angle Dot | 0.225 | 0.661 | cos(48.6°), Snell's window 97° |
| Critical Angle Width | 0.01 | 0.03 | softer edge under waves |
| Foam Roughness | 0.4 | 0.8 | foam 0.7–0.85 |
| Foam Distance (DF Width) | 256 | 200 cm | saturate(1 − d/Width) near the tower walls |
| Caustics (static switch) | — | True | Color Scale Behind Water for the view from the deck |

Requirement for DF foam: `r.GenerateMeshDistanceFields=True` (enabled). For large tower meshes, raise Distance Field Resolution Scale if needed.

## 2. Caustics: M_LF_OceanCaustics_AOS / MI_LF_OceanCaustics_AOS (Light Function on the DirectionalLight)

```
depth   = max(WaterZ − WorldPos.z, 0)                      WaterZ = 40 cm
mask    = saturate(depth / 50)                             cuts off the above-water part
sun     = exp(−Kd_PAR × depth),  Kd_PAR = 0.000725 cm⁻¹    (Kd 525/460 nm Jerlov II → 1 % at ~63 m)
caustic = min(Tex(panA ± shift) RGB, Tex(panB))            Caustics_Tiling_01_HDR, period 300 cm
fade    = exp(−depth / 1100) × (1 − smoothstep(1200, 1500, depth))
LF      = lerp(1, sun × lerp(1, lerp(0.25, 1, caustic), fade), mask)
```

127 pixel instructions. MI parameters: WaterZ, Kd_PAR_per_cm, CausticPeriod, ChromaticShift, CausticExtinctionDepth, CausticCutStart/End, CausticStrength, CausticFloor, CausticGain.

The engine reduces a Light Function to greyscale (dot(Color, 1/3)), so the chromatic shift only produces a soft blur.

## 3. Underwater post-process: MI_UnderwaterPostProcess_AOS (gameplay balance)

| Parameter | Was | Now |
|---|---|---|
| Absorption (rgb, a) | 25, 5, 2, 7500 | 0.030, 0.0092, 0.0075, **100** (at a=100 rgb is read in m⁻¹) |
| Fog | 0.0002 | 0.0002 cm⁻¹ |
| Fog Ambient Color | 0.1, 0.4, 0.75, 0.25 | 0.01, 0.08, 0.18, 0.35 |
| Fog Scatter Color | 0.5, 1, 0.75, 3 | 0.05, 0.35, 0.65, 0.6 |
| Scattering Aniso | 0.2 | 0.70 |

Red: −ln(0.55)/20 m = 0.030 m⁻¹. G, B = Kd Jerlov II × 0.115 (the physical G:B ratio is preserved).

| Distance | Red | Green | Blue | Fog transparency |
|---|---|---|---|---|
| 6 m | 84 % | 95 % | 96 % | 89 % |
| 15 m | 64 % | 87 % | 89 % | 74 % |
| 20 m | 55 % | 83 % | 86 % | 67 % |
| 50 m | 22 % | 63 % | 69 % | 37 % |
| 100 m | 5 % | 40 % | 47 % | 13 % |

WaterBodyOcean → Underwater Post Process Settings: Priority 10, White Temp 5000 K, Auto Exposure Histogram, Min EV100 0, Max EV100 6.

## 4. Light and fog (level actors)

| Actor | Parameter | Value |
|---|---|---|
| DirectionalLight | Light Function Material | MI_LF_OceanCaustics_AOS |
| | Light Function Fade Distance | 160 000 |
| | Disabled Brightness | 1.0 |
| | Volumetric Scattering Intensity | 5.0 (PDF 4–7) |
| | Light Shaft Occlusion / Bloom, Cast Volumetric Shadow | On |
| SkyLight | Volumetric Scattering Intensity | 1.0 (was 5 — uniform fog glow) |
| ExponentialHeightFog (Z = waterline 40) | Fog Density | 0.05 |
| | Fog Height Falloff | **0.001** (was 0.2 → e³² at −1600 m) |
| | Inscattering | 0.01, 0.08, 0.18 |
| | Max Opacity | 1.0 |
| | Volumetric: Scattering Distribution / Extinction Scale / Distance | 0.75 / 2.0 / 6000 |
| | Volumetric Albedo (sRGB) | 82, 223, 255 = normalized b/(a+b) Jerlov II |

I did not add a LocalFogVolume: the EHF with falloff 0.001 covers the 1.6 km water column uniformly. LFVs should only be placed locally, around the tower's signal lights (g ≈ 0.8, blue albedo, emissive 0), to produce halos.

## 5. Depth stratification: AAOSOceanDepthController (C++)

`Source/AOS_DK/Environment/Ocean/AOSOceanDepthController.h/.cpp`. The actor `AOS_OceanDepthController` is already placed in the level. It works only in PIE/game; the epipelagic values are what is saved in the level.

| Zone | Depth | Sun (DL) | SkyLight / fog / PP ambient |
|---|---|---|---|
| Surface | above water | base | base, AirFog preset |
| Epipelagic | 0–40 m | base; LF gives exp(−Kd·z) per pixel; Vol. scatter 5·e^(−Kd z) | × e^(−0.0725·z) |
| Mesopelagic | 40–150 m | turns off between 120–150 m | × e^(−0.0725·z), → 0 by 150 m |
| Bathypelagic | 150–1600 m | 0 (invisible, VSM freed) | 0 — only headlights, tower lights, Dracula emissive |

The surface height is taken from `GetWaterSurfaceInfoAtLocation` (accounting for Gerstner waves). Verified in PIE: 14.7 m → Sky 0.344; 59.7 m → Sky 0.0132; 231 m → Sun 0, Sky 0, inscattering 0.

## 6. Verification

Test spheres Dracula Orange / Pink at 6–24 m, captured by camera: with the old PP they turn cyan/blue, with the new one they stay orange/pink up to ~24 m, and beyond that they sink into blue-black.

Screenshots: `Saved/ClaudeExport/v_new_e06.png`, `v_old_e06.png`, `pie_15m.png`, `pie_70m.png`, `pie_5m_snell.png`.

## 7. Known limitations / what to do next

- The Daemon emissive (IdleGlow 22, ChargeGlowMax 160) blows out to white under this exposure (ACES desaturates). For a readable color, keep the emissive at ≈ 2–8 and leave the "brightness" to bloom.
- The Light Function in Volumetric Fog works in light space, without world-Z, so the depth attenuation of the rays is additionally done by the controller.
- Looking up at 5 m, the fog toward the sun is overexposed (Volumetric Scatter 5 + Fog Scatter). If it is a problem, set `SunVolumetricScatteringUnderwater` to 3–4.
- A 10×10 km WaterZone at RT 1024 gives ≈10 m per texel. For a 1 km map you can set Zone Extent ≈ 120 000 (Far Distance Mesh will fill in the horizon).

## 8. Marine Snow: AAOSMarineSnowField + M_MarineSnow_AOS

**Architecture (no Niagara simulation, 1 draw call, 0 CPU per particle):**

- `Source/AOS_DK/Environment/Ocean/AOSMarineSnowField.h/.cpp` — at BeginPlay builds a ProceduralMesh once from N quads (20,000 on Epic, 70 % on Medium, 40 % on Low). Each quad stores a world "seed" within one Box period and random data in the vertex color.
- `M_MarineSnow_AOS` (Masked, Unlit, Two-Sided; VS 279 / PS 200 instructions) — in WPO wraps the seed into a cube around the camera:
  `c = Cam + (frac((P0 + Drift·t − Cam) / Box) − 0.5) · Box`, Box = 40 m.
  The particles are stationary in the water, so real parallax works (sense of speed), and the field is infinite: a 1 × 1 × 1.6 km map costs exactly one Box.
- Every frame the actor only moves the bounds with the camera, hides the field above water, and passes the camera velocity, two headlights from the view target, and the sun to the MID.
- No shadows, Lumen, distance fields, ray tracing, collisions, or reflection/sky captures.

**Optics (PDF):**

- Headlights are computed analytically in the pixel: cone (inner/outer), inverse-square distance falloff, two-term Henyey-Greenstein phase function (g1 = 0.92, g2 = −0.35, α = 0.98).
- Sun: exp(−Kd_PAR · particle depth) × the same phase function, plus a weak blue ambient. In the bathypelagic zone, snow is visible only in the light of the headlights.
- The Masked material writes depth, so the underwater PP absorbs each flake according to its own distance.
- Motion streaks: the quad is stretched along the relative velocity perpendicular to the ray at the particle — radial "star" streaks when moving forward (StreakTime 0.04 s, maximum 40 cm).
- A minimum radius of ≈ 1 px (dist × 0.0012) removes flicker. Fade-out up close (20–40 cm) and at the edge of the Box (14–20 m); invisible quads collapse to zero and cost no pixels.

**MID parameters** (default values in the material): Gain 1500, SizeP (0.5, 2.4 cm, 0.0012, 0.04 s), FadeP (40, 1400 cm), Drift (3, 1.5, −0.6) cm/s, Phase (0.92, −0.35, 0.98), Amb (0.0003, 0.001, 0.0015). On the actor: ParticleCount 20000, BoxSize 4000, HeadlightScale 0.001, SunScale 0.002.

**PIE (Shell, headlights 2 × 5200 lm):**

- 80 m at rest: snow is visible in the headlight cone.
- 10 m/s: radial streaks.
- 300 m (bathypelagic): only flakes in the beams.

ProfileGPU: the entire PrePass takes 0.048 ms, the entire BasePass 0.39 ms (frame 10.5 ms), and the snow (40 thousand triangles) is rendered within them.

Script: `Tools/aos_marine_snow_setup.py` (idempotent).

## 9. Fixes after the PIE test (snow near the surface, darkness, caustics)

| Symptom | Cause (found in code/data) | Fix |
|---|---|---|
| Caustics missing | The Light Function used the plugin's HDR texture with streaming. The streamer does not see LF textures, so only the 1×1 mip remained in the LF — a flat value. Also, the caustics peak > 1 was clipped (LF output ≤ 1). | Custom `T_Caustics_AOS` (512², G8, NeverStream, pixels = HDR / 2). Pattern contrast ~3:1 (Floor 0.2, Gain 3). The mean LF of 0.545 is compensated on the sun by the controller: ×1/(1 − fade·(1 − 0.545)), so the irradiance E_d(z) is preserved. Caustics redistribute light rather than absorb it. |
| Dark right under the surface | 1) The LF dimmed the sun to 0.49 on average. 2) The PP fog color was set in absolute units (0.01, 0.08, 0.18) × 0.35 and looked black against the daytime exposure. 3) The minimum underwater exposure of EV100 = 0 clipped the daytime exposure. | LF: see above. Fog Ambient a = 4 (× e^(−Kd·z), driven by the controller). Minimum exposure −4 EV near the surface → 0 EV in the aphotic zone (smoothstep 40–150 m), driven by the controller. Mean frame brightness at 3 m: 0.03 → 0.09–0.12 (0.35 above water). |
| Snow visible in the air at the waterline | Field visibility was determined by a flat water plane: `GetWaterSurfaceInfoAtLocation` does not account for waves. The particles themselves were not clipped by the surface. | The VS computes the wave height at the particle's position: 16 Gerstner waves from `DA_OceanWaves_AOS`, the same clock as in the water mesh. Particles at a distance < 20 cm from the surface collapse. The controller and the snow query `TryQueryWaterInfoClosestToWorldLocation(ComputeLocation \| IncludeWaves)`. |
| Snow stands still while the Shell sways | The particles were rigidly fixed in the world. | The particles are passive tracers: Gerstner orbital displacement × e^(−k·z) ("Wave Physics…", u = ωA·e^{kz}). The streak velocity is computed relative to the water particle: v_cam − v_orbital(cam) − drift. At 9 m the relative velocity dropped from ~(85, 70, 88) to ~(60, 30, 20) cm/s. |
| Snow too dense near the surface | The snow ambient (0.0003…0.0015 × Gain 1500) lit every flake, and the sun phase was strong. | Amb ÷ 15, SunScale 0.002 → 0.0005. Density 25 % under the surface, 100 % from 25 m (in the wave-mixed layer, aggregates are destroyed). |
| Streaks too long | StreakTime 0.04 s | 0.02 s |

Verification in PIE (Shell, 16 waves, large Hs): waterline — no particles in the air; 3 m — blue water column; 6 m — caustic grid on the lit slab; 15 m; 60 m (mesopelagic); 300 m — only headlights; motion 7 m/s — short streaks. Sun: 9.7 near the surface, 6.15 at 14 m, 0 at 300 m.
