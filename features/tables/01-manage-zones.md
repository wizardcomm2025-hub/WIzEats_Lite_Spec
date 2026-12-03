# 01 — Manage zones in the app

## Summary

The owner opens Zone Management. They see every zone that isn't deleted, each with its table count, and can add a zone, rename one, or switch one on or off.

## Prerequisites

- **Backend:**
  - `POST /api/tables/getTablesZoneDetails`
  - `POST /api/tables/ZoneSave`

  See [api-contract.md](./api-contract.md).
- **Data:** `zones`, `tables` — [data-model.md](./data-model.md)
- **Depends on:** AUTH, ONB (the first zone)

## Actors & preconditions

- **Actor:** owner. The API refuses other roles with 403 (TBL-D3 / X-D1, since 2026-12-02).
- **Trigger:** menu → `Zone Management` (phone), or Setup (tablet).
- **Preconditions:** signed in as the owner.

## Main flow

1. The screen shows the header `ZONE MANAGEMENT` / restaurant name / `Manage restaurant seating areas` and a green `+` button. While loading it shows `Loading zones...`.
2. The app posts `{}` to `getTablesZoneDetails`. Each zone card shows the zone name, `Tables: <count>`, and an edit button and an on/off switch. Inactive zones are faded.
3. **Add:** `+` opens the sheet `Add Zone` with the field `Zone name (e.g. Garden)` and the button `Add Zone`. An empty name shows `Zone name is required`. On submit the button reads `Saving...` and the sheet closes once the server accepts (TBL-D5). The app sends `{ zoneName }`, and the new zone appears first in the list with `Tables: 0`.
4. **Rename:** the edit button opens `Edit Zone` with the name filled in, and a `Save Changes` button. On submit the sheet closes once the server accepts (TBL-D5). The app sends `{ zoneId, zoneName }` and then reloads the list.
5. **Switch:** the switch opens a dialog: `Deactivate zone?` / `Are you sure you want to deactivate "<name>"?` (or `Activate zone?`). On confirm the app sends `{ zoneId, isActive }`. The server sets the zone **and all its tables** to that state, and the toast reads `Zone "<name>" deactivated` / `… activated`.
6. While a save is in flight, the whole screen shows `Loading zones...`.

## Alternative flows

- **No zones.** Empty state `No Zones Found` / `Add zones to divide your space into manageable sections for better service.`
- **Add or rename fails** (server error, no network). The sheet stays open with the name, and shows the server message (e.g. `Zone name already exists.`) or `Something went wrong. Please try again.` in red under the field (TBL-D5); the zone isn't added or renamed.
- **Switch fails.** Toast with the server message, or `Failed to update status`.
- **After a switch.** The card shows `Tables: 0` until the screen is reopened.
- **Duplicate zone name.** 422 `Zone name already exists.` (any case, trimmed), on add and rename (TBL-D2, since 2026-12-02). The app shows it under the field (TBL-D5).
- **Zone switched off.** Home no longer shows it or its tables. Switching it back on re-activates **all** its tables, including ones that were off on their own.
- **Delete** (API only, `isDelete: true`). The zone disappears from the lists and from Home, and its tables are deleted too (TBL-D2, since 2026-12-02; before, they stayed active in the database and in `getTablesDetails`).

## Acceptance criteria

1. Given OWN-A, when Zone Management opens, then `Main Hall` shows with `Tables: 4`.
2. Given `Garden` is added, then it appears first with `Tables: 0`, and the Table Management zone list includes it.
3. Given `Main Hall` is renamed to `Hall A`, then the list shows `Hall A`, and Home shows `Hall A`.
4. Given `Main Hall` is switched off and confirmed, then the toast `Zone "Main Hall" deactivated` shows, the card is faded, and Home shows neither the zone nor its tables.
5. Given (4) and then switched back on, then the zone and all its tables are active.
6. Given an empty name, then `Zone name is required` shows and nothing is sent.
7. Given WTR-A calls `ZoneSave` through the API, then 403 and nothing changes (TBL-D3, since 2026-12-02).
8. Given `Main Hall` exists, when `main hall` is added, then no zone is added (server: 422 `Zone name already exists.`, TBL-D2). `Zone name already exists.` shows under the field and the sheet stays open.

## Platform notes

### POS API

- `TableController::ZoneSave` / `getTablesZoneDetails` → `TableService::saveZone` / `getTablesZone`.
- A save with a `zoneId` is an update; without one it is a create.
- An update looks for the zone in the caller's restaurant only, not deleted. If it isn't there (or the ID isn't 32 hex), the answer is 404 `Zone not found` (TBL-D2 / X-D4, since 2026-12-02; before, 500).

### Data — MySQL

- `zones` insert or update.
- When `isActive` is sent, `tables.isActive` is updated for every table of the zone, including deleted ones.

### POS app

- `ZoneManagementScreen`, `zone.thunks`, `zone.slice`.
- `loading` covers fetch and toggle, and shows the full-screen loader. Add and rename set `saving` instead, so the screen and its sheet stay in place (TBL-D5, since 2026-12-03).
- `onSubmit` awaits `addZone` / `editZone` with `.unwrap()`: on success it closes the sheet (and re-reads the list after a rename); on failure it keeps the sheet open and shows the rejected message — `getApiErrorMessage(err, 'Something went wrong. Please try again.')` — under the field. Typing clears it.

### Super-admin panel

See [03](./03-zones-tables-in-panel.md).

### Integrations

None.

## Configuration

None.

## Out of scope

- Deleting a zone from a screen — not offered.

## Open questions

- None open. Related decisions: TBL-D2 (fixed), TBL-D3 (fixed), TBL-D4 (fixed), TBL-D5 (fixed 2026-12-03).
