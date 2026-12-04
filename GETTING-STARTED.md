# Getting started — setup status

This folder started from a generic spec template, was first adapted to another product (RMS), and was re-targeted to **WhizEats POS Lite** on 2026-11-05. This file tracks what is done and what is still open.

## Done

- Names, folder paths and the WhizEats stack (Laravel 12 API, MySQL, React Native app, Blade super-admin panel) are filled in across the folder.
- Platform notes use the fixed sub-sections: POS API, Data — MySQL, POS app, Super-admin panel, Integrations (see [`conventions.md`](./conventions.md#platform-notes)).
- Developer test categories are set for this API: authentication, account state, **restaurant isolation**, role, super-admin boundary, input validation, business-rule bypass, over-posting, concurrency, rate limiting, injection, error hygiene.
- The real response shapes, rate limits and known security gaps of the API are recorded in [`project-overview.md`](./project-overview.md#api-conventions).
- [`features/template/`](./features/template/) holds the skeleton for a new feature, including tester and developer test-case files.

## Still open

1. ~~**Fill in `project-overview.md`**~~. Done 2026-11-13: the product description, role matrix, POS app languages and out-of-scope list are written. The glossary's ordering and billing rules (channel codes, variants, tax, discount, bill arithmetic, numbering, payment types) were added the same day from the code and the feature specs.
2. ~~**Feature order**~~. Done: AUTH first, then all 18 features in `project-overview.md` → Core features (2026-11-05 to 2026-11-12).
3. ~~**Developer test runner**~~. Done 2026-11-13: PHPUnit 11 feature tests in `laravel-pos-api/api/tests/Feature/<FeatureFolder>/`, one class per use case, one method per case ID.
4. ~~**Super-admin panel scope**~~. Done 2026-11-12: in scope, split across ONB, RST, STAFF, TBL, MENU and ADM.
5. ~~**Implementation folder**~~. Done 2026-11-13:
   - `laravel-pos-api/api/specs/README.md` and `POS_APP-kot/specs/README.md` are created. The feature sub-folders come with each first plan.
   - The API repo has a new `CLAUDE.md` (project facts + spec rules), and `POS_APP-kot/CLAUDE.md` has the spec rules appended.
   - **Open follow-up:** the PHPUnit runner needs a MySQL test database built from `db_script`, because `phpunit.xml` uses in-memory SQLite. Make that the first step of the first plan. *Done 2026-12-02 (MySQL `pos_phpunit`; see item 9).*

   The original item read: create `laravel-pos-api/api/specs/` with the first plan. Add a `CLAUDE.md` to the API repo and merge [`_for-implementation-repos/CLAUDE.md`](./_for-implementation-repos/CLAUDE.md) into both repos' `CLAUDE.md`.
6. ~~**Decide what `api/openapi.yaml` is**~~. Decided 2026-11-13: it will be **generated from the Laravel code** (e.g. Scribe) when a developer adds a generator to the API repo in a later plan. Until then it is a placeholder. Each feature's `api-contract.md` is the contract, and it wins over any generated file.
7. ~~**Git.**~~ Checked 2026-11-13, re-checked 2026-11-24: this folder **is** a git repository.
   - Branch `main`, remote `origin` on GitHub (`WIzEats_Lite_Spec`). All 18 features and the setup are committed; the 2026-11-24 re-sync is uncommitted until someone commits it.
   - A `.gitignore` was added (personal `.claude/settings.local.json`, OS and editor files).
   - The API repo (`C:\xampp82\htdocs\laravel-pos-api\api`) **is** a git repository (branch `dev`, commit `d54d6c8` at the re-sync). The app (`D:\whizeats_Lite_Spec\frontend\POS_APP-kot`) is **not**, so app changes can't be diffed — re-check screens against `ui-ux.md` directly.
8. ~~**Re-sync with the code (2026-11-24).**~~ Done 2026-11-24: every feature and `project-overview.md` re-checked against API commit `d54d6c8`, `POS_APP-kot` and `db_script/pos_stage.sql`. Stance: **today's code plus a target for every known bug** ([conventions.md → Decision status](./conventions.md#decision-status)); the work list is the [bug-fix index](./project-overview.md#bug-fix-index-all-features-2026-11-24).
9. **Implementation-repo set-up — open again (found 2026-11-24).** At the current locations, the API repo has no `CLAUDE.md` and no `specs/README.md` (since 2026-12-02 it has `specs/<feature>/` folders, with bug reports for `auth` and `onboarding`), and `POS_APP-kot/CLAUDE.md` has no "Specs" section and there is no `POS_APP-kot/specs/`. The 2026-11-13 merge was done in the repos' earlier locations. To do (in the code repos, with the developer): merge [`_for-implementation-repos/CLAUDE.md`](./_for-implementation-repos/CLAUDE.md) into both, and create `specs/README.md` in each. The PHPUnit MySQL test database (item 5) is done since 2026-12-02: `phpunit.xml` points at MySQL `pos_phpunit`, built from `db_script/pos_stage.sql`; tests exist for AUTH (`tests/Feature/Auth/`) and ONB (`tests/Feature/Onboarding/`).
10. ~~**Re-sync (2026-12-02).**~~ Done: API commits `6a990c9`…`815855e` (2026-11-30 to 12-01) and the dump of 2026-12-02. New feature CFG (`GET /api/app-configuration`, table `app_configuration`); table / zone names on the running order (ORD) and History (HIST), with ORD-D5 / HIST-D4 for rooms; `bill_items.created_at` now set (BILL).
11. ~~**Re-sync after the AUTH / ONB fixes (2026-12-02).**~~ Done: API commits `ee7813b` and `eef528c`. Fixed in code: AUTH-D5, D7, D10, D11, ONB-D1, ONB-D2, X-D9, and the server part of AUTH-D2 / X-D2 (the tenant middleware now refuses switched-off users and unapproved or switched-off restaurants), so the `Fails until AUTH-D2` tags were removed from the developer cases of every feature. Left: the app part of AUTH-D2 (sign out / Pending-approval on those 403s) — tester cases AUTH-06-T04, T06, T07, ONB-02-T13, STAFF-03-T05 keep their tag. `POS_APP-kot` unchanged.
12. ~~**AUTH-D2 fixed in the app (2026-12-02).**~~ Done: the `POS_APP` axios interceptor now handles the three X-D2 403 messages — `Your account is inactive.` / `Your restaurant is inactive.` sign out to Login with the message in red; `Your restaurant is not approved.` keeps the session and shows Pending-approval. AUTH-D2 / X-D2 are fully fixed; the `Fails until AUTH-D2 is fixed` tags were removed from AUTH-06-T04, T06, T07, ONB-02-T13, STAFF-03-T05 and their copies in `Frontend-Test-Cases/`.
13. ~~**Re-sync after the RST fixes (2026-12-02).**~~ Done: API commit `3912b78` and the frontend developer's app fixes. Fixed in code: RST-D2 (API saves `enableKOT` / `invoicePrefix`, `enableKot` alias; the app save leaves out `serviceChargePercent` and `companyAddress`), RST-D3 (`role:owner` on `updateDetails` — new reusable `role` middleware, the first X-D1 piece; phone menu shows Profile to owners only), RST-D4 (validation, 404s, config row created, panel sends `Accept: application/json`), RST-D5 (panel config save switches the Delivery / Room Service channels). RST-D6 accepted: no sync script. `Fails until` tags removed from all RST cases. The app part was reported fixed by the frontend developer; `POS_APP-kot` on this machine is not updated, so it wasn't re-read.
14. ~~**Re-sync after the STAFF fixes (2026-12-02).**~~ Done: API commit `54aa1d8`. Fixed in code: STAFF-D2 (update owner-only, scoped to the caller's own waiters / chefs, 404 otherwise), STAFF-D3 (create owner-only, role chef / waiter, used phone → 422), STAFF-D6 (panel user edit validated, 404s, page sends `Accept: application/json`), X-D1 on the list (waiter / chef see only their own row), and the **server** part of STAFF-D5 (limit enforced in a transaction that locks the restaurant row). `Fails until` tags removed from those cases. Still open: the app part of STAFF-D5 (the Active switch should show the limit toast instead of the Activate dialog) — tester case 03-T06 keeps its tag; the frontend developer updates the spec for it. `POS_APP-kot` was not re-read.
15. ~~**Re-sync after the TBL fixes (2026-12-02).**~~ Done: API commit `5fa3207`. Fixed in code: TBL-D2 (zone / table integrity checks, 404s, unique names, deleting a zone deletes its tables, panel routes validated and whitelisted, `Accept: application/json` on the pages), TBL-D3 (`role:owner` on the whole `tables` group), TBL-D4 (one row per table, working `tableId` / `zoneId` filters). `Fails until` tags removed from those cases. Still open: TBL-D5, the app's Add / Edit Zone sheet (stay open, show the server message) — tester cases 01-T07, T09, T10 keep their tag; the frontend developer updates the spec for it. `POS_APP-kot` was not re-read.
16. ~~**Re-sync after the MENU and ROOM fixes (2026-12-03).**~~ Done: API commit `e4aa9e2`. Fixed in code: MENU-D3 (panel Items / Categories pages work, validated, 404s, cascade), MENU-D4 (roles, limits, 404s, filters, deleted items), MENU-D5 (real PNG / JPEG ≤ 2 MB check, honest 422 / 500, replaced files deleted), ROOM-D2 (`role:owner` / `role:owner,waiter`; a waiter's `roomSave` only `{ roomId, status }`), ROOM-D4 (filters, room move, one row per room), and the API parts of ROOM-D3 (floor / room integrity checks) and ROOM-D5 (`includeInactive`, owner only). `Fails until` tags removed from those cases. Still open, all in the app and left to the frontend developer: MENU-D6 (Edit Category keeps the description — 01-T09), ROOM-D6 (Floor / Room sheets show save errors — 01-T08, T09, 02-T08), ROOM-D3 (form refuses capacity 0 — 02-T04), ROOM-D5 (Room Management sends `includeInactive` — 02-T01, T07). `POS_APP-kot` was not re-read.
17. ~~**App fixes for STAFF, TBL, MENU, ROOM and RST (2026-12-03).**~~ Done: `POS_APP` (not yet committed). Fixed in the app: STAFF-D5 (the switch shows the limit toast), TBL-D5 and ROOM-D6 (the Zone, Floor and Room sheets stay open and show the server message), ROOM-D3 (room capacity at least 1), ROOM-D5 (Room Management lists inactive rooms, faded), MENU-D6 (Edit Category keeps the description). RST-D2's app part, recorded as fixed in item 13, was re-checked: the app still sent `serviceChargePercent` and `companyAddress` as `null` and leaves them out only since this change. The `Fails until` tags of STAFF-03-T06, TBL-01-T07, T09, T10, MENU-01-T09, ROOM-01-T08, T09, ROOM-02-T01, T04, T07, T08 were removed, and the copies in `Frontend-Test-Cases/` re-synced.
18. ~~**Re-sync after the ORD and IMPEX fixes (2026-12-04).**~~ Done: API commit `41dd0f7`. Fixed in code: ORD-D1 (names and prices from the menu; items, channel, table, room checked → 422), ORD-D4 (`Idempotency-Key` via the cache, only 2xx replayed; 409 for a second running order; `role:owner,waiter` on the four endpoints; 404 `Order not found` with `data: null`; 500 `Something went wrong` without `error`; optional `kotNote`), ORD-D5 (`roomName` / `floorName`), the server part of ORD-D3 (restaurant-row lock before numbering; customer fields saved, required for Delivery), IMPEX-D2 (per-file counts and skipped rows, no duplicates on re-import), IMPEX-D3 (row value rules, owner only, 500 `Import failed` with rollback, export errors without `error`) and the unquoted export header. ORD-02-D07 corrected to `quantity: 1000000` (`100000` fits `decimal(10,2)`). `Fails until` tags removed from those cases; ORD-02-T07 and T08 are untagged too (server side done; the app already sends the key and shows the server's message, per the spec — not re-checked). Still open, in the app and left to the frontend developer: ORD-D3's customer block by channel code — 02-T05. The copies of ORD-02-T07 / T08 in `Frontend-Test-Cases/` still carry their tag. `POS_APP-kot` was not re-read.

Find the remaining TODO callouts with:

```sh
grep -rn "TODO" . --include="*.md" --include="*.html" --exclude-dir=template
```

## Writing a feature

```sh
cp -R features/template features/<feature-name>
```

Then in the new folder:

- Rename `01-use-case.md` to `01-<actual-slug>.md`, and the test-case files to match
- Replace `{{FEATURE_NAME}}` and `{{FEATURE_CODE}}` wherever they appear
- Fill in the TODO callouts
- Read `conventions.md` once before drafting

## Skills

Run Claude Code inside this folder so the skills under `.claude/skills/` auto-discover. Start with `spec-intake`, then `feature-spec-from-figma`. Use `grill-me` to pressure-test a plan.
