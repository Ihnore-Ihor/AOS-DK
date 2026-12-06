# Lab 6 — Env Polish: 6 live-playtest issues (2026-11-16)

UE 5.7.4, `Lvl_FirstPerson`. Evidence: `Saved/Lab6_EnvPolish_Verify/` (01-07 = before, 10-16 = after). C++ backup: `Saved/ClaudeBackup_Lab6_EnvPolish/`.

| # | Symptom | Verified root cause | Fix |
|---|---|---|---|
| 1 | Rain under an empty starry sky; clouds only after the rain | The director drove the engine cloud MID to `Cloud_GlobalCoverage -> 1` and `StormClouds -> S`. The engine material is **not monotonic**: coverage ~0.3 = full overcast, ->1 thins the layer to an empty sky, and `StormClouds > 0` swaps to isolated storm cells (clouds vanish at every coverage). Clouds only "appeared" while Clearing swept coverage back through 0.3-0.5. | `AAOSWeatherDirector`: coverage = lerp(base, `StormCoverage`=0.3, smoothstep(S / `CloudsFullAtStorm`=0.5)), density x`StormDensityScale`=1.5, `StormCloudsAtPeak`=0 (all EditAnywhere). Overcast is complete before the rain peaks. |
| 2 | Stars in daytime storms | `M_AOS_NightStars` used MPC `NightFactor`, which the subsystem boosts to `max(night, 0.5*StormAlpha)` to switch lamps on in storm gloom. At day, storm 0.5 gave NightFactor 0.25 -> visible stars. | New MPC scalar `StarVisibility` = pure day/night NightFactor x (1 - smoothstep(0.05, 0.5, StormAlpha)), written by `UAOSEnvironmentStateSubsystem`; the star material reads it. Lamps still use the boosted value. |
| 3 | Streaks slanted while drops fall straight | `NS_AOS_Rain` sim velocity is `(0,0,-1000..-1200)` (vertical, sprite `VelocityAligned`), but `M_AOS_RainStreak` WPO sheared every streak by `wind*0.0636*(0.5-V)` and its age-based drift did not move the drops. Measured with frozen-age frame pairs: streak slant dx/dy ~0.8-0.9 vs drop motion ~0. | WPO zeroed (dead nodes deleted). Wind lean is baked into the emitter velocity `X = 110..150`, so the velocity-aligned sprite follows the real path. After: motion -0.06 vs slant -0.13. `User.WindVector` write removed. |
| 4 | "Multiple directional lights..." at dusk/dawn | Sun and `DL_Moon` both had `ForwardShadingPriority` 0 and are lit together at the transitions (e.g. dawn 5.95 h: sun 1.495, moon 0.009). | Sun = 1, Moon = 0 in the level; `AAOSDayNightCycle` hands priority 1 to the brighter light at runtime (flip at ~18.26 h dusk, ~5.85 h dawn). 0 warnings across continuous dusk + dawn sweeps. Note: I could not make the engine print the warning on demand in the harness (forced tie too), so the pre-fix warning itself was not reproduced. |
| 5 | Jerky sun | Tick interval was `1/UpdateHz` (10 Hz): the sun rotated in discrete steps (19 changes in 90 frames, 0.05 deg each at 12 min/day; much larger at accelerated days). | Rotations written every frame; heavy publish (moon intensity, factors, priority) still at `UpdateHz`. Sun pitch changed on 119/119 frames. |
| 6 | Tiny moon | Atmosphere disk size comes from `LightSourceAngle`: DL_Moon had the sun-sized 0.536 deg. | `DL_Moon.LightSourceAngle` 4.5 deg, `AtmosphereSunDiskColorScale` 1.5 (also applied at BeginPlay from `AOSDayNightCycle.MoonSourceAngleDeg / MoonDiskColorScale`). |

## Regressions
- `pie_test_lab6_env_core.py`: 14/14 (B.storm_clouds assertion updated to the corrected mapping: cov 0.3, StormClouds 0, density x1.5). Includes the 15:00 sun azimuth (Ocean Optics) check.
- `pie_test_atoll_lagoon.py`: calm-lagoon mask intact (harbour / city surface deltas 0.0; outside the breakwater +/-300-600 cm waves). Temp actors cleaned up.
- UBT build `-WarningsAsErrors` succeeded. Content + map packages: 0 dirty.

## Files
C++: `AOSDayNightCycle.h/.cpp`, `AOSEnvironmentState.h/.cpp`, `AOSWeatherDirector.h/.cpp`.
Assets: `MPC_AOS_Atoll` (+`StarVisibility`), `M_AOS_NightStars`, `M_AOS_RainStreak`, `NS_AOS_Rain`, level lights `DirectionalLight` / `DL_Moon`.
Tools: `Tools/pie_envpolish_harness.py` (interactive PIE probe), `Tools/pie_test_lab6_env_core.py` (updated).
Knobs: `AOSWeatherDirector.StormCoverage / CloudsFullAtStorm / StormDensityScale`, `AOSDayNightCycle.MoonSourceAngleDeg / MoonDiskColorScale`.
