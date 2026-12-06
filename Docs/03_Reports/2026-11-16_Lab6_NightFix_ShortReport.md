# Lab 6 — Night Sky Fix + C1 Verification (2026-11-16)

## Root cause: "TimeOfDay 0 still looks like day" (two stacked causes)
1. **Auto-exposure re-brightened the moonlit scene.** The level has no PostProcessVolume and nothing clamped exposure above water (only the water body's underwater PP does). The project histogram auto-exposure range is -10..+20 EV (`ExtendDefaultLuminanceRange`), so at night (sun 0, moon 0.6, SkyLight 0.12) it adapted ~10 stops up and the SkyAtmosphere lit by the moon (atmosphere light index 1) rendered as a daytime blue sky. Light state itself was correct at runtime (`DirectionalLight` 0.0, `DL_Moon` 0.6, SkyLight 0.12).
2. **`StaticMeshActor_0` was a permanent daytime sky.** It is `SM_SkySphere` (scale 400) with `/Engine/EngineSky/M_SimpleSkyDome`: opaque, unlit, `IsSky`, no parameters, so it ignored the sun, moon and `NightFactor`. Hiding it still left a bright day sky (cause 1); fixing exposure alone is what made night dark (EV 2 test); the dome had to be replaced to get stars.

Not the cause: SkyLight capture (RealTimeCapture already True), DL_Moon (driven correctly by `AAOSDayNightCycle`), `AAOSOceanDepthController` (its exposure override only applies underwater), `PPV_Atoll` (no such volume in the level).

## Fix
- **C++ `AAOSDayNightCycle`** (backup: `Saved/ClaudeBackup_Lab6_NightFix/`): new unbound `UPostProcessComponent NightExposure` (priority -100, so the water body's underwater PP still wins when submerged). Min = Max AutoExposure brightness = `NightExposureEV` (default 1.0, EditAnywhere), `BlendWeight = NightFactor` every `Step()`; weight 0 by day and in the editor, so the calibrated daytime / Ocean Optics look is unchanged. `bClampNightExposure` toggles it.
- **New material `/Game/AOS_DK_Game/Environment/Water/M_AOS_NightStars`**: additive unlit, `T_Sky_Stars` (tiling 10x5, `StarGain` 7) x `MPC_AOS_Atoll.NightFactor` x (1 - `StormAlpha`) x camera-above-water gate (camera Z 40..50). Assigned to the dome actor (now `SM_SkySphere_NightStars`, scale 20000, shadows/GI/collision off).
- Level `Lvl_FirstPerson` saved, `modify()` called on both edited actors, 0 dirty packages. UBT build succeeded with warnings-as-errors.

## Verification (PIE, `Saved/Lab6_NightFix_Verify/`)
| Shot | Result |
|---|---|
| `01_before_tod0` | bug: bright day sky at TOD 0 |
| `02_dome_hidden_tod0` | dome hidden: still day (exposure cause) |
| `03_test_ev2_dome_hidden` | exposure fixed: dark night |
| `10_fixed_tod12`, `13_fixed_tod15` | bright clear daylight, no stars |
| `11/12_fixed_tod0` | dark starry night; windows, neon rings, lamps, vats stand out |
| `20/21_algae_vat_tod12/0` | `MI_AOS_AlgaeLiquid` (NightIntensity 2.2): soft cyan by day, strong cyan glow at night, not clipped |
| `30/31_storm_*` | Storm 1: rain on above water; submerged (depth 31.3 m, Z -2930, `IsCameraUnderwater` true) rain fully off, no star leakage |

## Notes
- Weather defaults to a random storm cycle; use `aos.env.Storm 0|1` to pin it when capturing.
- Python `unreal.Rotator` is (roll, pitch, yaw).
- Tuning knobs: `AOSDayNightCycle.NightExposureEV` (higher = darker), `MoonIntensity` (0.6), `StarGain` in the material.
