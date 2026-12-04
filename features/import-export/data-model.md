# Import & export — data model

Sources:

- `app/Services/Import/ImportService.php`
- `app/Services/Export/ExportService.php`
- the models in TBL, MENU and ROOM

IMPEX adds no tables or columns.

## What one row creates

| File | Parent row (find or create) | Child row (always created) |
|---|---|---|
| Zone | `zones` by `restaurantId` + `zoneName` (any case) + `isDelete = 0` | `tables`: `zoneId`, `tableName`, `capacity` = col3 (checked digits); `isActive` 1, `status` 0 |
| Menu | `item_categories` by `restaurantId` + `itemCategoryName` + `isDelete = 0` | `menu_items`: `categoryId`, `name`, `description` (empty → empty string, not NULL), `isVeg` from col4 (`1` / `true` / `veg` → 1; `0` / `false` / `non-veg` / empty → 0), `price` = col5 (checked decimal); `isActive` 1, `imageUrl` NULL |
| Floor | `floors` by `restaurantId` + `floorName` + `isDelete = 0`; `createdBy` = the caller's role | `rooms`: `floorId`, `roomName`, `capacity` = col3 (checked digits); `isActive` 1, `status` 0 |

New parents are active. A matched parent keeps its own `isActive`, so children may land in an inactive zone, category or floor (accepted). Since 2026-12-04 (IMPEX-D2) a parent is created only together with its first valid child row.

## Casting examples (before 2026-12-04)

| Text | `(int)` | `(float)` |
|---|---|---|
| `4` | 4 | 4.0 |
| `four` | 0 | 0.0 |
| `-3` | -3 | -3.0 |
| `2.9` | 2 | 2.9 |
| `₹120` | 0 | 0.0 |
| `1e9` | 1000000000 (fits a capacity) | 1000000000.0 → price out of range → row skipped |

## Rules

- All rows run in one transaction. Since 2026-12-04 each row is checked before any insert and skipped with a reason; there is no per-row catch, so an unexpected failure rolls back everything (IMPEX-D2, IMPEX-D3). Before, a row whose insert threw was caught, logged and skipped.
- A child name already in its parent (not deleted, any case, trimmed) — or earlier in the same file — is skipped (IMPEX-D2, since 2026-12-04; before, no uniqueness check). No lock: parallel imports may race.
- The casts above no longer decide values (IMPEX-D3, since 2026-12-04); a value that isn't valid skips the row.
- Export reads no data.
