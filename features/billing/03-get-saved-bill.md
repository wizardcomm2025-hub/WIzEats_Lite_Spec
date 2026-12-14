# 03 — Get a saved bill

## Summary

Reads an order's saved bill (for a reprint). The app has a call for it but no screen uses it (since 2026-12-14 Bill Payment uses it for every billed order — BILL-D4); the same snapshot also comes back from `POST /api/orders/{id}` once an order is billed (ORD 04).

## Prerequisites

- **Backend:** `POST /api/payments/bill/{orderId}` — [api-contract.md](./api-contract.md#post-apipaymentsbillorderid)
- **Data:** `bills`, `bill_items`

## Actors & preconditions

- **Actor:** owner or waiter (chefs 403 since 2026-12-04 — BILL-D3).
- **Preconditions:** none.

## Main flow

1. The client posts `/payments/bill/<orderId hex>`.
2. The server finds the bill by order ID and the caller's restaurant and answers 200 `Bill retrieved successfully` with the bill and its items.

## Alternative flows

- **No bill, or another restaurant's order.** 404 `{ status: false, message: "Bill not found" }`.
- **ID not hex / odd length.** 404 `Bill not found` (BILL-D3, since 2026-12-04; before, 500 `{ "message": "Server Error" }`).

## Acceptance criteria

1. Given ORDER-BILLED, then 200 with its `billNumber`, `billStatus` 0 and items.
2. Given ORDER-RUN (not billed) or ORDER-B, then 404 `Bill not found`.
3. *(BILL-D3)* Given `xyz`, then 404 `Bill not found`.
4. Given ORDER-BILLED-10, then the reply carries the saved figures the app shows (BILL-D4): `isDiscountPercent` 1, `discountPercent` 10, `discountAmount` 50.00, `taxAmount` 22.50, `roundOff` 0.50, `grandTotal` 473.00, `billNumber`, items.

## Platform notes

### POS API

`PaymentController::getBill` → `PaymentService::getBill` → `BillService::getBillByOrderId`.

### Data — MySQL

Read only.

### POS app

`cart.api.getBill` (treats 404 as "no bill"); called by `getOrders` for every billed order, so Bill Payment shows the saved figures (BILL-D4, fixed in the app 2026-12-14, `POS_APP` commit `e67b138`; until then defined but not called).

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Printing — PRN.

## Open questions

- None open. Related decision: BILL-D3 (fixed in code).
