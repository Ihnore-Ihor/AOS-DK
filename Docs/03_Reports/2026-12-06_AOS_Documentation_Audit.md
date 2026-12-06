# AOS-DK Documentation Audit and Reorganization Plan

> **Phase 2 update (2026-12-06):** this audit was written read-only in Phase 1. Phase 2 was executed afterwards; the outcome and **corrections to this text** are in the final section "Phase 2 outcome and corrections". Where the two disagree, the final section wins.

Date: 2026-12-06. Phase 1 of the two-phase protocol: **read-only**. No file was moved, renamed, edited or deleted. This file is the only addition.
Scope: `Docs/`, `Claude outputs/`, `Saved/*Verify*`, `Saved/Screenshots`, `Saved/ClaudeExport`, `Saved/ClaudeBackup_*`, `Source/AOS_DK/`, `Tools/`, Claude Project Knowledge ("AOS_DK", 40 docs, about 289 KB of a 2 MB quota).
Method limits: Project docs are not mounted on disk, so Project-vs-disk duplicates are judged by name, date and approximate size. Items marked *(byte-verify)* get an md5 check in Phase 2. Hashes below are real md5 comparisons between disk files.

---

## 0. Headline findings

1. **Docs/ on disk is the weak copy; Project Knowledge is the strong copy.** `Docs/` holds 15 files. The Master Overview, the bibles, the Subdrone doc, the LARS rig doc and 21 engineering reports exist only in Project Knowledge. If the Project is edited or cleaned, they are gone.
2. **Nothing under `Docs/`, `Claude outputs/`, `claude/`, `CLAUDE.md` or `*.docx` is in git.** `.gitignore` lines 94-102 ignore them (`git check-ignore` confirms; `git status` is clean). The Bachelor's-thesis material has no version history.
3. **`AOS_DK_Master_Overview.md` is stale.** It has no Lab 5, Lab 6, Atoll, Breakwater, Calm Lagoon, Spire A0, Monoliths, Reaper, FallRecovery or Teleport content, and still lists Lab 3/4 items as in progress.
4. **Script-path risk is small and fully mapped** (section 3). Three `generate_lab*_report.py` scripts hard-code `Docs/` paths and one `Claude outputs/` screenshot each. Everything else is comment-only.
5. **About 815 MB of raw screenshots** sit in `Saved/Screenshots/WindowsEditor` (538 files). `Saved/` is git-ignored and is where UE writes, so it is also the least safe place for thesis-grade images.

---

## 1. Inventory and cross-comparison

### 1.1 Disk: `Docs/` (15 files)

| Path | Size | Notes |
|---|---|---|
| `AOS_CargoPod_Spec_EN.md` | 9.9 KB | Also in Project as `claude/AOS_CargoPod_Spec_EN.md` *(byte-verify)* |
| `AOS_GIS_BusCoupler_Spec_EN.md` | 10.0 KB | Also in Project *(byte-verify)* |
| `AOS_SomaLock_Spec_EN.md` | 7.9 KB | Also in Project *(byte-verify)* |
| `AOS_Lab5_AI_Bots_Specification_EN.md` | 85.7 KB | Also in Project (v2, 2026-11-11). Largest single doc |
| `AOS_Lab6_Animations_Specification_EN.md` | 37.5 KB | Also in Project (2026-11-16) |
| `Ocean Optics Setup Lvl_FirstPerson.md` | 16.7 KB | **Same md5 as** `Saved/ClaudeExport/xfer/v7_doc.md`. Project name: `AOS_DK_Ocean_Optics_Setup_EN.md` |
| `Lab3/Lab3_HUD_Enemies_Energy.md` | 45.5 KB | **Same md5 as** `Saved/Lab3/Lab3_HUD_Enemies_Energy.md`. Project name: `AOS_DK_Lab3_EN.md` (about 45 KB) |
| `Lab3/Звіт_Лабораторна_3_Брайченко_ПЗ-43.docx` | 3.2 MB | Submitted academic report |
| `Lab6/Lab6_{B,C1,C2,D,EnvPolish,NightFix}_Report.md` | 2-5 KB each | Short chat reports. Not the same files as the Project's long `claude/AOS_Lab6_*_Report_*.md` |
| `Templates/Шаблон_звіту_ПРІ_2026.docx` | 24 KB | University template, used by 3 generator scripts |

### 1.2 Disk: `Claude outputs/` (30 files)

- `AOS_DK_Asset_Audit_2026-11-10.md`, `AOS_SpireA0_Build_Report_2026-11-13.md`: both also in Project.
- `build_spire_a0.py` (104,029 B): **identical md5 to `Tools/build_spire_a0.py`** and also in Project as `claude/Tools/build_spire_a0.py`. Three copies.
- `build_spire_a0_selftest.txt`.
- `Atoll_Stage1_WIP/`: `NOTES.md` (dated 2026-11-15, says nothing was run in Max), 3 helper `.py`, 4 `.png`. Superseded by the later Atoll Stage 2/2A/2B reports. Historical value only.
- About 19 PNG/JPG screenshots: `PIE_*`, `hud_*`, `SomaLock_*`, `marine_snow_*`, `ocean_fix_pie`, `SK_OOMReaper_preview`, `SpireA0_UE_visual_verification`, four numbered 2026-11-14 JPGs. Mixed: a few are thesis candidates, the rest are debug.

### 1.3 Disk: `Saved/` verification and backup material

| Folder | Files | Size | Verdict |
|---|---|---|---|
| `Screenshots/WindowsEditor` | 538 | 810 MB | Raw editor captures. Curate, then archive off-project |
| `Screenshots/Lab5` + 2 LARS jpg | 10 | 4.5 MB | Keep, thesis candidates |
| `Monoliths_Verify` | 17 | 74 MB | Showcase subset |
| `Lab6_C1_Verify` | 32 | 59 MB | Mostly debug |
| `Breakwater_Verify` | 26 | 47 MB | Showcase subset |
| `Atoll_Verify` | 18 | 42 MB | Showcase subset |
| `Lab6_RainShadowFix_Verify` | 24 | 39 MB | Debug chain, keep best 3-4 |
| `Atoll2B_Verify` (Calm Lagoon) | 28 | 31 MB | Showcase subset |
| `SpireA0_Verify` | 10 | 27 MB | Showcase subset |
| `Lab6_ShadowMoonFix_Verify` | 17 | 26 MB | Debug chain |
| `Lab6_NightFix_Verify` | 11 | 25 MB | Before/after pair is useful |
| `Lab6_EnvPolish_Verify` | 14 | 21 MB | 01-07 before, 10-16 after. Keep pairs |
| `Lab6_C2_Verify` | 21 | 18 MB | Keep PIE json plus 2-3 shots |
| `Lab6_D_Verify` | 11 | 9.8 MB | Keep PIE json plus 2 shots |
| `Lab6_RainFix_Verify` | 2 | 3.7 MB | Superseded by RainShadowFix |
| `Lab6_Verify` | 8 | 3.0 MB | Keep: holds the PIE json evidence (EnvCore, Reload) |
| `ClaudeExport` | 103 | 38 MB | 33 `.t3d`, 38 png, 10 json, 7 py/cpp: a UE-export staging area, not documentation |
| `ClaudeBackup_*` | 15 dirs | 4.5 MB | Code safety backups, not docs. Leave alone |
| `Backup_Favela_Stair_2026-11-15` | 6 | 4.6 MB | Safety backup, leave |

Other `Saved/` stray files: `Report_LR5_new.docx` (5.8 MB) and `Report_LR5_backup_before_Ris3.docx` (4.8 MB), both 2026-11-11, the working and backup copies of the Lab 5 report, living outside `Docs/`; `commit_msg.txt`; `Saved/Lab3/` (old scratch: `backup_v2_*`, polling `.py`, `build.log`, `daemon_preview.png`).

### 1.3a Exact and near duplicates (md5-verified on disk)

| Copy A | Copy B | Result |
|---|---|---|
| `Claude outputs/build_spire_a0.py` | `Tools/build_spire_a0.py` | **identical** |
| `Docs/Lab3/Lab3_HUD_Enemies_Energy.md` | `Saved/Lab3/Lab3_HUD_Enemies_Energy.md` | **identical** |
| `Docs/Ocean Optics Setup Lvl_FirstPerson.md` | `Saved/ClaudeExport/xfer/v7_doc.md` | **identical** |
| `Docs/Ocean Optics Setup ...md` (16.7 KB) | `Saved/ClaudeExport/ocean_doc_v2.md` (12.7 KB) | different: v2 is an older draft |
| `Saved/Report_LR5_new.docx` | `Saved/Report_LR5_backup_before_Ris3.docx` | different: backup is the pre-edit copy |

### 1.4 Project Knowledge (40 docs) vs disk

**Project-only (no copy found in `Docs/`, `Claude outputs/`, or the `Saved/` locations searched): 26 docs.** These are the orphan-risk set.

- Core: `AOS_DK_Master_Overview.md`, `AOS_PontoonHub_Urban_Bible_EN.md` (about 75 KB), `AOS_TowerA_Spatial_Bible_EN.md` (about 60 KB), `AOS_Subdrone_attacker_setup_EN.md` (about 11 KB), `claude/AOS_LARS_RoboticArm_Rig_EN.md`.
- Reports (21): Lab6 ShadowMoonFix, Lab6 RainShadowFix, Lab6 C2 Animated Objects, Lab6 NightFix, Atoll Stage2B CalmLagoon, Atoll Stage2A Breakwater, Atoll Stage2 City, Favela Tier B Stair Landing Fix, Monoliths Stage2, Reaper Evasion Diagnostic, Lab5 Deploy PIE, Lab5 Phase2 BT Nodes, Lab5 Reaper Pike DCC, Projectile Visibility FirstShot, LARS DockSequence, Headlights Interact Teleport, Lab4 TransitShafts, Lab3 Interactables, FluidPhysics Refactor, C01 Home A03, DeficitKit. (Names are as in Project; the count of 21 excludes the two with a disk twin: Asset Audit and SpireA0 report.)
- The Lab6 ones partly overlap the short `Docs/Lab6/*` reports by topic, not by content.

**Both places (14):** CargoPod, GIS_BusCoupler, SomaLock, Lab5 spec, Lab6 spec, Asset Audit, SpireA0 report, Ocean Optics, Lab3, and the 5 `claude/Tools/*.py`, which all exist in `Tools/` (`build_spire_a0.py`, `max_build_Monoliths_Kit.py`, `max_build_SpireA0_Kit.py`, `ue_build_Monoliths.py`, `ue_build_SpireA0_Megastructure.py`).

**Disk-only (should be in Project or at least in a thesis index):** the six `Docs/Lab6/*` short reports, the Lab 3 `.docx`, the template, `Atoll_Stage1_WIP/NOTES.md`.

### 1.5 Project Knowledge bloat

Approximate weight is from reads; the Project tool gives no per-doc sizes.

| Group | Approx. size | Why it burns tokens | Recommendation |
|---|---|---|---|
| 5 `claude/Tools/*.py` | about 260 KB | Source code. Lives in `Tools/` on disk. Largest single waste (about 90% of the Project) | **Remove from Project** |
| `build_spire_a0.py` alone | about 100 KB | Triple-stored (Tools, Claude outputs, Project) | Remove from Project, delete the `Claude outputs/` copy in Phase 2 |
| Lab5 AI Bots spec | about 86 KB | Implemented, closed (Reaper delivered, PIE passed). Appendix A9 is the only open item | Remove from Project, keep on disk under `02_Specs` |
| Lab6 Animations spec | about 37 KB | Implemented across chats A-D | Remove from Project, keep on disk |
| Fix-chain reports (RainShadow, ShadowMoon, NightFix, Favela stair, Projectile visibility, Reaper evasion, Lab5 Deploy/Phase2/Pike) | about 3-10 KB each | History of resolved bugs | Remove from Project after a disk copy exists |
| `AOS_Subdrone_attacker_setup_EN.md` | about 11 KB | Ammo numbers (18+54) are superseded by Lab3 §13 (32x8). Actively misleading | **Fix, or fold into Lab3, then remove** |
| `Asset_Audit_2026-11-10` | small | Superseded by later Atoll, Spire, Monoliths work | Remove |

Note on the quota: 289 KB is only 14% of 2 MB, so the cost is context-window tokens per chat, not storage. Removing the code files alone would cut the Project by roughly 90%.

---

## 2. Coverage and gap check (code and tools vs docs)

### 2.1 `AOS_DK_Master_Overview.md` is out of date

| Gap | Evidence |
|---|---|
| No section for Lab 5 (AI bots, Reaper, BT nodes) | Lab5 spec Appendix A9 explicitly says "add Reaper to Master Overview §6.1/§1.2". Not done |
| No section for Lab 6 (sky, weather, rain, night, wind turbines, gate beacons, harbour skiff) | Spec and 6 reports exist, Overview silent |
| No Atoll, Breakwater, Calm Lagoon, Spire A0, Monoliths | 8 reports in Project, none referenced |
| §7.2 Tier 2 still lists Lab 3/4 items as in progress | Lab3 doc §11-14 and the Lab4 TransitShafts report show them done |
| Links to `AOS_Guardian_Kinematics.md` | **Does not exist** on disk or in Project. Dead link |
| Bible names without `_EN` | Actual files are `..._Bible_EN.md`. Links break |
| No FallRecovery, Teleport, Headlights/Interact | Reports exist, no Overview entry |

### 2.2 Code present, doc coverage thin

`Source/AOS_DK/` has 8 top-level areas (`Core`, `Enemies`, `Environment`, `Gameplay`, `Player`, `Puzzles`, `Submarine`, `Systems`) and about 163 files. Implemented and reported but absent from any "system index": Reaper enemy, Lab 6 environment/sky/weather/Atoll classes, `AAOSGateBeacon`, FallRecovery, Teleport, Interactables, `Systems/Dock/LARS`, Terminal, Player. There is **no single code-to-doc map**; a reader must infer it from report names.

### 2.3 Planned in docs but absent in code (do not present as implemented)

`UAOSDKLevelValidationLibrary`, `AAOSLARSStation`, `UAOSHeaveCompensatorComponent`, `UAOSDepthStreamingSubsystem`, `AAOSPneumoHatch`, `AAOSInductiveCoupler`, `AAOSRoomVolume`, `BP_AOS_HermeticDoor`. These need a "Planned / not yet implemented" marker in the Overview so a thesis reader does not take them as delivered.

### 2.4 Other inconsistencies

- Ammo: Subdrone doc (18+54) vs Lab3 §13 (32x8).
- Two Lab 3 filenames for the same content (`Lab3_HUD_Enemies_Energy.md` on disk, `AOS_DK_Lab3_EN.md` in Project), likewise Ocean Optics.
- Terminal: CLAUDE.md describes a 3-layer rebuild (`WBP_TerminalScreen` -> `ATerminalActor` -> `UTerminalWorldSubsystem`, `/dev/` VFS). No terminal spec exists in Docs or Project. **Undocumented system.**
- Lab 4 and Lab 5 have no `.docx` submission on disk apart from the `Saved/Report_LR5*.docx` working copies.

---

## 3. Script reference safety check (`Tools/*.py`)

Hard-coded paths that **will break** on reorganization:

| Script | Reference | Must change if moved |
|---|---|---|
| `generate_lab5_report.py` | `Docs/Звіт_ЛР5_ШІ_Боти_Ігор_Брайченко.docx` (output), `Docs/Templates/Шаблон_звіту_ПРІ_2026.docx`, `Claude outputs/SK_OOMReaper_preview.png` | template, output dir, screenshot |
| `generate_lab6_report.py` | output `Docs/Звіт_ЛР6_Анімації_Ігор_Брайченко.docx`; sources `Docs/AOS_Lab6_Animations_Specification_EN.md`, `Docs/Lab6/*.md`, `claude/AOS_Lab6_RainShadowFix_Report...` | spec path, Lab6 dir, RainShadow report path |
| `generate_lab_report.py` | template `Docs/Templates/...`, output `Docs/Звіт_ЛР_Взаємодія_з_Акторами_Ігор_Брайченко.docx`, screenshot `Claude outputs/SomaLock_front34.png` | template, output, screenshot |

Comment-only (harmless): `max_build_Atoll_Kit.py` (lines 19, 22 -> `Claude outputs/Atoll_Stage1_WIP/`), `max_build_SK_OOMReaper.py`, `max_build_SM_WPN_SigkillPike.py` (Lab5 spec), `max_build_SK_WindGen.py` (Lab6 spec §4.1).

Runtime outputs under `Saved/` (`Saved/Lab6_Verify/*.json`, `Saved/Lab6_C2_Verify/...`) are written by `pie_test_*.py` and quoted in reports. **Do not move `Saved/*Verify*` folders**; copy curated shots instead.

**Mitigation for Phase 2:** edit the three generator scripts to a single `DOCS = Path("Docs")` constant block pointing at the new layout, and update the four comment references. No shims or symlinks needed. Re-run `python -m py_compile` on the three files as a check; do not regenerate the `.docx` files.

---

## 4. Proposed layout under `Docs/`

```
Docs/
  README.md                        <- index: what lives where, reading order
  00_Master/
    AOS_DK_Master_Overview.md      <- updated (Lab5, Lab6, Atoll, Spire, Monoliths, Breakwater, Lagoon)
    AOS_DK_Systems_Index.md        <- NEW: C++ class / system -> spec -> report map
  01_Bibles/
    AOS_TowerA_Spatial_Bible_EN.md
    AOS_PontoonHub_Urban_Bible_EN.md
    AOS_DK_Ocean_Optics_Setup_EN.md        (renamed from "Ocean Optics Setup Lvl_FirstPerson.md")
    AOS_DK_Lab3_EN.md                      (renamed from Lab3_HUD_Enemies_Energy.md)
    AOS_Subdrone_attacker_setup_EN.md      (ammo corrected or merged into Lab3)
    Assets/  CargoPod, GIS_BusCoupler, SomaLock, LARS_RoboticArm_Rig
  02_Specs/
    AOS_Lab5_AI_Bots_Specification_EN.md
    AOS_Lab6_Animations_Specification_EN.md
  03_Reports/                       <- chronological, prefix YYYY-MM-DD, thesis-ready
    2026-11-10_*  (C01_Home_A03, DeficitKit, FluidPhysics, Lab3_Interactables, Lab4_TransitShafts,
                   Headlights_Interact_Teleport, LARS_DockSequence, Asset_Audit)
    2026-11-11_*  (Lab5: Reaper_Pike_DCC, Phase2_BT_Nodes, Deploy_PIE, Projectile_Visibility)
    2026-11-12_*  (Reaper_Evasion_Diagnostic)
    2026-11-13_*  (SpireA0)
    2026-11-14_*  (Monoliths_Stage2)
    2026-11-15_*  (Atoll Stage2, 2A Breakwater, 2B CalmLagoon, Favela_Stair_Landing_Fix)
    2026-11-16_*  (Lab6 B, C1, C2, D, EnvPolish, NightFix)
    2026-11-17_*  (Lab6 RainShadowFix, ShadowMoonFix)
    Atoll_Stage1_WIP_NOTES.md      (from Claude outputs, marked historical)
  04_Academic/
    Templates/Шаблон_звіту_ПРІ_2026.docx
    Lab3/Звіт_Лабораторна_3_Брайченко_ПЗ-43.docx
    Lab5/Report_LR5_new.docx  (+ backup_before_Ris3 under Lab5/_backup/)
    Lab6/  (generated by script; .docx are git-ignored, back up manually)
  05_Screenshots/
    Showcase/    <- thesis-grade, 1920px, named  <area>_<what>_<YYYY-MM-DD>.png   (target 60-80 files)
    Evidence/    <- one before/after pair + PIE json per fix, grouped by report
    RawIndex.md  <- table: original Saved/ path, size, keep/archive verdict. Raw files stay in Saved/
```

Rules for the new layout:
- Move by **copy first**, delete only after the user approves a separate delete step (deletion is also blocked by default on this machine).
- `Saved/*Verify*` stay where PIE scripts write them; `05_Screenshots` holds curated copies only.
- Un-ignore the docs: add `!Docs/` handling (or a separate `Docs` git repo / backup) so the thesis material gets history. Needs the user's decision; `.gitignore` is not touched without consent.

### 4.1 Lean Project Knowledge set (target about 120-140 KB, from 289 KB)

**Keep (6-7 docs):** updated `AOS_DK_Master_Overview.md`, new `AOS_DK_Systems_Index.md`, `AOS_TowerA_Spatial_Bible_EN.md`, `AOS_PontoonHub_Urban_Bible_EN.md`, `AOS_DK_Lab3_EN.md`, `AOS_DK_Ocean_Optics_Setup_EN.md`, and `AOS_Subdrone_attacker_setup_EN.md` only if corrected.

**Remove from Project via the UI (only after Phase 2 confirms a disk copy of each):**
1. The 5 `claude/Tools/*.py` (about 260 KB).
2. `claude/AOS_Lab5_AI_Bots_Specification_EN.md`, `claude/AOS_Lab6_Animations_Specification_EN.md`.
3. The 21 other `claude/AOS_*_Report_*.md` fix and build reports.
4. `claude/AOS_DK_Asset_Audit_2026-11-10.md`.
5. Optionally CargoPod, GIS_BusCoupler, SomaLock, LARS_RoboticArm_Rig (asset specs, implemented). Keep only if you still edit those assets.

The Project tool cannot delete uploaded files, so removal is a manual UI step.

---

## 5. Phase 2 checklist (do not start without an explicit "OK")

1. **Backup first:** copy the 15 `Docs/` files plus the 2 `Claude outputs` md files to `Docs/_pre_reorg_backup_2026-12-06/` (copy, no deletion).
2. **Export the 26 Project-only docs to disk** with `project_read` into the layout above. Verify counts: all 40 Project docs accounted for.
3. Create folders, `mv` the disk files, apply the renames in section 4.
4. Patch the 3 generator scripts and 4 comment references (diffs only); `py_compile` check.
5. Copy curated screenshots; write `05_Screenshots/RawIndex.md`. No raw file is moved or deleted.
6. Rewrite the Master Overview (new §Lab5, §Lab6, §Atoll/Breakwater/Lagoon, §Spire/Monoliths, planned-vs-implemented table, fix dead link and filenames, update Tier 2), write `AOS_DK_Systems_Index.md`, write `Docs/README.md`.
7. `project_write` the updated Overview and Systems Index back to Project.
8. Report to the user the list of Project docs to remove through the UI.
9. Optional, needs a separate approval and `device_request_delete_permission`: remove the md5-identical duplicates (`Claude outputs/build_spire_a0.py`, `Saved/Lab3/Lab3_HUD_Enemies_Energy.md`, `Saved/ClaudeExport/xfer/v7_doc.md`, `Saved/ClaudeExport/ocean_doc_v2.md`).

## 6. Decisions needed from the user

1. Approve the layout in section 4 (names, numbering, date prefixes)?
2. May the Project Knowledge docs be exported to `Docs/` (yes/no)?
3. Un-ignore `Docs/` in git, or keep a separate backup route?
4. Screenshot curation: auto-select by naming and "final" markers, or review a contact sheet first?
5. Should the 4 md5-identical duplicates (section 5, step 9) be deleted, or only listed?

## 7. Verification notes

- md5 results in section 1.3a are from this session. Sizes for disk files are exact (`ls`, `du`).
- Project doc sizes and the "26 Project-only" count are name-based; the bibles, Overview, Lab3, Subdrone, Ocean Optics, Lab5 and Lab6 specs were read in full. Other reports were not opened, so their "resolved / superseded" status rests on filename and date.
- `Saved/ClaudeExport` (103 files) was only scanned by extension; no doc reports were found there.

---

## Phase 2 outcome and corrections (2026-12-06)

### Corrections to Phase 1
| Phase 1 statement | Correct |
|---|---|
| Disk `Ocean Optics Setup Lvl_FirstPerson.md` and `Lab3/Lab3_HUD_Enemies_Energy.md` are the Project's `_EN` docs (same name/size) | **Wrong.** They are the Ukrainian originals. The Project `_EN` docs are separate documents. Disk files were renamed `AOS_DK_Ocean_Optics_Setup_UA.md` / `AOS_DK_Lab3_HUD_Enemies_Energy_UA.md`, and the `_EN` docs were exported too. |
| 26 Project-only docs | **28** Project-only docs exported (the two `_EN` docs above were added). |
| Step 9 listed `Saved/ClaudeExport/ocean_doc_v2.md` among the md5-identical duplicates | **Wrong.** §1.3a already says it differs (older draft). It was **not** deleted. Exact duplicates that were deleted: 3. |

### What was done
- New layout `Docs/00_Master … 05_Screenshots`; 28 Project-only docs exported to disk; every transferred file was md5-compared (container vs device). **Limit:** Project docs were read inline and re-written, so the md5 check proves the transfer only, not that the text equals the Project original.
- Master Overview rewritten (Lab 5, Lab 6, Spire A-0, Monoliths, Atoll, Breakwater, Calm Lagoon, FallRecovery, LARS); `AOS_DK_Systems_Index.md` created; dead link `AOS_Guardian_Kinematics.md` marked `[PLANNED]`; planned-only classes marked (Overview §8).
- Subdrone doc: ammo fixed to 32-round ring + 7 reserve magazines (`18+54` kept only as the v2 history note).
- Generators `Tools/generate_lab{,5,6}_report.py` and 4 `max_build_*` comments re-pointed to the new paths; `py_compile` passed; originals kept in `_pre_reorg_backup_2026-12-06/`. The generators were **not run** (the new `.docx` output path is untested).
- `.gitignore`: only `Docs/README.md`, `00_Master/`, `01_Bibles/` (not `*_UA.md`), `02_Specs/`, `03_Reports/` are tracked; checked with `git check-ignore`. Nothing was committed.
- Screenshots: 69 files copied by filename into `05_Screenshots/Showcase` (40) and `Evidence` (29), md5-checked; `RawIndex.md` written. `Saved/*Verify*` untouched.
- Deleted (md5 re-checked with `cmp` immediately before `rm`): `Claude outputs/build_spire_a0.py`, `Saved/Lab3/Lab3_HUD_Enemies_Energy.md`, `Saved/ClaudeExport/xfer/v7_doc.md`; removed empty `Docs/Lab3`, `Docs/Lab6`, `Docs/Templates`.

### Findings still open
- Further exact duplicates found by a second md5 pass, **not deleted** (outside the approved list): `Saved/ClaudeExport/xfer/v8_aos_ocean_setup.py` = `Tools/aos_ocean_setup.py`; `Claude outputs/Atoll_Stage1_WIP/NOTES.md` = `Docs/03_Reports/2026-11-15_Atoll_Stage1_WIP_NOTES.md`; and inside `03_Reports/`, `2026-11-16_AOS_Lab6_NightFix_Report.md` = `2026-11-16_Lab6_NightFix_ShortReport.md` (identical bytes; keep one).
- `2026-11-13_AOS_SpireA0_Build_Report.md` header says the script was not yet run; later reports show 27/27 verified. Header not edited.
- `UTerminalWorldSubsystem` is absent from `Source/`; the 3-layer terminal/VFS is partial (`ATerminalActor`, `UTerminalDeviceComponent` only).
- Lab 5 / Lab 6 spec files on disk were not compared with the Project copies.
- Overview hero-asset mapping ("Evacuation Airlock Hatch" ≈ SomaLock breach) is an assumption to confirm.
- `Tools/__pycache__/*.pyc` (created by `py_compile`) could not be removed before delete permission was granted; the folder is git-ignored.
