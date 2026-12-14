# 01 — Generate the bill

## Summary

Staff save the bill before payment, for example to print it for the table. The bill gets its number, the order's totals are fixed, and the order takes no more KOTs. The bill pages open from the app since the BILL-D2 fix. Since 2026-12-04 the server works the totals out itself from the order lines, the tax % and the discount (BILL-D1).

## Prerequisites

- **Backend:** `POST /api/orders/generateBill/{orderId}` — [api-contract.md](./api-contract.md#post-apiordersgeneratebillorderid)
- **Data:** `orders`, `order_items`, `bills`, `bill_items`, `restaurant_configs`

## Actors & preconditions

- **Actor:** owner or waiter (the API refuses chefs since 2026-12-04 — BILL-D3).
- **Preconditions:** an order of the caller's restaurant with `orderStatus` 0.

## Main flow

1. Staff open the bill: cart `View Bill` (Dine In / Room Service; opens **Bill Breakdown** first), takeaway `Collect Payment`, or Order History → Live → bill button (opens **Bill Payment**). Bill Breakdown shows the lines, subtotal, tax and — if the restaurant's discount switch is on — the discount entry; applying a discount shows `Discount Applied!` with `−₹<amount>`.
2. **Bill Payment** works out the totals (for an order not billed yet; once billed, it opens with the saved bill's figures, no discount entry and no Bill Breakdown — BILL-D4, fixed in the app 2026-12-14) from the order lines, the order's tax % and the discount (discount first, tax on the rest, rounded to the nearest rupee) and offers to print or share the bill. Printing or sharing first saves it; on terminals with a customer display the amount to pay is shown there.
3. The app posts the eight totals to `/orders/generateBill/<orderId hex>` (with an `Idempotency-Key`). The server uses only the discount from the request (BILL-D1); the other totals are ignored.
4. The server, in one transaction: locks the order (must be the restaurant's and at status 0); locks the restaurant row; takes `max(billNumber) + 1` for the restaurant and the current financial year; creates the bill with its own calculation ([api-contract.md](./api-contract.md)); copies the customer fields from the order; snapshots the order lines into `bill_items`, grouped by item ID, name, price and tax %; copies the totals onto the order and sets `orderStatus` 1.
5. It answers 201 `Bill generated successfully` with the bill and its items. The app checks the saved `grandTotal` against its own; if they differ it shows `The bill was saved at ₹<x>, not ₹<y>. Check the amount and confirm again.`

## Alternative flows

- **Order already billed or paid.** 409 `Bill already generated for this order` (since 2026-12-04; before, 400).
- **Another restaurant's order, unknown, or a bad ID.** 404 `Order not found` (since 2026-12-04; before, 400 / the `hex2bin()` message). A dashed ID works.
- **A line with no item name, a figure too big for decimal(10,2), or `isDiscountPercent` not 0/1-like.** These can no longer happen: names come from the menu (ORD-D1) and the server computes the figures. An unexpected error → 500 `Something went wrong`, nothing saved.
- **Totals that don't match the lines.** Ignored — the server's figures are stored (since 2026-12-04).
- **Discount above the subtotal, or a discount while the switch is off** (API). 422 `The discount can't be more than the subtotal` / `Discounts are turned off for this restaurant`.
- **Chef through the API.** 403 (since 2026-12-04).

## Acceptance criteria

1. Given ORDER-RUN (subtotal 500.00, tax 5 %) and the matching totals (`grandTotal` 525.00), then 201, `billNumber` = previous + 1, `financialYear` `2026-27`, `billStatus` 0, one item `Paneer Tikka` × 2, and the order has status 1 and `grandTotal` 525.00.
2. Given the same order billed again, then 409 `Bill already generated for this order`.
3. *(BILL-D1)* Given `grandTotal` 1.00 for ORDER-RUN, then 201 and the bill stores 525.00 (the server's figure).
4. *(BILL-D1)* Given a 10 % discount on ORDER-RUN, then `discountAmount` 50.00, `taxAmount` 22.50, `roundOff` 0.50, `grandTotal` 473.00.
   - *(BILL-D5, since 2026-12-11)* The GST is two equal halves (CGST = SGST): ORDER-RUN with a 0.20 amount discount at 5 % → `taxAmount` 25.00 (each half 12.50), `roundOff` 0.20, `grandTotal` 525.00.
5. Given the app, when `View Bill` is tapped on a Dine In order with KOTs, then Bill Breakdown opens with the order's lines (BILL-D2 fixed).

## Platform notes

### POS API

`OrderController::generateBill` (`GenerateBillRequest`; refusals are `OrderRefusal`s, anything else 500 `Something went wrong`) → `BillService::generateBill`.

### Data — MySQL

See [data-model.md](./data-model.md). After billing, `POST /api/orders/{id}` returns `source: "bill"` (ORD 04) and adding a KOT is refused (ORD 03).

### POS app

`BillBreakdownScreen` (discount, `DiscountCelebration`), `BillPaymentScreen`, `useBillPayment.generateBillNow` → `generateOrderBill` thunk (sends an `Idempotency-Key`), `billing.utils.calculateBill`.

### Super-admin panel

None.

### Integrations

The terminal's customer display, when present (`useCustomerDisplay`).

## Configuration

Financial year from the server clock (`now()`); April starts a new sequence.

## Out of scope

- Voiding or editing a bill — not offered (accepted, BILL-D3).

## Open questions

- None open. Related decisions: BILL-D1 (fixed but the leg `amount` column), BILL-D2 (fixed), BILL-D3 (fixed but the unique key).
