# 01 — Import CSV files — developer cases

Use case: [01-import-csv.md](../01-import-csv.md). Contract: [api-contract.md](../api-contract.md#post-apidataimport). Fixtures: [README.md](./README.md#fixtures).

`POST /api/data/import`, multipart, OWN-A's bearer token unless stated. "Done" = 200 `{ status: true, message: "Import completed successfully" }` plus `data` with counts and skipped rows — [api-contract.md](../api-contract.md#post-apidataimport). Line numbers count the header as line 1. No case is tagged: IMPEX-D2 and IMPEX-D3 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| IMPEX-01-D01 | — (happy path) | `zone_file` = ZONE-OK; then `showDetails` | Done; `Main Hall` lists `Table 5`; one `Garden` zone (case-insensitive match) with `G1`, `G2` | 3 tables; 1 new zone |
| IMPEX-01-D02 | — (happy path) | `menu_file` = MENU-OK; then `getMenuItems` | Done; `Veg Roll` (Veg, 120.00, description `Crispy`) in Starters; `Butter Chicken` (Non-Veg, 350.00, description empty, `imageUrl` null) in new `Mains` | 2 items; 1 new category |
| IMPEX-01-D03 | — (happy path) | `floor_file` = FLOOR-OK; then `getFloorDetails`, `getRoomsDetails {}` | Done; `Ground Floor` with `roomCount` 2; rooms `101`, `102` listed | 1 floor (`createdBy` `owner`), 2 rooms with real binary `floorId` |
| IMPEX-01-D04 | — (all three) | all three OK files in one request | Done | everything from D01–D03 |
| IMPEX-01-D05 | Input validation | `zone_file` = ZONE-BAD | Done; `data.zone` `{ created: 1, skipped: 5 }`; `skippedRows`: line 2 `Zone name is required`, 3 `Table name is required`, 4 and 5 `Capacity must be a whole number of at least 1`, 7 `Name is longer than 255 characters` | `P9` in the inactive Patio (accepted: stays hidden from Home); **no** `Lobby` zone, no `L1` / `L2` |
| IMPEX-01-D06 | Input validation / Business-rule bypass | `menu_file` = MENU-BAD | Done; `data.menu` `{ created: 2, skipped: 4 }`; `skippedRows`: line 2 `isVeg must be 1, 0, true, false, veg or non-veg`, 3 and 4 `Price must be a number greater than 0 and at most 99999999.99`, 5 `Category name is required` | only the SQL-text and `=1+1` items, stored literally, in `Mains` |
| IMPEX-01-D07 | Business-rule bypass | `zone_file` = ZONE-OK twice | Done both; second answer `data.zone` `{ created: 0, skipped: 3 }`, each `Table name already exists.` | `Table 5`, `G1`, `G2` once each; `Garden` once |
| IMPEX-01-D08 | Input validation | no fields; then only a text field `zone_file=abc` | 422 `At least one CSV file is required.`; then 422 `The zone file field must be a file.` (plus the at-least-one error) | none |
| IMPEX-01-D09 | Input validation | `zone_file` = NOT-CSV; `menu_file` = BIG | 422 `The zone file field must be a file of type: csv, txt.`; 422 `The menu file field must not be greater than 10240 kilobytes.` | none |
| IMPEX-01-D10 | Error hygiene | (a) `menu_file` = HEADER-ONLY (b) a zone file of one line with no newline and no header (its only row is skipped as the header) (c) force a failure mid-import (e.g. revoke DB insert rights after the first row) | (a)(b) Done; counts 0; nothing created (c) 500 `{ status: false, message: "Import failed", data: null }` — no exception text; nothing written | none |
| IMPEX-01-D11 | Role | WTR-A and CHF-A each import ZONE-OK | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` each | none |
| IMPEX-01-D12 | Restaurant isolation | OWN-B imports ZONE-OK | Done | rows only in REST-B; REST-A's `Main Hall` untouched |
| IMPEX-01-D13 | Authentication / Super-admin boundary | no token / `Bearer garbage` / panel cookie only → 401; `GET` → 405 | as listed | none |
| IMPEX-01-D14 | Account state | OWN-P imports; NOREST imports | OWN-P: 403 `Your restaurant is not approved.`; NOREST: 403 `Restaurant context missing` | none |
| IMPEX-01-D15 | Over-posting | add text fields `restaurantId=<REST-B>`, `createdBy=admin` with ZONE-OK | Done | rows in REST-A; `createdBy` not set from the field |
| IMPEX-01-D16 | Concurrency | two parallel imports of FLOOR-OK | both Done | `Ground Floor` once or twice and rooms 2–4 (no lock, so the duplicate check may race — decided 2026-12-04) — record |
| IMPEX-01-D17 | Rate limiting | 20 imports of HEADER-ONLY in a minute | all Done; no 429 | none |
| IMPEX-01-D18 | Injection | a zone file with `Main Hall' OR '1'='1,T9,2` and a 5 MB single field | Done (or 422 if over size) | zone named literally; no other zone touched |
| IMPEX-01-D19 | Business rule | `zone_file` = ZONE-OK and `menu_file` = MENU-OK in one request | Done; `data` = `{ zone: { created: 3, skipped: 0 }, menu: { created: 2, skipped: 0 }, skippedRows: [] }` — no `floor` key (no file sent) | as D01 + D02 |
| IMPEX-01-D20 | Business rule | `zone_file` = ZONE-DUP | Done; `data.zone` `{ created: 1, skipped: 2 }`; lines 3 (`t7`, same file) and 4 (`Table 1`, already in Main Hall) `Table name already exists.` | one `T7`; no second `Table 1` |
| IMPEX-01-D21 | Input validation | `menu_file` = MENU-VEG | Done; `created` 5 | `A1` Veg, `A2` Non-Veg, `A3` Veg, `A4` Non-Veg, `A5` Non-Veg |
