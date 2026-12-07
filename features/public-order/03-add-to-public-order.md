# 03 — Add to a public order

## Summary

A customer whose order is still being prepared sends more items to it, using the `orderId` they got when placing it. Working since 2026-12-07 (PUB-D1 to PUB-D3 fixed).

## Prerequisites

- **Backend:** `POST /api/public/order` with `orderId` — [api-contract.md](./api-contract.md#post-apipublicorder)
- **Data:** `orders`, `kots`, `order_items`

## Actors & preconditions

- **Actor:** anyone holding a public order's ID.
- **Preconditions:** the order was created publicly (02) and is in progress.

## Main flow

1. The caller posts `{ orderId, restaurantId, kotNote, items: [ { menuItemId, quantity } ] }` with an `Idempotency-Key`.
2. The server finds the order: the restaurant's, created publicly (`createdBy` `customer`), locked for update. Not found → 404; billed → 409.
3. It checks the items as in 02, adds a KOT with the next number and the lines with menu prices, and raises the subtotal.
4. It answers 201 `KOT added successfully` with `{ orderId, orderNumber, kotId, kotNumber, subTotal }`. The kitchen gets the new KOT.

## Alternative flows

- **A staff-created order's ID, another restaurant's order, or an unknown ID.** 404 `Order not found`.
- **Malformed `orderId`.** 422 `The order id field must be 32 hexadecimal characters.` (not a string: `The order id field must be a string.`); `""` or `null` creates a new order (02).
- **Order billed or paid.** 409 `Bill already generated, cannot add items to this order`.
- **`kotNote` left out.** The KOT has no note.
- **Unexpected failure.** 500 `Something went wrong`, no exception text.

## Acceptance criteria

1. Given a public order from 02, when `Chicken 65` × 1 is added with its `orderId`, then 201, a second KOT, and the subtotal rises by 300.00.
2. Given ORD's ORDER-RUN (created by staff), then 404 `Order not found`.
3. Given the public order after its bill was generated, then 409.

## Platform notes

### POS API

`PublicController::order` (a filled `orderId`) → `PublicService::addKotToPublicOrder` → `KotService::forActor(…)->addKotToOrder()` limited to `createdBy` `customer` orders.

### Data — MySQL

See [data-model.md](./data-model.md#add-writes-use-case-03).

### POS app

None.

### Super-admin panel

None.

### Integrations

Google Sheet log on failure.

## Configuration

None.

## Out of scope

- Cancelling or changing items.

## Open questions

- None open. Related decisions: PUB-D1, PUB-D2, PUB-D3 (fixed 2026-12-07).
