# Import & export — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-04 (API commit `41dd0f7`: IMPEX-D2 and IMPEX-D3 fixed).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/data/import` | `auth:sanctum`, `restaurant.tenant`, `role:owner` | none | owner | [01](./01-import-csv.md) |
| `POST /api/export/zones`, `/export/menu`, `/export/floors` | same | none | owner | [02](./02-download-template.md) |

Owner only since 2026-12-04 (IMPEX-D3); others → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`. The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

## `POST /api/data/import`

`multipart/form-data`:

| Field | Rule |
|---|---|
| `zone_file` | optional; file; mimes `csv`, `txt`; ≤ 10 240 KB |
| `menu_file` | same |
| `floor_file` | same |
| — | at least one of the three |

| Situation | HTTP | Body |
|---|---|---|
| Processed (rows created or skipped) | 200 | `{ "status": true, "message": "Import completed successfully", "data": { … } }` (`data` below; since 2026-12-04, IMPEX-D2) |
| No file | 422 | `{ "status": false, "message": "At least one CSV file is required.", "errors": { "file": [...] } }` |
| Wrong type | 422 | `message`: `The <zone file|menu file|floor file> field must be a file of type: csv, txt.` |
| Too big | 422 | `message`: `The <…> field must not be greater than 10240 kilobytes.` |
| Not a file (a text field) | 422 | `message`: `The <…> field must be a file.` |
| Unexpected failure | 500 | `{ "status": false, "message": "Import failed", "data": null }`; the whole import is rolled back, nothing written (IMPEX-D3, since 2026-12-04; before, 400 with the exception text and earlier rows kept) |

**`data` (IMPEX-D2):**

```json
{
  "zone":  { "created": 3, "skipped": 1 },
  "menu":  { "created": 0, "skipped": 0 },
  "floor": { "created": 0, "skipped": 0 },
  "skippedRows": [ { "file": "zone", "line": 4, "reason": "Capacity must be a whole number of at least 1" } ]
}
```

Only the files sent appear as keys. `created` counts tables / items / rooms (not zones, categories, floors). `line` counts the header as line 1. A completely blank line is ignored (no count, not listed) but still counted for the line numbers.

**Row checks (IMPEX-D3) and reasons.** Rows are read by position; see [01](./01-import-csv.md) for each file's columns. The first failing check gives the reason:

| File | Check (in this order) | `reason` |
|---|---|---|
| all | parent name empty | `Zone name is required` · `Category name is required` · `Floor name is required` |
| all | child name empty | `Table name is required` · `Menu item name is required` · `Room name is required` |
| all | a name over 255 characters | `Name is longer than 255 characters` |
| zone, floor | capacity not plain digits (trimmed) from 1 to 2 147 483 647 | `Capacity must be a whole number of at least 1` |
| menu | `isVeg` not one of `1`, `0`, `true`, `false`, `veg`, `non-veg`, empty (any case; empty = Non-Veg) | `isVeg must be 1, 0, true, false, veg or non-veg` |
| menu | price not a plain decimal number > 0 and ≤ 99 999 999.99 (stored rounded to 2 places) | `Price must be a number greater than 0 and at most 99999999.99` |
| all | the child name already exists in that zone / category / floor (not deleted, any case, trimmed) — also an earlier row of the same file | `Table name already exists.` · `Menu item name already exists in this category` · `Room name already exists.` |

## `POST /api/export/zones` / `menu` / `floors`

No body. 200, `Content-Type: text/csv`, `Content-Disposition: attachment; filename=zone_file.csv` (or `menu_file.csv` / `floor_file.csv`). The body is one header line, unquoted, followed by a newline (since 2026-12-04; before, `fputcsv` quoted the names containing a space, e.g. `"Zone Name","Table Name","Table Capacity"`):

- zones: `Zone Name,Table Name,Table Capacity`
- menu: `Category Name,Item Name,Description,isVeg,Price,Image`
- floors: `Floor Name,Room Name,Room Capacity`

On an unexpected error: 500 `{ "status": false, "message": "Failed to export zones", "data": null }` (or `menu`, `floors`) — no `error` key (IMPEX-D3 / X-D5, since 2026-12-04; before, `{ "error": "Failed to export zones" }`).
