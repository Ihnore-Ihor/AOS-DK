# UAOSFluidPhysicsComponent — Refactor Report (2026-11-10, UE 5.7.4)

## Files
- NEW `Source/AOS_DK/Environment/Physics/AOSFluidPhysicsComponent.h/.cpp`
- MOD `Source/AOS_DK/Submarine/ShellPawn.h/.cpp` (backups: `Saved/ShellPawn.*.prefluid.bak`)

## Extracted from AShellPawn (removed there, zero duplication)
| Old (AShellPawn) | New (UAOSFluidPhysicsComponent) |
|---|---|
| `FGerstnerHarmonic`, `WaveHarmonics`, `InitializeWaves()` | `TArray<FAOSWaveHarmonic> WaveHarmonics` (same 4 harmonics, editable) + runtime cache |
| `EvaluateWaveKinematics()` | `EvaluateWaves()` (identical math; optional depth-decayed normal for Newtonian) |
| gravity toggle, entry gravity (980, 150 cm) | `SurfaceEntryGravity`, `SurfaceEntryDepth` |
| Morison drag, angular drag | `FluidDrag`, `FluidQuadraticDrag`, `AngularFluidDrag` |
| empty-boat flotation spring (-25 cm, 500 cm band, deep brake 4) | `bPassiveFlotation`, `FlotationDraft`, `FlotationCaptureDepth`, `FlotationStiffness`, `FlotationDamping`, `DeepHeaveBrake` |
| `RestoringStiffness` | `RightingStiffness` (gyro still uses ×3 via `GetRightingStiffness()`) |
| `OceanSurfaceZ` | `OceanSurfaceZ` (`AShellPawn::GetOceanSurfaceZ()` forwards) |

Kept in AShellPawn: thrust, ballast, halted sink, gyrostabilizer, air-state resets.

## Shell behaviour preservation
- `ResponseModel = VehicleAcceleration`, `bAutoSimulate = false`; Shell calls `StepFluidPhysics()` from `UpdateHydrodynamics()` → same frame order (fluid forces, then ballast/thrust/gyro).
- Vehicle path is a line-for-line port (same float/double expression types); WaveCoupling = 1 skips any remapping.
- BP_Shell CDO and level instance had no overrides of the moved properties (verified before the change), so nothing was lost.
- In-editor check: component wave query == legacy formula (diff ≤ 0.001 cm, float rounding).

## Newtonian model (default for props)
- Weight: engine gravity (m·g). Buoyancy: a = BuoyancyFactor·g·submersion (semi-implicit midpoint) → B<1 sinks, B>1 floats at submersion 1/B.
- Wave coupling C(m) = WaveInfluenceScale · min(1, WaveReferenceMassKg/m) · (1 − smoothstep(0.5·Immune, Immune, m)) → a_wave = F_wave/m; exactly 0 at ≥ WaveImmuneMassKg (1000 kg).
- C scales orbital velocity (drag-coupled drift), surface heave and wave-normal rocking.
- Waterline heave damping as fraction of critical (`HeaveDampingRatio`).
- Physics step for stability clamps = min(dt, MaxPhysicsDeltaTime) when not substepping.

## Verification
- UBT `AOS_DKEditor Win64 Development`: Succeeded, 0 warnings (UHT -WarningsAsErrors).
- PIE test (36 fps, cubes 1 m): drum 45 kg B4 → submersion 0.25, follows waves; box 200 kg B3 → 0.33, C=0.25; drum 45 kg B0.8 → sinks ~1.5 m/s, drifts; pod 1500 kg B0.5 → sinks 1.77 m/s, X/Y and rotation unchanged (C=0).
- Temp test asset `/Game/__AOS_Tmp` deleted; editor throttle setting restored.
