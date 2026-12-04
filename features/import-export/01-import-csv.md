# 01 — Import CSV files

## Summary

A caller uploads one, two or three CSV files in a single multipart request. The server reads them in order (zones, then menu, then floors) inside one transaction, and creates the missing zones, categories and floors and the tables, items and rooms listed. Since 2026-12-04 each row is checked first, the answer reports what was created and what was skipped and why, and a second import creates nothing new (IMPEX-D2, IMPEX-D3 — fixed in code).

## Prerequisites

- **Backend:** `POST /api/data/import` — [api-contract.md](./api-contract.md#post-apidataimport)
- **Data:** `zones`, `tables`, `item_categories`, `menu_items`, `floors`, `rooms` — [data-model.md](./data-model.md)

## Actors & preconditions

- **Actor:** the owner (others 403 since 2026-12-04 — IMPEX-D3 / X-D1).
- **Trigger:** a direct API call (no screen — IMPEX-D1).

## Main flow

1. The caller sends `multipart/form-data` with any of `zone_file`, `menu_file`, `floor_file`. Each must be a file of type csv / txt, up to 10 MB, and at least one must be present.
2. The server opens one transaction and reads each file, skipping its first line.
3. **Zone file**, per row `Zone Name, Table Name, Table Capacity`:
   1. Both names are trimmed and the row is checked (names, length, capacity, duplicate — [api-contract.md](./api-contract.md#post-apidataimport)); a failing row is skipped with its reason.
   2. The zone with that name (any case, not deleted, active or not) is found, or created with this first valid row.
   3. A table is created: active, status 0, with the row's capacity.
4. **Menu file**, per row `Category Name, Item Name, Description, isVeg, Price, Image`:
   1. The row is checked (names, length, `isVeg`, price, duplicate); a failing row is skipped with its reason.
   2. The category is found, or created with this first valid row.
   3. An item is created: active, `isVeg` from column 4, the row's price, no image.
5. **Floor file**, per row `Floor Name, Room Name, Room Capacity`:
   1. The row is checked (names, length, capacity, duplicate); a failing row is skipped with its reason.
   2. The floor is found, or created with this first valid row, with `createdBy` = the caller's role.
   3. A room is created: active, status 0.
6. A completely blank line is ignored (still counted for line numbers). An unexpected failure rolls back the whole import → 500 `Import failed`.
7. The answer is 200 `{ status: true, message: "Import completed successfully", data: { <file>: { created, skipped }, skippedRows: [ { file, line, reason } ] } }`.

Before 2026-12-04 (IMPEX-D2 / IMPEX-D3): any role could import, values were cast (`(int)` / `(float)`), only rows with an empty name were skipped (to the log), a row whose insert failed was logged and skipped, and the answer had no `data`.

## Alternative flows

- **No file.** 422 `At least one CSV file is required.`
- **Wrong type or too big.** 422, e.g. `The zone file field must be a file of type: csv, txt.` / `The zone file field must not be greater than 10240 kilobytes.`
- **Header only, or every row skipped.** 200, nothing is created, counts 0, and the skipped rows listed.
- **Same file twice.** The second import creates nothing; every row is skipped as already existing (since 2026-12-04; before, duplicated).
- **Bad values** (capacity `four` or `-3`, price `abc` or `-50`, isVeg `yes`). Skipped with a reason (since 2026-12-04; before, cast and saved as 0, -3, 0.00, -50.00, Non-Veg).
- **Columns in a different order.** They are read by position, so values land in the wrong fields; most such rows are then skipped by the checks.
- **Row in an inactive zone, category or floor.** Created there, and so hidden from Home / ordering (accepted).
- **Unexpected failure** (file unreadable, transaction error). 500 `{ status: false, message: "Import failed", data: null }`, nothing written (since 2026-12-04; before, 400 with the exception text).
- **Waiter or chef.** 403 (since 2026-12-04).

## Acceptance criteria

1. Given a zone file with `Main Hall,Table 5,4` and `Garden,G1,2`, then 200, `Table 5` is added to the existing Main Hall, and `Garden` is created with `G1`. Both show on Home.
2. Given a menu file with `Starters,Veg Roll,Crispy,1,120,` and `Mains,Butter Chicken,,0,350,x.png`, then the items are created: Veg Roll is Veg at 120.00, Butter Chicken is Non-Veg at 350.00 with no image. `Mains` is created, and both items are on the ordering screen.
3. Given a floor file with `Ground Floor,101,2`, then the floor and room `101` are created, and `getRoomsDetails {}` returns `101`.
4. Given rows with an empty name, then they are skipped and the others are imported; the answer lists them with their line numbers.
5. *(IMPEX-D2)* Given the same zone file twice, then the second answer has `created` 0 and every row skipped as `Table name already exists.`; no table exists twice.
6. Given no file, then 422 `At least one CSV file is required.`
7. *(IMPEX-D3)* Given rows with capacity `four`, price `-50` or isVeg `yes`, then they are skipped with the matching reason and nothing of theirs is created.
8. *(IMPEX-D3)* Given a waiter's token, then 403 and nothing is created.

## Platform notes

### POS API

- `ImportController::import` validates with `ImportRequest` and passes the files' temporary paths to `ImportService::import`.
- The restaurant is the caller's `users.restaurantId`.

### Data — MySQL

- One `DB::transaction`. Row checks run before any insert, so a skipped row writes nothing; an unexpected failure rolls back the whole import (since 2026-12-04; before, a failed row's statement failed on its own and MySQL kept the rest).
- `createdBy` is ignored for zones, tables, items and rooms (not fillable). It is set for floors only.

### POS app

The hidden `ImportExcelSection` (IMPEX-D1).

### Super-admin panel

None.

### Integrations

None. Errors are also sent to the Google Sheet log service.

## Configuration

PHP `upload_max_filesize` / `post_max_size` must allow 10 MB.

## Out of scope

- Updating existing tables or items from a file — not offered.

## Open questions

- None open. Related decisions: IMPEX-D2, IMPEX-D3 (both fixed 2026-12-04).
