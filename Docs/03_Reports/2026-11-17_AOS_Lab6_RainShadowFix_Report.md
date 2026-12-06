# AOS Lab6 — Rain Coverage & Storm Shadow Fix (2026-11-17)

## Root causes
1. **Rain/splashes culled by Niagara renderer camera-distance culling.** `NS_AOS_Rain` sprite renderers had `bEnableCameraDistanceCulling` (MaxCameraDistance 4500 streaks / 2500 splashes) evaluated on the raw pre-WPO particle position. The material WPO wraps particles around the camera, so culling killed particles that WPO had already brought near the player → empty areas, rain "pushing away" on approach.
2. **Component parked at world origin with ±160 m bounds** — far from the origin the system was bounds-culled / the lattice lost coverage.
3. **Streak near-fade too wide** (`M_AOS_RainStreak` Constant_157 300, Constant_158 0.005) → rain vanished within ~3 m of the camera.
4. **Splash mask** (`M_AOS_RainSplash`) rejected too many splashes on flat decks (flatMask threshold, keep 25%).
5. **Sun shadows razor-sharp in storm:** sun `LightSourceAngle` 0.736°, soft angle 0, `ShadowAmount` 1.0 never changed; storm only scaled intensity (`AAOSOceanDepthController::Apply` is the sole sun writer).

## Fixes
- `NS_AOS_Rain`: camera-distance culling off, shadows off, motion blur off on both renderers.
- `M_AOS_RainStreak`: Constant_157 300→60, Constant_158 0.005→1/180 (near fade 60→240 uu).
- `M_AOS_RainSplash`: flatMask `(hmax-hmin-14)/16`; keep 25%→50%.
- `AAOSWeatherDirector`: rain component follows the camera, hopping by whole common-lattice multiples (`RainLatticeXY=15000`, `RainLatticeZ=2000`) so the picture stays world-anchored; `DeactivateImmediate()` when underwater.
- `AAOSOceanDepthController`: storm shadow softening (`StormShadowStartAlpha 0.05`, `FullAlpha 0.6`, `StormSunSourceAngle 4°`, `StormSunSoftSourceAngle 8°`, `StormShadowAmount 0.35`), smoothstep on StormAlpha, quantised to 1/25 steps to avoid per-frame light-proxy recreation; `ShadowAmount` accessed via `UDirectionalLightComponent` (UE 5.7).
- Build: `start_build(warnings_as_errors=True)` Succeeded. Backups: `Saved/ClaudeBackup_Lab6_RainShadowFix/`.

## Verification (live PIE, Storm 1)
- Daytime streaks + splashes visible at hub, western market, northern favelas, southern agro-sector and over open harbor water; world-anchored while walking.
- Rain stops under market canopies; Niagara rain component inactive underwater (z=-250), active again at the surface.
- Sun at Storm 0: 0.736° / soft 0 / amount 1.0 (crisp); Storm 1: 4° / 8° / 0.35 (soft); returns to crisp after Storm 0.
- 0 dirty content/map packages. Screenshots: `Saved/Lab6_RainShadowFix_Verify/` (`montage_day_after.png`, `montage_shadow_S0_vs_S1.png`, `RSF_*`).
