# 01 — Open the delivery board — developer cases

Use case: [01-open-delivery-board.md](../01-open-delivery-board.md). Contract: [api-contract.md](../api-contract.md#post-apiorderschannelorderchannelid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/orders/channel/<id>`, no body, WTR-A's token unless stated. "Listed" = 200 `{ status: true, message: "Delivery orders retrieved successfully", data: [ … ] }`. No case is tagged: DLV-D1 and DLV-D2 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| DLV-01-D01 | — (happy path, empty) | REST-A has no delivery orders; `<id>` = CH-DLV | Listed with `data: []` |
| DLV-01-D02 | — (happy path) | DLV-ORD exists; `<id>` = CH-DLV; then CH-DLV in dashed form | Listed [DLV-ORD] both: `orderId` / `kotId` hex, `orderNumber`, `customerName` `Ravi`, `customerPhone`, `customerAddress` `12 Park St`, `grandTotal`, `kotStatus` 0, `kotNumber`, items |
| DLV-01-D03 | Restaurant isolation | `<id>` = CH-B-DLV; then CH-DINE (REST-A's Dine In channel) | 404 `{ status: false, message: "Channel not found", data: null }` both |
| DLV-01-D04 | Input validation / Injection / Error hygiene | `<id>` = `3` (the app's fallback); `NaN`; `xyzw`; `' OR 1=1 --` (URL-encoded) | 404 `{ status: false, message: "Channel not found", data: null }` each |
| DLV-01-D05 | Role | CHF-A, then OWN-A, with CH-DLV | CHF-A: 403 `{ status: false, message: "You do not have permission to perform this action", data: null }`; OWN-A: Listed |
| DLV-01-D06 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403 `Restaurant context missing`; WTR-A-OFF old token → 403 `Your account is inactive.` | as listed |
| DLV-01-D07 | Over-posting | CH-DLV with body `{ "restaurantId": "<REST-B hex>", "orderChannel": "DELIVERY" }` | same as D01 / D02 (body ignored) |
| DLV-01-D08 | Rate limiting | 60 calls in a minute | all answered; no 429 |
| DLV-01-D09 | Business rule | Two delivery orders, the second created later; and a third whose KOT is Completed (3) | Listed: the later order first; the Completed one absent |
| DLV-01-D10 | Error hygiene | force a failure (e.g. drop DB read rights) | 500 `{ status: false, message: "Something went wrong", data: null }` |
