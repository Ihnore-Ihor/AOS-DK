# AOS_DK — SubDrone_Attacker (v2): Status, Architecture, Setup

Status as of 2026-11-04 (iteration 2 after the first PIE test): C++ is built (unity + non-unity), all assets are created and saved in the editor, and Blueprints are compiled without errors. The next step is a gameplay PIE test.

> **Revision 2026-12-06 (documentation audit):** the ammunition figures (§2, §6) were corrected to the current implementation. The original v2 values (18-torpedo ring + 54 reserve) were superseded by the v3 magazine geometry in `AOS_DK_Lab3_HUD_Enemies_Energy_UA.md` §13 (and its English summary in Master Overview §3.3): **32-torpedo ring + 7 reserve magazines = 8 magazines x 32 = 256 torpedoes**. Everything else in this document is unchanged from 2026-11-04.

---

## 1. Drone States (R)

| State | Where | Behavior | Visual indicators |
|---|---|---|---|
| **Formation** (passive, default) | Crescent ahead-right-above, `(627, 174, 95)` in the Shell frame → ≈27° to the right, 15° up from the crosshair | Holds tight formation, nose along the Shell heading, slow hull rotation | Dim cold glow of the spirals, slow pulsation, torpedoes in the ring glow faintly |
| **Deployed** (active, R) | Working position `(780, 150, 10)` → ≈17° to the right of the crosshair, at horizon level, farther forward | Smooth arc "launch" (+45 cm), looser hovering (comfort zone 60 cm), nose constantly tracks the crosshair | Brighter spirals, faster pulsation, "combat" idle spin, ring charged |
| Attack (LMB in Deployed) | — | Spin-up → cavitation vortex in the groove → burst | White-hot spirals, NS_CoreVortex vortex |
| **Docking / Docked** | Socket on the hull `(-130, ±69, 69)` | Only for ammunition resupply; then automatically back | Amber pulsation (resupply request) |

- Formation ↔ Deployed is a continuous blend (`DeployBlend`) of position, motion profile, and visuals, so there are no abrupt switches. A second press of R smoothly returns the drone to formation.
- LMB in Formation is completely ignored: the transition to combat mode (Deployed) is performed exclusively with the R key. LMB activates spin-up and attack only when the drone has already transitioned to Deployed.
- The formation is configured in `BP_Shell → DroneBay → Formation` (Center, Radius, Arc, Height); the working position is in `Slots[i].CombatOffset`.

## 2. Ammunition (two-tier)

- **CurrentRingAmmo** — 32 torpedoes in the magnetic ring (visible in the groove). *(v2: 18; superseded by Lab3 §13.)*
- **InternalReserveAmmo** — 7 reserve magazines x 32 = 224 torpedoes inside the drone (7 full ring reloads; 256 torpedoes in total with the ring). *(v2: 54 = 3 ring reloads; superseded by Lab3 §13.)*
- The ring is replenished from the reserve: 1 torpedo / 0.12 s, with a 0.35 s pause after a shot; in the dock — 1 / 0.04 s.
- Reserve = 0 → `IsResupplyRequested` (amber pulsation of the spirals and core, event `OnResupplyRequestChanged`). If the ring is also empty → the drone flies to the socket by itself, resupplies (Dock Resupply: 0.03 s/torpedo via `DroneBay.RequestMunitionResupply` — the connection point for the future RAM inventory of the Shell) and returns to the state it was in (or to Deployed, if R was pressed during docking).
- Alternative policy `Timed Regeneration (generator)` — the reserve regenerates slowly, without docking. Switched with the `Reserve Supply Policy` field in BP_SubDrone_Attacker.

## 3. Performance — What Was Fixed

1. **Ring (ISMC):** previously, `MarkRenderStateDirty()` was called during every replenishment/animation (a full render-proxy rebuild every frame). Now — only incremental `UpdateInstanceTransform(..., bMarkRenderStateDirty=false)` for the changed slots, batched once per frame; no per-frame scale animation.
2. **Materials:** 3 Dynamic Material Instances with per-frame parameter changes were replaced with Custom Primitive Data (indices 0–5) — without invalidating cached draw commands; values are sent only on change.
3. **Hierarchy:** the per-frame offset of VisualRoot (bob) was removed; the "floating" is now built into the spring target → one actor transform update per frame.
4. **Torpedoes:** substeps are integrated in local variables; one sweep and one `SetActorLocationAndRotation` per frame (previously — a sweep + move on every substep). Niagara parameters — only on change.
5. **Shadows/lighting:** Cast Shadow, Distance Field Lighting, Decals, and collision are disabled on the hull, core, ring, and torpedoes (moving small meshes no longer invalidate Virtual Shadow Maps).
6. **Tick:** DroneBay does not tick; torpedoes tick only in flight (pool); the aim trace — only when the drone is in Deployed or LMB is held; water — 0.2 s cache.
7. **Niagara:** all effects (except the ribbon trail) are Lightweight (stateless) emitters, the cheapest simulation type.

## 4. Materials (CPD indices)

| Index | Parameter | Material |
|---|---|---|
| 0 | GlowIntensity / Charge (torpedoes) | M_SubDrone_SpiralGlow / M_MicroTorpedo_Body, M_MicroTorpedo_Glow |
| 1 | PulsePhase | SpiralGlow |
| 2 | PulseDirection | SpiralGlow |
| 3 | SpinAlpha | SpiralGlow, CoreCoils |
| 4 | AlertAlpha | SpiralGlow, CoreCoils |
| 5 | Heat | CoreCoils |

- **M_MicroTorpedo_Body** (new): dark metal (Roughness 0.16) + glowing cavitation tip (`TipGlow` 14, mask by UV.V ≤ `TipLength` 0.28) + induction glow of the body (`InductionGlow` 0.7). Brightness is multiplied by `Charge`: 0.45 in formation, 0.8 in combat position, 1.0 during attack and in flight.
- **M_MicroTorpedo_Glow:** a 40× emission stripe × Charge.
- FX materials: `FX/Materials/M_FX_Bubble` (bubbles with a rim and a highlight), `M_FX_Vapor` (soft vapor), `M_FX_CavityRibbon` (trail ribbon).

## 5. Niagara (`Subdrones/Attacker/FX`)

| System | Type | What it does | User parameter (C++) |
|---|---|---|---|
| NS_CoreVortex | Lightweight, local | Vapor-gas ring r = 13.5 cm in the groove; the component is a child of RingPivot, so the vortex rotates together with the magnetic ring | `VortexRate` = 900 × combat^1.2 |
| NS_DroneBubbles | Lightweight, local | Micro-bubbles on a cylinder of 115 cm around the hull; +Z acceleration in world coordinates (they always rise) | `BubbleRate` = 25 + 180·speed + 140·spin |
| NS_TorpedoCavitation | Lightweight + standard ribbon | (1) A 36 cm cavitation sheath around the needle made of bubbles breaking off backward; (2) a 2.2 cm world-space ribbon trail, lifetime 0.45 s | `SheathRate` = 60 → 700 as cavitation increases |
| NS_TorpedoHit | Lightweight, burst | 90 bubbles, scatter 150–650 cm/s, rising, 1.6 s, auto-pool | — |

The systems were created procedurally via `UAOSDKFxAuthoringLibrary` (`Source/AOS_DK/Core/Tools`) — an editor helper for configuring Lightweight emitters via reflection and rapid-iteration parameters. Scripts: `Saved/SubDroneSetup/fx_v2.py`, `mat_v2.py`. All values can be further edited manually in the Niagara editor.

## 6. Key Tuning Parameters

| Where | Parameter | Default |
|---|---|---|
| BP_Shell → DroneBay | FormationCenter / Radius / Arc / Height | (300,0,0) / 370 / 56° / 95 |
| BP_Shell → DroneBay | Slots[0].CombatOffset | (780, 150, 10) |
| BP_SubDrone_Attacker → Motion | FormationMotion / DeployedMotion | tight / looser profile |
| … → Motion | DeployTransitionHalfLife / DeployArcHeight | 0.3 s / 45 cm |
| … → Ammo | RingSlotCount / ReserveMagazines | 32 / 7 (v2 values were 18 / 54 torpedoes; see Lab3 §13) |
| … → Ammo | RingRefillInterval / RingRefillDelayAfterShot | 0.12 s / 0.35 s |
| … → Spin | FormationSpinAlpha / ArmedSpinAlpha | 0.03 / 0.12 |
| … → Visual | GlowFormation / GlowArmed / GlowMax | 1.2 / 6 / 40 |
| … → Visual | RingChargeFormation / RingChargeArmed | 0.45 / 0.8 |
| BP_MicroTorpedo | SheathMaxRate / Ballistics | 700 / as in v1 |

## 7. Files

- C++: `Source/AOS_DK/Submarine/Subdrones/{Core,Attacker}`, `Source/AOS_DK/Core/Tools/AOSDKFxAuthoringLibrary.*`; editor-only `UnrealEd` and `NiagaraEditor` were added to `AOS_DK.Build.cs`.
- Geometry: `SourceArt/Submarine/Subdrones/Attacker` (3ds Max generator, .max, 4 FBX).
- Content: `Content/AOS_DK_Game/Submarine/Subdrones/Attacker/{Meshes,Materials,FX}`, `BP_SubDrone_Attacker`, `BP_MicroTorpedo`; `Core/Input/Actions/IA_Sub_DroneToggle`, `IA_Sub_DroneAttack`; modified `IMC_Submarine`, `BP_Shell`.
