# 03 — Add to a public order — developer cases

Use case: [03-add-to-public-order.md](../03-add-to-public-order.md). Contract: [api-contract.md](../api-contract.md#post-apipublicorder). Fixtures: [README.md](./README.md#fixtures) (ROW-SNAP for every case).

`POST /api/public/order`, JSON, no token, header `Idempotency-Key: <new UUID>`. "Body+" = PUB-BODY with the items replaced by `[ { "menuItemId": "<ITEM-2 hex>", "quantity": 1 } ]`, plus `orderId`. "Added" = 201 `{ status: true, message: "KOT added successfully", data: { orderId, orderNumber, kotId, kotNumber, subTotal } }`, one new `kots` row and one new line. "Not found" = 404 `{ status: false, message: "Order not found", data: null }`.

| ID | Category | Request / manipulation | Expected | After |
|---|---|---|---|---|
| PUB-03-D01 | — (happy path) | Body+ with `orderId` = PUB-ORD hex | Added; `orderNumber` = PUB-ORD's; `kotNumber` the restaurant's next; `subTotal` 800.00 (500 + 300); the kitchen lists the new KOT | PUB-ORD: +1 KOT, +1 line, `subTotal` 800.00 |
| PUB-03-D02 | Business-rule bypass | Body+ with `orderId` = ORDER-RUN hex (ORD — created by staff, REST-A) | Not found — only publicly created orders can be added to | Unchanged |
| PUB-03-D03 | Input validation | Body+ with `orderId` = (a) `0` (b) `5` (c) `"0"` (d) an unknown 32-char hex (e) PUB-ORD hex in upper case with dashes | (a)–(c) 422 `The order id field must be 32 hexadecimal characters.` (d) Not found (e) Added | (a)–(d) Unchanged; (e) +1 KOT |
| PUB-03-D04 | Business-rule bypass | Body+ with `orderId` PUB-ORD hex and items (a) ITEM-3 (b) ITEM-B1 (c) `price` 1 on ITEM-2 | (a)(b) 422 `Menu item not available` (c) Added at 300.00 | (a)(b) Unchanged |
| PUB-03-D05 | Input validation | D01 without the `kotNote` key | Added; the KOT has no note | +1 KOT |
| PUB-03-D06 | Account state / Business rule | Body+ with `orderId` = PUB-ORD-BILLED hex | 409 `{ status: false, message: "Bill already generated, cannot add items to this order", data: null }` | Unchanged |
| PUB-03-D07 | Restaurant isolation | Body+ with `orderId` PUB-ORD hex and `restaurantId` REST-B hex | Not found | Unchanged |
| PUB-03-D08 | Input validation / Over-posting | Body+ with `orderId` = (a) `""` (b) `null` (c) `["x"]` (d) `true`; (e) PUB-ORD hex plus `"subTotal": 0, "orderStatus": 2, "createdBy": "admin"` | (a)(b) treated as a new order: Created as in 02 (c)(d) 422 `The order id field must be a string.` (e) Added; the extra fields ignored | (a)(b)(e) as stated; (c)(d) Unchanged |
| PUB-03-D09 | Input validation | `{ "orderId": "<PUB-ORD hex>" }` only; then Body+ with `"items": []` | 422 `The restaurant id field is required.`; then 422 `The items field is required.` (validation before any lookup) | Unchanged |
| PUB-03-D10 | Authentication / Super-admin / Rate limiting / Concurrency / Injection | D01 with (a) `Bearer garbage` (b) a panel cookie only; (c) `GET` → 405; (d) D01 twice with the same `Idempotency-Key`; (e) 11 order calls in a minute; (f) `"orderId": "1 OR 1=1"` | (a)(b) Added (c) 405 (d) one KOT; the second reply equals the first (e) call 11 429 (f) 422 order-id format | (d) +1 KOT only; `orders` intact |
| PUB-03-D11 | Error hygiene | Inspect every 4xx / 5xx reply in this file; force a failure (rename `kots` in a throwaway database) with SHEET-CATCH | No reply has an `error` key, a file path, SQL or customer data; the forced failure gives 500 `{ status: false, message: "Something went wrong", data: null }` and SHEET-CATCH gets the detail | Unchanged |
