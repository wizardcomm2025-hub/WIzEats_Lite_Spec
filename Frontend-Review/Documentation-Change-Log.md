# Documentation change log (frontend)

Every change to the frontend documents in `Frontend-Specifications/`, `Frontend-Test-Cases/` and `Frontend-Review/`, newest first. Following the folder's rule for spec edits, each entry states what changed and why, the layers affected, whether it's breaking or additive, and the test cases added, updated or removed.

When a feature's test cases change, the copies in `Frontend-Test-Cases/` must be updated in the same change and logged here ([README → Keeping the copies in step](../Frontend-Test-Cases/README.md#keeping-the-copies-in-step)).

---

## 2026-12-02 (latest) — Specifications made folder-based

**Why.** Requested: Frontend-Specifications to be folder-based, like Frontend-Test-Cases.

**What changed.** Each `Frontend-Specifications/NN-<Feature>.md` moved to `Frontend-Specifications/NN-<Feature>/README.md`, with the same folder names as `Frontend-Test-Cases/NN-<Feature>/`; `00-Frontend-Architecture` too. All links into and out of the moved files were updated (1010 links checked, 0 broken). Content unchanged.

**Breaking / additive.** Breaking for links to the old file paths only. **Test cases.** None changed.

---

## 2026-12-02 (later) — Split by screen feature

**Why.** Requested: organise the frontend documents per app screen, not as all-in-one files.

**What changed.**

- `Frontend-Specifications/02` … `06` (requirements, workflows, validation, API map, use cases) were split into **19 screen-feature files** `01-App-Start-and-Version-Check.md` … `19-How-to-Setup.md`. Each has the same sections: screens, use cases, functional requirements, workflow, field validation, API calls, server dependencies, open questions, plus the full text of any FE use case it owns. App-wide rules (error handling, states, client rules) moved to `04-App-Shell-Navigation-and-Errors.md`. `01-Frontend-Architecture.md` was renamed `00-Frontend-Architecture.md`. `README.md` is now the feature index.
- `Frontend-Test-Cases/Developer-Test-Cases.md` and `Tester-UI-Test-Cases.md` were split into **19 folders**, one per screen feature, each with its own `Developer-Test-Cases.md` and `Tester-UI-Test-Cases.md`. The column guide moved to `Frontend-Test-Cases/README.md`. End-to-end and security files stay shared.
- Links across the review documents were updated to the new files.

**Breaking / additive.** Breaking for links to the removed files only. No content was added, dropped or reworded. Totals unchanged: 579 developer and 396 tester cases (checked per feature), and 73 requirements. FR-INV-01 is listed in the README because it belongs to no screen.

**Test cases.** None added, updated or removed.

---

## 2026-12-02 — Frontend specifications and test cases created

**Why.** A frontend review was requested: are the specs generic or project-specific, what is missing, what needs correcting. The brief asked for frontend specifications plus separate developer and tester test cases, organised by use case. The review was presented and approved on 2026-12-02, with these decisions:

- build on the newest spec work (branch `backend`, commit `71a27a7`);
- use the requested folder layout, with full copies of the test cases;
- keep test results out of the spec (no Actual Result / Status columns);
- list areas the app doesn't have as gaps only.

**Baseline change (git, no commit).** The `spec/` folder was on `main` (`5f6bceb`), 3 commits behind GitHub branch `backend`. A local branch `backend` tracking `origin/backend` was checked out. No commit, no push.

**Layers.** Documentation only. No code, API, database or payload changed. No existing feature file under `features/` was changed.

**Breaking / additive.** Additive.

**Added:**

| File | Content |
|---|---|
| `Frontend-Specifications/README.md` | Index and how to use the folder |
| `Frontend-Specifications/00-Frontend-Architecture/README.md` | Stack, layout, start-up switch, phone and tablet shells, API client rules, storage, shared behaviour |
| `Frontend-Specifications/README.md` | 73 requirements (`FR-…`), each with a status and a source spec |
| `Frontend-Specifications/README.md` | Screen map by role, 13 workflows, app-wide states |
| `Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md#8-app-wide-rules-all-screens` | Field rules per form, 18 error rules, 6 gaps |
| `Frontend-Specifications/README.md#screen-features` | Every API call by screen, client rules, server dependencies |
| `Frontend-Specifications/README.md` | Catalogue of 44 in-scope use cases; new use cases FE-01 … FE-05 in the full template |
| `Frontend-Test-Cases/README.md` | Scope, IDs, statuses, priority rule, how to record results |
| `Frontend-Test-Cases/Developer-Test-Cases.md` | 552 copied developer cases in the requested columns + 27 new (`FE-01-D01` … `FE-05-D11`) |
| `Frontend-Test-Cases/Tester-UI-Test-Cases.md` | 356 copied tester cases + 40 new (`FE-01-T01` … `FE-05-T06`) |
| `Frontend-Test-Cases/End-to-End-Test-Cases.md` | 13 new flows `E2E-01` … `E2E-13` |
| `Frontend-Test-Cases/Security-and-Negative-Test-Cases.md` | Developer cases grouped by 12 security categories + FE summary |
| `Frontend-Review/Frontend-Gap-Analysis.md` | Verdict, drift, brief checklist, gaps |
| `Frontend-Review/Existing-vs-Required-Specifications.md` | Module-by-module comparison |
| `Frontend-Review/Open-Questions.md` | FE-Q1 … FE-Q20 (all open) |
| `Frontend-Review/Documentation-Change-Log.md` | This file |

**Updated:** `README.md` and `CLAUDE.md` (repo structure only: pointers to the three new folders).

**Test cases:** added FE-01-T01 … T10, FE-01-D01 … D13, FE-02-T01 … T07, FE-03-T01 … T12, FE-03-D01 … D03, FE-04-T01 … T05, FE-05-T01 … T06, FE-05-D01 … D11, E2E-01 … E2E-13. None updated or removed in `features/`.

**Corrections made while checking against the code (before publishing):**

- The owner's phone drawer groups set-up screens under a collapsible `Setup`, and Dashboard and Order History under a collapsible `Analytics`. FE-03, FE-04, 03 and the E2E paths were written to match.
- E2E-07 no longer creates a delivery order in the app: the app can't (DLV-D4). The order comes from online ordering.
- Two source defects were found while copying (duplicate `AUTH-04-T11`; unescaped `|` in AUTH-02-D17 and AUTH-04-D02). The copies flag and escape them. The feature files are unchanged (FE-Q20).
- FE-05-D01 / D02 / D04 / D09 were limited to what the code does (only cart and table check `status: false`; the logout behaviour of other screens is FE-Q16).

**Source:** app `POS_APP` branch `kot` commit `191faee` (v1.0.7); specs `71a27a7`; backend `backend\laravel-pos-api-dev` (routes and services read only).
