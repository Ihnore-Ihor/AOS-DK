# Lab 6 — Batch D: Animated Wind Turbines (T3-DCC SK_Agro_WindGen) — Report, 2026-11-16

**Result: 7/7 PIE checks PASS; C++ build 0 errors / 0 warnings (`-WarningsAsErrors`); `Lvl_FirstPerson` saved, 0 dirty packages.**

## Assets / code
- Max: `Tools/max_build_SK_WindGen.py` -> `SourceArt/Atoll/SK_Agro_WindGen.max` (clean). 9 rigid-skinned bones `WG_Root > WG_Tower > WG_Nacelle_Yaw > {WG_TailVane, WG_Light_Obstr, WG_Rotor_Hub > WG_Blade_0/1/2}`; 3 takes @30 fps: `A_WindGen_Spin` (90 f), `A_WindGen_Hunt` (240 f), `A_WindGen_Furl` (60 f).
- UE `Content/AOS_DK_Game/Environment/Atoll/WindGen/`: `SK_Agro_WindGen`, `SKEL_Agro_WindGen`, 3 `UAnimSequence`, `ABP_WindGen` (parent `UAOSWindGenAnimInstance`, no AnimGraph clicking), `BP_AOS_WindGen` (parent `AAOSWindGenerator`). Tools: `ue_import_SK_WindGen.py`, `ue_deploy_WindGen_assets.py`.
- C++ `Source/AOS_DK/Environment/Atoll/`: `AOSWindGenAnimInstance.*` (FAnimInstanceProxy; per-bone blend of Spin/Hunt/Furl by `SpinRate`/`HuntTime`/`FurlAlpha`), `AOSWindGenerator.*` (reads `Wind01`, `NightFactor`, `StormAlpha` from `UAOSEnvironmentStateSubsystem` @10 Hz; obstruction light + `MS_Beacon` emissive).

## Level
- Static ISM `Actor_UAID_D843AE8DD121211503_1705351579` (D3_AgroSector) is **hidden, collision off, not deleted**.
- 3 x `BP_AOS_WindGen_0..2` placed at its exact 3 transforms (1875.62,-3003.17,80 yaw 95.893 / 105.39,-3009.19,80 yaw 71.102 / 1859.07,-170.41,80 yaw 125.893), folder `Environment/Atoll/Animated`.

## PIE (`Tools/pie_test_lab6_windgen.py` -> `Saved/Lab6_D_Verify/Lab6_D_PIE.json`)
| Check | Result |
|---|---|
| D.calm_spin | hub 116–136 °/s, linear fit max residual 16.7–19.6 °, monotonic, 2–3 rev / 8 s |
| D.calm_hunt | nacelle yaw −10…+10 ° (range 20 °), vane range 30 ° (lag) |
| D.storm (`aos.env.Storm 1`) | Wind01 0.30 -> 1.0; SpinRate peak 2.5–3.0 (calm ≈1.0–1.16); FurlAlpha 0.997; blade pitch change 79.7 °; nacelle +52…63 ° |
| D.night_on (`TimeOfDay 0`) | all 3 lights on, alpha 1.0 (also on in daytime storm) |
| D.day_off | all 3 lights off, alpha 0 |
| D.static_hidden | ISM hidden + no collision |

## Notes / limitations
- PHYS asset skipped (tower uses `TowerCapsule` + `BaseCollision` box, an addition to the spec).
- Per-frame dt jitter in the Slate tick gives spurious spikes in single-frame rate; linearity is therefore judged by a regression over game time.
- In the PIE harness the three storm screenshots were taken in the same frame and are identical (`D_storm_midfurl/furled/lights.png`); `D_night_closeup.png` shows the red obstruction light.
- Original Max scene backed up to `Saved/ClaudeBackup_Lab6_D/pre_windgen_Breakwater_Kit.max`.
