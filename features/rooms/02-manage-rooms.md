# 02 — Manage rooms

## Summary

The owner opens Room Management, picks a floor, and sees that floor's rooms. They can add a room, edit its name and capacity, or switch it on or off. All of this works since 2026-11-16 (ROOM-D1 fixed in the API and the app). Since 2026-12-03 a switched-off room stays listed, faded, because Room Management sends `includeInactive` (ROOM-D5). Since 2026-12-03 the server checks the floor, duplicate names and capacity (ROOM-D3).

## Prerequisites

- **Backend:**
  - `POST /api/rooms/getRoomsDetails`
  - `POST /api/rooms/roomSave`
  - `POST /api/rooms/getFloorDetails`

  See [api-contract.md](./api-contract.md).
- **Data:** `rooms`, `floors`, `orders`
- **Depends on:** [01](./01-manage-floors.md); IMPEX (importing rooms); ORD (the Room Service order screen uses the same rooms)

## Actors & preconditions

- **Actor:** owner. The API: owner and waiter for the list and `roomSave` (a waiter only `{ roomId, status }`); a chef gets 403 (ROOM-D2 / X-D1, since 2026-12-03).
- **Trigger:** menu → `Room Management` (only while Room Service is on).
- **Preconditions:** at least one floor.

## Main flow

1. The header shows `ROOM MANAGEMENT` / restaurant name / `Manage hotel rooms`, a dark floor picker (the first floor is selected) and a green `+`. While loading it shows `Loading rooms...`.
2. The app posts `{ floorId: <selected floor>, includeInactive: true }` to `getRoomsDetails` (ROOM-D5) and shows that floor's rooms. Each card shows the room name, `Capacity: <n>`, an edit button and a switch.
3. Picking another floor reloads with that floor's rooms, or `No Rooms Found` / `Create rooms to better organize your dining areas and service zones.`
4. **Add:** `+` opens `Add Room` with the fields `Room Name` and `Capacity` and the button `Save Room`. The app checks `Room name is required`, `Capacity is required`, `Must be a number` and `Capacity must be at least 1` (ROOM-D3). The button reads `Saving...` (`Updating...` when editing) and the sheet closes once the server accepts (ROOM-D6). The app sends `{ roomName, capacity, floorId }`; the server creates the room (active, status 0) and the room appears first in the list.
5. **Edit:** the edit button opens `Edit Room` with the values filled in and `Update Room`. The app sends `{ roomId, roomName, capacity }`; the card updates.
6. **Switch:** the dialog `Deactivate room?` / `Are you sure you want to deactivate "<name>"?` (or `Activate room?`). On confirm the app sends `{ roomId, isActive }`; the toast reads `Room "<name>" deactivated` / `Room "<name>" activated` and the card fades. It stays listed, faded, with its switch off, and can be switched back on (ROOM-D5).

## Alternative flows

- **No floors.** No picker and no `+`; `No Floors Found`.
- **Add or edit fails.** The sheet stays open with the typed values and shows the server message (e.g. `Room name already exists.`) or `Something went wrong. Please try again.` in red under the name (ROOM-D6).
- **Capacity `0`.** The server refuses it with 422 `The capacity field must be at least 1.` (since 2026-12-03). The form refuses it first: `Capacity must be at least 1`, nothing sent (ROOM-D3).
- **Duplicate room name on a floor.** 422 `Room name already exists.` (since 2026-12-03, ROOM-D3).
- **API with a floor ID that isn't the restaurant's.** 422 `Invalid floor` (since 2026-12-03, ROOM-D3).
- **Moving a room to another floor (API).** Saved, if the floor is valid (since 2026-12-03, ROOM-D4).
- **A room with two running orders.** Listed once, with the higher `orderId` (since 2026-12-03, ROOM-D4).
- **Room Service order screen.** Owners and waiters occupy / free rooms through `roomSave` `{ roomId, status }` — specified in ORD. Since 2026-12-03 (ROOM-D2) a waiter may send only those two fields; any editable field besides them gets 403.

## Acceptance criteria

1. Given Ground Floor with rooms `101`, `102` (active) and `103` (inactive), then Room Management shows `101` and `102` (ROOM-D1 fixed) and `103` faded (ROOM-D5).
2. Given `201`, capacity `2`, is saved, then the sheet closes and `201` appears first in the list.
3. Given an empty name or capacity, or `abc`, then the matching message shows and nothing is sent; `0` too (`Capacity must be at least 1`, ROOM-D3).
4. Given no floors, then `No Floors Found` shows, with no picker and no `+`.
5. Given `102` is edited to capacity `4`, then the card shows `Capacity: 4`.
6. Given `102` is switched off and confirmed, then the toast `Room "102" deactivated` shows and the card fades; after reopening it is still listed and can be switched back on.
7. Given `101` exists on Ground Floor, when `101` is added there again, then nothing is added (server: 422 `Room name already exists.`, ROOM-D3). The message shows under the name and the sheet stays open.

## Platform notes

### POS API

- `RoomController::roomSave` / `getroomsDetails` → `RoomService::saveRoom` / `getrooms`.
- The create rules: `roomName` required string; `floorId` required string (converted from hex); `capacity` required integer; `status` in 0, 1, 2.

### Data — MySQL

- `rooms` insert or update.
- The list joins the highest running order per room, so a room appears once (ROOM-D4, since 2026-12-03).

### POS app

- `RoomConfigScreen` (`roomScreen.tsx`) asks for the selected floor's rooms and keeps those whose `floorId` equals the floor's (string comparison — ROOM-D1 fixed; it used `Number(...)`).
- Room Management loads with `GetRooms({ floorId, includeInactive: true })` on every visit and floor change (ROOM-D5, since 2026-12-03); `RoomCard` fades inactive rooms (`opacity-40`). The Room Service order screen (`roomOrder.tsx`) calls `GetRooms({ floorId })` and filters out `isActive: false` rooms from the shared list.
- Add and edit set the slice's `saving` flag, not `loading`, so the list stays on screen (ROOM-D6). The screen awaits `CreateRoom` / `UpdateRoom` with `.unwrap()`, trims the name, closes the sheet on success, and on failure keeps it open with the server message or `Something went wrong. Please try again.` under the name. Typing clears it.
- The capacity field also checks `Capacity must be at least 1` (ROOM-D3, since 2026-12-03).

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Picking a room for a Room Service order — ORD.

## Open questions

- None open. Related decisions: ROOM-D1, ROOM-D2, ROOM-D4 (fixed), ROOM-D3 and ROOM-D5 (fixed, API and app), ROOM-D6 (fixed 2026-12-03).
