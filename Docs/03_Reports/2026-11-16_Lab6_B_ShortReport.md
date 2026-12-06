# Lab 6 / Chat B — Sky and weather core (Task 4, C++) — report

Date: 2026-11-16. Build: UBT `-WarningsAsErrors`, 0 errors / 0 warnings. PIE: `Tools/pie_test_lab6_env_core.py` → **14 / 14 passed** (`Saved/Lab6_Verify/Lab6_EnvCore_PIE.json`). Level saved, 0 dirty packages.

## Delivered
| File | Role |
|-|-|
| `Environment/Sky/AOSEnvironmentState.h/.cpp` | `UAOSEnvironmentStateSubsystem` (game/PIE worlds only). Composes SunScale, SkyScale, FogDensityScale, FogInscatterScale, `Revision++` on a change > 0.002. Single writer of `NightFactor`, `Wetness`, `StormAlpha`, `Wind01` in `MPC_AOS_Atoll`. `NightFactor = max(night, 0.5·storm)`. |
| `Environment/Sky/AOSDayNightCycle.h/.cpp` | 12 min / 24 h, start 15 h, lat 8°, 10 Hz. Sun + antipodal moon rotations only. Azimuth offset solved at BeginPlay (15:00 yaw = authored −10.3°). Console: `aos.env.TimeOfDay`, `aos.env.DayLengthMin`, `aos.env.Pause`. |
| `Environment/Sky/AOSWeatherDirector.h/.cpp` | FSM Clear 150–330 → Building 25–40 → Raining 90–180 → Clearing 30–50 s (first storm 60–120 s). Wind01, Wetness (+1/25 s, −1/120 s), StormAlpha, cloud MID (`Cloud_GlobalCoverage`, `Cloud_GlobalDensity`, `StormClouds`). Optional `RainSystem` (null until Batch C). Console: `aos.env.Storm <0|1|auto>`. |
| `Environment/Ocean/AOSOceanDepthController.h/.cpp` (backup in `Saved/ClaudeBackup_Lab6_B/`) | Multiplies cached base sun/sky/volumetric/fog by the subsystem scales inside `Apply()`; re-applies on `Env.Revision` change. New `GetSurfaceLightFactor()`, `IsCameraUnderwater()`. Sun lookup now picks the atmosphere-index-0 light, so `DL_Moon` cannot be taken by mistake. |
| `MPC_AOS_Atoll` | + `Wetness`, `StormAlpha`, `Wind01` (default 0) |
| `Lvl_FirstPerson` | + `AOS_DayNightCycle`, `AOS_WeatherDirector` (`Environment/Sky`), `DL_Moon` (`Lighting`; atmosphere index 1, 9000 K, no shadows, intensity 0 until runtime). `modify()` called, level saved. |

## PIE results (noon / dusk / night)
| Time | NightFactor (MPC) | Sun intensity | Sky intensity | Moon |
|-|-|-|-|-|
| 12:00 | 0.00 | 6.0 | 1.00 | 0 |
| 15:00 | 0.00 | 6.0 (yaw −10.31°) | 1.00 | 0 |
| 18:00 | 0.35 | 2.11 | 0.43 | 0 |
| 00:00 | 1.00 | 0 (hidden) | 0.12 | 0.6 (pitch −sun pitch) |

Storm (`aos.env.Storm 1`): Building → Raining, StormAlpha 1.0, Wind01 0.90, sun ×0.25, sky ×0.60, air fog density ×4.0, cloud coverage → 1.0, StormClouds 1.0, Wetness 1.0 after 34.5 s, NightFactor 0.5 at noon. `Storm 0`: Clearing → Clear, StormAlpha 0, Wind01 0.28, rain 0, Wetness drying (1.0 → 0.68 in ~50 s), sun back to 6.0. `Storm auto` resumes the random FSM. Ocean Optics at 15:00 clear: sun 6.0, sky 1.0 (unchanged).

## Deviations / notes
1. **Moon intensity is set by `AAOSDayNightCycle`** (spec §5.2), because the controller only knows the sun/sky. The sun and sky intensities are written only by the controller.
2. `GetSurfaceLightFactor()` returns `exp(−Kd·z) × aphotic` (the controller's `AmbientFactor`), not the aphotic term alone. This way the unattenuated moon cannot light the epipelagic at night. It is 1.0 in air.
3. The underwater post-process fog colours are also multiplied by SkyScale / SunScale (same controller, so night dims them too). Both are 1 at clear noon.
4. `Wind01` MPC default is 0.0 (as requested; the spec said 0.2).
5. Forced storms use `ForcedTransitionSeconds` = 10 s for Building / Clearing (fast tests); the random cycle uses the spec durations.
6. Found and fixed while testing: the cloud-density write used a 0.002 threshold on a ~0.01-scale value (stopped at 0.0185 instead of 0.020). The threshold is now 1e-4.
7. Not touched: Gerstner waves, `M_Water_Ocean_AOS`, `SubDrone_Attacker`, Reaper, `NS_AOS_Rain`, `M_Atoll_Master`, `M_AOS_AlgaeLiquid`, beacons, skiff. Not run in this chat: `pie_test_atoll_lagoon.py`, a `stat unit` capture.
