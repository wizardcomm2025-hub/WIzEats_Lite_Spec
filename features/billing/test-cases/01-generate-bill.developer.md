# 01 — Generate the bill — developer cases

Use case: [01-generate-bill.md](../01-generate-bill.md). Contract: [api-contract.md](../api-contract.md#post-apiordersgeneratebillorderid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/orders/generateBill/<order hex>`, body TOT-525, OWN-A's token unless stated. "Billed" = 201 `{ status: true, message: "Bill generated successfully", data: <bill> }`. No case is tagged: BILL-D1 and BILL-D3 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| BILL-01-D01 | — (happy path) | ORDER-RUN | Billed: `billNumber` N+1, `financialYear` `2026-27`, `billStatus` 0, `grandTotal` `"525.00"`, `items` = 1 (`Paneer Tikka`, quantity 2, price `"250.00"`, total `"500.00"`, tax `"25.00"`) | 1 `bills` row, 1 `bill_items` row; order status 1, `grandTotal` 525.00, `taxAmount` 25.00 |
| BILL-01-D02 | Business rule | D01 again; ORDER-BILLED; a paid order | 409 `{ status: false, message: "Bill already generated for this order", data: null }` each | no new bill |
| BILL-01-D03 | Restaurant isolation | ORDER-B | 404 `{ status: false, message: "Order not found", data: null }` | nothing |
| BILL-01-D04 | Business-rule bypass | ORDER-RUN with `{ subTotal: 1, taxPercent: 0, taxAmount: 0, isDiscountPercent: 0, discountPercent: 0, discountAmount: 0, roundOff: 0, grandTotal: 1 }` | Billed, `subTotal` `"500.00"`, `taxAmount` `"25.00"`, `grandTotal` `"525.00"` — the sent totals are ignored | bill and order store 525.00 |
| BILL-01-D05 | Input validation / Error hygiene | ORDER-RUN with (a) `{}` (b) `discountPercent: 150, isDiscountPercent: true` (c) `isDiscountPercent: "abc"` (d) `grandTotal: 1000000000` | (a) Billed with no discount (b) 422 `The discount percent field must not be greater than 100.` (c) 422 `The is discount percent field must be true or false.` (d) Billed, `grandTotal` `"525.00"` | (a)(d) bill at 525.00; (b)(c) nothing |
| BILL-01-D06 | Business rule | ORDER-NONAME | can't occur since ORD-D1 was fixed (2026-12-04 — names come from the menu, so ORDER-NONAME can't be created); recorded as such, not run | — |
| BILL-01-D07 | Input validation / Injection / Error hygiene | `<id>` = `xyz`; `zz`; `' OR 1=1 --` (URL-encoded); ORDER-RUN in dashed UUID form | 404 `Order not found` for the first three, no `hex2bin()` text; dashed: Billed | only the last creates a bill |
| BILL-01-D08 | Role | CHF-A bills ORDER-RUN; then WTR-A | CHF-A: 403 `{ status: false, message: "You do not have permission to perform this action", data: null }`; WTR-A: Billed | one bill, `createdBy` `waiter` |
| BILL-01-D09 | Concurrency | (a) 2 parallel D01 calls on one order (b) parallel calls on two different REST-A orders | (a) one Billed, one refused (409) (b) both Billed | (a) one bill (b) numbers N+1 and N+2, no duplicate (the `restaurants` row lock; no unique key yet — BILL-D3) |
| BILL-01-D10 | Over-posting | TOT-525 + `billNumber: 1`, `financialYear: "1999-00"`, `billStatus: 1`, `restaurantId: "<REST-B hex>"`, `orderStatus: 2`, `customerName: "X"` | Billed | number N+1, `2026-27`, `billStatus` 0, REST-A, order status 1, customer from the order |
| BILL-01-D16 | Business rule (BILL-D5 fixed) | ORDER-RUN (subtotal 500.00, tax 5 %) billed with an amount discount of 0.20 | 201 `taxAmount` `25.00` (each half 12.50; not 24.99), `discountAmount` `0.20`, `roundOff` `0.20`, `grandTotal` `525.00`; the order row has the same; `taxAmount` in paise is even |
| BILL-01-D11 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403; WTR-A-OFF old token → 403 `Your account is inactive.` | as listed | — |
| BILL-01-D12 | Concurrency / Rate limiting | D01 twice with the same `Idempotency-Key`; then 30 calls in a minute | both 201 with the same body; no 429 | one bill |
| BILL-01-D13 | Business rule | Insert by SQL a REST-A bill `financialYear` `2025-26`, `billNumber` 999, and a REST-B bill `2026-27` number 500; then D01 | Billed, `billNumber` N+1 | neither inserted bill affects the number |
| BILL-01-D14 | Business rule | ORDER-RUN with DISC-10 (discount fields only) | Billed: `subTotal` `"500.00"`, `discountAmount` `"50.00"`, `taxAmount` `"22.50"`, `roundOff` `"0.50"`, `grandTotal` `"473.00"` | bill and order at 473.00 |
| BILL-01-D15 | Input validation | (a) ORDER-RUN with `{ "isDiscountPercent": false, "discountAmount": 600 }` (b) REST-A discount switch off; DISC-10 | (a) 422 `The discount can't be more than the subtotal` (b) 422 `Discounts are turned off for this restaurant` | nothing |
