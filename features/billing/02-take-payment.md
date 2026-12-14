# 02 — Take payment

## Summary

Staff record how the bill was paid — cash, UPI, or a split of both — and the order is closed, its bill marked paid and its table or room freed. An order not billed yet is billed in the same request. The page opens from the app since the BILL-D2 fix. Since 2026-12-04 the legs are checked against the bill (BILL-D1).

## Prerequisites

- **Backend:** `POST /api/payments/create2` (the app's), `POST /api/payments/create` (older single payment) — [api-contract.md](./api-contract.md#post-apipaymentscreate2)
- **Data:** `orders`, `bills`, `bill_items`, `payments`, `tables`, `rooms`

## Actors & preconditions

- **Actor:** owner or waiter (the API refuses chefs since 2026-12-04 — BILL-D3).
- **Preconditions:** an order of the caller's restaurant with `orderStatus` 0 or 1.

## Main flow

1. On **Bill Payment** the cashier enters one leg per method (CASH with the cash handed over and the change due; UPI with the QR from the restaurant's UPI ID), until the remaining balance is 0, then confirms. The customer display, if any, shows the amount to pay.
2. The app first saves the bill (01) if it isn't saved, checks the saved total equals the screen's (if the bill was saved earlier, the app pays it as saved and doesn't generate it again — BILL-D4, since 2026-12-14), then posts `{ orderId, payments: [ { paymentType, amount, receivedAmount, changeAmount, paymentNote } ] }` with an `Idempotency-Key`.
3. The server, in one transaction: locks the order (the restaurant's, not status 2); if status 1, reads its bill; if status 0, generates the bill from the discount sent (pay-and-bill); checks each leg and that the legs add up to the grand total; creates one `payments` row per leg; frees the order's table / room; sets the bill's `billStatus` 1, and the order's `orderStatus` 2 and `paymentStatus` 1. A Delivery-channel order's KOTs are set to Completed and the customer gets the completed WhatsApp text (DLV-D3, since 2026-12-04).
4. It answers 200 `Payment created successfully` with `{ payments, bill }`.
5. The app shows the payment success dialog (`Done`, or `Next Order` for takeaway); the customer display shows the change, if any.

## Alternative flows

- **Already paid.** 409 `Order is already paid` (since 2026-12-04; before, 500).
- **Another restaurant's order, unknown, or a bad / dashed ID.** 404 `Order not found`; dashed IDs accepted (since 2026-12-04; before, 500 or the `hex2bin()` message).
- **Status 0 and no totals.** Billed from the discount sent (none → no discount) (since 2026-12-04; before, 500 `Bill not generated for this order` or `Undefined array key "subTotal"`).
- **Legs that don't add up** (e.g. one leg of ₹1 on a ₹525 bill). 422 `Payment total does not match the bill`; nothing written (since 2026-12-04; before, the order was paid).
- **`paymentType` other than CASH / UPI.** 422 (since 2026-12-04; before, stored).
- **`payments` missing and no old-payload fields.** 422 (first message, e.g. `The amount field is required when payments is not present.`).
- **Old-payload fields only, on `create2`.** 422 `Payment details are required` (since 2026-12-04; before, 500).
- **Database failure.** 500 `Failed to create payment`; everything rolled back.
- **Bill generated earlier** (printed or shared from Bill Payment, then reopened from Order History → `Live`, from the cart, or on another device). The page reads the saved bill (03), shows its figures and bill number with no discount entry, and posts only `create2` (BILL-D4, fixed in the app 2026-12-14; before, the app called `generateBill` again and got 409 `Bill already generated for this order`).
- **Discount label.** The bill shows the discount as a percentage, also for an amount discount (its share of the subtotal, e.g. ₹52 off ₹500 → `Discount (10.4%)`) — [ui-ux.md §3](./ui-ux.md#3-bill-payment) (since 2026-12-14).
- **Fully discounted bill.** The app sends one zero-value leg with the note `Fully discounted — nothing to collect`.
- **`payments/create`** — one payment from `amount`, `paymentType`, `paymentNote`; `amount` is stored as `receivedAmount`. Same rules otherwise; `amount` must equal the grand total.

## Acceptance criteria

1. Given ORDER-BILLED (`grandTotal` 525.00), when `create2` posts one CASH leg with `amount` 525 and `receivedAmount` 600, `changeAmount` 75, then 200; one payment (`receivedAmount` 600.00, `changeAmount` 75.00; target also `amount` 525.00 — the column is still open, BILL-D1); bill `billStatus` 1; order status 2, `paymentStatus` 1.
2. *(BILL-D1)* Given ORDER-BILLED, when `create2` posts one leg with `amount` 1, then 422 `Payment total does not match the bill` and the order stays unpaid.
3. Given an order already paid, then 409 `Order is already paid`.
4. Given ORDER-RUN (status 0) and `payments` (no totals needed), then the bill is generated and paid in one request.
5. Given Table 1 holds an app order, when it is paid in the app, then Table 1 is `Available` again (BILL-D2 fixed).
6. *(BILL-D4)* Given an order whose bill was generated earlier, when staff open Bill Payment from Order History → `Live`, from the cart, or on another device, and pay the saved total, then the payment succeeds with no second `generateBill` and no `Bill already generated for this order`.
7. *(BILL-D4)* Given a bill generated with a discount, when Bill Payment opens again on any path, then it shows the saved discount, tax, round-off, grand total and bill number, and offers no discount entry.

## Platform notes

### POS API

`PaymentController::store2` / `store` (`PaymentStoreRequest`) → `PaymentService::create2` / `create`. Refusals are `OrderRefusal`s with their own code; anything else is 500 `Failed to create payment` with no exception text (since 2026-12-04).

### Data — MySQL

See [data-model.md](./data-model.md). Target adds `payments.amount` (migration — still open, BILL-D1).

### POS app

`useBillPayment.confirmPayment` → `createPayments` thunk (`payments/create2`, with an `Idempotency-Key`). It calls `generateBillNow` first unless it sees a saved bill (`savedBill`, from `orderData.bill`); for a billed order read from `POST /api/orders/{id}` there is none (`cart.api.getOrders` looks for `data.bill`), hence BILL-D4. `useCustomerDisplay` mirrors the total and the change on terminals with a customer display.

### Super-admin panel

None.

### Integrations

None (UPI is recorded, not collected; the QR on the bill comes from RST). Customer display on supported terminals.

## Configuration

None.

## Out of scope

- Refunds — not offered (accepted, BILL-D3).

## Open questions

- None open. Related decisions: BILL-D1 (fixed but the leg `amount` column), BILL-D2 (fixed), BILL-D3 (fixed but the unique key), BILL-D4 (fixed in the app 2026-12-14), DLV-D3 (fixed in code).
