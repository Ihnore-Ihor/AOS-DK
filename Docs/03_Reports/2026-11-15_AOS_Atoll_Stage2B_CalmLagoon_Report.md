# AOS_DK — Pontoon Atoll Stage 2B: calm-lagoon wave mask + Taylor bubble curtains (2026-11-15)

Scope: C++ wave mask (water-plugin queries + `UAOSFluidPhysicsComponent`), GPU mask and analytic foam in the water material, marine-snow mask, Niagara curtains, level hook-up, PIE verification. Level `Lvl_FirstPerson` saved, 0 dirty packages.

Scripts: `Tools/ue_build_AtollLagoon.py` (modes `gpu`, `fx`, `place`, `capture`), `Tools/pie_test_atoll_lagoon.py` (`start` / `poll` / `stop` / `cleanup`), `Tools/aos_marine_snow_setup.py` (patched). Output: `Saved/Atoll2B_Verify/` (PNG shots, `atoll_lagoon_pie.json`). Backups of edited sources: `Saved/ClaudeBackup_Atoll2B/`. Build log: `Saved/Atoll2B_Build.log`.

## Engine verification (Bible §7) — two findings that changed the design
1. **`UGerstnerWaterWaves` cannot be subclassed in installed 5.7.4.** The class is `MinimalAPI`; `UnrealEditor-Water.lib` exports only its `FVTableHelper` constructor, destructor, the three wave virtuals and `RecomputeWaves`. The default constructor and `PostDuplicate` / `PostEditUndo` / `PostEditChangeProperty` are not exported, so a game-module subclass fails at link. `GetWaveAttenuationFactor` itself is `virtual` and exported, as the Bible assumed.
   - Implemented instead: `UAOSAtollGerstnerWaves : UWaterWavesBase` (same pattern as the plugin's `UWaterWavesAssetReference`). It references `DA_OceanWaves_AOS`, returns the asset's `UGerstnerWaterWaves` from `GetWaterWaves()` (GPU wave data, snow field and depth controller unchanged) and multiplies `GetWaveAttenuationFactor` by the mask. It is assigned to `WaterBodyOcean.WaterWaves` in place of the asset reference; `DA_OceanWaves_AOS` and its 16 waves are untouched.
2. **There is no `Water_Underside` material in 5.7.** `Water_Underside` is a material function inside `Water_Material`; one material renders both faces. `M_Water_Underside_AOS` was therefore not created: `M_Water_Ocean_AOS` covers the surface and the underside.
3. Wave insertion point: `ComputeGerstnerWaves` (outputs `Wave Attributes`, `Normal`, `WPO`) feeds the `Enable Waves` switch. Foam in the plugin is Opacity + Roughness + foam scattering (`BeachFoam`).
4. Scripted edits of `Set/GetMaterialAttributes.AttributeSet/GetTypes` assert in 5.7.4 (pins are only added on an array-add event). The build script sizes the pin arrays through reflection first.

## C++ (`Source/AOS_DK/Environment/Ocean/`, UBT `-WarningsAsErrors`: Succeeded, 0 warnings)
| Class | Role |
|-|-|
| `UAOSAtollSettings : UDeveloperSettings` (Config=Game) | Centre (-1000, 700), RCalm 11 200, RFull 15 200, RingFoamR 11 000 (width 120), gates 180° / 60° / 300°, half-angle 0.0667, GateCurtainR 12 120, gate foam width 400 / strength 0.9. `AOSAtoll::WaveScale(P)` = `smoothstep(RCalm, RFull, dist_xy)` |
| `UAOSAtollGerstnerWaves : UWaterWavesBase` | CPU mask for every water-plugin query (see finding 1) |
| `AAOSDampingPerimeter : AActor` | Not spatially loaded. Writes the settings into `MPC_AOS_Atoll`, warns in the editor if MPC defaults drift > 1 cm, owns and lays out the 5 curtain components from the settings, 10 Hz `PlayerPos` / `User.CameraAzimuth` / near-ring patch. Probes: `ProbeWaterWaves`, `QueryWaterSurfaceZ` |
| `UAOSFluidPhysicsComponent::EvaluateWaves` | Amplitude × `AOSAtoll::WaveScale` (elevation, orbital flow, slope); early-out to flat water when the mask is 0. New `bApplyAtollWaveMask` (default true) |
| `UAOSDKFxAuthoringLibrary` | + `DuplicateEmitter`, `RenameEmitter` |

`AOS_DK.Build.cs`: + `DeveloperSettings`.

## GPU (`/Game/AOS_DK_Game/Environment/Water/` — the live water folder, not the Bible's `Ocean/Materials/`)
- `MPC_AOS_Atoll`: `AtollCenter` (-1000, 700, 40), `Radii` (11200, 15200, 11000, 120), `GateFoam` (12120, 400), `Gate0..2` (cos, sin, 0.0667, 0.9), `PlayerPos`, `NightFactor`.
- `MF_AOS_AtollWaveMask`: Absolute World Position (shader offsets excluded) − `AtollCenter` through a Subtract node (LWC-safe), then one Custom node. Outputs `WaveScale`, `FoamAdd` (Bible 2.4 ring + gate formulas, hash value noise, no textures).
- `M_Water_Ocean_AOS` (copy of plugin `Water_Material`): WPO × WaveScale, normal = normalize(lerp(up, N, WaveScale)); foam → BaseColor, Roughness 0.8, Opacity and foam scattering. 663 VS / 1 740 PS instructions (plugin 643 / 1 515).
- Parent chain: `MI_Water_Ocean_AOS` → `MI_Water_Material_Ocean_AOS` → `MI_Water_Material_Inst_AOS` → `M_Water_Ocean_AOS` (copies of the two plugin instances; Jerlov II values kept).
- `M_MarineSnow_AOS`: orbital displacement and surface elevation × the same smoothstep read from `MPC_AOS_Atoll` (inlined in the vertex Custom node, because the particle position is computed there). 486 VS / 200 PS.

## Niagara (`/Game/AOS_DK_Game/Environment/Atoll/FX/`, lightweight stateless emitters)
| System | Emitters | Placement |
|-|-|-|
| `NS_AOS_TaylorCurtain_Gate` | `E_PlumeBubbles` 520/s (box 60 × 1700, Z −1800 … −420, rise 80–110 cm/s), `E_SurfaceBoil` 90/s (80 → 260 cm), `E_Spray` burst 30 every 1.4–2.6 s | 3 components at r 12 120, Z 40, yaw = gate azimuth, cull 20 000 |
| `NS_AOS_TaylorCurtain_Ring` | `E_RingBoil` 240/s, ring R 11 000 | centre, Z 43 |
| `NS_AOS_TaylorCurtain_RingNear` | `E_RingBubblesNear` 300/s (Z −800 … −340) | moved to the BC-R point nearest the camera, active within 4 000 cm of the ring |

Materials: `M_FX_FoamPatch_AOS` (lit translucent, depth fade 30), `M_FX_Spray_AOS`, existing `M_FX_Bubble`. Peak particle count ≈ 8 100 (budget 8 400).

## Verification
Water-plugin CPU sweep, 600 samples over 60 s (`ProbeWaterWaves`):
| Point | Mask | Wave height min / max, cm |
|-|-|-|
| centre, city r 4 000 / 7 000, harbour r 9 300, ring r 11 000, r 11 200 | 0 | 0.000 / 0.000 |
| BW inner face r 11 300 | 0.0018 | −1.4 / +1.2 |
| gate line r 12 120 | 0.134 | −84 / +45 |
| BW outer face r 12 700 | 0.316 | −259 / +191 (freeboard 1 200) |
| r 13 200 | 0.500 | −401 / +286 |
| r 15 200, 16 000, 30 000 | 1.000 | −730 / +529, −730 / +516, −654 / +681 |

Mask values match Bible table 2.3.

PIE, 30 s, 241 frames (`atoll_lagoon_pie.json`):
| Probe | Inside | Outside |
|-|-|-|
| `TryQueryWaterInfoClosestToWorldLocation(IncludeWaves)` surface ΔZ | 0.000 cm (centre, city r 5 000, harbour r 9 300) | 1 320 cm and 1 546 cm peak-to-peak at r 16 000 |
| `BP_Phys_BuoyantDrum` heave | 0.000 cm (r 2 000, 8 500, 9 500) | 575 cm and 734 cm (r 18 000, 16 500) |
| Drum tilt | 0.0° change | up to 14–15° |
| Drum drift | 0 cm | 12–16 m |
| Fluid-component surface at the Shell (docked) | 0.000 cm | — |

Shots (`pie_02 … pie_10`): calm water at the decks and in the harbour, full swell beyond the wall, foam band + boil sprites across all 3 gates, BC-R ring foam and boil, bubble plume under gate 180.

## Not done / open points
1. `stat unit` / `stat gpu` budgets (Bible 6.8) not measured: PIE ran at about 8 fps with the editor window in the background, so the numbers would be meaningless.
2. The Shell was only sampled docked on the LARS arm (Z 500). No sail-out through a gate was flown; the fluid component it uses was verified through the drums.
3. Snow "no particles in air above the lagoon" (Bible 6.8) was not inspected visually; the material compiles and uses the same mask.
4. The gate boundary is a 40 m smoothstep ramp, not a hard seam. Foam and boil mark the gate line (r 11 720 … 12 520); the open-ocean swell stays visible through the gates beyond it.
5. `E_Upwelling` (mesh dome `SM_FX_BoilDome`) from Bible 2.5 is not authored. Boil sprites are camera-facing, not +Z-facing: a residual ±0.5–0.8 m wave at the gate line would bury or float flat patches.
6. `WaterStaticMeshMaterial` (`Water_Material_Ocean_LOD`) and the zone far mesh still use plugin materials (no mask).

## Findings outside the scope
- `BP_Phys_BuoyantDrum` has `OceanSurfaceZ` = 0 while the ocean actor sits at Z 40: drums float about 40 cm low against the rendered surface.
- `M_Atoll_Glass` (Stage 1) fails to compile: ThinTranslucent needs Surface ForwardShading lighting and the ThinTranslucent output node.
- Editor captures: the water mesh does not render in SceneCapture2D after an editor restart until the level viewport camera has been moved near the scene and one frame has passed.
- `close_editor` kills child processes; the UBT batch must be detached with `cmd /c start`.
