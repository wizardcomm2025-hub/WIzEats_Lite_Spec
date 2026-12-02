# Zones & tables — data model

Sources:

- `db_script/pos_stage.sql` (re-checked 2026-12-02: no TBL table changed)
- `app/Services/Table/TableService.php`
- `app/Models/Table.php`, `TableZone.php`
- `AdminController` (zone and table methods)

TBL adds no tables or columns.

## `zones`

| Column | Type | Notes |
|---|---|---|
| `zoneId` | binary(16) PK | new GUID on create |
| `restaurantId` | binary(16) null | the caller's restaurant (API); the posted one (panel) |
| `zoneName` | varchar(255) NOT NULL | unique per restaurant among non-deleted zones, any case, trimmed (TBL-D2, since 2026-12-02; no lock against a parallel create) |
| `isActive` | tinyint NOT NULL, 1 | |
| `isDelete` | tinyint NOT NULL, 0 | API only |
| `createdBy` | varchar null | never set |
| `created_at`, `updated_at` | | |

## `tables`

| Column | Type | Notes |
|---|---|---|
| `tableId` | binary(16) PK | new GUID on create |
| `restaurantId` | binary(16) null | |
| `zoneId` | binary(16) null | a non-deleted zone of the same restaurant, else 422 `Invalid zone` (TBL-D2, since 2026-12-02) |
| `tableName` | varchar(255) NOT NULL | duplicate check on create and on any update that changes the name or zone, in the API and the panel: same restaurant + zone, not deleted, case-insensitive (since 2026-12-02) |
| `capacity` | int NOT NULL | 1 to 2147483647 (since 2026-12-02) |
| `isActive` | tinyint NOT NULL, 1 | follows the zone when the zone is switched through the API |
| `status` | tinyint NOT NULL, 0 | 0 free · 1 occupied · 2 ordered — set by ORD / BILL; the API also accepts 0–2. Outside 0–2 (possible only through the panel), building the `status_key` / `status_color` attributes throws, and every API response that includes the table fails |
| `version`, `createdBy` | | not set by TBL |
| `isDelete` | tinyint NOT NULL, 0 | API only (and panel over-posting) |

## Reads

| Reader | Zones | Tables |
|---|---|---|
| `getTablesZoneDetails` | restaurant, not deleted (active **and** inactive), plus `tableCount` = all tables of the zone | — |
| `getTablesDetails` | — | restaurant, not deleted (active and inactive, any zone — including deleted or foreign zones), left join `orders` with status 0 / 1 → `orderId` (one row per table, with the highest running order, since 2026-12-02 — TBL-D4) |
| `showDetails` (RST) | restaurant, active, not deleted | active, not deleted, in that zone; latest running order |
| Panel pages | restaurant, **all** (deleted too) | restaurant, all, with the zone name |

## Rules

- `ZoneSave` with `isActive` updates `tables.isActive` for every table of the zone, including deleted ones. The panel's zone switch doesn't.
- Deleting a zone (`isDelete = 1`) also sets `isDelete = 1` on its tables, in one transaction (TBL-D2, since 2026-12-02).
- API updates find the row within the caller's restaurant. Panel updates find it by ID alone.
- IDs are returned as 32-character hex. API input accepts hex with or without dashes.
