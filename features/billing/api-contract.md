# Bill & payment — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-04 (API commit `f55c63a`: BILL-D1 and BILL-D3 fixed in code, except the two schema parts below). Rows marked **Target** describe agreed fixes that are not in the code yet. The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/orders/generateBill/{orderId}` | `auth:sanctum`, `restaurant.tenant`, `role:owner,waiter` | none | owner, waiter | [01](./01-generate-bill.md) |
| `POST /api/payments/create2` | same | none | owner, waiter | [02](./02-take-payment.md) |
| `POST /api/payments/create` | same | none | owner, waiter | [02](./02-take-payment.md) |
| `POST /api/payments/bill/{orderId}` | same | none | owner, waiter | [03](./03-get-saved-bill.md) |

Since 2026-12-04 (BILL-D3): chefs → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`; `Idempotency-Key` honoured on the three writes, as in ORD-D4 (scope = route + order ID; same key + same body → the first answer, nothing written; same key + different body → 422 `Idempotency-Key reused with a different request`; only 2xx answers are stored). Order IDs are 32 hex characters, dashes allowed, on every route. The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` Validation failures: 422 `{ "status": false, "message": "<first error>", "errors": { … } }`. Refusals below are `{ "status": false, "message": "…", "data": null }`.

**Bill object** (all endpoints): `{ billId, billNumber, financialYear, billStatus, orderId, orderNumber, orderChannelId, subTotal, taxPercent, taxAmount, isDiscountPercent, discountPercent, discountAmount, roundOff, grandTotal, customerName, customerPhone, createdAt, items: [ { menuItemName, quantity, price, total, taxPercent, taxAmount } ] }` — IDs hex, money as decimal strings.

**Bill calculation (BILL-D1, since 2026-12-04)** — the app's own rules, worked out in whole paise: `subTotal` = Σ order lines; `discountAmount` = `subTotal × discountPercent / 100` (percent mode, rounded to 2 decimals) or the amount sent, capped at `subTotal`; `taxAmount` = 2 × round((`subTotal` − `discountAmount`) × order `taxPercent` / 200, 2), half up — two equal halves, CGST = SGST (BILL-D5, since 2026-12-11; before: the whole GST rounded once); `grandTotal` = that sum rounded to the nearest rupee (.50 up); `roundOff` = `grandTotal` − the unrounded sum. Stored discount fields: percent mode → `discountPercent` as sent and `discountAmount` computed; amount mode → `discountPercent` 0 and `discountAmount` as sent. The same totals are copied onto the order.

---

## `POST /api/orders/generateBill/{orderId}`

| Field | Rule |
|---|---|
| `isDiscountPercent` | optional boolean (default false) |
| `discountPercent` | optional numeric 0–100 (percent mode) |
| `discountAmount` | optional numeric ≥ 0 (amount mode) |
| `subTotal`, `taxPercent`, `taxAmount`, `roundOff`, `grandTotal` | optional, ignored (the server works them out) |

| Situation | HTTP | Body |
|---|---|---|
| OK | 201 | `{ "status": true, "message": "Bill generated successfully", "data": <bill> }` — with the server's figures |
| Order not the restaurant's / unknown / malformed ID | 404 | `Order not found` |
| Order status ≠ 0 (already billed or paid) | 409 | `Bill already generated for this order` |
| Discount above the subtotal | 422 | `The discount can't be more than the subtotal` |
| Non-zero discount with the restaurant's discount switch off | 422 | `Discounts are turned off for this restaurant` |
| Unexpected | 500 | `Something went wrong` — no exception text |

## `POST /api/payments/create2`

| Field | Rule |
|---|---|
| `orderId` | required string; 32 hex, dashes allowed |
| discount fields | as in generateBill — used only when the order is at status 0 (pay-and-bill); other totals ignored |
| `payments` | required array, ≥ 1 entry → else 422 `Payment details are required` (also for the old `amount` / `paymentType` payload) |
| `payments.*.amount` | required with `payments`, numeric ≥ 0; > 0 except on a ₹0 bill → else 422 `The payments.0.amount field must be greater than 0.`. Checked, but **not stored** — the `payments.amount` column is still a target (BILL-D1) |
| `payments.*.paymentType` | required with `payments`, `CASH` or `UPI` → else 422 `The selected payments.0.paymentType is invalid.` |
| `payments.*.receivedAmount` | nullable numeric ≥ 0. CASH: ≥ the leg's `amount` → else 422 `The payments.0.receivedAmount field must be at least the payment amount.`; when not sent, taken as the leg's `amount`. UPI: stored as sent (NULL when not sent) |
| `payments.*.changeAmount` | nullable numeric ≥ 0 — ignored; CASH: computed as `receivedAmount − amount`; UPI: NULL |
| `payments.*.paymentNote` | nullable string |
| — | the legs' amounts must add up to the bill's `grandTotal` (compared in paise) → else 422 `Payment total does not match the bill`; nothing written |

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Payment created successfully", "data": { "payments": [ { paymentId, restaurantId, transactionId, orderId, paymentType, receivedAmount, changeAmount, paymentStatus, paymentNote, createdBy, created_at, updated_at } ], "bill": <bill with billStatus 1> } }` (**target:** each payment also has `amount` — BILL-D1, schema) |
| Unknown / other restaurant's / malformed order | 404 | `Order not found` |
| Order at status 1 without a bill | 404 | `Bill not found` |
| Already paid | 409 | `Order is already paid` |
| Amounts don't add up / leg checks | 422 | as in the field table |
| Pay-and-bill discount refusals | 422 | as in generateBill |
| Unexpected | 500 | `Failed to create payment` — no exception text |

## `POST /api/payments/create`

The same path as `create2` with one leg: `amount` (required, ≥ 0.01, must equal the bill's `grandTotal` → else 422 `Payment total does not match the bill`; stored as `receivedAmount`, change 0), `paymentType` (`CASH` / `UPI`), `paymentNote`; the same codes. 200 `data: { payment: {…}, bill: <bill> }`.

## `POST /api/payments/bill/{orderId}`

| Situation | HTTP | Body |
|---|---|---|
| Bill found | 200 | `{ "status": true, "message": "Bill retrieved successfully", "data": <bill> }` |
| No bill / another restaurant's / malformed ID | 404 | `{ "status": false, "message": "Bill not found", "data": null }` (malformed: since 2026-12-04; before, a bare 500 `Server Error`) |
| Database error | 500 | `{ "status": false, "message": "Failed to retrieve bill", "data": null }` |
