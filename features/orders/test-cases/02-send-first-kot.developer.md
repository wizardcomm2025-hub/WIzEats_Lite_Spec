# 02 — Send the first KOT — developer cases

Use case: [02-send-first-kot.md](../02-send-first-kot.md). Contract: [api-contract.md](../api-contract.md#post-apiorderscreateorder). Fixtures: [README.md](./README.md#fixtures).

`POST /api/orders/createOrder`, JSON, OWN-A's token unless stated. "Created" = 201 `Order created successfully` with `data { orderId, orderNumber, kotId, kotNumber, subTotal }`. No case is tagged: ORD-D1, ORD-D4, ORD-D5 and the server part of ORD-D3 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| ORD-02-D01 | — (happy path) | basic | Created; `orderNumber` `CODE-A/1` (first today); `kotNumber` 1; `subTotal` 500 | order status 0, tax % 5.00, subtotal 500.00, grandTotal 0.00; 1 KOT (status 0); 1 line: price 250.00, qty 2, total 500.00, tax 25.00 |
| ORD-02-D02 | Business rule (ORD-D2 fixed) | basic with `orderChannelId: CH-DINE`, `tableId: "<Table 1 hex>"`; then `showDetails` | Created; `showDetails` gives Table 1 this `orderId` and `status` 2 (`ordered`) | order `tableId` = Table 1; Table 1 `status` 2 |
| ORD-02-D03 | Business rule (ORD-D2 fixed) | basic with `orderChannelId: CH-ROOM`, `roomId: "<101 hex>"`; then `getRoomsDetails` for Ground Floor | Created; room `101` has `status` 2 and this `orderId` | order `roomId` = 101; room status 2 |
| ORD-02-D04 | Business rule | (a) `orderChannelId: CH-DLV` with `customerName: "Ravi"`, `customerPhone: "9876543210"` (b) CH-DLV without them (c) basic (Takeaway) with them | (a)(c) Created (b) 422 `{ status: false, message: "Customer name is required for delivery orders", data: null }` | (a)(c) customer name and phone saved (b) none |
| ORD-02-D05 | Business-rule bypass | basic with `price: 0`; then with `price: 1`, `menuItemName: "Free Lobster"` | Created both; `subTotal` 500 each | lines named `Paneer Tikka` at 250.00 |
| ORD-02-D06 | Business-rule bypass | `menuItemId` = ITEM-3 (inactive); = ITEM-B1 (REST-B); = 32 hex of no item; = an item of an inactive category | 422 `{ status: false, message: "Menu item not available", data: null }` each | none |
| ORD-02-D07 | Error hygiene | `quantity: 1000000` for ITEM-1 (total 250 000 000.00 — over `decimal(10,2)`; corrected 2026-12-04 from `100000`, whose 25 000 000.00 fits and is created) | 500 `{ status: false, message: "Something went wrong", data: null }` — no `error` key | nothing (rolled back) |
| ORD-02-D08 | Input validation | (a) no `items` (b) `items: []` (c) `quantity: 0` (d) no `orderChannelId` (e) `quantity: 1.5` | 422: (a)(b) `The items field is required.` (c) `The items.0.quantity field must be at least 1.` (d) `The order channel id field is required.` (e) `The items.0.quantity field must be an integer.` | none |
| ORD-02-D09 | Input validation / Error hygiene | (a) `orderChannelId: "1"` (b) `menuItemId: "xyz"` | (a) 422 `{ status: false, message: "Invalid channel", data: null }` (b) 422 `{ status: false, message: "Menu item not available", data: null }` | none |
| ORD-02-D10 | Restaurant isolation | `orderChannelId` = CH-B (REST-B's channel) | 422 `{ status: false, message: "Invalid channel", data: null }` | none |
| ORD-02-D11 | Restaurant isolation | CH-DINE with `tableId` = TABLE-B1 | 422 `{ status: false, message: "Invalid table", data: null }` | none; TABLE-B1 unchanged |
| ORD-02-D12 | Role | CHF-A sends basic | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` | none |
| ORD-02-D13 | Business rule | D02 twice (Table 1) | first Created; second 409 `{ status: false, message: "This table already has a running order", data: { orderId: "<first>" } }` | one running order on Table 1 |
| ORD-02-D14 | Over-posting | basic + `orderStatus: 2`, `restaurantId: "<REST-B>"`, `grandTotal: 1`, `orderNumber: "X"`, `taxPercent: 0` | Created | status 0, REST-A, own number, tax 5.00, grandTotal 0.00 |
| ORD-02-D15 | Concurrency | 10 parallel basic orders | all Created; 10 **different** `orderNumber`s and `kotNumber`s (restaurant-row lock since 2026-12-04; not run in PHPUnit — checked by code review plus D22) | 10 orders |
| ORD-02-D16 | Authentication / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405 | as listed | none |
| ORD-02-D17 | Account state | OWN-P; WTR-A-OFF's old token; NOREST | OWN-P → 403 `Your restaurant is not approved.`; WTR-A-OFF → 403 `Your account is inactive.`; NOREST → 403 | none |
| ORD-02-D18 | Concurrency | (a) basic twice with the same `Idempotency-Key` (b) then the same key with `quantity: 3` | (a) both 201 with the **same** body (b) 422 `{ status: false, message: "Idempotency-Key reused with a different request", data: null }` | one order |
| ORD-02-D19 | Rate limiting | 30 orders in a minute | all Created; no 429 | 30 orders |
| ORD-02-D20 | Injection | `kotNote` = `'); DROP TABLE orders; --` and `<script>alert(1)</script>` | Created | stored exactly; tables intact |
| ORD-02-D21 | Business rule | (a) CH-DLV after Delivery is switched off (b) CH-DINE with an inactive table (c) CH-ROOM with a deleted room (d) CH-DINE with `tableId: "xyz"` | (a) 422 `{ status: false, message: "Invalid channel", data: null }` (b)(d) 422 `{ status: false, message: "Invalid table", data: null }` (c) 422 `{ status: false, message: "Invalid room", data: null }` | none |
| ORD-02-D23 | Business rule / Input validation (ORD-D7) | (a) CH-DINE, no `tableId` (b) CH-DINE, `tableId: ""` (c) CH-ROOM, no `roomId` (d) CH-ROOM with a table only (e) CH-DINE with a room only; then (f) CH-DINE with a table, (g) CH-ROOM with a room, (h) CH-TAKE with neither | (a)(b)(e) 422 `Table is required for dine in orders` (c)(d) 422 `Room is required for room service orders`; no order created for (a)–(e); (f)(g)(h) 201 |
| ORD-02-D22 | Business rule (numbering changed 2026-11-16) | three basic orders one after another, the first of the day | `orderNumber` `CODE-A/1`, `/2`, `/3`; `kotNumber` 1, 2, 3 | — |
