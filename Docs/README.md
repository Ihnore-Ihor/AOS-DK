# AOS-DK Documentation

Layout introduced 2026-12-06. Start with [`00_Master/AOS_DK_Master_Overview.md`](00_Master/AOS_DK_Master_Overview.md); find a class, its spec and its report in [`00_Master/AOS_DK_Systems_Index.md`](00_Master/AOS_DK_Systems_Index.md).

| Folder | Contents | In Git |
|---|---|---|
| `00_Master/` | Master Overview (single source of truth), Systems Index | yes |
| `01_Bibles/` | Satellite design bibles (Tower A, Pontoon Hub, Lab 3, Ocean Optics, SubDrone Attacker) and `Assets/` hero-asset specs. `*_UA.md` are the Ukrainian originals | yes, except `*_UA.md` |
| `02_Specs/` | Lab 5 (AI bots) and Lab 6 (animations) specifications | yes |
| `03_Reports/` | Build and verification reports named `YYYY-MM-DD_<Name>.md` | yes |
| `04_Academic/` | University lab reports (`.docx`, Ukrainian) and the department template | no |
| `05_Screenshots/` | `Showcase/`, `Evidence/` copies and `RawIndex.md`; originals stay in `Saved/` | no |
| `_pre_reorg_backup_2026-12-06/` | Pre-reorganisation copies of changed files | no |

## Conventions
- Status tags in the Overview: `[DONE]`, `[IN REBUILD]`, `[PLANNED]`. A class in a bible that is absent from `Source/AOS_DK/` is `[PLANNED]` (list: Overview §8).
- New report → `03_Reports/YYYY-MM-DD_AOS_<Name>_Report.md`, then add its class rows to the Systems Index.
- `Saved/*Verify*` folders are read by PIE verification scripts. Do not move or rename them.
- The lab-report generators live in `Tools/generate_lab*_report.py` and write to `Docs/04_Academic/`.
- Do not copy coordinates, mesh tables or formulas into the Overview; link to the bible.

## Git policy
`.gitignore` ignores everything under `Docs/` except `README.md`, `00_Master/`, `01_Bibles/` (without `*_UA.md`), `02_Specs/`, `03_Reports/`. `*.docx`, `Claude outputs/`, `claude/` and `Saved/` stay ignored. Ignored folders need a separate backup.
