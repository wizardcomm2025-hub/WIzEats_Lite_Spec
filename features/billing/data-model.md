# Bill & payment — data model

Sources:

- `db_script/pos_stage.sql` (`bills`, `bill_items`, `payments`, `orders`; re-checked 2026-12-02: unchanged). `bills` / `bill_items` have no migration (X-D7)
- `app/Services/Bill/BillService.php`, `app/Services/Payment/PaymentService.php`
- `app/Models/Bill.php`, `BillItem.php`, `Payment.php`

## `bills`

| Column | Value |
|---|---|
| `id` | new GUID |
| `restaurantId`, `orderId`, `orderNumber`, `orderChannelId` | from the order |
| `financialYear` | `YYYY-YY`, April–March, from the server date |
| `billNumber` | int; `max(billNumber) + 1` for the restaurant and year, under the `restaurants` row lock (since 2026-12-04); no unique key yet — target unique (`restaurantId`, `financialYear`, `billNumber`) (BILL-D3, schema) |
| `subTotal` … `grandTotal` (8 totals) | worked out by the server from the lines, the order's tax % and the discount (since 2026-12-04, BILL-D1; before, as posted) — [api-contract.md](./api-contract.md) |
| `billStatus` | 0 on create; 1 on payment |
| `customerName`, `customerPhone` | from the order (since 2026-12-04, ORD-D3: set when the app's Takeaway or Delivery cart filled them in; NULL otherwise) |
| `createdBy` | caller's role |

## `bill_items`

One row per distinct (`menuItemId`, `menuItemName`, `price`, `taxPercent`) of the order's lines: `quantity`, `total`, `taxAmount` summed. `menuItemName` NOT NULL (BILL-D1). No `restaurantId`. `created_at` = the time the bill was generated since 2026-12-01 (commit `815855e` made it fillable); rows from earlier bills have `created_at` NULL (the model has no timestamps, so it was silently dropped).

## `payments`

| Column | Value |
|---|---|
| `paymentId` | new GUID |
| `restaurantId`, `orderId` | caller's restaurant; the order |
| `transactionId` | `TXN-` + 12 random upper-case letters / digits |
| `paymentType` | `CASH` or `UPI` (since 2026-12-04; before, any text) |
| `amount` | **target only** — new column `decimal(10,2)` (migration needed; BILL-D1, still open): the leg's share of the bill |
| `receivedAmount` | `create`: `amount`; `create2`: CASH — `receivedAmount`, or the leg's `amount` when not sent; UPI — as sent (NULL when not sent) |
| `changeAmount` | CASH: `receivedAmount − amount`, computed by the server (since 2026-12-04); UPI: NULL; `create`: 0 |
| `paymentStatus` | `COMPLETED` |
| `paymentNote`, `createdBy` | as posted; caller's role |

Since 2026-12-04 the legs must add up to the bill's `grandTotal` (BILL-D1). `payments.*.amount` is checked but still not stored anywhere; target: in the new `amount` column.

## `orders` changes

| Event | Columns |
|---|---|
| Bill generated | the server's 8 totals, `orderStatus` 1 |
| Paid | `orderStatus` 2, `paymentStatus` 1 |

## Other side effects of payment

`tables.status` / `rooms.status` = 0 for the order's table / room, if any (app orders have one since the ORD-D2 fix). Since 2026-12-04 (DLV-D3): a Delivery-channel order's KOTs → status 3, and the completed WhatsApp text goes to its `customerPhone`.

## Locks

- Generate: `orders` row and the `restaurants` row, `FOR UPDATE` (since 2026-12-04; before, the `restaurant_configs` row, which a restaurant without one didn't have).
- Pay: `orders` row `FOR UPDATE`; pay-and-bill runs the generate step inside the same transaction.
