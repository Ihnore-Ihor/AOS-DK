# AOS-DK Lab 3 — Interactive Actors Suite: build report (2026-11-10, UE 5.7.4)

Level `Lvl_FirstPerson`. **Static verification: PASS (0 fails), 15 Shell-1 routes clear (box 400×200×200 + sphere R245), 7/7 controls hit. PIE gameplay tests: all pass. Level saved.**
Dump: `Saved/Interactables_verify.json`. TowerA_Wall backup: `Saved/TowerA_Wall_removed.json`.

## 1. Code (UBT AOS_DKEditor Win64 Development: Succeeded, UHT -WarningsAsErrors)
NEW `Source/AOS_DK/Gameplay/Interactables/`
| Class | Role |
|-|-|
| `AAOSPhysicsProp` | Mesh = simulating root (PhysicsActor) + `UAOSFluidPhysicsComponent` (Newtonian). Optional `ContactMaterial`. |
| `AAOSStaticObstacle` | Static BlockAll mesh root. |
| `AAOSCableTangle` | Profile `AOS_SoftFoliage`; on Shell overlap: velocity ×0.5 at once + extra linear drag k = d·f/(1−f) (d = Shell FluidDrag) for 3.0 s, 2 s re-snag cooldown. Tag `AOS.FuseTarget`, CanBeDamaged, Integrity 40 (3 micro-torpedo hits) → `Sever()` frees the Shell, FX, Destroy. |
| `AAOSPickupBase` (abstract) | Sphere trigger r150 (QueryOnly, overlaps Pawn/PhysicsBody/Vehicle — Shell root is a PhysicsBody box), bob + spin, point light. Success → chime, NS_DroneBubbles burst, hide, `SetLifeSpan(0.9)` → Destroy. Refused pickups stay. |
| `AAOSPickup_EnergyCell` | `UShellEnergyComponent::AddEnergy(25)`; refused at full core / during Kernel Panic. Log `core: energy cell absorbed +25%`. |
| `AAOSPickup_TorpedoMagazine` | First `ASubDrone_Attacker` in the drone bay → `AddToReserve(32)`; log `attacker: +32 torpedoes salvaged`; refused (stays) when the reserve is full. |

MOD `ShellEnergyComponent.h/.cpp` (+`AddEnergy`), `AOS_DK.Build.cs` (+PhysicsCore), `Config/DefaultEngine.ini` (+profile `AOS_SoftFoliage`: QueryOnly, WorldDynamic, overlap Pawn/PhysicsBody/Vehicle/Projectile, ignore the rest). Backups `Saved/*.preinteract.bak`.

## 2. Assets (`/Game/AOS_DK_Game/Gameplay/Interactables/`)
- Blueprints: `BP_Phys_CargoPod` (SM_Cargo_Pod_Phys, 1500 kg, B 0.4, PM_AOS_CargoSkid μ 0.3/0.35 Min), `BP_Phys_BuoyantDrum` (Megascans drum 57×62×88, 45 kg, B 3.5), `BP_Obstacle_Bulkhead`, `BP_Obstacle_CableTangle`, `BP_Pickup_EnergyCell`, `BP_Pickup_TorpedoMagazine`.
- Procedural meshes (`Tools/gen_interactable_assets.py` → `SourceArt/Interactables/*.obj`, Interchange OBJ): SM_AOS_EnergyCell (88 cm, Yellow window + Green terminals), SM_AOS_TorpedoCanister (160 cm, Pink bands + Purple strips), SM_AOS_BulkheadSlab (1520×120×1250, ribs, Orange status band, 1 UBX), SM_AOS_CableTangle (435×745×540, 21 cables, Nanite, 1 UBX).
- MIs of `M_AOS_HeroSurface` (Dracula sRGB→linear): Pickup_Glow Yellow/Green/Pink/Purple, Bulkhead_Status_Orange, Cable_Sheath, Cable_FiberCore. Audio (synthesised): SW_Pickup_EnergyChime, SW_Pickup_TorpedoLatch, SW_Tangle_Snag, SW_Tangle_Sever.
- Re-run: `Tools/author_interactables.py` (`AI_MODE` import/materials/blueprints/verify/all).

## 3. Deployment (`Tools/deploy_interactables_c01.py`, `DI_MODE` deploy/verify/save/all; idempotent)
TowerA_Wall (Cylinder_F3FB4229, r ≈ 500 m, BlockAll) deleted. 14 actors in `Environment/Interactables`, tags `AOS_Interactable`, `AOS_InteractableID=`, `AOS_Zone=`, `AOS_Cluster=C-01`, `AOS_Lab=3`. Floors found by WorldStatic traces (water bodies excluded).
| Actor | Place |
|-|-|
| IA_CargoPod_R4 | Canteen R4 (−47450, 22050), yaw 90, on floor −9800 |
| IA_CargoPod_D1_A / _B | D-1 mouth, Seg_01 bottom stave −93776 (x 24700 / 25350) |
| IA_Drum_R3_A / _B | Rec Hall R3 mid-water (rise to ceiling at play) |
| IA_Drum_Socket_A/B/C | waterline at ANC_Socket_Rim (−60000, 0, 0) |
| IA_Bulkhead_R1 | Lobby R1 x −52350, spans y 21590…23110: blocks SomaLock→R2/K-1 sight line; gaps S 990 / N 690 |
| IA_CableTangle_K1 | K-1 between ribs 0–1 (x −50200) |
| IA_EnergyCell_R5_A/_B, IA_EnergyCell_R6, IA_TorpedoMag_R6 | Server Node R5 / Dispatch R6 |

## 4. Verification
Static: routes centre→SomaLock (2 legs, through the former wall), R1 south & north gaps → R2 arch / K-1, K-1 full length, R4 from K-1 and D-S, R2→R5→R6, D-1 top lane — no hit. Controls: direct SomaLock→arch and over-top hit the bulkhead; pod lines hit the pods; Shell box in K-1 overlaps the tangle; re-spawned legacy wall blocks the centre route. No interpenetration.
PIE (32 fps):
- Pods settle 2 cm onto skids, C(m) = 0, v = 0, rotation 0; a 900 cm/s Shell bump slides the R4 pod 40 cm, upright.
- Socket drums: submersion 0.25–0.50 (static 1/B = 0.286), ride the Gerstner swell (−110…+74 cm) and drift; R3 drums rise and rest under the ceiling.
- Energy: core 100 → refused; 60 → 85, actor destroyed. Torpedo: reserve 224/224 → refused; with capacity 256 (test hook) → +32, destroyed.
- Tangle: entry 600 → 300 cm/s; coast 85 cm vs 368 cm in open water; released after 3 s; 3 × 14 damage → severed, destroyed.

## 5. Notes / open items
- At 3 fps (editor background throttle) with substepping the Newtonian waterline spring is unstable (ω·dt ≈ 2: drums jump 3 m). It is stable at normal frame rates. A per-substep force callback would make it robust.
- The Attacker starts with a full reserve, so magazines only accept after firing and reloading.
- The props have not been reviewed in the viewport.
