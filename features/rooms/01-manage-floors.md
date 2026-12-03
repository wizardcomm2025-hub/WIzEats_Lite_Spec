# 01 — Manage floors

## Summary

The owner opens Floor Management and sees the floors with their room counts. They can add a floor, rename it, or switch it on or off; switching a floor switches all its rooms. Rename and switch work since 2026-11-16 (ROOM-D1 fixed).

## Prerequisites

- **Backend:** `POST /api/rooms/getFloorDetails`, `POST /api/rooms/floorSave` — [api-contract.md](./api-contract.md)
- **Data:** `floors`, `rooms` — [data-model.md](./data-model.md)
- **Depends on:** RST (Room Service on, so the menu shows)

## Actors & preconditions

- **Actor:** owner. The API: `floorSave` owner only; `getFloorDetails` owner and waiter; a chef gets 403 (ROOM-D2 / X-D1, since 2026-12-03).
- **Trigger:** menu → `Floor Management` (shown only while Room Service is on).
- **Preconditions:** signed in as the owner; Room Service on (set in the panel).

## Main flow

1. The screen shows the header `FLOOR MANAGEMENT` / restaurant name / `Manage hotel floors` and a green `＋`. While loading, it shows the loading state.
2. The app posts to `getFloorDetails`. Each card shows the floor name, `Rooms: <count>`, an edit button and a switch. Inactive floors are faded.
3. **Add:** `＋` opens `Add Floor` with the field `Floor name (e.g. Ground Floor)` and the button `Add Floor`. An empty name shows `Floor name is required`. On submit the button reads `Saving...` and the sheet closes once the server accepts (ROOM-D6). The server creates the floor (active, `createdBy` = the caller's role) and answers `floor created successfully`. The floor appears first, with `Rooms: 0`.
4. **Rename:** the edit button opens `Edit Floor` with the name filled in and a `Save Changes` button. The app sends `{ floorId, floorName }`; the server answers `floor updated successfully` and the list reloads with the new name.
5. **Switch:** the dialog `Deactivate floor?` / `Are you sure you want to deactivate "<name>"?` (or `Activate floor?`). On confirm the app sends `{ floorId, isActive }`. The server sets the floor **and all its rooms** to that state; the toast reads `Floor "<name>" deactivated` / `Floor "<name>" activated`. The card shows `Rooms: 0` until the list reloads.

## Alternative flows

- **No floors.** `No Floors Found` / `Start by adding your first floor to organize your restaurant layout.`
- **Add or rename fails** (no network, name over 255 characters, duplicate). The sheet stays open with the name and shows the server message (e.g. `Floor name already exists.`) or `Something went wrong. Please try again.` in red under the field (ROOM-D6).
- **Duplicate name.** 422 `Floor name already exists.` (any case), on add and rename (since 2026-12-03, ROOM-D3). The app shows it under the field (ROOM-D6).
- **Switch fails.** Toast with the server message or `Failed to toggle floor status`.
- **Switched back on.** All the floor's rooms become active again, including ones switched off on their own.
- **Delete** (API only, `isDelete: true`). The floor disappears from the lists, and its rooms are deleted too (since 2026-12-03, ROOM-D3).
- **Room Service off.** The menu doesn't show Floor Management. The API still accepts floors (accepted — ROOM-D2).
- **Waiter or chef through the API.** `floorSave` → 403 for both; `getFloorDetails` is open to a waiter, 403 for a chef (since 2026-12-03, ROOM-D2).

## Acceptance criteria

1. Given Room Service is off, then the owner's menu has no Floor Management or Room Management.
2. Given Room Service is on and no floors exist, then `No Floors Found` shows.
3. Given `Ground Floor` is added, then it appears first with `Rooms: 0`.
4. Given an empty name, then `Floor name is required` shows and nothing is sent.
5. Given `Ground Floor` is renamed to `Level 0`, then the list shows `Level 0` (ROOM-D1 fixed).
6. Given `Ground Floor` is switched off and confirmed, then the toast `Floor "Ground Floor" deactivated` shows, the card fades, and all its rooms are inactive (ROOM-D1 fixed).
7. Given a floor with rooms, then its card shows the number of all its rooms, including inactive ones.
8. Given `Ground Floor` exists, when `ground floor` is added, then nothing is added (server: 422 `Floor name already exists.`, ROOM-D3). The message shows under the field and the sheet stays open.

## Platform notes

### POS API

- `RoomController::floorSave` / `getRoomFloorDetails` → `RoomService::saveFloor` / `getRoomFloorDetails`.
- An update finds the floor by hex ID (dashes removed) within the caller's restaurant (since 2026-11-16). A miss (or a deleted floor, or an ID that isn't 32 hex) is 404 `Floor not found` (since 2026-12-03, ROOM-D3 / X-D4).

### Data — MySQL

`floors` insert or update; when `isActive` is sent, `rooms.isActive` for every room of the floor.

### POS app

- `FloorManagementScreen` (`floorScreen.tsx`), `floor.thunks`, `floor.slice`.
- `loading` covers fetch and switch, and shows the full-screen loading state. Add and rename set `saving` instead, so the screen and its sheet stay in place (ROOM-D6, since 2026-12-03).
- The screen awaits `CreateFloor` / `UpdateFloor` with `.unwrap()`: on success it closes the sheet (and re-reads the list after a rename); on failure it keeps the sheet open and shows the rejected message — the server's, or `Something went wrong. Please try again.` — under the field. Typing clears it.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Deleting floors — no screen.

## Open questions

- None open. Related decisions: ROOM-D1, ROOM-D2, ROOM-D3, ROOM-D4 (fixed), ROOM-D6 (fixed 2026-12-03).
