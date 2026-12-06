# AOS-DK: SM_Favela_Tier_B stair + landing redesign (2026-11-15)

Level: `Lvl_FirstPerson`. Engine: UE 5.7.4, 3ds Max 2027. Scripts: `Tools/max_build_Atoll_Kit.py` (`b_favela_tier_b`, `climb`, `BR_Y`), `Tools/ue_build_Atoll_City.py` (UCX total now = spec sum), new `Tools/pie_test_favela_climb.py`.
**Result: PASS. Verify 45/45, nav flood fill OK (145 798 nodes, all 16 stack tops reached), PIE walk of S1-L (4 tiers) and mirrored S1 (3 tiers) with zero jumps. Level saved (dirty_after 0).**

## 1. Defect (root cause)
The old stair was a 400 cm, 41.2 deg ramp spanning the whole strip (x -200 .. 200). The only flush spot with the roof was the last tread; the room wall + slab edge blocked a turn onto the deck; no end cap at x = 200; the ramp hull was lifted 12.5 at the foot. Upper tiers started at the slab edge with no front approach.
A continuous ramp needs >= ~362 cm of run for 350 rise at the 44.765 deg walkable angle, so landings cannot fit inside the 400 cm footprint: the module now overhangs 120 cm on +X (stack-relative), on the stair side only.

## 2. New geometry (UE-local, stair strip y -300 .. -200)
| Part | Value |
|-|-|
| Entry apron | x -200 .. -120, top +12 (one kerb, <= 25), open to the front (-X) and to the porch strip (+Y) |
| Flight | 14 treads, rise 24.14 (<= 25), run 26.43, 42.4 deg (< 44.765), x -120 .. 250 |
| Top landing | x 250 .. 320, flat, flush with the roof (Z 350), 70 deep |
| Roof tab | x 200 .. 320, y -200 .. -100, Z 330..350: joins the landing to the roof deck without a step |
| Guardrails | solid parapets 56 high (end x 320, outer y -300, tab north) + 105 rails; sloped outer rail along the flight |
| Footprint | 520 x 600 (was 413.7 x 600), sockets: Stair_Base (-160,-250,12), Stair_Top (285,-250,350), new Roof_Tab |

Stack alignment (stack yaw 180 per tier): tier N landing -> tab -> deck -> porch strip (x 100..200 of the rotated tier) -> N+1 entry apron. Each tier floor Z = roof of the tier below (350 step), so every apron is flush with the roof it starts from.

## 3. Collision (UCX, 18 hulls, max 10 verts; was 11)
Base, apron, ramp wedge (ends at the old tier edge x = 200, so the ground footprint is unchanged), thin ramp plate over the overhang (x 200..250), deck, tab, landing, three walls, balcony rail, sloped flight rail, landing rail, end rail (x 320), tab rail. Total UCX in the kit: 56 -> 63.

## 4. Knock-on changes
* M-07 bridges: `BR_Y` 60 -> 10 (rope spans y -60..80). The roof tab of a rotated tier occupies world y 100..200 and clipped the old bridge end (y -10..130). The 16 `Path_Rope` instances were moved in place (Static, `modify()`), end error vs spec <= 2.5 cm (existing bridge-pitch tolerance).
* Ramp wedge cut back to x = 200: the full wedge to x = 250 blocked the SC-E M-04 alley route at world x 2000.
* `climb()` routes rebuilt (apron -> flight -> landing -> tab -> deck -> porch -> next apron); `Atoll_Kit_spec.json` regenerated.
* Hard-coded "56 UCX" check replaced by the spec sum.

## 5. Verification
* `ATOLL_MODE=verify`: 45/45 (stack climbs T1..T4 and T1..T3 mirrored, 16 bridges, SC-E route, UCX per mesh = spec).
* Nav flood fill: Z range 20..1480, every spec waypoint (132), all 16 stack top tiers and all 32 bridge ends reached.
* PIE (`Tools/pie_test_favela_climb.py`, `Saved/FavelaClimb_PIE.json`): AAdminCharacter (walkable angle 44.765, MaxStepHeight 45, speed 600) walks ground -> T4 roof of stack (2,1) (foot Z 1481.9 / target 1480, 10.4 s) and ground -> T3 roof of stack (5,0) mirrored (1132.1 / 1130, 7.2 s): MOVE_WALKING every frame, never FALLING, no jumps, no stuck, no fall below route.
* Screenshots: `Saved/Favela_Stair_Shots/Max_Tier_B_*.png` (Max), `Saved/Atoll_Verify/Favela_StairFix_0*.png` (UE).
* Backup of the previous script / spec / .max / FBX / uasset: `Saved/Backup_Favela_Stair_2026-11-15/`.
