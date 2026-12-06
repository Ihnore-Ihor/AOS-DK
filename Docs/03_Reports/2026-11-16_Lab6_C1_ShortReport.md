# Lab 6 — Batch C1 Report (Shaders + Rain)

## Result
| Item | State |
|---|---|
| `M_Atoll_Master` NightResponse / DayEmissiveScale / MPC.Wetness | Done, defaults no-op |
| NightResponse = 1.0 on Window, Status, Beacon, Neon, LED, Screen, Lumi MIs | Done |
| `M_Atoll_Glass` compile error | Fixed (TLM_SURFACE_PER_PIXEL_LIGHTING + ThinTranslucent output node) |
| `M_AOS_AlgaeLiquid` / `MI_AOS_AlgaeLiquid` on `SM_Agro_AlgaeVat` MS_Liquid | Done |
| `NS_AOS_Rain` (Streaks + Splashes) in `Atoll/FX/` | Done |
| `AOSWeatherDirector.RainSystem` = `NS_AOS_Rain` | Set in level (`modify()` called); level NOT yet saved |
| Content packages dirty after save | 0 |

## PIE verification (Saved/Lab6_C1_Verify/)
- Day vs night (`aos.env.TimeOfDay 12 / 0`): vat liquid, windows, lamps glow stronger at night (`c1_day_vats`, `c1_night_vats*`).
- `aos.env.Storm 1`: streaks + ring splashes on decks, decks glisten (Wetness 1.0) (`c1_rain_final5`, `c1_storm_deck_vat`).
- Roof occlusion: dry zone under a market tent canopy (`c1_tent_b`).
- Underwater cut-off: NOT exercised in PIE (pawn could not be placed under water); relies on the director's IsCameraUnderwater contract from Batch B.

## Deviations
1. Wetness has no per-instance param; driven only by MPC.Wetness (0 when dry = identical to before).
2. Rain is a stateless Niagara system (library cannot add stateful modules) -> no depth collision. Roof occlusion is done in the material from a baked top-down height map `T_AOS_RainHeight` (1024², 16-bit grayscale, H = R*1638.4 cm, trace-baked from Z=1600, mapping u=(Y-700)/30000+0.5, v=0.5-(X+1000)/30000). The map is static: re-bake if roofs move.
3. Wind is applied in the material (WPO drift/shear from MPC.Wind01), since a Vec3 user param could not be added.
4. Splash culling (25 % kept) and Z placement (H+2) are done in the material.
5. Anode/Liquid MIs not given NightResponse. AlgaeLiquid NightIntensity lowered to 2.2 (4.0 clipped to white).
6. Observation (Batch B scope): at TimeOfDay 0 the sky still looks daytime in captures.
