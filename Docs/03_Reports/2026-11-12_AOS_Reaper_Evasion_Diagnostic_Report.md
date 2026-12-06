# AOS Lab 5 — RPR-6 "OOM Reaper" stopped dodging in PIE: diagnosis and fix (2026-11-12, UE 5.7.4)

## Symptom
Torpedoes fired from the Attacker never made the Reaper skitter or launch a cavitation decoy. It took every hit.

## Diagnosis (live PIE + code + log)
| Suspect | Finding |
|---|---|
| AI paused / BT halted | **Not the cause.** `BrainComponent` `is_running = true`, `is_paused = false`; Blackboard ThreatLevel = Hostile, `bHasLineOfSight = true`, `bIsEvading = false`, `bInHazard = false`; phase cycles Survey / Chase. The test scripts that call `stop_logic` (`capture_lab5_screenshots.py`, `pie_test_lab5_*.py`) restore it with `restart_logic`. |
| Threat registration | **Not the cause.** `ASubDrone_Attacker::FireOnce` -> `UAOS_CombatThreatSubsystem::ReportTorpedoLaunch` -> `IsThreatenedBy` -> `UAOS_EvasionComponent::EvaluateSalvo`. Every salvo produced an `oom_reaper[PID] evade: D=.. P=.. u=..` log line, so the pipeline was reached. |
| `CanEvade` prerequisites | Not the cause: `charges=3` in every line, cooldown 1.5 s, `bEvading` false, not in brine (`HazardScale` 1). |
| `M_aware` | Working as specified (LOS 1.0 / heard <= 3 s 0.5 / else 0.2). Only the first salvo of a fresh encounter dropped to P ~ 0.10 (no LOS yet). |
| **Debug CVar override** | **ROOT CAUSE.** `aos.ai.ForceDodge` was `0` ("never dodge"). The log shows `aos.ai.ForceDodge = "0"` from 21:49, set by a test/screenshot pass (`Tools/pie_test_lab5_reaper.py` sets 0 / 1 during its A/B steps and only restores -1 at the end). A console CVar lives in the editor process, not in the PIE world, so it survived every later PIE session. In `EvaluateSalvo`: `bDodge = (Force == 1) ? bCanAct : (Force == 0 ? false : U < PDodge)`. Evidence: lines with `u=0.05 P=0.25 -> hold`, `u=0.10 P=0.18 -> hold`, `u=0.13 P=0.42 -> hold` (u < P, yet no dodge). |

### Secondary defect found on the way: correlated rolls
The roll seed was `PID * 7919 + SalvoId`. `FRandomStream` maps consecutive seeds to near-linear first outputs (+0.0457 per +1), so `u` climbed by ~0.05 per salvo (0.29, 0.34, 0.39, 0.48, 0.53 ...). Result: long runs of "all hold" or "all dodge" instead of independent rolls (a later regression run showed 7 of 8 dodges at P = 0.42 purely from this sawtooth). Not the reason for the original total passivity, but it defeats "reliable" rolling.

## Fix
1. **Immediate:** `aos.ai.ForceDodge -1`. A live run on the existing PIE immediately produced `-> DODGE`.
2. **`AOS_CombatThreatSubsystem` (`OnWorldBeginPlay`, new):** every PIE/game start resets `aos.ai.ForceDodge` to -1 and logs `Warning: aos.ai.ForceDodge was 0 (left over from an earlier session) - reset to -1`. Test scripts set the CVar after boot, so they are unaffected.
3. **`AOS_EvasionComponent::EvaluateSalvo`:**
   - seed = `Mix32(Mix32(PID) ^ SalvoId * 0x9e3779b9)` (avalanche hash; still deterministic per PID and salvo);
   - `Warning` on every roll while `Force != -1`, and the roll line gets a ` force=N` suffix (only when forced, so the line format for the default model is unchanged).
4. New regression test `Tools/pie_test_evasion_regression.py` (real fire via `set_primary_action_held`, live thinking Reaper, 8 volleys at ~14-16 m launch distance). Backups of the pre-change sources: `Saved/ClaudeEvasionBackup/`.

Build: `AOS_DKEditor Win64 Development -WarningsAsErrors` — Succeeded, 0 errors, 0 warnings (`Saved/EvasionFix_Build.log`). No assets or the level were modified (no dirty packages).

## Verification (live PIE, new build, started with `ForceDodge 0` on purpose)
- The log shows the reset warning at PIE start; the CVar reads -1 afterwards.
- 8 real volleys, BT running: 3 DODGE / 5 hold, `P` 0.42 (14.2-14.3 m), 0.25 (9.5 m), 0.10 (first salvo, no LOS yet). `u` is now independent: 0.96, 0.25, 0.70, 0.10, 0.43, 0.97, 0.39, 0.08.
- Every DODGE: lateral skitter 386-388 cm in the final run (3 runs of the earlier build: 340-349 cm; the measure is the horizontal displacement from the start, so BT movement adds to it), cavitation decoy spawned with 1.19 s lifetime, torpedoes closed to 125-135 cm of the decoy, Reaper HP delta 0.0. Every hold: 28 HP lost (2 torpedoes x 14).
- All 9 checks of the regression PASS (`Saved/Evasion_Regression_PIE.json`).

## Notes for the author
- The dodge law is unchanged (spec 6.3: D_pb 400, D_far 2500, P_min 0.05, P_max 0.80), so at 12-20 m the base P is 0.36-0.65 times `M_aware`; at a launch distance of 14.3 m it is 0.42. If a flat 50-75 % is wanted for 12-20 m, change `PointBlankDistance`, `MinProbability` (e.g. 0.30) or `FarDistance` on `UAOS_EvasionComponent`; I did not retune the spec without a decision.
- Skitter length in the component and spec is 340 cm (task text says 344).
- In the previous PIE the Reaper stood still in `CHASE` at 21.5 m: the Shell was over open water with no path, which is the designed `Pursue` fallback, not a pause.
- Procedure that avoids a repeat: after a test, run `aos.ai.ForceDodge -1` (now done automatically at each PIE start).
