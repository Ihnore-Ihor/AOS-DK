# AOS-DK — Master Project Overview

**Engine:** Unreal Engine 5.7.4 | **Role of this file:** Single Source of Truth and High-Level Context Hub
**Audience:** Any developer or AI agent that needs the whole game concept, metaphor, and systems in one read.
**Last revised:** 2026-12-06 (reflects work through Lab 6, 2026-11-17; implementation status checked against `Source/AOS_DK/`).

> **Rule of use:** This document contains *summaries only*. Raw coordinates, mesh tables, and formulas live in the satellite bibles listed below. Do not copy them here; link to them.
> **Status tags:** `[DONE]` implemented and verified in a report · `[IN REBUILD]` partly implemented, being reworked · `[PLANNED]` specified or intended, **not present in `Source/` or the level yet**.
> **Where is what:** class → spec → report lookup is in [`AOS_DK_Systems_Index.md`](AOS_DK_Systems_Index.md). All paths below are relative to `Docs/`.

## Satellite Bibles & Implementation Truth (Modular References)

| Domain | Document | Status |
|---|---|---|
| Subsea macro-geometry, breaches, and residential clusters | `01_Bibles/AOS_TowerA_Spatial_Bible_EN.md` | exists |
| Surface urbanism, LARS docking, and wave damping | `01_Bibles/AOS_PontoonHub_Urban_Bible_EN.md` | exists |
| Ambient guardian kinematics and sensor rules | `AOS_Guardian_Kinematics.md` | `[PLANNED]` — document was never written; the old link was dead |
| Water optics, depth stratification, and marine snow | `01_Bibles/AOS_DK_Ocean_Optics_Setup_EN.md` (Ukrainian original: `AOS_DK_Ocean_Optics_Setup_UA.md`) | exists |
| C++ Slate HUD, energy dynamics, and Daemon FSM | `01_Bibles/AOS_DK_Lab3_EN.md` (Ukrainian original: `AOS_DK_Lab3_HUD_Enemies_Energy_UA.md`) | exists |
| SubDrone Attacker mechanics, ammo ring, and tuning | `01_Bibles/AOS_Subdrone_attacker_setup_EN.md` | exists, ammo figures corrected 2026-12-06 (32-round ring + 7 reserve magazines) |
| OOM Reaper AI (Lab 5) | `02_Specs/AOS_Lab5_AI_Bots_Specification_EN.md` | exists |
| Sky, weather, animated objects (Lab 6) | `02_Specs/AOS_Lab6_Animations_Specification_EN.md` | exists |
| Hero-asset specs (Cargo Pod, GIS Bus Coupler, SomaLock, LARS arm rig) | `01_Bibles/Assets/` | exists |
| Build and verification reports (chronological) | `03_Reports/YYYY-MM-DD_*.md` | exists |

---

## 1. HIGH CONCEPT & SYSTEM METAPHOR

### 1.1 Core Premise
AOS-DK is a vertical, flooded sci-fi supercomputer megastructure sunk into the ocean. The entire game is an extended metaphor: **exploring the ocean is exploring an operating system.**

### 1.2 The Metaphor Map

| Game Element | OS Concept |
|---|---|
| **The Admin** (player) | The root user |
| **Submarine Shell-1** | The interactive terminal / shell |
| **The Cluster** (flooded hardware) | The file system and hardware |
| **Drones** | Processes |
| **Drone slots / swapping** | CPU cores, context switching, paging |
| **Energy** | CPU time / power budget |
| **Water** | The hostile medium: drag, latency, corruption |

### 1.3 The Inciting Event
The **Hydro-Synthesizer** entered an **"Infinite Loop"**, causing a catastrophic overflow that flooded the Cluster. The system answered with a **"Kernel Panic"** protocol lockdown, sealing the structure and stranding its subsystems. The Admin returns to restore, shut down, or drain the system.

### 1.4 Core Loop
1. **Hub Preparation** on the surface (loadout, R&D, salvage trading)
2. **LARS Dive** (Launch and Recovery System from the Moonpool dock)
3. **Subsea Metroidvania Exploration** (gated by ability, drone, and permission unlocks)
4. **Swapping / Extraction** (move data and salvage to the surface via paging)
5. **Return** to the Hub, convert salvage into upgrades, and dive deeper

---

## 2. WORLD ARCHITECTURE (VERTICAL STRATIFICATION)

| Layer | Computing Analog | Mood / Content | Status |
|---|---|---|---|
| **Surface: Pontoon Atoll** | Motherboard City | Scavenger Solarpunk society, LARS Moonpool dock | Current scope — city, breakwater, calm lagoon, weather and day/night built `[DONE]` |
| **Tower A** | User Interface | Digital ruins, brutalist megastructures, meeting twin spires, pre-flood residential capsules | Current scope — Spire A-0, monoliths, Tower A-3 envelope, C-01 `/home/a03` built `[DONE]` |
| **Tower B** | System Bus / Hardware | Dark industrial; high-speed conduit flow tunnels; **Overdrive drift mode** | Future `[PLANNED]` |
| **Tower C** | Kernel Space | Abstract neon labyrinth; "zero cycles" | Future `[PLANNED]` |
| **The Deep Core** | Generator Hall | The Infinite Loop script; three branching endings | Story endpoint `[PLANNED]` |

- **Surface:** Scavengers live atop the pontoon and run the R&D and salvage economy (§5.6). The Moonpool is the gateway for every dive. *See `01_Bibles/AOS_PontoonHub_Urban_Bible_EN.md`.*
- **Tower A:** The first subsea region, intended as the player's learning ground. Its spires, capsules, and breach points are defined in `01_Bibles/AOS_TowerA_Spatial_Bible_EN.md`.
- **Tower B / C:** Future content. Tower B teases itself through the Guardian (§6.2).
- **Deep Core:** Host of the Generator and the final choice (§2.1).

### 2.1 Core Story Endings (at the Generator)

| Ending | Choice | Meaning |
|---|---|---|
| **A: Restart Service** | Restart the Hydro-Synthesizer service | **Status-Quo.** Order is restored, but the loop that caused the disaster persists. |
| **B: Shutdown** | Halt the system | The structure goes dark; the cycle ends, and so does what depended on it. |
| **C: Drain / Revert** | Drain the flood and roll back | Reverts the catastrophe; costs the post-flood world the survivors built. |

### 2.2 Built world state in `Lvl_FirstPerson` (as of 2026-12-06)

| Area | What exists | Report |
|---|---|---|
| Pontoon Atoll city | 18-mesh kit, 28 actors / 226 instances, `SafeGround` tags, favela stair stacks with 4-tier PIE walk-through, `PlayerStart_0` on Hub J-E | `03_Reports/2026-11-15_AOS_Atoll_Stage2_City_Build_Report.md`, `…Favela_Tier_B_Stair_Landing_Fix_Report.md` |
| Outer Damping Breakwater (BW) | 12-gon wall, 3 gates (180° / 60° / 300°), 12 mooring lines, 70 Taylor pipes in the BC-R ring, 27/27 checks | `03_Reports/2026-11-15_AOS_Atoll_Stage2A_Breakwater_Build_Report.md` |
| Calm lagoon | Wave mask (`UAOSAtollGerstnerWaves`, GPU mask in `M_Water_Ocean_AOS`), Taylor bubble curtains, marine-snow mask | `03_Reports/2026-11-15_AOS_Atoll_Stage2B_CalmLagoon_Report.md` |
| LARS dock | `ALARSDockArm`: hold, launch and recovery sequence, 31/31 PIE checks | `03_Reports/2026-11-10_AOS_LARS_DockSequence_Report.md` |
| Fall recovery (surface) | `AAOSFallRecoveryVolume` + `UAOSSafeGroundTracker`: water trigger returns the on-foot Admin to the last safe deck pose, no damage | no dedicated report; spec: Urban Bible §4.5; volume `FallRecovery_X0_Y2` noted in the Breakwater report |
| Transit stations (teleport) | `AAOSTeleportStation` ETS-A (surface socket) ↔ ETS-B (Tower A C-01), two-way, 3 s anti-loop cooldown | `03_Reports/2026-11-10_AOS_Lab4_TransitShafts_Report.md`, `…Headlights_Interact_Teleport_Report.md` §3 |
| Spire A-0 + Kikutake slab + S4 ring bus | 29 meshes, 204 actors; regression 27/27 | `03_Reports/2026-11-13_AOS_SpireA0_Build_Report.md` (its header still says "not yet run in the editor"; the Monoliths report of 2026-11-14 re-runs it 27/27) |
| Tower A Stage 2 | Sector bed (440 tiles), Tower A-3 hull envelope, 24 monoliths (M-01…M-24), 43/43 checks | `03_Reports/2026-11-14_AOS_Monoliths_Stage2_Build_Report.md` |
| Cluster C-01 `/home/a03` | 6 rooms (R1–R6), 86 shell boxes, 19 portals, TriggerBox room volumes, legacy mesh swap | `03_Reports/2026-11-10_AOS_C01_Home_A03_Build_Report.md` |
| Deficit Kit | 28 modular meshes (pipes, racks, catwalks, bulkheads, arches, stairs) | `03_Reports/2026-11-10_AOS_DeficitKit_Build_Report.md` |
| Interactables | 14 placed actors: cargo pods, drums, bulkhead, cable tangle, pickups | `03_Reports/2026-11-10_AOS_Lab3_Interactables_Report.md` |
| Sky and weather (Lab 6) | 12-minute day, moon, weather FSM, rain, wetness, storm; night, rain-coverage and shadow fixes | `03_Reports/2026-11-16_Lab6_B_ShortReport.md`, `…Lab6_EnvPolish_ShortReport.md`, `…AOS_Lab6_NightFix_Report.md`, `…AOS_Lab6_RainShadowFix_Report.md`, `…AOS_Lab6_ShadowMoonFix_Report.md` |
| Animated objects (Lab 6) | 3 `BP_AOS_WindGen` wind turbines (skeletal, 7/7 PIE), 3 gate beacons, harbour skiff on a level sequence (8/8 PIE) | `03_Reports/2026-11-16_Lab6_D_ShortReport.md`, `…AOS_Lab6_C2_Animated_Objects_Report.md` |

---

## 3. SUBMARINE "SHELL-1" & CORE DYNAMICS

### 3.1 Navigation
- **6DOF** movement in a fluid medium. `[DONE]`
- Two handling regimes: **High Drag** (default, deliberate, precise) `[DONE]` and **Overdrive** (high-speed flow, used in Tower B conduits) `[PLANNED]`.
- Fluid model: `UAOSFluidPhysicsComponent` (vehicle-acceleration model for the Shell, Newtonian model for props), with the Atoll wave mask applied. `[DONE]` *See `03_Reports/2026-11-10_AOS_FluidPhysics_Refactor_Report.md`.*

### 3.2 Energy: Dual Health / Resource
Energy is both the resource pool and the health bar.
- **Passive draw:** 0%
- **Boost:** up to **1.5%/s**
- **Drones:** Deployed 0.05%/s, spin-up/attack up to 0.8%/s; manual reload costs 1.5% once.
- **Failure state:** **Kernel Panic at 0% core charge**, then recovery to the dock with 40% charge.

*Implementation: `01_Bibles/AOS_DK_Lab3_EN.md` §2, §12.1.*

### 3.3 Cockpit Vector HUD
- **C++ Slate** vector framework with a **Dracula** palette. `[DONE]`
- **Concentric battery arc** around the display.
- Weapon readout: **32-round ring + 7 reserve magazines** (8 magazines, 256 torpedoes).
- `[F]` reticle prompt for interaction; headlight proximity auto-dimming. `[DONE]` *See `03_Reports/2026-11-10_AOS_Headlights_Interact_Teleport_Report.md`.*

*Implementation: `01_Bibles/AOS_DK_Lab3_EN.md` §3, §12–14.*

### 3.4 Launch and recovery
The Shell is held in the air by the LARS arm, lowered through the Moonpool and released; recovery reverses the sequence. `[DONE]` *See §2.2.*

---

## 4. DRONE PROCESS MANAGEMENT (CPU & MEMORY ARCHITECTURE)

### 4.1 Scheduling Model
- **Dual-core active slots:** only two drones run actively at once. `[PLANNED]` (only the Attacker exists, so the slot system is not exercised yet)
- **Context switching overhead:** swapping an active drone costs time/energy, so the player must plan their loadout.

### 4.2 Process State Colors

| Color | State | Meaning |
|---|---|---|
| 🟢 Green | Running | Active on a core |
| 🟡 Yellow | Ready | Queued, available to swap in |
| 🔴 Red | Damaged | Needs repair |
| 🔵 Blue | Detached / Swapping | Out of the field, in transit or paged out |
| 🟠 Orange | Idle / Dock Waiting | Parked at the dock |

### 4.3 Full 8-Drone Fleet

| # | Drone | Role | OS Analog | R&D Path (direction) | Status |
|---|---|---|---|---|---|
| 1 | **Attacker** | Direct combat, clears threats | Foreground compute process | Damage, rate of fire, burst | `[DONE]` |
| 2 | **Defender** | Shields and area protection | Security / access-control process | Shield capacity, regen | `[PLANNED]` |
| 3 | **Pathfinder** | Scouting, maps routes, reveals paths | Directory traversal / `ls`, `find` | Range, mapping speed | `[PLANNED]` |
| 4 | **Analyzer** | Scans objects, decodes data | Debugger / profiler | Scan depth, puzzle hints | `[PLANNED]` |
| 5 | **Collector** | Gathers salvage and data | I/O / read process | Capacity, pickup speed | `[PLANNED]` |
| 6 | **Logger** | Records events, enables replay and clues | Logging daemon (`syslog`) | Log retention, event tagging | `[PLANNED]` |
| 7 | **Decoy** | Draws enemy attention | Honeypot / signal spoof | Duration, count | `[PLANNED]` |
| 8 | **Power Manager** | Manages energy, recharges Shell-1 | Power / scheduler governor | Efficiency, transfer rate | `[PLANNED]` |

*Status: Attacker is implemented [Ref: `01_Bibles/AOS_Subdrone_attacker_setup_EN.md`; hit feedback and first-shot warm-up: `03_Reports/2026-11-11_AOS_Projectile_Visibility_FirstShot_Report.md`]. The remaining 7 drones are planned for the Bachelor's Diploma milestone (§7.3), with individual drone upgrade trees classified as a stretch goal (§7.4).*

### 4.4 Inventory & Memory `[PLANNED]`
- **Grid RAM:** inventory is a grid of memory cells.
- **Fragmentation:** mixed-size items leave unusable gaps.
- **Defragger module:** repacks the grid to reclaim contiguous space.
- **Pneumatic Mail (Paging / Swapping):** items are sent to the surface to free RAM and retrieved later, so storage becomes a page-out/page-in decision. (`AAOSPneumoHatch` is not in `Source/` yet.)

---

## 5. INTERACTION, TERMINAL & OS PUZZLES

### 5.1 IntelliSense Terminal `[IN REBUILD]`
Target architecture (CLAUDE.md): `WBP_TerminalScreen` → `ATerminalActor` → `UTerminalWorldSubsystem`, with a `/dev/` Virtual File System.
- Present in `Source/`: `ATerminalActor`, `UTerminalDeviceComponent` (exposes `/dev/` device nodes), `UManSaveSubsystem`.
- **Not present:** `UTerminalWorldSubsystem` `[PLANNED]`. The Common UI button grid and `WBP_TerminalScreen` are Blueprint assets and were not verified from source.
- **Dracula colorizer** for syntax highlighting.

### 5.2 Tactical Pause as "Breakpoint" `[PLANNED]`
- **ESC** pauses into a **glitched wireframe inspector**, which is the in-fiction debugger breakpoint.
- A **Low-Pass filter** muffles audio while paused.

### 5.3 OS-Wiki & man pages `[PLANNED]`
Data cartridges found in the world are decoded into in-game `man` pages and wiki entries. These supply the knowledge needed to solve OS puzzles. (`UManSaveSubsystem` stores man-page progress.)

### 5.4 Full Suite of OS Logic Puzzles `[PLANNED]`

| Puzzle | Concept | Gameplay Pattern |
|---|---|---|
| **Mutex / Race Condition** | Shared resource, mutual exclusion | Two actors contend for one lock or console; the player must serialize access to avoid corruption. |
| **Dining Philosophers (Deadlock)** | Circular wait | Several resources, each held while waiting on the next; break the cycle by changing acquisition order or releasing one. |
| **Fork Bomb** | Runaway process spawning | A spawner multiplies entities exponentially; the player must terminate the parent or cap the limit before resources collapse. |
| **Zombie Process (`wait()`)** | Finished child not reaped | Dead entities clog a table; the parent must "wait" to reap them and free the slot. |
| **Orphan Process (init, PID 1)** | Parent died; child adopted | Stranded entities lose their controller; reparent them to `init` (PID 1) to restore control. |
| **Page Fault** | Needed data not in RAM | Required data is absent from the active grid; the player must page it in (from the surface or storage) before proceeding. |
| **Protection Rings (Ring 0 / Rootkit)** | Privilege levels | Areas are gated by privilege ring; reaching Ring 0 requires escalation, and a Rootkit-style threat hides at that level. |
| **Chmod permissions** | `rwx` access control | Doors and nodes enforce read/write/execute bits; the player changes permissions to gain access. |

### 5.5 Puzzle Design Principle
Every puzzle teaches a real OS concept through the Shell-1 terminal and drone tools. Solutions should be derivable from the `man` pages found in-world.

### 5.6 Surface NPC R&D Loop & Salvage Economy `[PLANNED]`
1. **Dive** and collect salvage (hardware scrap, data cartridges).
2. **Return** via Pneumatic Mail or LARS recovery.
3. **Trade** salvage with surface scavenger NPCs.
4. **R&D** converts salvage into drone upgrades and new fleet unlocks (§4.3).
5. Upgrades enable deeper, harder dives.

*Today only the salvage pickups exist (energy cell, torpedo magazine; `[F]` interaction, §2.2).*

---

## 6. THREAT ECOSYSTEM & BIOSPHERE

### 6.1 System Threats
- **Daemons** `[DONE]`: patrol/strike finite-state machine, no BehaviorTree by design. *See `01_Bibles/AOS_DK_Lab3_EN.md` §5, §11.*
- **OOM Reaper (RPR-6)** `[DONE]`: a six-legged enemy using the full AI stack — C++ Behavior Tree nodes and Blackboard, perception, evasion (roll, 340 cm skitter, cavitation decoy), Sigkill Pike melee (5% of core energy per strike), brine-pool hazard, 3D RSS Page Map health bar, 6 s auto-respawn. One Reaper deployed in a submerged arena near C-01 A-3. *See `02_Specs/AOS_Lab5_AI_Bots_Specification_EN.md` and the Lab 5 reports: `…Lab5_Reaper_Pike_DCC_Build_Report`, `…Lab5_Phase2_BT_Nodes_Report`, `…Lab5_Deploy_PIE_Report`, `…Reaper_Evasion_Diagnostic_Report` (all 2026-11-11/12).*
- **Damping hazards** `[DONE]` as individual actors: `AAOSCableTangle` (Interactables report) and the Reaper's brine volumes. A general "Memory Leak" sludge-zone system `[PLANNED]`.
- **Turrets & Firewalls:** static defenses guarding protected areas. `[PLANNED]`

### 6.2 Biomechanical Guardian ("Lizard Antivirus") `[PLANNED]`
An ambient, colossal watcher that patrols the depths. It sets scale and dread and teases Tower B. Its specification document (`AOS_Guardian_Kinematics.md`) has not been written. The Monoliths build assumed the guardian route to be the az 180° radial (D-4 / V-3).

### 6.3 Flora & Fauna `[PLANNED]`
- **Fiber-optic corals** and **cable kelp** (environment and lighting)
- **Jammer anemones** (interfere with signals/HUD)
- **Sonar hunters** (detect and pursue)
- **Scavenger crabs** (compete for salvage)

*Environmental lighting, water optics, and marine snow `[DONE]`: `01_Bibles/AOS_DK_Ocean_Optics_Setup_EN.md`. Surface sky, weather and night (Lab 6) `[DONE]`: see §2.2.*

---

## 7. PROJECT STATUS & IMPLEMENTATION ROADMAP

### 7.1 Tier 1: IMPLEMENTED & VERIFIED [DONE]
- **Core C++ Foundation:** ~100% logic in C++ (UE 5.7.4), zero BP logic nodes in the Lab 3 systems.
- **Cockpit Slate Vector HUD:** Native C++ Slate painter (`FAOSHudPainter`), Dracula palette, curved battery arc, 32-round ammo ring + 7 reserve magazines [Ref: `01_Bibles/AOS_DK_Lab3_EN.md`].
- **Submarine Energy & Panic:** Energy as health/resource, zero idle drain, boost drain up to 1.5%/s, Kernel Panic sequence with dock recovery [Ref: `01_Bibles/AOS_DK_Lab3_EN.md`].
- **Threat Engine (Daemons):** Deterministic FSM (`AAOS_EnemyDaemon`), sweep collision, proximity-fuse micro-torpedoes [Ref: `01_Bibles/AOS_DK_Lab3_EN.md`].
- **Ocean Optics:** Jerlov II calibrated SLW, `AAOSOceanDepthController`, single-draw-call procedural marine snow field [Ref: `01_Bibles/AOS_DK_Ocean_Optics_Setup_EN.md`].
- **SubDrone Attacker v2:** Magnetic ISMC ring batching, RMB manual reload (-1.5% core), phasing unstuck watchdog [Ref: `01_Bibles/AOS_Subdrone_attacker_setup_EN.md`].
- **Terminal backend:** partial — see §5.1 `[IN REBUILD]`.

### 7.2 Tier 2: LAB / SPRINT SCOPE [DONE as of 2026-11-17]
*The Tier 2 list of the earlier revision ("in progress") is complete; the evidence is in the reports.*
- **Level Assembly (Tower A & Pontoon Hub):** done well beyond the 100-object target — 503 actors in `Lvl_FirstPerson` after Monoliths Stage 2; Atoll city 226 instances, Deficit Kit 28 meshes, Spire A-0 kit 29 meshes, Monoliths kit 5 meshes (§2.2).
- **Custom 3D hero assets (3ds Max):** LARS robotic arm `SK_LARS_RoboticArm` `[DONE]` (`01_Bibles/Assets/AOS_LARS_RoboticArm_Rig_EN.md`); Cargo Pod, GIS Bus Coupler and SomaLock have specs in `01_Bibles/Assets/`, with `SM_Cargo_Pod_Phys` / `BP_Phys_CargoPod`, the S4 ring bus modules and `SM_Breach_SomaLock` in the level. The original list named an "Evacuation Airlock Hatch"; the nearest built asset is the SomaLock breach — this mapping is an assumption to confirm.
- **LARS docking rig sequence:** `[DONE]` (31/31 PIE).
- **Interactive Actors Suite:** `[DONE]` — static obstacles (bulkhead, cable tangle), physical props (cargo pods, buoyant drums), pickups (energy cell, torpedo magazine).
- **Triggered long-distance teleportation:** `[DONE]` — two linked transit stations with fade (Lab 4).
- **Lab 5 (AI bots):** `[DONE]` (§6.1). **Lab 6 (animations, sky, weather):** `[DONE]` (§2.2).

### 7.3 Tier 3: BACHELOR'S DIPLOMA CORE SCOPE [PLANNED FOR DIPLOMA]
*Target: Full Bachelor's Thesis Feature Complete.*
- **Dual Control Architecture:** Full, seamless Gamepad and Keyboard/Mouse support across on-foot character, 6DOF sub, and terminal UI.
- **On-Foot Surface Exploration:** First-person Admin character navigation across Pontoon Atoll (the Admin character, fall recovery and the city walk-through exist; the full loop does not).
- **Hydrodynamic Submarine Handling:** 6DOF fluid physics, Gerstner wave surface rocking, smooth Possess/Disembark transitions (largely `[DONE]`; see §3.1).
- **Surface Scavenger Economy & R&D:** NPC trade hubs, salvage bartering, data block decryption for tech progression.
- **Complete 8-Drone Process Fleet:** Full operational integration of all modules (Attacker, Defender, Pathfinder, Analyzer, Collector, Logger, Decoy, Power Manager).
- **Submarine RAM & Cache Management UI:** Interface to load stored drones into submarine RAM; interface to assign 2 active processes into dual-core CPU Cache slots.
- **Submarine Hardware Upgrades:** Progression system expanding cargo hold, RAM capacity, CPU cache throughput, and core energy reserves.
- **Subsea Economy & Progression Collectables:** In-world pickups for Currency, Man pages (lore/command unlocks), Scrap (upgrades), and Data Block cartridges.
- **Submarine Overdrive Mode:** Secondary high-speed, low-drag drift flight regime for industrial conduits.
- **In-World Terminal Linux Interaction:** Command-line control over local room devices and actuators via `/dev/` nodes (`[IN REBUILD]`, §5.1).
- **Core Suite of OS Logic Puzzles:** Fork Bomb, Dining Philosophers (Deadlock), Process Race Condition (Mutex), and Chmod permission rings.
- **Emergency Evacuation Capsules:** Fast travel extraction conduits returning player to the surface hub (the transit stations are the first form of this).
- **Dynamic Threat Responses:** Neutral vs aggressive behavioral states for system daemons and fauna.

### 7.4 Tier 4: STRETCH GOALS [IF TIME PERMITS]
*Target: Polish & Extended Features.*
- **Individual Drone Upgrades:** Distinct perk and stat progression trees for individual drones.
- **Dynamic Pneumatic Mail Loop:** Dispatching companion drones to transport gathered loot to surface pneumatic hatches and picking them up upon return.
- **In-Game Text Editor Terminal:** Interactive code editor for custom script execution or advanced puzzle solving.
- **Ambient Colossal Lizard Guardian:** Procedural multi-segmented kinetic watcher patrolling megastructures [Ref: `AOS_Guardian_Kinematics.md` — `[PLANNED]`, not yet written].
- **Towers B & C Complete Geometry:** Full level design for the high-speed System Bus and abstract Kernel Space sectors.

---

## 8. SPECIFIED BUT NOT BUILT (`[PLANNED]` classes)

Verified absent from `Source/AOS_DK/` on 2026-12-06 by a targeted search of the class names. Treat these names in the bibles as design intent, not as existing code.

| Name | Intended role | Nearest thing that exists |
|---|---|---|
| `UTerminalWorldSubsystem` | Layer 3 of the terminal architecture, owns the `/dev/` VFS | `ATerminalActor`, `UTerminalDeviceComponent` |
| `UAOSDKLevelValidationLibrary` | Editor-side level validation helpers | Per-build `verify` modes of the `Tools/*.py` scripts |
| `AAOSLARSStation` | Surface LARS station actor | `ALARSDockArm`, `AShellDock` |
| `UAOSHeaveCompensatorComponent` | Heave compensation for the LARS arm | none (arm uses planar IK on a fixed pedestal) |
| `UAOSDepthStreamingSubsystem` | Depth-based streaming of macro geometry | none (Data Layers / HLOD not assigned) |
| `AAOSPneumoHatch` | Pneumatic-mail hatch | none |
| `AAOSInductiveCoupler` | IC-P collars at monolith junctions | none (collars and discs not built, Monoliths report §5) |
| `AAOSRoomVolume` | Room volume actor | `TriggerBox` actors tagged `AOS_RoomVolume` (C-01 report) |
| `BP_AOS_HermeticDoor` | Hermetic door leaves with lock state | openings are physically open; lock state lives in tags |

Classes that the bibles did **not** list but that now exist: `UAOSAtollSettings`, `UAOSAtollGerstnerWaves`, `AAOSDampingPerimeter`, `AAOSGateBeacon`, `AAOSWindGenerator`, `AAOSFallRecoveryVolume`, `UAOSSafeGroundTracker`, `AAOSDayNightCycle`, `AAOSWeatherDirector`, `UAOSEnvironmentStateSubsystem`, `UAOSFluidPhysicsComponent`, the Reaper AI set (see the Systems Index).

---

## Maintenance Notes
- Update **§7** whenever a milestone item changes tier, and **§8** whenever a planned class is implemented.
- Put detailed specs in the satellite bibles, not here. Add every new class to `AOS_DK_Systems_Index.md`.
- Keep metaphor mappings (§1.2) consistent across all documents.
- Report file names: `03_Reports/YYYY-MM-DD_<Name>.md`.
