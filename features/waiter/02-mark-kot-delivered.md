# 02 — Mark a KOT delivered

## Summary

When the food reaches the customer, the waiter taps `Delivered to Customer` on the ready card. The server marks the KOT picked up and the card moves to the `Delivered` tab. Since 2026-12-04 the server picks up only a Ready KOT of the restaurant, once (WAIT-D1, WAIT-D2). Since the same day's app fix, the `Delivered` tab loads the restaurant's pick-ups today from the server (WAIT-D2).

## Prerequisites

- **Backend:** `POST /api/waiter/updatePickedUpStatus/{kotId}`, `POST /api/waiter/ready-kots` (`pickedUp: true`, since 2026-12-04) — [api-contract.md](./api-contract.md#post-apiwaiterupdatepickedupstatuskotid)
- **Data:** `kots`

## Actors & preconditions

- **Actor:** waiter. The API refuses other roles (since 2026-12-04, WAIT-D2 / X-D1).
- **Preconditions:** a ready card on screen.

## Main flow

1. The waiter taps `Delivered to Customer`. That button shows a spinner; the other cards' buttons are disabled.
2. The app posts `/waiter/updatePickedUpStatus/<kotId>` with `{}`.
3. The server checks the role, finds the KOT by hex ID in the caller's restaurant, checks it is Ready and not yet picked up, sets `isPickedUp` 1 and `pickedUp_at` now, and answers 200 with that KOT (`kotId`, `kotNumber`, `pickedUp_at`). (Since 2026-12-04; before, `UPDATE kots … WHERE kotId = '<path text>'`, then every `kots` row with `isPickedUp` 1 of all restaurants was returned.)
4. On success the app moves the card to `Delivered` (blue `DELIVERED` pill) at once and removes it from `Pickup`. Then it reloads both lists.
5. The `Delivered` tab loads `ready-kots` with `{ "pickedUp": true }` — the restaurant's pick-ups today, from every device — together with the Pickup list: on open, every 15 s, on pull-to-refresh (both tabs) and after each pick-up. A KOT already shown is not listed twice (WAIT-D2, since 2026-12-04).

## Alternative flows

- **Hex `kotId`.** Picked up (since 2026-12-04; dashes allowed).
- **Raw ID (percent-encoded bytes).** 400 `{ "message": "Malformed URL." }` from Laravel before routing; nothing changed. Another restaurant's, an unknown or a malformed hex ID → 404 `KOT not found`.
- **KOT not Ready, or already picked up.** 409 `KOT is not ready for pickup` / `KOT already picked up`; nothing written (since 2026-12-04).
- **Failure in the app** (including a 409). The spinner stops; no message; both lists reload, so a KOT picked up elsewhere leaves `Pickup`.
- **App restarted, signed out, or another device.** The `Delivered` tab shows the restaurant's pick-ups today (WAIT-D2, since 2026-12-04; before, it was empty — memory only).

## Acceptance criteria

1. *(WAIT-D1)* Given KOT-R (Ready, REST-A), when WTR-A sends its hex ID, then 200 with `kotNumber` and `pickedUp_at`, and KOT-R has `isPickedUp` 1.
2. *(WAIT-D2)* Given KOT-R is already picked up, then 409 `KOT already picked up`; given KOT-P (Pending), then 409 `KOT is not ready for pickup`.
3. *(WAIT-D2)* Given KOT-BR (REST-B), then 404 `KOT not found` and it is unchanged.
4. *(WAIT-D2, fixed 2026-12-04)* Given WTR-A delivered a KOT on DEV-1, when the app is restarted or Ready Orders is opened on DEV-2, then `Delivered` lists it.

## Platform notes

### POS API

`StaffController::updateKOTPickedUpStatus` → `StaffService::updateKOTPickedUpStatus`. No form request; the body is ignored. Since 2026-12-04 a transaction with the scoped `FOR UPDATE` lookup, the two 409 checks and the two-column update; refusals via `OrderRefusal`, anything else 500 `Something went wrong`.

### Data — MySQL

`kots.isPickedUp`, `kots.pickedUp_at`. The KOT's `status` isn't changed.

### POS app

`confirmKot` thunk; `fetchDeliveredKots` thunk → `getPickedUpKots` (`ready-kots` with `pickedUp: true`); `waiter.slice` replaces `deliveredKots` with the server list. `PickupKotCard`, `DeliveredKotCard`.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Closing the order or the table — BILL / TBL.

## Open questions

- None open. Related decisions: WAIT-D1 (fixed), WAIT-D2 (fixed).
