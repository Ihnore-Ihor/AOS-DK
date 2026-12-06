# AOS Lab6 — Storm Sun Shadows + Moon in Storm Fix (2026-11-17)

## Root causes (measured in live PIE, not assumed)
1. **Storm shadows stayed sharp because Virtual Shadow Maps clamp the directional penumbra.** `r.Shadow.Virtual.SMRT.MaxRayAngleFromLight` = 0.03 rad (~1.7 deg). The previous fix raised the sun `LightSourceAngle` to 4 deg, which VSM clamped back to ~1.7 deg, so storm shadows were only ~2x softer than clear (0.736 deg). ShadowAmount 0.35 still left shadows 65 % dark and the sun is still 25 % intensity (1.5 at TOD 17.4), so the crane/railing shadows on the deck stayed readable. Measured before: Storm 1 @ TOD 17.4 -> sun 1.5, 4.0 deg, soft 8.0, amount 0.35, CVar 0.03.
2. **DL_Moon had no storm term at all.** `AAOSDayNightCycle::Step()` computed `MoonIntensity * night * surface` only. At StormAlpha 0.998 the moon was still 0.6 intensity, visible, disk colour scale 1.5. The volumetric cloud layer at full storm (`Cloud_GlobalCoverage` 0.3) is patchy: the lit moon glowed through thin spots and showed blue sky gaps around them ("between layers"). Setting the moon intensity to 0 alone removed the glow and disk (isolated test), proving the light, not the cloud material, was the cause.

Not the cause: `CastShadows`, `AAOSWeatherDirector` (cloud params are correct and unchanged), `cast_cloud_shadows` (off on the sun, left as authored), `SkyLight` capture.

## Fix (C++, backups in `Saved/ClaudeBackup_Lab6_ShadowMoonFix/`)
- `AAOSOceanDepthController`: `StormSunSourceAngle` 4 -> 25 deg; `StormShadowAmount` 0.35 -> 0.10; new `StormShadowMaxRayAngleRad` 0.5. The CVar `r.Shadow.Virtual.SMRT.MaxRayAngleFromLight` is captured in `CaptureBaseline`, lerped with the same smoothstep/quantised `SoftQ` as the angle (`ECVF_SetByCode`), and restored when the storm clears and at EndPlay (the `Apply(false,0)` restore path). Clear-sky sun (0.736 deg) is below the engine clamp, so Storm 0 is unchanged.
- `AAOSDayNightCycle`: new `MoonStormFadeStartAlpha` 0.02 / `MoonStormFadeEndAlpha` 0.35. `Step()` multiplies the moon intensity by `1 - smoothstep(StormAlpha)`; at zero the light is hidden (`SetVisibility(false)`), which removes the atmosphere disk too. The update gate also fires on the zero crossing so the light never stays at a tiny non-zero value. `UWorld`/`Env` fetched once per `Step()`.
- Level instances had no overrides (new defaults picked up); level not modified.
- Build: `start_build(warnings_as_errors=True)` Succeeded (exit 0, 17 s), editor relaunched.

## Verification (live PIE, `Saved/Lab6_ShadowMoonFix_Verify/`)
| State | Sun (ang / soft / amount / VSM clamp) | Moon | Result |
|---|---|---|---|
| Storm 0, TOD 17.4 | 0.736 / 0 / 1.0 / 0.03, sun 6.0 | off (day) | crisp long shadows |
| Storm 1, TOD 17.4 | 25 / 8 / 0.10 / 0.5, sun 1.5 | off | crane/railing shadows gone (soft smudge only) |
| Storm 0 again | 0.736 / 0 / 1.0 / 0.03 | - | crisp shadows return, values fully restored |
| Storm 1, TOD 18.0 | 25 / 8 / 0.10 / 0.5, sun 0.53 | off | no shadows; sun is exactly on the horizon at TOD 18 (lat 8, decl 0) |
| Storm 1, TOD 21 (moon el 44.4) | - | 0.0, hidden | no disk, no cloud glow, no sky gaps |
| Storm 0, TOD 21 | - | 0.599, visible | moon disk visible |
| Storm 1, TOD 0 (moon el 82) | - | 0.0001, hidden | moon hidden |
| Storm 0, TOD 0 | - | 0.5996, visible | moon disk visible |
- `pie_test_lab6_env_core.py`: **14/14 passed** (`Saved/Lab6_Verify/Lab6_EnvCore_PIE.json`).
- Montages: `montage_shadow_before_after.png`, `montage_moon_before_after.png`.

## Reaper posture documentation shots (Lab 6 Task 2)
`Saved/Lab6_Verify/reaper_posture_stowed.png` (STOWED, s = 0.0, pike slung aft) and `reaper_posture_ready.png` (READY, s = 1.0, pike forward). Taken in PIE with a side camera and 3 temporary point lights placed in the editor level as `TMP_Cap*` actors (PIE has no Python spawn API), scale 0.3 of the base intensities; the Reaper pinned like in `pie_test_lab6_posture.py`. The 4 TMP actors were destroyed afterwards (0 left), the level was never saved (file mtime unchanged, 0 dirty packages). Tool: `Tools/capture_lab6_posture_lit.py`.

## Notes
- Tunables: `StormSunSourceAngle`, `StormShadowAmount`, `StormShadowMaxRayAngleRad` (keep >= source angle in radians: 25 deg = 0.44 rad), `MoonStormFadeStart/EndAlpha`.
- Under full storm the sun keeps 25 % intensity as before (existing regression test expects it) with shadow darkness 0.10: a roofed area receives a little unshadowed sun at full storm; the wide penumbra keeps near-contact occlusion.
- With the moon faded, a storm at midnight is dark apart from lamps/neon (readable silhouettes in `mnf_N21_S1_level.png`, `mnf_N0_S1_level.png`).
- The `r.Shadow.Virtual.SMRT.*` CVar is a process-wide value; a console-set (`SetByConsole`) value wins over the `SetByCode` write, which is the desired developer override.
