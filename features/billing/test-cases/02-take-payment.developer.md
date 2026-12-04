# 02 — Take payment — developer cases

Use case: [02-take-payment.md](../02-take-payment.md). Contract: [api-contract.md](../api-contract.md#post-apipaymentscreate2). Fixtures: [README.md](./README.md#fixtures).

`POST /api/payments/create2` with PAY-525 for ORDER-BILLED, OWN-A's token, unless stated. "Paid" = 200 `{ status: true, message: "Payment created successfully", data: { payments: [...], bill: <bill, billStatus 1> } }`; database: bill `billStatus` 1, order `orderStatus` 2 and `paymentStatus` 1. Only the `amount` parts of D01 and D19 are tagged (*Fails until BILL-D1 is fixed* — the `payments.amount` column); the rest of BILL-D1 and BILL-D3 is fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| BILL-02-D01 | — (happy path) | PAY-525 | Paid; one payment: `paymentType` `CASH`, `receivedAmount` 600 and `changeAmount` 75, `paymentStatus` `COMPLETED`, `transactionId` `TXN-` + 12 characters, `paymentId` / `orderId` hex; `amount` 525 — *Fails until BILL-D1 is fixed* (not stored yet) | 1 `payments` row: 600.00 / 75.00; `amount` 525.00 — *Fails until BILL-D1 is fixed* |
| BILL-02-D02 | — (split) | `payments`: CASH `amount` 300 `receivedAmount` 300; UPI `amount` 225 | Paid; 2 payments | 2 rows; the UPI row's `receivedAmount` NULL |
| BILL-02-D03 | Business-rule bypass | fresh ORDER-BILLED each: (a) one leg `amount: 1` (b) `amount: -500` (c) `paymentType: "BITCOIN"`, `amount` 525 | (a) 422 `{ status: false, message: "Payment total does not match the bill", data: null }` (b) 422 `The payments.0.amount field must be at least 0.` (c) 422 `The selected payments.0.paymentType is invalid.` | order unpaid |
| BILL-02-D04 | Business rule (pay-and-bill) | ORDER-RUN; PAY-525 alone | Paid; `bill.billNumber` N+1, `grandTotal` 525.00 | bill created and paid; order status 2 |
| BILL-02-D05 | Business rule / Error hygiene | ORDER-RUN with (a) PAY-525 only (b) PAY-525 + `grandTotal: 525` only | Paid both — the server works out the bill | bill and payment |
| BILL-02-D06 | Business rule / Concurrency | D01, then D01 again with the same `Idempotency-Key`; then with a new key | first two: Paid with the same body; third: 409 `{ status: false, message: "Order is already paid", data: null }` | one payment |
| BILL-02-D07 | Restaurant isolation | ORDER-B-BILLED | 404 `Order not found` | nothing |
| BILL-02-D08 | Input validation | (a) `{ "orderId": "<hex>" }` (b) `payments: [ {} ]` (c) `receivedAmount: -1` (d) no `orderId` | 422: (a) `Payment details are required` (b) `The payments.0.amount field is required when payments is present.` (c) `The payments.0.receivedAmount field must be at least 0.` (d) `The order id field is required.` | nothing |
| BILL-02-D09 | Input validation / Error hygiene | (a) `{ orderId, amount: 525, paymentType: "CASH" }` (old payload on create2) (b) PAY-525 with ORDER-BILLED in dashed UUID form (c) `orderId: "xyz"` | (a) 422 `Payment details are required` (b) Paid (c) 404 `Order not found` — no `hex2bin()` text | (b) order paid |
| BILL-02-D10 | Business rule (BILL-D2 fixed) | ORDER-T1 billed then paid | Paid | Table 1 `status` 0 |
| BILL-02-D11 | Role | CHF-A pays; then WTR-A | CHF-A: 403 `{ status: false, message: "You do not have permission to perform this action", data: null }`; WTR-A: Paid | one payment, `createdBy` `waiter` |
| BILL-02-D12 | Concurrency | 2 parallel D01 calls (different keys) | one Paid, the other refused — 409 `Order is already paid` | one payment |
| BILL-02-D13 | Over-posting | PAY-525 leg + `paymentStatus: "FAILED"`, `transactionId: "X"`, `createdBy: "admin"`; top-level `restaurantId: "<REST-B hex>"`, `billStatus: 0` | Paid | `COMPLETED`, generated `TXN-…`, `createdBy` `owner`, REST-A |
| BILL-02-D14 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403; WTR-A-OFF old token → 403 `Your account is inactive.` | as listed | — |
| BILL-02-D15 | — (legacy `payments/create`) / Input validation | `POST /api/payments/create` (a) `{ orderId, amount: 525, paymentType: "CASH" }` (b) `amount: 0` (c) `amount: 10` | (a) 200 `data: { payment: {…, receivedAmount: 525}, bill }` (b) 422 `The amount field must be at least 0.01.` (c) 422 `{ status: false, message: "Payment total does not match the bill", data: null }` | (a) order paid |
| BILL-02-D16 | Rate limiting | 30 payment calls in a minute (already-paid order) | all refused (409); no 429 | — |
| BILL-02-D17 | Injection | `paymentNote` = `'); DROP TABLE payments; --` and `<script>alert(1)</script>` | Paid | note stored exactly; tables intact |
| BILL-02-D18 | Business rule | ORDER-BILLED: CASH `amount` 300 `receivedAmount` 200 | 422 `The payments.0.receivedAmount field must be at least the payment amount.` (with `amount` 300 the legs also don't add up; the leg check comes first) | unpaid |
| BILL-02-D19 | Business rule | An order billed with a 100 % discount (`grandTotal` 0): one CASH leg `amount` 0, note `Fully discounted — nothing to collect` | Paid | one payment; `amount` 0.00 — *Fails until BILL-D1 is fixed* (not stored yet) |
