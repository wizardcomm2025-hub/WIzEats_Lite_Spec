# 02 — Mark a KOT delivered

## Summary

When the food reaches the customer, the waiter taps `Delivered to Customer` on the ready card. The server marks the KOT picked up and the card moves to the `Delivered` tab. Since 2026-12-04 the server picks up only a Ready KOT of the restaurant, once (WAIT-D1, WAIT-D2 server parts). The app's `Delivered` tab still lives in memory (WAIT-D2 app part, To fix).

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
4. On success the app moves the card to `Delivered` (blue `DELIVERED` pill) and removes it from `Pickup`.
5. **Target (app, WAIT-D2):** the `Delivered` tab loads `ready-kots` with `{ "pickedUp": true }` — today's picked-up KOTs of the restaurant, from every device. The server list exists since 2026-12-04; the app doesn't call it yet.

## Alternative flows

- **Hex `kotId`.** Picked up (since 2026-12-04; dashes allowed).
- **Raw ID (percent-encoded bytes).** 400 `{ "message": "Malformed URL." }` from Laravel before routing; nothing changed. Another restaurant's, an unknown or a malformed hex ID → 404 `KOT not found`.
- **KOT not Ready, or already picked up.** 409 `KOT is not ready for pickup` / `KOT already picked up`; nothing written (since 2026-12-04).
- **Failure in the app.** The spinner stops; the card stays in `Pickup`; no message.
- **App restarted, signed out, or another device.** Today the `Delivered` tab is empty (memory only). *Target (app, WAIT-D2):* it shows today's picked-up KOTs.

## Acceptance criteria

1. *(WAIT-D1)* Given KOT-R (Ready, REST-A), when WTR-A sends its hex ID, then 200 with `kotNumber` and `pickedUp_at`, and KOT-R has `isPickedUp` 1.
2. *(WAIT-D2)* Given KOT-R is already picked up, then 409 `KOT already picked up`; given KOT-P (Pending), then 409 `KOT is not ready for pickup`.
3. *(WAIT-D2)* Given KOT-BR (REST-B), then 404 `KOT not found` and it is unchanged.
4. *(Target, WAIT-D2 — app part)* Given WTR-A delivered a KOT on DEV-1, when the app is restarted or Ready Orders is opened on DEV-2, then `Delivered` lists it.

## Platform notes

### POS API

`StaffController::updateKOTPickedUpStatus` → `StaffService::updateKOTPickedUpStatus`. No form request; the body is ignored. Since 2026-12-04 a transaction with the scoped `FOR UPDATE` lookup, the two 409 checks and the two-column update; refusals via `OrderRefusal`, anything else 500 `Something went wrong`.

### Data — MySQL

`kots.isPickedUp`, `kots.pickedUp_at`. The KOT's `status` isn't changed.

### POS app

`confirmKot` thunk; `waiter.slice` keeps `deliveredKots` in memory only today (target: loaded from `ready-kots` with `pickedUp: true`). `PickupKotCard`, `DeliveredKotCard`.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Closing the order or the table — BILL / TBL.

## Open questions

- None open. Related decisions: WAIT-D1 (server fixed), WAIT-D2 (server fixed, app part open).
