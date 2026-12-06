# AOS_Lab5_AI_Bots_Specification — WD-7 "Watchdog" Sentinel

**Engine:** Unreal Engine 5.7.4 (no upgrade) · **DCC:** 3ds Max 2027 · **Units:** 1 UU = 1 cm · **Axes:** +X east, +Y north, +Z up
**Level:** `Lvl_FirstPerson` (shared with the Lab 3 Daemons) · **Author role:** AI architecture, systems, 3D art direction
**Status:** Specification, ready for implementation (C++ build + 3ds Max authoring + UE asset wiring)

**Sources of truth (read before implementing):**

| Domain | Document | What this spec takes from it |
|---|---|---|
| Concept, metaphor, threat ecosystem | `AOS_DK_Master_Overview.md` | OS metaphor (§1.2), threat list (§6.1), C++-first policy (§7.1) |
| Daemon, Lab 3 health gauge, cockpit HUD, Dracula palette | `AOS_DK_Lab3_EN.md` | What the new health bar must **not** look like; `ApplyPointDamage` pattern; PID log style |
| CPD layout, Dracula linear values, collision profiles, 3ds Max export rules | `AOS_TowerA_Spatial_Bible_EN.md` §3.0.2–3.0.4 | Socket naming, `UCX_` rules, `MF_AOS_ArchSignal` CPD indices 0–9 |
| Pedestrian graph, character envelope, LARS dock, hazard stripes | `AOS_PontoonHub_Urban_Bible_EN.md` §3, §4, §5.3 | Capsule ≤ R 45, step 45, headroom 220, `MI_HazardStripe`, Moonpool degaussing lore |

> **Lab 3 vs Lab 5.** Lab 3 deliberately used no AI framework (`AAOS_EnemyDaemon` is an `AActor` with a deterministic FSM). Lab 5 requires the opposite: `ACharacter` + `AAIController` + `UAIPerceptionComponent` + Behavior Tree + NavMesh. The two enemy families live side by side and share no code paths except the palette, the damage API and the logging style.

---

## 0. Compliance Matrix (syllabus → implementation)

| # | Requirement | Where it is satisfied | Penalty guarded |
|---|---|---|---|
| R1 | > 50 % C++ (target ≥ 80 %) | All AI, combat, evasion, perception, UI-building and hazard logic in C++ (~4 700 lines, §3.6). Blueprints: class defaults, montage mapping, anim graph wiring, BT/BB assets only. **0 Blueprint logic nodes.** | −2 |
| R1a | `AAOS_AIEnemyCharacter : ACharacter` | §3.2, §4.6 | |
| R1b | `AAOS_AIController : AAIController` + `UAIPerceptionComponent` | §4 | |
| R1c | `AAOS_AIWeapon : AActor` on a skeletal socket | §2.2, §3.2, §5.6 | |
| R1d | C++ BT Tasks / Services / Decorators | §5 (7 tasks, 1 service, 4 decorators, 2 nav filters, 2 anim notify states) | |
| R1e | `AAOS_AIObstacleTrigger : AActor` | §8 | |
| R2 | Skeletal Mesh enemy fitting the setting | `SK_Enemy_WatchdogSentinel` on the UE5 Mannequin skeleton (§2.1) | |
| R2a | Weapon = separate asset on a skeletal socket | `SM_WPN_IRQBaton` → `SOCKET_Weapon_R` on `hand_r` (§2.2) | |
| R2b | Distinct 3D health bar | **TTL Dial** — world-space, extruded, depth-tested procedural mesh; colour encodes alert state, cells encode HP, inner arc encodes evasion readiness (§7). Differs from the Lab 3 screen-space UMG strip and from the Slate cockpit HUD in form, space and function. | |
| R2c | Coexists with Lab 3 Daemons in `Lvl_FirstPerson` | Daemons stay underwater (Shell pilot only); Watchdogs patrol the dry piers (on-foot Admin only). Acceptance §9 step 11. | |
| R3 | Patrol with periodic stops, survey, optimal path choice | `BTT_AOS_SurveyArea` + `BTT_AOS_SelectPatrolPoint` (coverage-staleness scoring over NavMesh path cost, §5.4–5.5) | |
| R3a | Walk → sprint immediately on sight | Perception callback switches locomotion in the same frame (§4.4) | |
| R4 | Light weapon damage in reach | `BTT_AOS_MeleeStrike` + `UAOS_ANS_WeaponTrace` → 6 % Suit Integrity (§5.6) | |
| R5 | Distance-proportional dodge | `P_dodge(D)` linear law + modifiers, seeded roll, lateral root-motion dash (§6) | −2 |
| R6 | Trigger obstacle hindering the NPC | `AAOS_AIObstacleTrigger` "Degauss Plate": clamps ballast boots, blinds the visor, suppresses dodge, NavArea cost (§8) | −1 |

---

## 1. Narrative Identity & Visual Lore Profile

### 1.1 The process: `watchdogd`

A hardware **watchdog timer** is a countdown that healthy processes must periodically "kick". If nobody kicks it, the watchdog assumes the system has hung and forces a hard reset.

When the Hydro-Synthesizer's Infinite Loop flooded the Cluster and the Kernel Panic lockdown sealed it, the watchdog subsystem stayed alive. With kernel space under water, it re-homed its enforcement into the only hardware still dry: the **WD-7 maintenance frames** that serviced the LARS Moonpool and pier winches in storm weather. Their magnetic ballast boots, built to stand on pitching pontoon decks, now carry them on endless sweeps of the surface piers.

The Admin logs in with an unsigned root session that never kicks the watchdog. To `watchdogd`, the Admin is a **hung process**. A Watchdog's answer is an interrupt: a shock from its **IRQ Baton** that knocks the Admin's suit systems back toward reset.

| Item | OS analog | Gameplay meaning |
|---|---|---|
| WD-7 Watchdog Sentinel | Hardware watchdog / soft-lockup detector | Patrols user space (dry decks), hunts the on-foot Admin |
| IRQ Baton | Hardware interrupt request | Light melee damage to the Admin's Suit Integrity |
| TTL Dial (health bar) | The watchdog's own countdown register | Each hit "drains" the Sentinel's timer; at 0 the process exits (`SIGKILL`) |
| Survey stops | Periodic polling of process tables | Stops at nodes, scans, picks the stalest unchecked node |
| Lateral dash | Interrupt masking (it ignores a signal it saw coming) | Distance-proportional evasion of the Admin's Signal Packets |
| Degauss Plate (obstacle) | Electromagnetic interference / bus fault | Clamps ferromagnetic boots, scrambles the visor, prevents dodging |

**Why Daemons and Watchdogs ignore each other:** Daemons are kernel-space threats in the flooded column and only react to Shell-1. Watchdogs are user-space enforcers on dry steel and only react to the on-foot Admin. They share the Cluster but not an address space. This is the in-fiction reason both can run in `Lvl_FirstPerson` at once with no cross-interaction.

**PID convention:** Daemons log as `daemon[41xx]`. Watchdogs take PIDs from 4700 up and log as `watchdogd[47xx]`. Example: `watchdogd[4701]: target acquired: admin (LOS 14.2 m) -> SPRINT`.

### 1.2 Visual language (deliberate contrast to the Daemon)

| Axis | Lab 3 Daemon | Lab 5 Watchdog |
|---|---|---|
| Body plan | Floating icosphere, tentacles, organic | Upright industrial humanoid, 2.07 m, plated |
| Medium | Underwater, 6DOF | Dry deck, NavMesh, gravity |
| Palette | Purple core, Orange → Pink → Red telegraph | Gunmetal + hazard Yellow chevrons + Cyan visor; weapon accent Pink |
| Silhouette | Round, radial | Inverted triangle: broad pauldrons, narrow waist, oversized ballast boots |
| Health readout | Screen-space UMG strip, HP-gradient colour | World-space extruded dial, state colour, evasion arc |
| Threat cue | Chevrons on the gauge, body swelling | Visor flare + baton coils turning Red during the 0.35 s wind-up |

### 1.3 Silhouette read at 30 m (art direction rules)

1. The **pauldron line** must be at least 1.6× the hip width (74 vs 42 cm in game).
2. The **ballast boots** are the heaviest masses on the body. They read as anchors and explain the slow, planted walk and the deck-clamp weakness.
3. The **visor slit** is the only face. It is one horizontal Cyan band and carries all "attention" acting: it widens its glow when the Sentinel spots the Admin.
4. The **TTL core** on the back (vertical canister with 8 emissive slots) echoes the TTL Dial above the head, so the player learns that the dial *is* the robot's timer.
5. Hazard Yellow is used only on edges that move in combat: shoulders, forearm bracers, shin fronts, boot toes. The player reads attacks from the Yellow motion.

### 1.4 Behaviour personality

Methodical in patrol: stop, scan, choose. Explosive on contact: sprint the same instant it sees the Admin. Twitchy at range: the farther the shot, the more likely it side-steps. Committed in melee: once the baton is wound up it barely dodges, which is the player's opening. Vulnerable on degaussing plates: it cannot sprint, half-blind, and cannot dodge well.

---

## 2. 3D DCC Modeling Blueprint (for Sonnet / 3ds Max 2027)

### 2.0 Global DCC rules (inherit Spatial Bible §3.0.2)

| Parameter | Value |
|---|---|
| System Unit / Display Unit | Centimeters / Centimeters |
| FBX preset | `AOS_DK` (cm, Z-up) via `mcp__3dsmax__export_fbx` |
| Collision naming (static meshes) | `UCX_<Mesh>_NN`, ≤ 32 vertices per hull, convex |
| Socket naming (static meshes) | Dummy helper `SOCKET_<Name>`, linked to the mesh, **socket +X = emission / pointing direction** |
| Material slot naming | `MS_<Name>`, fixed order (tables below) |
| Smoothing | Hard edges on panel breaks; 2-segment chamfers 0.3–0.6 cm on all exposed metal edges (silhouette catch-light) |
| Triangulation | Leave quads; UE triangulates on import |
| Scene file | `SourceArt/Enemies/Watchdog/WD7_Sentinel.max`, `SourceArt/Weapons/IRQBaton.max` |
| Export files | `SourceArt/Enemies/Watchdog/SK_Enemy_WatchdogSentinel.fbx`, `SourceArt/Weapons/SM_WPN_IRQBaton.fbx` |

### 2.1 Enemy Character Mesh — `SK_Enemy_WatchdogSentinel`

#### 2.1.1 Skeleton strategy (critical — read first)

The Sentinel is skinned to the **UE5 Mannequin skeleton** already in the project: `Content/AOS_DK_Game/Player/Mannequins/Meshes/SK_Mannequin`. This shares the skeleton asset, so every existing Mannequin animation plays on the robot with no retargeting: `BS_Idle_Walk_Run`, `MM_Attack_01..03`, `MF_Unarmed_Jog_Left/Right`, `MM_Death_*`, `MM_Dash`.

To stay compatible, the robot is **authored around the Mannequin's bind pose at Mannequin scale** (about 180 cm). The in-game size of 207 cm comes from a uniform component scale of **1.14** in C++ (`GetMesh()->SetRelativeScale3D(FVector(1.14))`). Uniform scale keeps every animation valid, including root and pelvis translation.

**Procedure:**

1. In UE: Content Browser → `SKM_Manny_Simple` → right-click → *Asset Actions → Export* → FBX (`SourceArt/Enemies/Watchdog/_ref/SKM_Manny_Simple.fbx`), default options.
2. In 3ds Max: import that FBX with Skin and Animation off. This gives the exact bone hierarchy and bind pose. **Do not rotate, rescale, rename, re-parent or delete any bone**, including `ik_*`, `interaction`, `center_of_mass` and finger bones even if no geometry uses them.
3. Delete or hide the Manny body mesh. Model the robot parts around the bones (tables 2.1.3–2.1.4).
4. Skin every part to the imported bones (rules in 2.1.6).
5. Export **with the same orientation in which the skeleton arrived**. The round trip must be an identity; never "fix" the facing direction in Max.
6. Import into UE with **Skeleton = `SK_Mannequin`**, *Update Skeleton Reference Pose* = off, *Use T0 As Ref Pose* = off, *Import Animations* = off, *Import Morph Targets* = off, *Create Physics Asset* = on (the generated asset is renamed `PA_WD7_Sentinel`).

> If the import dialog reports "skeleton bone hierarchy mismatch", a bone was renamed or removed in Max. Re-import the reference FBX and re-skin. Do not create a new skeleton: that breaks every animation reference in §5.

#### 2.1.2 Overall proportions and bounding dimensions

Two columns: **Authored** is what Sonnet models in 3ds Max (scale 1.0, around the Manny skeleton). **In-game** = authored × 1.14.

| Measure | Authored (cm) | In-game (cm) | Note |
|---|---|---|---|
| Total height, sole to visor crest | 181.6 | 207 | Antenna fins excluded (+4 authored) |
| Shoulder width over pauldrons | 64.9 | 74 | Widest point of the silhouette |
| Chest carapace width | 45.6 | 52 | |
| Waist width (abdomen band 2) | 27.2 | 31 | Narrowest point; inverted triangle |
| Hip / skirt width | 36.8 | 42 | |
| Depth, chest front to TTL core back | 42.1 | 48 | Deepest point |
| Boot length × width × height | 29.8 × 13.2 × 12.3 | 34 × 15 × 14 | Boot sole at Z = 0 |
| Eye (visor centre) height | 158.0 | 180 | `SOCKET_Visor`; AI sight origin |
| Bounding box (bind pose, arms included) | ≈ 150 × 42 × 182 | ≈ 171 × 48 × 207 | Depends on the Manny bind-pose arm angle |

**Runtime envelope (C++ defaults):** capsule radius **40**, half-height **104**. Mesh relative location (0, 0, −104), relative yaw −90° (standard Mannequin facing). This complies with the Hub character rules (R ≤ 45, M-07 clear width 120 ≥ 2R + 30 = 110; headroom 220 ≥ 207).

#### 2.1.3 Anatomical silhouette & mechanical breakdown

All sizes **authored** (in-game in brackets). Build each item as a separate Editable Poly object named exactly as in the *Object* column. One object = one rigid skin binding unless stated otherwise.

| Region | Object | Shape & construction | Dimensions authored [in-game] | Bone | Slots |
|---|---|---|---|---|---|
| Head | `WD_Head_Helm` | Faceless wedge helm. Front is a 25° raked prow; top has a 2 cm ridge crest. Rear flares into a neck guard. | 22.8 W × 26.3 D × 24.6 H [26 × 30 × 28] | `head` | MS_CastMetal |
| Head | `WD_Head_Visor` | Recessed horizontal slit band wrapping 140° around the prow, inset 1.2 cm into the helm. Single emissive strip. | 15.8 W × 3.1 H, inset 1.2 [18 × 3.5] | `head` | MS_StatusEmissive |
| Head | `WD_Head_AudioDisc_L/R` | Side "ear" microphone discs (Hearing sense lore), 6 radial vents | Ø 6.1 × 1.8 [Ø 7 × 2] | `head` | MS_CastMetal + 1 cm emissive ring (MS_StatusEmissive) |
| Head | `WD_Head_AntennaFin_L/R` | Two swept dorsal fins, 2 cm thick, raked back 35° | 10.5 L × 4 H [12 × 4.6] | `head` | MS_HazardPaint (tips only) |
| Neck | `WD_Neck_Bellows` | 4-corrugation rubber bellows, 12-sided | Ø 12.3 × 7.0 L [Ø 14 × 8] | `neck_01` / `neck_02` / `head` blend | MS_RubberSeal |
| Torso | `WD_Chest_Carapace` | Front + side shell, 3 overlapping horizontal plates with 0.8 cm shadow gaps. Chevron cut on the sternum. | 45.6 W × 26.3 D × 35.1 H [52 × 30 × 40] | `spine_04` (upper plate `spine_05`) | MS_CastMetal; collar chevrons MS_HazardPaint |
| Torso | `WD_Chest_PIDPlate` | Recessed status plate on the sternum, 7 vertical emissive bars (shows "busy" pattern) | 9.6 W × 4.4 H [11 × 5] | `spine_04` | MS_StatusEmissive |
| Back | `WD_Back_TTLCore` | Vertical canister, 16-sided, with 8 vertical emissive slots (2 × 12 cm each) and top/bottom clamp rings | Ø 14.0 × 26.3 H [Ø 16 × 30] | `spine_04` | MS_CastMetal + slots MS_StatusEmissive |
| Back | `WD_Back_Thruster_L/R` | Lower-back stabiliser nozzles angled 30° outward (dodge-dash VFX source) | Ø 5.3 × 7.0 L [Ø 6 × 8] | `spine_01` | MS_CastMetal; inner cone MS_StatusEmissive |
| Abdomen | `WD_Abdomen_Band_01..03` | Three stacked segmented rings, each slightly narrower toward the waist; 1 cm gaps expose cable bundles | 31.6 → 27.2 → 29.0 W × 22.8 D × 6.1 H each [36 → 31 → 33 × 26 × 7] | `spine_01`, `spine_02`, `spine_03` | MS_CastMetal |
| Abdomen | `WD_Conduit_L/R_00..01` | 4 cable conduits (2 per side) bridging chest to pelvis, 8-sided tubes with 3 clamp collars each | Ø 2.2, length ≈ 26 [Ø 2.5] | 2-bone blend `spine_01` ↔ `spine_04` | MS_RubberSeal; clamps MS_CastMetal |
| Pelvis | `WD_Pelvis_Core` | Pelvic block with hip servo housings | 32 W × 21 D × 14 H [36.5 × 24 × 16] | `pelvis` | MS_CastMetal |
| Pelvis | `WD_Skirt_F/B/L/R` | 4 armour flaps hanging 8° outward; side flaps carry 45° hazard chevrons | F/B 18 × 16; L/R 14 × 16, thickness 1.5 | F/B `pelvis`; L/R `thigh_l` / `thigh_r` | MS_CastMetal; L/R faces MS_HazardPaint |
| Shoulder | `WD_Pauldron_L/R` | Three-tier stacked shoulder plates, outer edge with hazard band | 19.3 W × 21.0 D × 14.0 H [22 × 24 × 16] | `clavicle_l` / `clavicle_r` (outer tier `upperarm_*`) | MS_CastMetal; edge MS_HazardPaint |
| Shoulder | `WD_ShoulderServo_L/R` | Exposed servo drum visible under the pauldron, 12 bolt heads on the rim | Ø 10.5 × 8.8 [Ø 12 × 10] | `upperarm_*` | MS_CastMetal; seal ring MS_RubberSeal |
| Arm | `WD_UpperArm_L/R` | Tapered tube shell with a front slot for the piston | Ø 11.4 → 9.6 × 22.8 L [Ø 13 × 26] | `upperarm_*` | MS_CastMetal |
| Arm | `WD_ElbowServo_L/R` | Exposed joint servo (drum + side cap) | Ø 7.9 × 7.0 [Ø 9 × 8] | `lowerarm_*` | MS_CastMetal |
| Arm | `WD_ElbowPiston_L/R` | Hydraulic piston: barrel on the upper arm, rod on the forearm (2 objects each) | Barrel Ø 2.2 × 12; rod Ø 1.3 × 10 | barrel `upperarm_*`, rod `lowerarm_*` | MS_CastMetal (rod chrome via roughness mask) |
| Forearm | `WD_Bracer_L/R` | Armoured bracer; hazard band on the outer edge; the right bracer carries a 2.5 cm power coupling port facing the palm | 26.3 L × 12.3 W × 10.5 H [30 × 14 × 12] | `lowerarm_*` | MS_CastMetal; band MS_HazardPaint; port ring MS_StatusEmissive |
| Hand | `WD_Hand_L/R_Palm` | Box palm with knuckle guard | 9.6 × 3.9 × 9.6 [11 × 4.5 × 11] | `hand_*` | MS_CastMetal |
| Hand | `WD_Hand_L/R_<finger>_01..03` | Segmented digits, 8-sided, one object per phalanx, for all five Manny fingers | Ø 2.1, lengths per Manny phalanges | `thumb_01..03_*`, `index_01..03_*`, `middle_*`, `ring_*`, `pinky_*` | MS_CastMetal; knuckle pads MS_RubberSeal |
| Leg | `WD_Thigh_L/R` | Front and outer thigh armour, open at the back to show the hydraulic bundle | 17.5 W × 19.3 D × 33.3 L [20 × 22 × 38] | `thigh_*` | MS_CastMetal |
| Leg | `WD_KneeServo_L/R` | Exposed knee servo with a forward guard cap | Ø 9.6 × 8.8 [Ø 11 × 10] | `calf_*` | MS_CastMetal; guard cap MS_HazardPaint |
| Leg | `WD_KneePiston_L/R` | Rear hydraulic piston: thigh → calf | Barrel Ø 2.6 × 14; rod Ø 1.6 × 12 | barrel `thigh_*`, rod `calf_*` | MS_CastMetal |
| Leg | `WD_Shin_L/R` | Shin armour, 2 plates, hazard chevrons on the front | 14.0 W × 15.8 D × 35.1 L [16 × 18 × 40] | `calf_*` | MS_CastMetal; front MS_HazardPaint |
| Ankle | `WD_Ankle_Bellows_L/R` | Rubber bellows, 3 corrugations | Ø 9.6 × 4.4 [Ø 11 × 5] | blend `calf_*` ↔ `foot_*` | MS_RubberSeal |
| Foot | `WD_Boot_L/R` | **Magnetic ballast boot**: heavy block with a 20° toe bevel, side ribs, rear counterweight lug | 29.8 L × 13.2 W × 12.3 H [34 × 15 × 14] | rear 2/3 `foot_*`, toe cap `ball_*` | MS_CastMetal; toe MS_HazardPaint |
| Foot | `WD_Boot_L/R_MagPlate_00..01` | Two copper electromagnet sole plates per boot, inset 0.4 cm, edge-lit (Purple when clamped by the Degauss Plate) | 10.5 × 8.8 × 1.3 [12 × 10 × 1.5] | `foot_*` / `ball_*` | MS_StatusEmissive |

#### 2.1.4 Required sockets (created in UE on the **Skeletal Mesh**, not on `SK_Mannequin`)

Skeletal-mesh sockets do not come through FBX. Add them in the Skeletal Mesh Editor → Skeleton Tree → right-click bone → *Add Socket*, then right-click the socket → **Copy to Mesh**, and delete it from the skeleton. This keeps the shared player skeleton clean.

Targets are given in **mesh component space, in-game scale** (what you see in the Skeletal Mesh Editor viewport with preview scale 1.14). Bone-local values depend on the Manny bind pose, so place visually and then type the rounded value shown in Details.

| Socket | Bone | Target position (mesh space, in-game) | Orientation | Used by |
|---|---|---|---|---|
| `SOCKET_Weapon_R` | `hand_r` | Grip centre at the centre of the closed fist | Socket +X runs along the baton out of the **thumb side** of the fist; +Z toward the back of the hand | `AAOS_AIWeapon` attach (§3.2) |
| `SOCKET_Head_UI` | `head` | 30 cm above the visor crest (≈ Z 237) on the head's vertical axis | Any (the dial uses absolute rotation) | `UAOS_TTLDialComponent` (§7) |
| `SOCKET_Visor` | `head` | Centre of the visor band, 1 cm in front of its surface (≈ Z 180) | +X = gaze direction | `GetActorEyesViewPoint` → AI sight (§4.2) |
| `SOCKET_FX_Thruster_L/R` | `spine_01` | Mouth of each lower-back nozzle | +X along the nozzle outward | Dodge dash Niagara (§6.6) |
| `SOCKET_FX_Boot_L/R` | `foot_l` / `foot_r` | Centre of the sole, 1 cm below | +X down (−Z world) | Degauss spark Niagara (§8) |
| `SOCKET_FX_Core` | `spine_04` | Centre of the TTL core | +X backward | Death "core dump" burst (§7.6) |

**`SOCKET_Weapon_R` starting values** (Manny UE5 `hand_r`, to be corrected visually): Relative Location (−9.5, 3.5, 0.5), Relative Rotation (Pitch 0, Yaw 0, Roll 90). Validation: add the preview asset `SM_WPN_IRQBaton` to the socket and scrub `MM_Attack_01`. The fingers must wrap the grip with ≤ 0.5 cm interpenetration and the baton must not clip the bracer at the swing apex.

#### 2.1.5 Material slots (fixed order)

| Index | Slot | Material Instance | Parent / look | Notes |
|---|---|---|---|---|
| 0 | `MS_CastMetal` | `MI_WD_CastMetal` | Dark gunmetal, base colour sRGB #3A3D46, Metallic 1, Roughness 0.55 with cavity-driven edge wear to 0.3 (bright steel on chamfers), salt bloom in crevices (white 10 % via AO mask) | Same parent as Hub `MI_Steel_Painted_*` |
| 1 | `MS_RubberSeal` | `MI_WD_RubberSeal` | Near-black rubber #1C1C20, Roughness 0.85, Specular 0.3, subtle salt streaks | Bellows, conduits, knuckle pads |
| 2 | `MS_HazardPaint` | `MI_WD_HazardPaint` | Child of Hub `MI_HazardStripe`: Dracula Yellow #F1FA8C on Background #282A36, stripes 45°, period 6 cm in-game, chipped to metal at edges | Moving edges only (§1.3 rule 5) |
| 3 | `MS_StatusEmissive` | `MI_WD_StatusEmissive` | Unlit-looking emissive on dark glass. Colour and intensity come from Custom Primitive Data (indices below). An R-channel mask splits **Visor/PID/Core** (mask 1) from **MagPlates** (mask 0). | Driven only from C++ |

**CPD layout on the skeletal mesh component** (aligned with `MF_AOS_ArchSignal`, Spatial Bible §3.0.3):

| Index | Meaning | Written by |
|---|---|---|
| 0–2 | Status RGB (linear Dracula) | `AAOS_AIEnemyCharacter::ApplyStatusVisuals` |
| 3 | ErrorBlend (lerp to Red, used at HP ≤ 25 %) | same |
| 4 | Intensity 0…8 | same |
| 5 | HitFlash 0…1 (decays 0.25 s) | `TakeDamage` |
| 6 | MagPlate RGB → intensity (Purple when clamped, 0 otherwise) | `SetHazardClamp` |
| 7 | Visor flare 0…1 (spot / strike wind-up) | perception callback, `ANS_StrikeTelegraph` |
| 8 | SignalMode 0 steady, 1 sine, 3 error flicker | state changes |

> **Verify in 5.7.4:** Custom Primitive Data on `USkeletalMeshComponent`. If it does not reach the material, fall back to one `UMaterialInstanceDynamic` on slot 3, created in `BeginPlay`, with the same parameter names. The C++ wrapper `SetStatusParam(int32 Index, float Value)` hides which path is active.

#### 2.1.6 Topology, skinning, UVs and LODs

| Item | Rule |
|---|---|
| LOD0 budget | ≤ 40 000 triangles total; head ≤ 4 000; each hand ≤ 2 500; boots ≤ 2 500 each |
| LODs | Generated in UE: LOD1 50 % (screen size 0.5), LOD2 20 % (0.25), LOD3 7 % (0.1). Fingers removed at LOD2 (palm keeps the silhouette). |
| Skinning — rigid | Every armour object 100 % on its single bone (column *Bone* in 2.1.3). Mechanical robots must not "melt" at joints. |
| Skinning — blended | Only `WD_Neck_Bellows`, `WD_Conduit_*` and `WD_Ankle_Bellows_*`: linear gradient between the two listed bones along the object's length. Max 4 influences; prune weights < 0.05. |
| Joint clearance | At every rigid joint, the parent and child shells must overlap by ≥ 1.5 cm in bind pose, and the servo drum must cover the gap through ±90° of motion. Check with `MM_Attack_01`, `MF_Unarmed_Jog_Left` and `MM_Death_Front_01` in the Max preview or after import. |
| Normals | Weighted normals on chamfered shells; hard edges on every UV seam |
| UV0 | Tileable / trim-sheet mapping for the 3 surface materials; texel density 512 px/m (in-game) |
| UV1 | Unique, non-overlapping, 2048², for the baked AO / curvature / emissive mask used by the wear and emissive split |
| Pivot / origin | Scene origin = skeleton root (between the feet, Z = 0). Do not move the root. |
| Physics Asset | `PA_WD7_Sentinel`, auto-generated capsules, then: boots → boxes, head → sphere R 13 (authored). Used only for the death ragdoll fallback and per-bone hit location. |

### 2.2 Weapon Asset — `SM_WPN_IRQBaton` (Interrupt Request Baton)

#### 2.2.1 Archetype and role

One-handed **shock baton** with a forked emitter head. It is an industrial tool: the WD-7 used it to discharge static from winch cables before maintenance. In combat it delivers a short "interrupt" arc: light damage, a small knockback and a suit-system glitch on the Admin.

It is a **Static Mesh**: no moving parts. The arc is a Niagara beam between the prong sockets. The weapon actor attaches it to `SOCKET_Weapon_R` **without inheriting the 1.14 mesh scale**, so the weapon is modelled at in-game size.

#### 2.2.2 Dimensions (in-game = authored; scale 1.0)

Pivot = **grip centre**. +X runs from the pommel to the tip. Prongs spread along ±Y. +Z is the "top" of the weapon (the side the thumb rests on).

| Section | X range (cm) | Shape | Size | Slot |
|---|---|---|---|---|
| Pommel cap | −13 … −9 | 8-sided cap with a cable stub on the end face | Ø 5.2 | MS_HardenedAlloy |
| Grip | −9 … +7 (16 cm) | 12-sided cylinder, 6 raised knurled rings 0.6 mm proud | **Ø 4.0** (fits the 1.14-scaled Manny fist) | MS_HardenedAlloy (knurl via normal) |
| Guard / cross-bracket | +7 … +11 | Flat bracket, chamfered 0.5 | 10 (Y) × 3 (Z) | MS_HardenedAlloy |
| Capacitor housing | +11 … +27 | Box with two side windows (8 × 3) that show the coil | 6.0 (Y) × 6.5 (Z) | housing MS_HardenedAlloy; visible coil MS_PowerCoil |
| Power conduit feeds | −12 … +12 | Two Ø 1.2 hoses running along the grip's underside from pommel to housing, 2 clips each | Ø 1.2 | MS_PowerCoil |
| Shaft | +27 … +71 (44 cm) | 12-sided tube | Ø 3.2 | MS_HardenedAlloy |
| Reinforcement brackets | collars at +38, +52, +66 | Rings with 4 bolt heads each | Ø 4.6 × 1.5 | MS_HardenedAlloy |
| Emitter coil ring | +69 … +73 | Toroidal coil, 10 turns modelled | Ø 7.0 | MS_PowerCoil |
| Emitter fork ("IRQ fork") | +71 … +83 | Two prongs at Y ±4.25, each 3.5 W × 4 H × 12 L, inner faces copper, outer faces hardened | **Head width 12.0 (Y), thickness 4.0 (Z), prong gap 5.0** | outer MS_HardenedAlloy; inner faces MS_AccentEmissive |
| Tip | X = +83 | — | — | — |
| **Overall** | −13 … +83 | — | **Length 96.0, max width 12.0, max height 6.5** | — |

Target: LOD0 ≤ 3 500 triangles, LOD1 40 %, LOD2 15 %. Nanite off (small, will be physics-simulated on death). Mass override 2.4 kg.

#### 2.2.3 Sockets (dummy helpers in Max)

| Socket | Position (X, Y, Z) | +X axis | Purpose |
|---|---|---|---|
| `SOCKET_Grip` | (0, 0, 0) | +X | Sanity reference; must coincide with the pivot |
| `SOCKET_Trace_Start` | (+45, 0, 0) | +X | Start of the melee sweep segment |
| `SOCKET_Tip` | (+83, 0, 0) | +X | End of the melee sweep segment, impact FX |
| `SOCKET_FX_Arc_L` | (+79, −2.5, 0) | +Y | Arc beam start (inner face of the left prong) |
| `SOCKET_FX_Arc_R` | (+79, +2.5, 0) | −Y | Arc beam end |
| `SOCKET_Cable_In` | (−13, 0, 0) | −X | Cosmetic cable / spark on death |

#### 2.2.4 Simplified collision (UCX)

Used for the dropped-weapon physics and Visibility traces. Melee hits are **not** UCX-based: they are a swept sphere between `SOCKET_Trace_Start` and `SOCKET_Tip` (§5.6).

| Hull | X range | Shape | Cross-section | Vertices |
|---|---|---|---|---|
| `UCX_SM_WPN_IRQBaton_00` | −13 … +7 | 8-sided prism (pommel + grip) | Ø 5.2 circumscribed | 16 |
| `UCX_SM_WPN_IRQBaton_01` | +7 … +27 | Box (guard + housing) | Y ±5.0, Z ±3.5 | 8 |
| `UCX_SM_WPN_IRQBaton_02` | +27 … +71 | 8-sided prism (shaft incl. brackets) | Ø 4.6 circumscribed | 16 |
| `UCX_SM_WPN_IRQBaton_03` | +71 … +83 | Box (fork, gap filled) | Y ±6.0, Z ±2.0 | 8 |

Collision Complexity = *Use Simple Collision As Complex*. Default collision profile on the asset: `NoCollision` (the actor switches to `PhysicsActor` on death).

#### 2.2.5 Material slots (fixed order)

| Index | Slot | Material Instance | Look |
|---|---|---|---|
| 0 | `MS_HardenedAlloy` | `MI_WPN_HardenedAlloy` | Blued tool steel #2B2F3A, Metallic 1, Roughness 0.35, heat tint (straw → blue) toward the head |
| 1 | `MS_PowerCoil` | `MI_WPN_PowerCoil` | Copper windings, Metallic 1, Roughness 0.3, faint emissive Orange 0.5 that rises to 3 during the strike |
| 2 | `MS_AccentEmissive` | `MI_WPN_AccentEmissive` | Dracula **Pink #FF79C6** (linear 1.0, 0.1912, 0.5647), idle intensity 2, wind-up ramps to **Red #FF5555** intensity 8, CPD indices 0–2 / 4 like the body |

---

## 3. C++ Class Hierarchy & Module Architecture

### 3.1 Module changes

**`Source/AOS_DK/AOS_DK.Build.cs`** — add the AI and navigation modules:

```csharp
PublicDependencyModuleNames.AddRange(new string[] {
    "Core", "CoreUObject", "Engine", "InputCore", "EnhancedInput", "UMG", "Water", "Niagara",
    "ProceduralMeshComponent", "PhysicsCore",
    "AIModule", "GameplayTasks", "NavigationSystem"   // Lab 5
});
```

**`Config/DefaultEngine.ini`** — additions:

```ini
[/Script/Engine.CollisionProfile]
+Profiles=(Name="AOS_AIHazard",CollisionEnabled=QueryOnly,bCanModify=True,ObjectTypeName="WorldDynamic",CustomResponses=((Channel="WorldStatic",Response=ECR_Ignore),(Channel="WorldDynamic",Response=ECR_Ignore),(Channel="Pawn",Response=ECR_Overlap),(Channel="Visibility",Response=ECR_Ignore),(Channel="Camera",Response=ECR_Ignore),(Channel="PhysicsBody",Response=ECR_Ignore),(Channel="Vehicle",Response=ECR_Ignore),(Channel="Destructible",Response=ECR_Ignore),(Channel="Projectile",Response=ECR_Ignore)),HelpMessage="AOS Lab5: AI hazard volume. Overlaps Pawn only.")

[/Script/NavigationSystem.RecastNavMesh]
RuntimeGeneration=DynamicModifiersOnly   ; Degauss Plate can be toggled from the terminal
AgentRadius=42.0
AgentHeight=210.0
AgentMaxStepHeight=45.0
AgentMaxSlope=44.0

[/Script/AIModule.AISense_Sight]
bAutoRegisterAllPawnsAsSources=False      ; only the Admin registers explicitly (Shell, other bots are not sight sources)
```

> **Verify in 5.7.4:** that `bAutoRegisterAllPawnsAsSources` is still a config property of `UAISense_Sight` (or of its config class); if not, leave auto-registration on and filter in `AAOS_AIController::IsHostileActor`.

### 3.2 Class map

```
AActor
├─ ACharacter
│   ├─ AAdminCharacter                         (existing; + 3 components, Lab 5 diff §3.5)
│   └─ AAOS_AIEnemyCharacter                   Enemies/Watchdog/   ◄ R1a
│        components: UAOS_EvasionComponent, UAOS_TTLDialComponent,
│                    UAIPerceptionStimuliSourceComponent (Hearing only, for allies later)
│        implements: IAOS_HazardReceiver
├─ AController → AAIController
│   └─ AAOS_AIController                       Enemies/Watchdog/   ◄ R1b
│        components: UAIPerceptionComponent (Sight, Hearing, Damage)
│        implements: IGenericTeamAgentInterface (Team 7 "watchdogd")
├─ AAOS_AIWeapon                               Enemies/Watchdog/   ◄ R1c
├─ AAOS_SignalPacket                           Player/Combat/      (player projectile)
└─ AAOS_AIObstacleTrigger                      Gameplay/Hazards/   ◄ R1e

UActorComponent / USceneComponent
├─ UAOS_EvasionComponent                       Enemies/Watchdog/   (P_dodge model, §6)
├─ UAOS_TTLDialComponent                       Enemies/Watchdog/UI (health dial, §7)
├─ UAOS_SuitIntegrityComponent                 Player/Combat/      (player HP)
└─ UAOS_SignalCasterComponent                  Player/Combat/      (player attack)

UWorldSubsystem
└─ UAOS_CombatThreatSubsystem                  Systems/Combat/     (attack broadcast → evasion)

UBTTaskNode            BTT_AOS_SetLocomotion, BTT_AOS_SelectPatrolPoint, BTT_AOS_SurveyArea,
                       BTT_AOS_ChaseTarget, BTT_AOS_MeleeStrike, BTT_AOS_HoldWhileEvading,
                       BTT_AOS_ClearInvestigation                                   ◄ R1d
UBTService             BTS_AOS_TargetTracking
UBTDecorator(_BlackboardBase)
                       BTD_AOS_ThreatLevel, BTD_AOS_InWeaponReach, BTD_AOS_IsEvading,
                       BTD_AOS_StrikeCooldown
UNavArea               UAOS_NavArea_Degauss
UNavigationQueryFilter UAOS_NavFilter_Patrol, UAOS_NavFilter_Chase
UAnimInstance          UAOS_WatchdogAnimInstance
UAnimNotifyState       UAOS_ANS_WeaponTrace, UAOS_ANS_StrikeTelegraph
UInterface             IAOS_HazardReceiver, IAOS_ThreatListener
```

### 3.3 File layout

| Folder (`Source/AOS_DK/…`) | Files |
|---|---|
| `Enemies/Watchdog/` | `AOS_WatchdogTypes.h`, `AOS_AIEnemyCharacter.h/.cpp`, `AOS_AIController.h/.cpp`, `AOS_AIWeapon.h/.cpp`, `AOS_EvasionComponent.h/.cpp`, `AOS_WatchdogAnimInstance.h/.cpp`, `AOS_HazardReceiver.h`, `AOS_ThreatListener.h`, `AOS_WatchdogDebug.h/.cpp` (CVars, console commands) |
| `Enemies/Watchdog/AI/` | `BTT_AOS_*.h/.cpp` (7), `BTS_AOS_TargetTracking.h/.cpp`, `BTD_AOS_*.h/.cpp` (4), `AOS_NavFilters.h/.cpp` |
| `Enemies/Watchdog/Anim/` | `AOS_ANS_WeaponTrace.h/.cpp`, `AOS_ANS_StrikeTelegraph.h/.cpp` |
| `Enemies/Watchdog/UI/` | `AOS_TTLDialComponent.h/.cpp` |
| `Player/Combat/` | `AOS_SuitIntegrityComponent.h/.cpp`, `AOS_SignalCasterComponent.h/.cpp`, `AOS_SignalPacket.h/.cpp` |
| `Systems/Combat/` | `AOS_CombatThreatSubsystem.h/.cpp` |
| `Gameplay/Hazards/` | `AOS_AIObstacleTrigger.h/.cpp`, `AOS_NavArea_Degauss.h/.cpp` |

Content (`Content/AOS_DK_Game/Enemies/Watchdog/…`):

| Folder | Assets (configuration only, 0 logic nodes) |
|---|---|
| `Meshes/` | `SK_Enemy_WatchdogSentinel`, `PA_WD7_Sentinel`, `SM_WPN_IRQBaton` |
| `Materials/` | `MI_WD_CastMetal`, `MI_WD_RubberSeal`, `MI_WD_HazardPaint`, `MI_WD_StatusEmissive`, `MI_WPN_*` (3), `M_WD_TTLDial` |
| `Anims/` | `ABP_Watchdog` (parent `UAOS_WatchdogAnimInstance`), `AM_WD_Strike_A/B`, `AM_WD_Dodge_L/R`, `AM_WD_Death_F/B/L/R` |
| `AI/` | `BB_Watchdog`, `BT_Watchdog` |
| `Blueprints/` | `BP_WatchdogSentinel` (child of `AAOS_AIEnemyCharacter`), `BP_AIWeapon_IRQBaton` (child of `AAOS_AIWeapon`), `BP_AIObstacle_Degauss` (child of `AAOS_AIObstacleTrigger`) |
| `FX/` | `NS_WD_DodgeThrust`, `NS_WD_BatonArc`, `NS_WD_BatonImpact`, `NS_WD_CoreDump`, `NS_Degauss_Field`, `NS_Degauss_BootSparks`, `NS_SignalPacket`, `NS_SignalPacket_Impact` |

### 3.4 Shared types — `AOS_WatchdogTypes.h`

```cpp
UENUM(BlueprintType)
enum class EAOSThreatLevel : uint8 { None, Suspicious, Hostile };

UENUM(BlueprintType)
enum class EAOSLocomotionMode : uint8 { Walk, Investigate, Sprint, Combat };

UENUM(BlueprintType)
enum class EAOSWatchdogPhase : uint8   // drives TTL Dial colour + evasion M_state
{ Patrol, Survey, Investigate, Chase, StrikeWindup, StrikeActive, StrikeRecover, Evading, Dead };

namespace AOSWatchdogBB
{
    inline const FName TargetActor        = TEXT("TargetActor");        // Object (AActor)
    inline const FName ThreatLevel        = TEXT("ThreatLevel");        // Enum EAOSThreatLevel
    inline const FName bHasLineOfSight    = TEXT("bHasLineOfSight");    // Bool
    inline const FName TargetDistance     = TEXT("TargetDistance");     // Float (cm)
    inline const FName bInWeaponReach     = TEXT("bInWeaponReach");     // Bool
    inline const FName LastKnownLocation  = TEXT("LastKnownLocation");  // Vector
    inline const FName InvestigateLocation= TEXT("InvestigateLocation");// Vector
    inline const FName PatrolLocation     = TEXT("PatrolLocation");     // Vector
    inline const FName PatrolNodeIndex    = TEXT("PatrolNodeIndex");    // Int
    inline const FName bIsEvading         = TEXT("bIsEvading");         // Bool
    inline const FName bInHazard          = TEXT("bInHazard");          // Bool
}

USTRUCT(BlueprintType)
struct FAOSAttackEvent                       // broadcast by the player's caster (§6.2)
{
    GENERATED_BODY()
    UPROPERTY() TWeakObjectPtr<AActor> Instigator;
    UPROPERTY() TWeakObjectPtr<AActor> Projectile;
    UPROPERTY() FVector Origin = FVector::ZeroVector;     // muzzle, world
    UPROPERTY() FVector Direction = FVector::ForwardVector; // unit
    UPROPERTY() float Speed = 2200.f;                      // cm/s
    UPROPERTY() float Radius = 8.f;                        // cm
    UPROPERTY() int32 Sequence = 0;                        // attack counter, seeds the roll
};
```

### 3.5 Player-side additions (required for R4 and R5 to be testable)

The on-foot `AAdminCharacter` currently has no health and no attack. Lab 5 adds both in C++. **No change** to the Shell, the cockpit HUD or Lab 3 code.

| Addition | Purpose | Key values |
|---|---|---|
| `UAOS_SuitIntegrityComponent` | Player "health". `AAdminCharacter::TakeDamage` forwards to it. | Max 100; regen 4 /s after 5 s without damage; at 0 → `admin: segfault (core dumped)` → 0.4 s fade out → teleport to the dock `DisembarkPoint` (Lab 3 `AShellDock`) → SI 60 → 0.6 s fade in. Feedback: camera vignette intensity = 0.15 + 0.6 × (1 − SI/100) for 0.5 s after each hit, scene-colour tint toward Red 0.2, camera shake class (asset `CS_WD_BatonHit`). |
| `UAOS_SignalCasterComponent` | Player attack: fires a "Signal Packet" (`kill -15`). | Input `IA_Admin_Fire` (LMB) added to the character IMC; interval 0.35 s; muzzle = camera + forward 60 − up 12; reports Hearing noise (loudness 1.0, range 2 500) at the muzzle; broadcasts `FAOSAttackEvent` to `UAOS_CombatThreatSubsystem` on spawn. |
| `AAOS_SignalPacket` | Projectile. | `USphereComponent` R 8, profile `Projectile`; `UProjectileMovementComponent` speed 2 200, gravity 0; lifespan 1.6 s (35 m); on hit `ApplyPointDamage(20)`, `UAISense_Damage::ReportDamageEvent`, Hearing noise at the impact (loudness 0.6, range 1 200); Niagara `NS_SignalPacket` (Pink core, Cyan trail). |
| `UAIPerceptionStimuliSourceComponent` | Makes the Admin perceivable. | `RegisterAsSourceForSenses = {Sight, Hearing}`, `bAutoRegister = true` |

`AAdminCharacter` diff (summary):

```cpp
// AdminCharacter.h
UPROPERTY(VisibleAnywhere, Category="AOS_DK|Combat") TObjectPtr<UAOS_SuitIntegrityComponent> SuitIntegrity;
UPROPERTY(VisibleAnywhere, Category="AOS_DK|Combat") TObjectPtr<UAOS_SignalCasterComponent>  SignalCaster;
UPROPERTY(VisibleAnywhere, Category="AOS_DK|AI")     TObjectPtr<UAIPerceptionStimuliSourceComponent> StimuliSource;
UPROPERTY(EditAnywhere, Category="Input")            TObjectPtr<UInputAction> FireAction;
virtual float TakeDamage(float Damage, const FDamageEvent& Event, AController* Instigator, AActor* Causer) override;
void Fire(); // bound to FireAction Started/Triggered (hold = auto-fire at the caster interval)
```

### 3.6 C++ share audit (R1)

| Area | Est. C++ lines | Blueprint content |
|---|---|---|
| Character, controller, weapon, types, debug | 1 450 | `BP_WatchdogSentinel`, `BP_AIWeapon_IRQBaton`: class defaults only |
| Evasion component + threat subsystem | 520 | — |
| BT tasks (7), service (1), decorators (4), nav filters | 1 250 | `BT_Watchdog`, `BB_Watchdog`: node layout and key names only |
| Anim instance + 2 notify states | 230 | `ABP_Watchdog`: AnimGraph wiring only (no EventGraph nodes); montages: notify placement |
| TTL Dial | 300 | `M_WD_TTLDial` material |
| Player combat (3 classes + Admin diff) | 600 | `IA_Admin_Fire`, IMC entry |
| Obstacle trigger + nav area | 350 | `BP_AIObstacle_Degauss`: defaults only |
| **Total** | **≈ 4 700** | **0 logic nodes** |

Acceptance (§9 step 1): `cloc Source/AOS_DK/Enemies/Watchdog Source/AOS_DK/Player/Combat Source/AOS_DK/Systems/Combat Source/AOS_DK/Gameplay/Hazards` ≥ 4 000 lines. Opening every Lab 5 Blueprint shows an **empty EventGraph**, so the logic share is 100 % C++ (requirement ≥ 80 % met).

---

## 4. Controller & Perception Architecture

### 4.1 `AAOS_AIController : AAIController, IGenericTeamAgentInterface`

| Property (category `AOS_DK\|Watchdog\|AI`) | Type | Default | Purpose |
|---|---|---|---|
| `BehaviorTreeAsset` | `TObjectPtr<UBehaviorTree>` | `BT_Watchdog` | Run in `OnPossess` |
| `PerceptionComp` | `UAIPerceptionComponent` (created in ctor, `SetPerceptionComponent`) | — | Sight + Hearing + Damage |
| `SightConfig` / `HearingConfig` / `DamageConfig` | `UAISenseConfig_*` sub-objects | §4.2 | |
| `LoseTargetGrace` | float | 1.5 s | Hostile → Suspicious after LOS loss |
| `InvestigateTimeout` | float | 20 s | Suspicious → None |
| `TeamId` | `FGenericTeamId` | 7 | `watchdogd` team |
| `SightDegradeScale` | float (runtime) | 1.0 | Written by the Degauss Plate (0.5) |

Lifecycle:

1. **Constructor:** create the perception component and the three configs, `ConfigureSense` each, `SetDominantSense(UAISense_Sight::StaticClass())`, bind `OnTargetPerceptionUpdated → HandleTargetPerceptionUpdated`.
2. **`OnPossess(APawn*)`:** `UseBlackboard(BT->BlackboardAsset)`, `RunBehaviorTree(BT)`, cache `AAOS_AIEnemyCharacter* Sentinel`, write `PatrolNodeIndex = -1`, `ThreatLevel = None`.
3. **`OnUnPossess` / death:** `GetBrainComponent()->StopLogic("Dead")`, `PerceptionComp->SetSenseEnabled(…, false)` for all senses.

### 4.2 Sense configuration

| Sense | Parameter | Value | Reason |
|---|---|---|---|
| **Sight** | `SightRadius` | 2 200 | Hub open decks; ≥ the 20 m upper bound of the dodge model |
| | `LoseSightRadius` | 2 600 | 4 m hysteresis |
| | `PeripheralVisionAngleDegrees` | 70 (half-angle → 140° cone) | Visor band wraps 140° (§2.1.3) |
| | `AutoSuccessRangeFromLastSeenLocation` | 300 | Short occlusions (railings, crates) do not drop the target |
| | `PointOfViewBackwardOffset` / `NearClippingRadius` | 0 / 0 | |
| | `DetectionByAffiliation` | Enemies + Neutrals + Friendlies all true | Filtering is done in C++ (`IsHostileActor`) |
| | `MaxAge` | 4 s | |
| | Eye point | `SOCKET_Visor` via `AAOS_AIEnemyCharacter::GetActorEyesViewPoint` override | Sight originates at the visor, not the capsule centre |
| **Hearing** | `HearingRange` | 1 800 | Packet impacts and the caster's muzzle noise |
| | `MaxAge` | 3 s | |
| | Affiliation | all true | |
| **Damage** | `MaxAge` | 5 s | Being shot reveals the shooter's position |

`IsHostileActor(AActor* A)`: `A` is an `AAdminCharacter`, is controlled by a `APlayerController`, is not hidden in game, and is not attached to a Shell (the pilot is out of the Watchdog's address space). Every other stimulus is ignored. This is what keeps Daemons, Shell-1, drones and other Watchdogs out of the perception pipeline.

### 4.3 Blackboard `BB_Watchdog`

| Key | Type | Written by | Read by |
|---|---|---|---|
| `SelfActor` | Object | engine | — |
| `TargetActor` | Object (base `Actor`) | perception callback, tracking service | Engage branch, strike, chase |
| `ThreatLevel` | Enum `EAOSThreatLevel` | perception callback, tracking service | `BTD_AOS_ThreatLevel` |
| `bHasLineOfSight` | Bool | perception callback, tracking service | evasion `M_aware`, service |
| `TargetDistance` | Float | tracking service (10 Hz) | debug, strike |
| `bInWeaponReach` | Bool | tracking service | `BTD_AOS_InWeaponReach` |
| `LastKnownLocation` | Vector | perception callback (sight lost), damage sense | investigate |
| `InvestigateLocation` | Vector | hearing / damage / LOS-loss prediction | Investigate branch |
| `PatrolLocation` | Vector | `BTT_AOS_SelectPatrolPoint` | `MoveTo` |
| `PatrolNodeIndex` | Int | `BTT_AOS_SelectPatrolPoint` | survey scoring |
| `bIsEvading` | Bool | `UAOS_EvasionComponent` | `BTD_AOS_IsEvading` |
| `bInHazard` | Bool | `AAOS_AIEnemyCharacter::SetHazardClamp` | debug, BT logging |

Key names are the `AOSWatchdogBB::*` constants (§3.4). The BB asset is pure data configuration.

### 4.4 Perception callback — "sprint immediately"

```cpp
void AAOS_AIController::HandleTargetPerceptionUpdated(AActor* Actor, FAIStimulus Stimulus)
{
    if (!IsHostileActor(Actor) || !Sentinel || Sentinel->IsDead()) return;
    UBlackboardComponent* BB = GetBlackboardComponent();
    const FAISenseID Sense = Stimulus.Type;

    if (Sense == UAISense::GetSenseID<UAISense_Sight>())
    {
        if (Stimulus.WasSuccessfullySensed())
        {
            const bool bWasHostile = BB->GetValueAsEnum(AOSWatchdogBB::ThreatLevel) == (uint8)EAOSThreatLevel::Hostile;
            BB->SetValueAsObject(AOSWatchdogBB::TargetActor, Actor);
            BB->SetValueAsBool  (AOSWatchdogBB::bHasLineOfSight, true);
            BB->SetValueAsEnum  (AOSWatchdogBB::ThreatLevel, (uint8)EAOSThreatLevel::Hostile);
            // R3a: switch gait in the SAME frame the stimulus arrives, not on the next BT tick.
            Sentinel->SetLocomotionMode(EAOSLocomotionMode::Sprint);
            SetFocus(Actor, EAIFocusPriority::Gameplay);
            if (!bWasHostile)
            {
                Sentinel->PlaySpotReaction();          // visor flare CPD 7 → 1, decays 0.4 s
                AOS_WD_LOG(Sentinel, TEXT("target acquired: admin (LOS %.1f m) -> SPRINT"),
                           FVector::Dist(Actor->GetActorLocation(), Sentinel->GetActorLocation()) / 100.f);
            }
        }
        else
        {
            BB->SetValueAsBool  (AOSWatchdogBB::bHasLineOfSight, false);
            BB->SetValueAsVector(AOSWatchdogBB::LastKnownLocation, Stimulus.StimulusLocation);
            LostSightTime = GetWorld()->GetTimeSeconds();   // service downgrades after LoseTargetGrace
        }
    }
    else if (Sense == UAISense::GetSenseID<UAISense_Hearing>() || Sense == UAISense::GetSenseID<UAISense_Damage>())
    {
        if (BB->GetValueAsEnum(AOSWatchdogBB::ThreatLevel) != (uint8)EAOSThreatLevel::Hostile)
        {
            BB->SetValueAsVector(AOSWatchdogBB::InvestigateLocation, Stimulus.StimulusLocation);
            BB->SetValueAsEnum  (AOSWatchdogBB::ThreatLevel, (uint8)EAOSThreatLevel::Suspicious);
            Sentinel->SetLocomotionMode(EAOSLocomotionMode::Investigate);
        }
        if (Sense == UAISense::GetSenseID<UAISense_Damage>()) SetFocalPoint(Stimulus.StimulusLocation);
    }
}
```

The BT reacts on the same frame through observer aborts: `BTD_AOS_ThreatLevel` observes `ThreatLevel` with *Abort Lower Priority*, so the Patrol branch (including an in-progress Survey) is cancelled immediately.

**Acceptance:** `MaxWalkSpeed` reaches the sprint value within ≤ 0.20 s after the Admin enters the sight cone with clear LOS. The latency is the sight sense's own query budget; the gait change itself adds 0 frames.

### 4.5 Sense degradation (used by the obstacle)

```cpp
void AAOS_AIController::SetSightDegradation(float RadiusScale, float HalfAngleDeg)
{
    SightConfig->SightRadius                  = BaseSightRadius * RadiusScale;
    SightConfig->LoseSightRadius              = BaseLoseSightRadius * RadiusScale;
    SightConfig->PeripheralVisionAngleDegrees = HalfAngleDeg;
    PerceptionComp->ConfigureSense(*SightConfig);           // re-registers the listener
    PerceptionComp->RequestStimuliListenerUpdate();
}
```

> **Verify in 5.7.4:** that calling `ConfigureSense` after `BeginPlay` updates the sight listener in place. If it does not, keep the config constant and apply the degradation in `IsHostileActor` instead: reject sight stimuli farther than `SightRadius × RadiusScale` or outside the narrowed cone.

### 4.6 `AAOS_AIEnemyCharacter : ACharacter, IAOS_HazardReceiver, IAOS_ThreatListener`

| Group | Property / function | Default / behaviour |
|---|---|---|
| Construction | Capsule R 40 / HH 104, profile `Pawn`; mesh scale 1.14, rel. (0, 0, −104), yaw −90, profile `CharacterMesh`; `AIControllerClass = AAOS_AIController`; `AutoPossessAI = PlacedInWorldOrSpawned` | |
| Movement | `bOrientRotationToMovement = true`, `RotationRate = (0, 540, 0)`, `bUseControllerRotationYaw = false`, `MaxAcceleration` 1 400 (2 000 in Sprint), `BrakingDecelerationWalking` 2 000, `NavAgentProps.AgentRadius` 42 | |
| Locomotion table | `WalkSpeed` 160, `InvestigateSpeed` 300, `SprintSpeed` 520, `CombatSpeed` 140 | Sprint auto-scales: `clamp(0.92 × Admin.MaxWalkSpeed, 420, 640)` at the first acquisition, so a fleeing Admin can always open distance (fair chase) |
| `SetLocomotionMode(Mode)` | Writes `MaxWalkSpeed = Base(Mode) × HazardSpeedScale`; in `Combat` it switches to `bUseControllerDesiredRotation = true` (face the focus) | Logs mode changes at `Verbose` |
| Health | `MaxHealth` 100, `Health` | `TakeDamage`: subtract, CPD 5 flash, TTL Dial update, `ReportDamageEvent` handled by the packet; ≤ 0 → `Die(HitDirection)` |
| Weapon | `WeaponClass` (`BP_AIWeapon_IRQBaton`), `WeaponSocket = SOCKET_Weapon_R` | Spawned in `BeginPlay`, `AttachToComponent(GetMesh(), SnapToTargetNotIncludingScale, WeaponSocket)` |
| Patrol | `TArray<TObjectPtr<AActor>> PatrolNodes` (level `ATargetPoint`s), `HomeRadius` 1 500 | No nodes → 8 random reachable points around the spawn |
| Hazard | `HazardSpeedScale`, `HazardDodgeScale`, `ActiveHazards` (TSet) | §8.4 |
| Death | `Die()`: stop BT, capsule `NoCollision`, `AM_WD_Death_*` by hit direction (front/back/left/right from the dot products), weapon detach + `SetSimulatePhysics(true)` with profile `PhysicsActor`, TTL Dial core dump, log `watchdogd[PID]: terminated (SIGKILL)`, `SetLifeSpan(8)` | |
| Water safety | Tick at 2 Hz: if Z < WaterSurfaceZ − 50 (knocked off a pier), teleport to the nearest patrol node and log `fell off deck -> recovered` | Matches the Hub's no-handrail edges |
| Eye point | `GetActorEyesViewPoint` → `SOCKET_Visor` location, controller rotation | Sight origin |
| PID | Static counter from 4 700 | Log prefix |

---

## 5. Behavior Tree & C++ Nodes Specification

### 5.1 `BT_Watchdog` layout

Every node below is a custom C++ class, except `MoveTo`, which is the engine's C++ `UBTTask_MoveTo` with a custom C++ `FilterClass`.

```
ROOT  (Blackboard: BB_Watchdog)
└─ Selector  "WD_Root"
   │  Service: BTS_AOS_TargetTracking  (Interval 0.10 s, RandomDeviation 0.02)
   │
   ├─ [1] Sequence "Evade"
   │     Decorator: BTD_AOS_IsEvading         key bIsEvading == true      Abort: Lower Priority
   │     └─ BTT_AOS_HoldWhileEvading
   │
   ├─ [2] Sequence "Engage"
   │     Decorator: BTD_AOS_ThreatLevel        ThreatLevel >= Hostile      Abort: Both
   │     ├─ BTT_AOS_SetLocomotion  (Sprint)
   │     └─ Selector "Strike or Chase"
   │         ├─ Sequence "Strike"
   │         │     Decorator: BTD_AOS_InWeaponReach    key bInWeaponReach   Abort: Both
   │         │     Decorator: BTD_AOS_StrikeCooldown   1.2 s after the last strike ended
   │         │     ├─ BTT_AOS_SetLocomotion (Combat)
   │         │     └─ BTT_AOS_MeleeStrike
   │         └─ BTT_AOS_ChaseTarget   (UAOS_NavFilter_Chase, acceptance 110)
   │
   ├─ [3] Sequence "Investigate"
   │     Decorator: BTD_AOS_ThreatLevel        ThreatLevel >= Suspicious   Abort: Lower Priority
   │     ├─ BTT_AOS_SetLocomotion  (Investigate)
   │     ├─ MoveTo  InvestigateLocation  (UAOS_NavFilter_Patrol, acceptance 80, allow partial)
   │     ├─ BTT_AOS_SurveyArea     (Mode = Investigate: 7 headings, ±120°)
   │     └─ BTT_AOS_ClearInvestigation
   │
   └─ [4] Sequence "Patrol"
         ├─ BTT_AOS_SetLocomotion  (Walk)
         ├─ BTT_AOS_SelectPatrolPoint
         ├─ MoveTo  PatrolLocation  (UAOS_NavFilter_Patrol, acceptance 60)
         └─ BTT_AOS_SurveyArea     (Mode = Patrol: 5 headings, ±80°)
```

Priority logic: Evade pre-empts everything (the dash must not fight a `MoveTo`). Engage pre-empts Investigate and Patrol the moment `ThreatLevel` becomes Hostile. A Survey in progress is aborted by the observer abort, which is what makes the "stop and look" a real search state rather than a blocking animation.

### 5.2 Decorators

| Class | Base | Condition | Notes |
|---|---|---|---|
| `BTD_AOS_ThreatLevel` | `UBTDecorator_BlackboardBase` (key filtered to Enum) | `BB[ThreatLevel] >= MinLevel` | `MinLevel` is an editable `EAOSThreatLevel`; observer aborts come from the base class's key observer |
| `BTD_AOS_InWeaponReach` | `UBTDecorator_BlackboardBase` (Bool) | `bInWeaponReach` **and** a live re-check in `CalculateRawConditionValue` (distance and facing, §5.6), so a stale BB value cannot start a strike | |
| `BTD_AOS_IsEvading` | `UBTDecorator_BlackboardBase` (Bool) | `bIsEvading == true` | |
| `BTD_AOS_StrikeCooldown` | `UBTDecorator` | `Now − Sentinel->LastStrikeEndTime >= Cooldown` | No BB key; `Cooldown` 1.2 s |

### 5.3 Service — `BTS_AOS_TargetTracking` (10 Hz)

Per tick:

1. Resolve `TargetActor`. If null, write `bInWeaponReach = false` and return.
2. `TargetDistance = |T − B|` (3D, cm).
3. **Reach:** `d_h = |T.xy − B.xy| − R_target`, `Δz = |T.z − B.z|`, `facing = angle(Forward.xy, (T − B).xy)`. `bInWeaponReach = d_h ≤ StrikeRange (125) && Δz ≤ 110 && facing ≤ 35°`.
4. **LOS downgrade:** if `!bHasLineOfSight && Now − LostSightTime > LoseTargetGrace (1.5 s)` → `ThreatLevel = Suspicious`, `InvestigateLocation = ProjectToNav(LKL + LastSeenVelocity × 0.8 s)` (predict where the Admin went), `TargetActor = null`, `ClearFocus`, log `lost target -> investigate`.
5. **Suspicion decay:** if `ThreatLevel == Suspicious && Now − SuspiciousSince > InvestigateTimeout (20 s)` → `None`.
6. Push the current `EAOSWatchdogPhase` to the TTL Dial and the evasion component.
7. Debug draw if `aos.ai.Debug ≥ 1`: sight cone, reach ring, LKL marker.

### 5.4 `BTT_AOS_SelectPatrolPoint` — optimal path choice

The task chooses the next node by **coverage staleness against path cost**. It runs instantly (no latent state).

For each candidate node *n* (every `PatrolNodes` entry except the current one):

```
T_check(n)  = max( T_visit(n),  T_seen(n) − 10 s )          // seeing a node counts 10 s less than visiting it
Staleness(n)= clamp( (Now − T_check(n)) / H , 0, 1 )         // H = StaleHorizon = 30 s
C(n)        = NavPath(B → n, UAOS_NavFilter_Patrol).GetCost() // includes the Degauss area cost
Cnorm(n)    = C(n) / max_k C(k)
Score(n)    = 1.00·Staleness(n) − 0.35·Cnorm(n) + 0.05·Jitter(n)
              Jitter(n) = FRandomStream(PID * 131 + VisitCount).FRand()   (deterministic per bot)
Unreachable / partial path  →  Score = −∞
```

Pick `argmax Score`. Write `PatrolLocation` (node projected onto the NavMesh, extent (50, 50, 120)) and `PatrolNodeIndex`. Log `patrol -> node WD_Node_02 (score 0.81, stale 0.93, cost 1240)`.

**Effect:** the bot goes where it has not looked recently and prefers short, hazard-free routes. Because the Degauss NavArea cost is part of `C(n)`, patrols route around the plate unless it is the only way. That is the "survey to choose the optimal path" behaviour asked for in Task 2.1.

`T_visit` and `T_seen` live in a `TArray<FAOSPatrolNodeMemory>` on the character (not in the BB), indexed like `PatrolNodes`.

### 5.5 `BTT_AOS_SurveyArea` — stop and look around (latent)

`bCreateNodeInstance = true`, `bNotifyTick = true`.

| Parameter | Patrol mode | Investigate mode |
|---|---|---|
| Headings (relative to the arrival yaw) | 5: −80°, −40°, 0°, +40°, +80° (order shuffled per bot by seed) | 7: −120°…+120° step 40° |
| Turn rate | 150 °/s (`RInterpConstantTo` on the controller's control rotation; the pawn faces it via `bUseControllerDesiredRotation`) | 220 °/s |
| Hold per heading | 0.45 s (+ 0–0.15 s seeded jitter) | 0.35 s |
| Head sweep (anim) | `HeadSurveyYaw` oscillates ±30° at 1.2 Hz on the anim instance | ±40° at 1.6 Hz |
| Visor | CPD SignalMode 2 (scanner chase), Cyan | Yellow |
| Total duration | ≈ 3.2 s | ≈ 3.6 s |

At each hold the task performs a **coverage scan**. For every patrol node within 1 800 cm and inside a ±35° cone around the current heading, it line-traces (Visibility) from `SOCKET_Visor` to the node + 120 cm. On a clear trace it sets `T_seen(n) = Now`. These updates feed the next `SelectPatrolPoint`, so what the bot *saw* during the stop changes where it goes next.

On finish: restore `bOrientRotationToMovement`, write `T_visit(current) = Now`, log `survey: 5 headings, 2 nodes refreshed`. `OnTaskFinished` with `Aborted` (the threat abort) restores rotation flags immediately.

### 5.6 `BTT_AOS_MeleeStrike` + weapon trace (Task 2.2)

Latent task, `bCreateNodeInstance = true`.

| Step | Time (montage-relative) | What happens |
|---|---|---|
| Start | 0.00 | Pick `AM_WD_Strike_A` or `_B` (alternating). `SetFocus(Target)`. Phase = `StrikeWindup`. |
| Telegraph | 0.00 – 0.35 | `UAOS_ANS_StrikeTelegraph`: weapon accent Pink → Red, intensity 2 → 8; coil emissive 0.5 → 3; visor flare 1; `NS_WD_BatonArc` between `SOCKET_FX_Arc_L/R`. Evasion `M_state = 0.4`. |
| Active | 0.35 – 0.50 | `UAOS_ANS_WeaponTrace` → `AAOS_AIWeapon::BeginSwing()`: every tick, `SweepMultiByChannel` (Pawn channel) with a sphere R 10 from the previous to the current `SOCKET_Trace_Start → SOCKET_Tip` segment (swept volume, no tunnelling). First `AAdminCharacter` hit → `ApplyPointDamage(StrikeDamage = 6)`, `LaunchCharacter(dir × 250 + Z 80)`, `NS_WD_BatonImpact`, log `strike: hit admin 6`. **One hit per swing.** |
| Recover | 0.50 – 1.05 | `EndSwing()`. Phase = `StrikeRecover`, evasion `M_state = 0.6`. |
| End | montage end / blend-out | `LastStrikeEndTime = Now` → `Succeeded`. Aborted → `Montage_Stop(0.15)` + `EndSwing()` → `Aborted`. |

Montage mapping (asset configuration only): `AM_WD_Strike_A` ← `MM_Attack_01`, `AM_WD_Strike_B` ← `MM_Attack_02`, slot `DefaultSlot`, root motion off. Adjust **Rate Scale** so the contact frame lands at 0.35 s, then place the two notify states on the timeline.

Tuning: `StrikeRange` 125, `StrikeDamage` 6 (Admin SI 100 → 17 hits; "light damage"), `StrikeKnockback` 250, `StrikeCooldown` 1.2 s.

### 5.7 Remaining tasks

| Task | Type | Behaviour |
|---|---|---|
| `BTT_AOS_SetLocomotion` | Instant | Editable `EAOSLocomotionMode Mode` → `Sentinel->SetLocomotionMode(Mode)`; Walk/Investigate also `ClearFocus(Gameplay)` |
| `BTT_AOS_ChaseTarget` | Latent | `MoveToActor(Target, 110, true, true, false, UAOS_NavFilter_Chase::StaticClass(), true)`; re-issues the move when the target moves > 150 cm from the last goal (0.25 s check); `Succeeded` when `bInWeaponReach`; `Failed` when the path is invalid for > 1 s (→ BT re-evaluates; the service will downgrade to Investigate) |
| `BTT_AOS_HoldWhileEvading` | Latent | `StopMovement()`; finishes `Succeeded` when `bIsEvading` becomes false (max 1.0 s safety timeout) |
| `BTT_AOS_ClearInvestigation` | Instant | `ThreatLevel = None`, clear `InvestigateLocation`, log `investigation closed` |

### 5.8 Navigation filters

| Class | Area override | Effect |
|---|---|---|
| `UAOS_NavFilter_Patrol` | none (uses `UAOS_NavArea_Degauss` defaults: travel cost 6, entering cost 400) | Calm patrols avoid the plate |
| `UAOS_NavFilter_Chase` | `UAOS_NavArea_Degauss`: `bOverrideTravelCost = true, TravelCostOverride = 1`; `bOverrideEnteringCost = true, EnteringCostOverride = 0` | An aggressive chase takes the shortest line, **through** the plate. That makes it a trap the player can lure the bot into (§8). |

### 5.9 Animation — `UAOS_WatchdogAnimInstance` + `ABP_Watchdog`

C++ `NativeUpdateAnimation` computes `GroundSpeed`, `bIsSprinting`, `bIsClamped`, `LeanYaw` (yaw-rate × 0.05, clamped ±12°) and `HeadSurveyYaw` (from the survey task). The `ABP_Watchdog` AnimGraph is wiring only:

```
BS_Idle_Walk_Run (Speed = GroundSpeed / 1.14)        // mesh is scaled; feed unscaled speed
 → Transform (Modify) Bone  "head"   Rotation Yaw += HeadSurveyYaw   (Add to Existing, Component Space)
 → Transform (Modify) Bone  "spine_03" Roll += LeanYaw
 → Slot 'DefaultSlot'
 → Output Pose
```

The EventGraph stays empty.

---

## 6. Mathematical Evasion Model (Task 2.3)

### 6.1 Definitions

| Symbol | Meaning | Unit |
|---|---|---|
| **O** | Attack origin: the Signal Packet muzzle at spawn | cm (world) |
| **û** | Unit attack direction | — |
| **B** | Sentinel capsule centre at the moment of the attack | cm |
| **D** | Attack distance `D = ‖B − O‖` | cm |
| s | Along-track distance `s = (B − O)·û` | cm |
| d⊥ | Miss distance (closest approach) `d⊥ = ‖(B − O) − s·û‖` | cm |
| v_p | Packet speed (2 200) | cm/s |
| τ | Time to impact `τ = s / v_p` | s |

### 6.2 Event pipeline

1. `UAOS_SignalCasterComponent::Fire` spawns the packet and calls `UAOS_CombatThreatSubsystem::BroadcastAttack(FAOSAttackEvent)`.
2. The subsystem iterates its registered `IAOS_ThreatListener`s (Watchdogs register in `BeginPlay`, ≤ 8 actors, O(n)).
3. **Threat filter:** an attack concerns a bot only if `s > 0` and `d⊥ ≤ R_threat`. `R_threat = R_capsule + r_packet + 27 = 40 + 8 + 27 = 75 cm` (the packet would hit or graze).
4. `UAOS_EvasionComponent::EvaluateAttack(Event)` computes `P_dodge`, rolls once, and executes or ignores. **One roll per packet.** A failed roll is final for that packet.

### 6.3 Base law — dodge chance proportional to distance

```
            ⎧ 0                                            if τ < t_gate                 (physically impossible)
P_base(D) = ⎨ P_min                                        if D ≤ D_pb                   (point-blank)
            ⎪ P_min + k · (D − D_pb),   k = (P_max − P_min)/(D_far − D_pb)   if D_pb < D < D_far
            ⎩ P_max                                        if D ≥ D_far
```

| Constant | Value | Rationale |
|---|---|---|
| `D_pb` | 250 cm | Within one baton reach + a step; the Admin is "in its face" |
| `D_far` | 2 000 cm | = 0.9 × sight radius; beyond this the packet flies ≥ 0.9 s |
| `P_min` | 0.05 | Point-blank shots almost always land |
| `P_max` | 0.85 | A long shot is never a guaranteed miss |
| `k` | 0.8 / 1 750 = **4.571 × 10⁻⁴ cm⁻¹** (4.57 % per metre) | Constant slope: P is a linear, proportional function of D on [D_pb, D_far] |
| `t_gate` | 0.08 s → s < 176 cm | Below the servo reaction time nothing can dodge |

**Reference values** (`P_base`):

| D (m) | 2.0 | 2.5 | 5 | 7.5 | 10 | 12.5 | 15 | 17.5 | 20 | 25 |
|---|---|---|---|---|---|---|---|---|---|---|
| P_base | 0.05* | 0.050 | 0.164 | 0.279 | 0.393 | 0.507 | 0.621 | 0.736 | 0.850 | 0.850 |

\* = 0 if the bot is less than 1.76 m down-range (τ < t_gate).

### 6.4 Contextual modifiers

```
P_dodge = clamp( P_base(D) · M_aware · M_state · M_fatigue · M_hazard , 0 , P_max )
```

| Modifier | Values | Meaning |
|---|---|---|
| `M_aware` | 1.0 if `bHasLineOfSight` to the instigator; 0.35 if the instigator was heard / damaged it within 2 s; **0** if unaware | It cannot dodge what it never perceived (shots in the back of a patrolling bot always land) |
| `M_state` | Patrol, Survey, Investigate, Chase: 1.0 · StrikeWindup: 0.4 · StrikeActive: 0.0 · StrikeRecover: 0.6 · Evading: 0 · Dead: 0 | Committed attacks are the punish window |
| `M_fatigue` | `φⁿ`, φ = 0.6, n = dodges executed in the last W = 4 s | Discourages dodge chains |
| `M_hazard` | 0.25 while inside an `AAOS_AIObstacleTrigger` (ballast clamped), else 1 | §8 synergy |
| Cooldown | No roll at all for 1.2 s after a dodge starts | Hard rate limit |

Worked example — sustained fire at 15 m on a chasing, aware bot: dodge #1 at P = 0.621; the cooldown blocks rolls for the next 3 packets (0.35 s interval); then P = 0.621 × 0.6 = 0.373; then 0.224. The 5 hits needed for a kill cost ≈ 5 packets point-blank and ≈ 6–7 packets at 15 m under sustained fire (cooldown and fatigue cap the dodges). Single, spaced shots at 15 m, where every roll is fresh, cost `5 / (1 − 0.621)` ≈ 13 packets. The player is rewarded for closing distance, and closing distance exposes them to the baton. That is the intended risk/reward.

### 6.5 Roll (deterministic, testable)

```cpp
const int32 Seed = OwnerPID * 7919 + Event.Sequence;  // reproducible per bot and per shot
FRandomStream Stream(Seed);
const float U = Stream.FRand();                        // U ~ U[0,1)
const bool bDodge = U < P_dodge;
AOS_WD_LOG(Owner, TEXT("evade: D=%.1fm P=%.2f u=%.2f -> %s"), D/100.f, P_dodge, U, bDodge ? TEXT("DODGE") : TEXT("hold"));
```

CVar override for testing: `aos.ai.ForceDodge` = −1 (model), 0 (never), 1 (always, still subject to the side-clearance check).

### 6.6 Dodge execution — lateral dash

1. **Side:** `ŝ₀ = normalize(û × Ẑ)`. `side = sign( ((B − O) − s·û) · ŝ₀ )`: move *away* from the packet line. If |offset| < 5 cm, choose the side with nav clearance; a tie is broken by the seeded stream.
2. **Target:** `G = ProjectPointToNavigation(B + side·ŝ₀·L_d)`, `L_d = 280 cm`, extent (50, 50, 120). Validate with a capsule sweep from B to G (WorldStatic + WorldDynamic). If blocked, try the other side. If both are blocked: no dash, log `evade: blocked`; the roll is consumed and the packet may hit.
3. **Motion:** `FRootMotionSource_MoveToForce` (StartLocation B, TargetLocation G, Duration **0.38 s**, `bRestrictSpeedToExpected = true`, `FinishVelocityParams.Mode = SetVelocity`, `SetVelocity = 0`) applied through `GetCharacterMovement()->ApplyRootMotionSource`. Average speed 737 cm/s, peak at mid-dash.
4. **Visual:** `AM_WD_Dodge_L` / `AM_WD_Dodge_R` (from `MF_Unarmed_Jog_Left/Right`, Rate Scale 1.8, blend in 0.05 / out 0.12, root motion off) + `NS_WD_DodgeThrust` from `SOCKET_FX_Thruster_L/R` (the side opposite the dash fires).
5. **Packet negation:** on a successful roll the component calls `Packet->CollisionSphere->IgnoreActorWhenMoving(Owner, true)`. The rolled outcome is therefore exactly what happens, even when the projectile's path still grazes the dashed-to position (an honest and testable model).
6. **State:** `bIsEvading = true` (BB) for 0.38 s → BT branch [1] pre-empts movement; Phase = `Evading`; TTL inner arc empties and refills over the 1.2 s cooldown (§7).

### 6.7 Verification hooks

| Command | Output |
|---|---|
| `aos.ai.Debug 1` | Above each bot: `D 12.4 m · P 0.53 · u 0.21 · DODGE R`; the packet line and the d⊥ segment are drawn for 1 s |
| `aos.ai.DodgeMonteCarlo 10000` | For D = 2.5 … 20 m in 2.5 m steps, runs N seeded rolls of the pure base law and prints empirical vs analytic P. Pass if every \|Δ\| ≤ 3σ, σ = √(P(1−P)/N) ≤ 0.005 |
| `aos.ai.DodgeStats` | Per bot: attacks evaluated, dodges, blocked dodges, mean D of dodges vs of hits |

---

## 7. Distinct 3D Health Bar UI — the "TTL Dial"

### 7.1 Why it is different (R2b)

| Aspect | Lab 3 Daemon gauge (`UEnemyHealthBarWidget`) | Cockpit HUD (`FAOSHudPainter`) | **Lab 5 TTL Dial** (`UAOS_TTLDialComponent`) |
|---|---|---|---|
| Technology | UMG `UUserWidget` in a `UWidgetComponent` | C++ Slate vector painter | **C++ procedural 3D mesh** (`UProceduralMeshComponent`) + 2 `UTextRenderComponent`s; no UMG, no Slate |
| Space | Screen space, constant pixel size | Screen overlay | **World space**, constant world size (34 cm), lit by depth |
| Shape | Thin horizontal strip, 10 divisions | Concentric arcs, honeycomb | **Vertical circular dial of 16 extruded cells** (2.5 cm deep) + inner arc |
| Occlusion | Trace at 5 Hz, hidden when occluded | Never occluded | **Depth-tested**: real geometry hides it naturally |
| Colour encodes | HP (Green → Yellow → Orange → Red gradient) | Energy level | **Alert state** (Cyan / Yellow / Orange / Purple); HP is encoded by the *number* of lit cells |
| Extra function | Damage "ghost", attack chevrons | — | **Evasion readiness arc** (shows the dodge cooldown the player can exploit), spin rate = aggression |
| Audience | Shell pilot only | Shell pilot | On-foot Admin |
| Metaphor | Process HP | Battery | **The watchdog's own countdown register (time-to-live)** |

### 7.2 Geometry (built once in C++ in `OnRegister`)

All values in-game cm, in the dial's local frame (+X toward the viewer, +Z up, YZ = dial plane).

| Element | Construction | Dimensions |
|---|---|---|
| HP cells (×16) | Annular sectors, 22.5° pitch with a 2.0° gap (20.5° each), extruded along X, 4 arc subdivisions per cell, front and back caps + side walls | R_in 13.0, R_out 17.0, depth 2.5 |
| Bezel ring | Thin dark ring behind the cells (constant colour Background #282A36) | R 12.4 – 17.6, depth 0.8, offset X −1.6 |
| Evasion arc | 48-segment flat annulus, filled clockwise from 12 o'clock by `Readiness ∈ [0,1]` | R 9.5 – 10.5, depth 1.0 |
| HP number | `UTextRenderComponent`, centred, text = integer HP | World size 7.0, SpaceMono Bold font material |
| Process label | `UTextRenderComponent` under the dial | `wd:4701`, world size 3.2, offset Z −21 |

Cells are ordered **clockwise from 12 o'clock** and extinguish clockwise, like a countdown clock running out. Lit cells: `ceil(16 · Health / MaxHealth)`.

Vertex colours carry everything. Updates use `UpdateMeshSection_LinearColor` only when a value changes (≤ 30 Hz while an animation runs, otherwise event-driven). Triangle count ≈ 1 500.

Material `M_WD_TTLDial`: Unlit, Opaque, Emissive = VertexColor.rgb × `Intensity` (scalar, default 6) × (1 + 2 × VertexColor.a), where alpha marks "flashing" cells. Two-sided off, depth test on, casts no shadow, `bReceivesDecals = false`, Translucency Sort irrelevant.

### 7.3 State colour table

| Phase / condition | Lit cell colour | Dark cell | Spin of the lit pattern (chase highlight) |
|---|---|---|---|
| Patrol / Survey | Cyan #8BE9FD, intensity 4 | Background × 0.08 | 30 °/s |
| Investigate (Suspicious) | Yellow #F1FA8C, intensity 5 | same | 60 °/s |
| Chase / Strike (Hostile) | Orange #FFB86C, intensity 6 | same | 120 °/s |
| HP ≤ 25 % (any phase) | Red #FF5555, SignalMode error flicker 7 Hz | same | 180 °/s |
| Clamped by the Degauss Plate | Purple #BD93F9, intensity 6 | same | 0 (frozen: "bus fault") |
| Evasion arc ready | Purple #BD93F9 | — | — |
| Evasion arc recharging | Comment-Blue (0.1221, 0.1683, 0.3712), fills over the 1.2 s cooldown | — | — |
| Lost cell (hit) | Foreground #F8F8F2 flash 0.15 s → fades to dark over 0.40 s (vertex alpha 1 → 0) | — | — |

"Spin" is a moving brightness highlight (one cell at +60 % intensity travelling around the lit cells), not a rotation of the mesh. The digits stay upright.

### 7.4 Placement and orientation

1. Attach to `SOCKET_Head_UI` with `SetUsingAbsoluteRotation(true)` and `SetUsingAbsoluteScale(true)`, so the 1.14 mesh scale and head roll do not affect the dial.
2. Position follows the socket through a critically damped spring (ω = 12 rad/s), so the head bob in sprint does not jitter the dial.
3. Each visible frame: yaw-and-pitch billboard toward the **local player camera** (`PlayerCameraManager->GetCameraLocation()`), pitch clamped to ±35°.

### 7.5 Visibility rules

| Rule | Value |
|---|---|
| Max distance | 3 000 cm (fades out between 2 600 and 3 000 via the `Intensity` scalar) |
| Shown when | `ThreatLevel ≥ Suspicious` **or** Health < Max **or** the Admin looks within 25° of the bot (dot test) |
| Hidden when | The local player is piloting Shell-1 (the Watchdog is outside the pilot's address space) |
| Ticking | Component tick enabled only while shown, 30 Hz (`SetComponentTickInterval(1/30)`) |

### 7.6 Death — "core dump"

At HP 0: all 16 cells flash Foreground, then shatter outward. Each cell is detached as a short-lived procedural section moving radially at 150 cm/s with gravity, 0.6 s. Simultaneously `NS_WD_CoreDump` (a burst of 200 hex-glyph sprites, Pink → Purple) plays from `SOCKET_FX_Core`, the label text switches to `SIGKILL`, and the component is destroyed after 1.0 s.

---

## 8. Environmental Obstacle Trigger — `AAOS_AIObstacleTrigger` ("Degauss Plate")

### 8.1 Concept

The Moonpool crews demagnetise drones and hull plating on **degaussing deck plates** before every dive, so magnetised hardware does not upset Shell-1's compass and drone formation sensors. The Watchdog frames anchor themselves with **ferromagnetic ballast boots**. When a Sentinel steps onto an energised plate, its boots clamp to the deck and the coil field induces static in its visor optics. The Admin's composite suit is non-ferrous and unaffected.

The obstacle hinders **only the NPC** (Task 3): only actors implementing `IAOS_HazardReceiver` react to it.

### 8.2 Components

| Component | Class | Settings |
|---|---|---|
| `TriggerVolume` (root) | `UBoxComponent` | Extent 300 × 200 × 120 (6 × 4 m plate, 2.4 m tall), profile `AOS_AIHazard`, `bGenerateOverlapEvents = true` |
| `NavModifier` | `UNavModifierComponent` | `AreaClass = UAOS_NavArea_Degauss`; failsafe extent = box extent |
| `PlateMeshes` | `UInstancedStaticMeshComponent` | `SM_Hazard_DegaussTile` tiled 3 × 2 (200 × 200 each), NoCollision (the deck below carries collision) |
| `FieldFX` | `UNiagaraComponent` | `NS_Degauss_Field`: low Purple arcs on the plate; `User.Intensity` 0.3 idle → 1.0 while a receiver is inside |
| `FieldAudio` | `UAudioComponent` | Transformer hum; pitch 1.0 → 1.25 while clamping |
| `Terminal` (optional) | `UTerminalDeviceComponent` | DeviceID `/dev/degauss_00`; VirtualFiles `state` (on/off), `duty` (continuous/pulsed), `clamped` (count). Lets the existing terminal toggle the plate. |

`UAOS_NavArea_Degauss : UNavArea`: `DefaultCost = 6.0`, `FixedAreaEnteringCost = 400.0`, `DrawColor = Purple`.

### 8.3 Parameters (`AOS_DK|Hazard|Degauss`)

| Property | Default | Meaning |
|---|---|---|
| `bActive` | true | Master switch (terminal writes it) |
| `DutyMode` | Continuous | or `Pulsed`: `OnTime` 4 s / `OffTime` 2 s |
| `SpeedScale` | 0.35 | Multiplies `MaxWalkSpeed`; Sprint is impossible inside (520 → 182 cm/s, below the Admin's walk) |
| `SightRadiusScale` / `SightHalfAngle` | 0.5 / 35° | Visor static: sight 2 200 → 1 100, cone 140° → 70° |
| `DodgeScale` | 0.25 | Becomes `M_hazard` in the evasion model |
| `ReleaseRamp` | 0.6 s | Effects fade out after leaving the plate |
| `ClampRampIn` | 0.15 s | Effects fade in on entry (a visible "stomp") |

### 8.4 Behaviour (C++)

```cpp
void AAOS_AIObstacleTrigger::OnOverlapBegin(UPrimitiveComponent*, AActor* Other, ...)
{
    if (!bActive || !Other->Implements<UAOS_HazardReceiver>()) return;   // Admin is ignored
    Receivers.Add(Other);
    IAOS_HazardReceiver::Execute_EnterHazard(Other, this, MakeHazardParams());
    FieldFX->SetFloatParameter(TEXT("User.Intensity"), 1.f);
}
```

The receiver side (`AAOS_AIEnemyCharacter::EnterHazard / ExitHazard`):

| Effect | Implementation |
|---|---|
| Movement clamp | `ActiveHazards.Add(Source)`; `HazardSpeedScale = min over active hazards` (min, not product, so overlapping plates do not compound to zero), ramped 0.15 s in / 0.6 s out; reapplied through `SetLocomotionMode(CurrentMode)` |
| Visor static | `AIController->SetSightDegradation(0.5, 35°)` (§4.5); restored on the last exit |
| Dodge suppression | `Evasion->SetHazardScale(0.25)` |
| Visual | CPD 6: MagPlates Purple intensity 6; TTL Dial Purple and frozen; `NS_Degauss_BootSparks` on `SOCKET_FX_Boot_L/R`; `bIsClamped` → anim lean −5° (heavy steps) |
| Blackboard | `bInHazard = true` |
| Log | `watchdogd[4701]: EMI fault - ballast clamped (plate /dev/degauss_00)` and on exit `ballast released` |

Toggling `bActive` off while receivers are inside calls `ExitHazard` on all of them. `NavModifier->SetAreaClass(bActive ? UAOS_NavArea_Degauss::StaticClass() : UNavArea_Default::StaticClass())` updates the NavMesh (requires `DynamicModifiersOnly`, §3.1).

### 8.5 Tactical role

- **Patrol avoids it:** the Patrol filter pays travel cost 6 plus an entering cost of 400, so the survey scoring (§5.4) prefers routes around the plate.
- **Chase ignores it:** the Chase filter overrides the cost to 1, so a hunting Sentinel runs straight across. The player can retreat over the plate: the pursuer drops to 182 cm/s, sees half as far, and its dodge chance falls to a quarter (at 15 m: 0.621 → 0.155).
- This produces the intended loop: *get spotted → retreat across the plate → shoot the clamped Sentinel from range*.

### 8.6 3D asset — `SM_Hazard_DegaussTile` (small extra for Sonnet)

| Item | Spec |
|---|---|
| Size | 200 × 200 × 6 cm, pivot at the top-centre, Z = 0 at the walking surface |
| Detail | Steel frame 12 cm wide; inner field of 4 × 4 square coil pads (40 × 40, 2 cm chamfered), each with a 4-turn copper spiral groove 0.6 cm deep; hazard chevrons on the frame |
| Slots | `MS_Steel` → `MI_Deck_SteelPlate_Rust`; `MS_Coil` → `MI_WPN_PowerCoil`; `MS_Hazard` → `MI_HazardStripe`; `MS_Glow` → emissive Purple, CPD (Spatial Bible §3.0.3) |
| Collision | None on the tile (it sits on existing deck collision); if a tile is placed standalone, one `UBX_` 200 × 200 × 6 |
| Budget | ≤ 1 200 triangles, Nanite on |

---

## 9. Step-by-Step PIE Acceptance Checklist

### 9.1 Level setup in `Lvl_FirstPerson` (do once)

1. Place a `NavMeshBoundsVolume` covering the walkable pier decks (Floor1–Floor3 around the dock and `LARS_DockArm`). Press **P** to show navigation: green must cover the decks and stop at the edges; no green on the water.
2. Place **5 `ATargetPoint`s** named `WD_Node_00..04` on the decks, ≥ 6 m apart, at least two of them out of line of sight of each other (behind containers or the dock house).
3. Place **2 × `BP_WatchdogSentinel`** (`WD_Sentinel_A`, `WD_Sentinel_B`). Assign the 5 nodes to both `PatrolNodes` arrays (each bot keeps its own coverage memory).
4. Place **1 × `BP_AIObstacle_Degauss`** across a chokepoint between two nodes (the plate must be wider than the deck's free width, so going around costs ≥ 4 m of detour).
5. Leave `EnemySpawner_WestWater` / `EastWater` (Lab 3) untouched.
6. Build: navigation rebuilds automatically; check that the plate area shows Purple in the **P** view.

### 9.2 Acceptance steps

| # | Step | Expected result | Pass criterion |
|---|---|---|---|
| 1 | **Build & C++ share.** Build `AOS_DKEditor` Development. Run `cloc` on the Lab 5 folders (§3.6). Open every Lab 5 Blueprint. | 0 errors, 0 warnings in Lab 5 files. ≥ 4 000 C++ lines. All EventGraphs empty. | ≥ 80 % logic in C++ (R1) |
| 2 | **Spawn & visuals.** PIE as the on-foot Admin. Look at a Sentinel from 8 m. | 2.07 m robot with Cyan visor; baton in the right hand; the TTL Dial appears when you look at it (16 Cyan cells, `100`, `wd:4701`). | Weapon follows the hand through the walk cycle with no visible drift (R2, R2a) |
| 3 | **Dial is distinct.** Board Shell-1 near a Daemon spawner, compare its bar; exit. | Daemon: flat screen-space strip. Watchdog: world-space dial, occluded by a container when you step behind it. | Visual and functional difference (R2b) |
| 4 | **Patrol & survey.** Hide (no LOS) and watch with `aos.ai.Debug 1`. | Walk at 160 cm/s to a node, stop, 5-heading scan with the head sweep, then the next node. Log `patrol -> node …` with score; `survey: 5 headings, N nodes refreshed`. | ≥ 3 consecutive node→survey cycles; the chosen node changes according to staleness (R3) |
| 5 | **Patrol avoids the plate.** Watch a patrol whose straight line crosses the Degauss Plate. | The bot walks around the plate. | Path (debug draw) does not enter the Purple area while Patrol (§8.5) |
| 6 | **Sprint on sight.** Step into a Sentinel's view at 12–18 m. | Visor flare, log `target acquired … -> SPRINT`, TTL Dial turns Orange, speed jumps to sprint. | `MaxWalkSpeed` = sprint value within ≤ 0.20 s of LOS (`aos.ai.Debug 2` prints the timestamp delta) (R3a) |
| 7 | **Melee damage.** Let it reach you. | Baton coils turn Red for 0.35 s, the swing hits: vignette pulse, small knockback, log `strike: hit admin 6`. Suit Integrity 100 → 94. | Exactly one hit per swing; no hit when you sidestep out of `StrikeRange` during wind-up (R4) |
| 8 | **Dodge vs distance.** `aos.ai.Debug 1`. Fire 20 packets at an aware Sentinel at ≈ 3 m, then 20 at ≈ 18 m. | Close: almost every packet lands. Far: frequent lateral dashes with thruster FX, `evade: D=… P=… u=… -> DODGE L/R`. | Logged P matches §6.3 within ±0.01 for the logged D. Far dodge count clearly higher than near (R5) |
| 9 | **Dodge model unit test.** Console `aos.ai.DodgeMonteCarlo 10000`. | Table of empirical vs analytic P for 2.5…20 m. | All rows PASS (abs(Δ) ≤ 3σ) |
| 10 | **Obstacle.** Get spotted, retreat across the Degauss Plate, then shoot the Sentinel while it is on the plate. | The bot chases straight onto the plate. Boots spark Purple, dial turns Purple and freezes, speed drops to ~182 cm/s, log `EMI fault - ballast clamped`. Dodges become rare (P ≈ 0.15 at 15 m). On exit: `ballast released`, sprint returns after 0.6 s. | Movement, sight and dodge are all reduced only for the NPC; the Admin's speed is unchanged on the plate (R6) |
| 11 | **Coexistence.** Board Shell-1, dive, fight Daemons; resurface and disembark. | Daemons behave as in Lab 3; Watchdogs ignore the Shell and resume patrol; their dials stay hidden while you pilot. | No errors in the Output Log; `stat unit` Game ≤ 8 ms with 2 Watchdogs + 6 Daemons (R2c) |
| 12 | **Kill & death.** Land 5 packets on one Sentinel. | Dial cells extinguish clockwise with white flashes; at 0: death montage by hit direction, the baton drops and tumbles, core-dump burst, log `watchdogd[47xx]: terminated (SIGKILL)`; the actor is removed after 8 s. | Other Sentinel keeps working (R1–R2) |
| 13 | **Player defeat.** Stand still in front of a Sentinel until SI reaches 0. | Log `admin: segfault (core dumped)`, fade out, respawn at the dock `DisembarkPoint` with SI 60. Watchdogs lose the target and return to Investigate → Patrol. | No stuck BT state; `showdebug ai` shows the Patrol branch within 25 s |
| 14 | **Edge safety.** Lure a Sentinel to a deck edge and shoot it at range so it dodges toward the water. | The side-clearance check picks the inland side or reports `evade: blocked`. If it still falls: `fell off deck -> recovered`. | No Sentinel lost in the water |

### 9.3 Debug tools

| Tool | Use |
|---|---|
| `aos.ai.Debug 0/1/2` | 1: cones, reach ring, LKL, evasion numbers; 2: + timing deltas and BT branch names |
| `aos.ai.ForceDodge -1/0/1` | Force the evasion roll (§6.5) |
| `aos.ai.DodgeMonteCarlo N` / `aos.ai.DodgeStats` | §6.7 |
| Gameplay Debugger (apostrophe key) | Perception (sight cones and stimuli ages), Behavior Tree, Blackboard, NavMesh |
| `LogAOSAI` (`log LogAOSAI Verbose`) | All `watchdogd[PID]` lines |

---

## Appendix A — Implementation Order

| Phase | Work | Exit check |
|---|---|---|
| A1 | Build.cs + ini; `AOS_WatchdogTypes.h`; player combat (SI, caster, packet, Admin diff); `IA_Admin_Fire` | Admin can shoot; packets hit walls; SI takes debug damage |
| A2 | 3ds Max: `SK_Enemy_WatchdogSentinel` (§2.1) + `SM_WPN_IRQBaton` (§2.2); import; sockets; materials; `ABP_Watchdog` | Mesh plays `BS_Idle_Walk_Run` with the baton in hand |
| A3 | Character + controller + perception + BB/BT skeleton with Patrol only (SelectPatrolPoint, Survey) | Checklist steps 2, 4 |
| A4 | Engage branch: tracking service, chase, strike, weapon trace, notify states | Steps 6, 7 |
| A5 | Threat subsystem + evasion component + dodge montages + FX | Steps 8, 9 |
| A6 | TTL Dial | Steps 2, 3, 12 |
| A7 | Degauss obstacle + nav area + filters | Steps 5, 10 |
| A8 | Full checklist, Lab 5 report (`claude/AOS_Lab5_AI_Bots_Report_<date>.md`), add Watchdogs to Master Overview §6.1 and §1.2 | All 14 steps |

## Appendix B — Verify in UE 5.7.4 Before Implementing

| # | What | Fallback if different |
|---|---|---|
| 1 | `bAutoRegisterAllPawnsAsSources` location and name | Keep auto-registration, filter in `IsHostileActor` |
| 2 | `UAIPerceptionComponent::ConfigureSense` at runtime | Software degradation in `IsHostileActor` (§4.5) |
| 3 | `FRootMotionSource_MoveToForce` fields and `ApplyRootMotionSource` signature | `LaunchCharacter` lateral 740 cm/s + `BrakingFrictionFactor` 0 for 0.38 s |
| 4 | `UAnimNotifyState::NotifyBegin/Tick/End` signatures with `FAnimNotifyEventReference` | Match the engine header |
| 5 | Custom Primitive Data on `USkeletalMeshComponent` | One MID on slot 3 (§2.1.5) |
| 6 | `UBTTask_MoveTo::FilterClass` exposure | Use `BTT_AOS_ChaseTarget` logic for both moves with a filter parameter |
| 7 | `UNavModifierComponent::SetAreaClass` runtime update with `DynamicModifiersOnly` | Static NavArea; toggling `bActive` then affects only effects, not pathing |
| 8 | Admin `MaxWalkSpeed` and capsule radius in `BP_AdminCharacter` | Sprint clamp (§4.6) already adapts; `R_target` read at runtime |
| 9 | `SK_Mannequin` bind pose orientation after FBX round trip | Never correct in Max; re-export the reference FBX |

## Appendix C — Tuning Sheet (all `EditAnywhere`, category `AOS_DK|Watchdog|…`)

| Group | Parameter | Default |
|---|---|---|
| Body | Mesh scale / capsule R / HH | 1.14 / 40 / 104 |
| Health | MaxHealth / packet damage | 100 / 20 |
| Locomotion | Walk / Investigate / Sprint / Combat | 160 / 300 / 520 (auto) / 140 cm/s |
| Perception | Sight / LoseSight / half-angle / MaxAge | 2 200 / 2 600 / 70° / 4 s |
| | Hearing range / MaxAge; Damage MaxAge | 1 800 / 3 s; 5 s |
| | LoseTargetGrace / InvestigateTimeout | 1.5 s / 20 s |
| Patrol | StaleHorizon / cost weight / jitter | 30 s / 0.35 / 0.05 |
| Survey | Headings / turn rate / hold (Patrol) | 5 / 150 °/s / 0.45 s |
| Strike | Range / damage / knockback / cooldown / telegraph | 125 / 6 / 250 / 1.2 s / 0.35 s |
| Evasion | D_pb / D_far / P_min / P_max / t_gate | 250 / 2 000 / 0.05 / 0.85 / 0.08 s |
| | R_threat / cooldown / φ / W | 75 / 1.2 s / 0.6 / 4 s |
| | Dash length / duration | 280 cm / 0.38 s |
| TTL Dial | Cells / R_in / R_out / depth / max distance | 16 / 13 / 17 / 2.5 / 3 000 |
| Degauss | Speed / sight / half-angle / dodge scales | 0.35 / 0.5 / 35° / 0.25 |
| | NavArea travel / entering cost | 6 / 400 |
| Player | SI max / regen / regen delay / respawn SI | 100 / 4 per s / 5 s / 60 |
| | Packet speed / radius / interval / lifespan | 2 200 / 8 / 0.35 s / 1.6 s |
