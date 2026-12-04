# 02 — Move a delivery order on — developer cases

Use case: [02-move-delivery-order.md](../02-move-delivery-order.md). Contract: [api-contract.md](../api-contract.md#post-apiordersupdate-statuskotid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/orders/update-status/<id>`, JSON, WTR-A's token unless stated; `<id>` is the KOT's hex unless stated. "Updated(s)" = 200 `{ status: true, message: "KOT status updated successfully", data: { kotId: "<hex>", status: s } }`. "Unchanged" = every `kots` row matches SNAP and WA-CATCH received nothing. No case is tagged: DLV-D2 and the server part of DLV-D3 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| DLV-02-D01 | — (happy path) | DLV-KOT; `{ "status": 1 }` | Updated(1) | DLV-KOT status 1 |
| DLV-02-D02 | — (happy path) | DLV-KOT in turn: 1, 4, 3 | Updated(1), Updated(4), Updated(3) | status 3; DLV-ORD leaves the board list |
| DLV-02-D03 | Business-rule bypass | DLV-KOT (Pending): `4`; then `3`; then, after `2` (Rejected), `1` | 409 `{ status: false, message: "Invalid status change", data: null }` each, except the `2` → Updated(2) | final status 2 |
| DLV-02-D04 | Input validation | DLV-KOT with (a) `{}` (b) `{ "status": "x" }` (c) `{ "status": 99 }` | (a)(b) 422 `{ status: false, message: "Validation error", errors: { status: […] } }` (c) 422 `The selected status is invalid.` | Unchanged |
| DLV-02-D05 | Restaurant isolation | DLV-KOT-B (REST-B) with WTR-A; `{ "status": 1 }` | 404 `{ status: false, message: "KOT not found", data: null }` | Unchanged |
| DLV-02-D06 | Business rule | DINE-KOT (not a delivery order); `{ "status": 1 }` | 404 `{ status: false, message: "KOT not found", data: null }` | Unchanged |
| DLV-02-D07 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403; WTR-A-OFF old token → 403 `Your account is inactive.` | as listed | Unchanged |
| DLV-02-D08 | Role | DLV-KOT `{ "status": 1 }` with CHF-A's token; then with OWN-A's | CHF-A: 403 `{ status: false, message: "You do not have permission to perform this action", data: null }`; OWN-A: Updated(1) | status 1 after OWN-A |
| DLV-02-D09 | Over-posting | DLV-KOT `{ "status": 1, "kotId": "<KOT-L hex>", "customerPhone": "9999999999" }` | Updated(1) | only DLV-KOT changes; WhatsApp to 9876543210, not 9999999999 |
| DLV-02-D10 | Input validation / Injection / Error hygiene | `<id>` = `0`; `NaN`; `00000000000000000000000000000000`; `1 OR 1=1` (URL-encoded); `{ "status": 4 }` each | 404 `{ status: false, message: "KOT not found", data: null }` each — no SQL text | Unchanged |
| DLV-02-D11 | Rate limiting | 60 calls in a minute on an unknown hex ID | all answered; no 429 | Unchanged |
| DLV-02-D12 | Concurrency / Error hygiene | Two parallel calls on DLV-KOT (Pending): `1` and `2`; repeat D10 with `APP_DEBUG=true` | one Updated, the other 409 (row lock; a sequential second change → 409 is what PHPUnit checks); with debug on, still no `exception` / `trace` in any body | status 1 or 2 |
| DLV-02-D13 | Integration | DLV-KOT: `1`, then `4`; separately a delivery KOT whose order has no `customerPhone`: `1` | WA-CATCH gets `Your order has been accepted.` and `Your order is out for delivery.` addressed to 9876543210; nothing for the order without a phone (logged) | statuses 4 and 1 |
| DLV-02-D14 | Business rule | DLV-KOT at 4; generate the bill and pay it in full through BILL (`payments/create2`) | DLV-KOT status 3; a bill and payment exist for DLV-ORD; WA-CATCH gets `Your order has been completed.`; DLV-ORD no longer in the board list | — |
