# AOS-DK: Drone projectile visibility and first-shot hitch (2026-11-11)

Engine UE 5.7.4. Scope: Attacker drone (`ASubDrone_Attacker`), `AMicroTorpedo`, torpedo FX, crosshair HUD.

## 1. First-shot hitch

### Root causes found
1. Torpedo pool grew on demand with `SpawnActor` inside `FireOnce`.
2. First-use render costs of torpedo visuals (trail ribbon, hit Niagara, materials) landed on the first launch and first impact.
3. `NS_CoreVortex` (CavityFX) is first activated at the first wind-up, about 65 ms of render-thread time (game thread only about 10 ms), roughly 10 frames after the trigger is pressed.

### Changes (C++, `Source/AOS_DK/Submarine/Subdrones/Attacker/`)
- `SubDrone_Attacker`: pool prewarm 8 to 24 (6 at BeginPlay, then 2 per frame via `TickPoolWarmup`), so nothing is spawned while firing.
- Invisible warm-up of every torpedo visual, one torpedo per frame, 0.75 s after BeginPlay. Pieces are parked 1.5 m in front of the active camera at 2 % scale and zero intensity. The engine only draws what the camera sees, and below about 1 % scale it culls Niagara (measured).
- Vortex warm-up: at the first deploy, CavityFX is run once in place at 0.3x rate for 20 frames, then cleared. At tiny scale, camera-parked, or at BeginPlay it did not remove the first-wind-up stall.
- `MicroTorpedo`: `BeginWarmup(bSpawnImpactFx, WorldLocation)`, 8 warm frames, location saved and restored.
- Log line `torpedo pool ready: 24 pooled, effects warmed` marks the end of warm-up.

### Measured, cold editor process, editor in foreground, same harness (Shell at dock, drones deployed, 2 s fire)
| Build | Stalls after first fire |
|---|---|
| Original code | +11 fr 69 ms, +13 fr 37 ms, +57 fr 66 ms (first launch), +59 fr 36 ms, +141 fr 73 ms |
| Final | none. Max frame 20.5 ms, median 12.7 ms (pre-fire median 11.3 ms) |

Isolation test: removing the vortex asset after warm-up gives a fully smooth first fire, which pins the leftover stall on `NS_CoreVortex`.

### Known residual cost (moved, not removed)
- One about 66 ms render-thread stall about 8 frames after the first drone deploy (vortex first activation).
- About 2 to 3 stalls of 60 to 70 ms during the first 1.2 s after level start (warm-up draws). These sit inside the load period.
- Proper fix would be at asset level inside `NS_CoreVortex` (what in it makes first activation expensive). Not investigated.
- The stall at +141 frames in the original run lines up with the drone "rescue teleport" in this dock test scene. It does not occur in the final build.

## 2. Visibility and hit feedback
- Per-torpedo speed-stretched additive HDR tracer (`TracerMesh`, Cylinder, `M_FX_TorpedoTracer` / `MI_FX_TorpedoTracer`), cyan, brightness via Custom Primitive Data 0.
- Cavitation ribbon rebuilt and widened (`M_FX_CavityRibbon`), brighter bubbles, retuned `NS_TorpedoCavitation` and `NS_TorpedoHit`.
- Impact: flash sphere, shockwave ring and short point light, all pooled with the torpedo. Target hit is pink-white, surface hit is cyan, expiry is small.
- Crosshair hit-marker: new `FOnSubDroneProjectileImpact` on the Bay (`ESubDroneImpactKind`: Expired / Surface / Target), `UAOSHudCrosshair::PulseHit` draws an X (large pink-white for Target, small cyan for Surface, none for Expired).
- Tunables on `AMicroTorpedo`: `TracerWidth` (14 on BP), `TracerMinLength/MaxLength`, `ImpactFxScale`, `ImpactFlashRadius`, `ImpactRingRadius`, `ImpactLightIntensity/Radius`, `TargetImpactColor`, `SurfaceImpactColor`. Material boost in the three `MI_FX_*` instances.

### Verification status
- Tracer streaks and a cyan impact ring with spray were seen in PIE screenshots; a pink-white target flash was seen earlier near a daemon.
- `OnProjectileImpact` verified in PIE for Target, Surface and Expired.
- Not visually verified: the crosshair X marker (the cockpit HUD is not shown when the Shell is possessed through the test script) and `FlipRamp` head orientation of the tracer.

## 3. Saved assets
`BP_MicroTorpedo`, `NS_TorpedoHit`, `NS_TorpedoCavitation`, `M_FX_TorpedoTracer`, `M_FX_ImpactFlash`, `M_FX_ImpactRing`, `M_FX_CavityRibbon`, `MI_FX_TorpedoTracer`, `MI_FX_ImpactFlash`, `MI_FX_ImpactRing`. No dirty packages remain.

## 4. Files changed (C++)
`SubDroneTypes.h`, `SubDroneBayComponent.h`, `MicroTorpedo.h/.cpp`, `SubDrone_Attacker.h/.cpp`, `HudCrosshair.h/.cpp`, `PlayerSubmarineHUDWidget.h/.cpp`. Originals: `Saved/ClaudeProjectileBackup/*.orig`; final copies of the four Attacker files: `Saved/ClaudeProjectileBackup/mine/`.

## 5. Build and test notes
- UBT crashes on git's octal-quoted non-ASCII paths (an untracked Cyrillic .docx under `Docs/Lab3`). Workaround used in `Saved/ClaudeBuild/build.bat` only: `GIT_CONFIG_COUNT=1`, `GIT_CONFIG_KEY_0=core.quotepath`, `GIT_CONFIG_VALUE_0=false`. Repo git config untouched. Permanent option: `git config core.quotepath false` or commit/ignore that file.
- Close the editor fully (and Live Coding) before running UBT; Live Coding blocks the build otherwise.
- The editor throttles to about 8 fps when not the foreground window; frame-time tests are only valid with it focused.
- A new editor start is required after the C++ changes (already built).
