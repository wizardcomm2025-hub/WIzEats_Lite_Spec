# 08 — Edit settings — developer cases

Use case: [08-edit-settings.md](../08-edit-settings.md). Contract: [api-contract.md → Saves](../api-contract.md#saves-unchanged-routes-changed-rules); base behaviour in [RST api-contract](../../restaurant-settings/api-contract.md). Fixtures: [README.md](./README.md#fixtures).

All requests with SESS and `X-CSRF-TOKEN`, JSON. REST-A starts with GST `19AACCR4189A1ZE`, FSSAI `10012031000436`, `taxPercent` 5.00, `serviceChargePercent` 10.00, `invoicePrefix` `INV`.

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| ARP-08-D01 | — (happy path); input | `POST /admin/restaurant/config/update` `{ restaurantId, enableRestaurant: 1, enableDelivery: 1, enableKOT: 1, enableRoomService: 0 }` (no tax, charge, prefix) | 200 `{ "success": true }` | switches set; `taxPercent` 5.00, `serviceChargePercent` 10.00, `invoicePrefix` `INV` unchanged; DELIVERY channel `isActive` 1 |
| ARP-08-D02 | — ; concurrency | `POST /admin/restaurant/update` `{ restaurantId, restaurantName, restaurantContact, restaurantOwnerName, restaurantAddress }` (no GST / FSSAI), and in parallel `{ restaurantId, restaurantGstId: "27AAACR5055K1ZB", restaurantFssaiId: "10012031000436" }` | 200 both | details from the first call; GST `27AAACR5055K1ZB` from the second; nothing set to `NULL` |
| ARP-08-D03 | Input validation | `restaurant/update` with `restaurantGstId` of 14, then 16 characters | 422 `The restaurant gst id field must be 15 characters.` | unchanged |
| ARP-08-D04 | Input validation | `restaurantFssaiId` `1001203100043A`; then `1001203100043` | 422 `The restaurant fssai id field must be 14 digits.` | unchanged |
| ARP-08-D05 | Over-posting | `restaurant/update` with `isApproved: 2, status: 0, restaurantEmail: "x@y.z"` plus valid details | 200 | `isApproved`, `status`, `restaurantEmail` unchanged |
| ARP-08-D06 | CSRF | Either POST without `X-CSRF-TOKEN` | 419 (JSON `{ "message": "CSRF token mismatch." }`) | unchanged |
| ARP-08-D07 | — (happy path, ARP-D24) | `POST /admin/restaurant/settings` with every field: name, contact, owner, address, GST, FSSAI, the eight switches, `kotDisplayName`, `taxPercent` 12.5, `serviceChargePercent` empty, `invoicePrefix` | 200 `{ "success": true }` | `restaurants` and `restaurant_configs` hold the values; empty service charge is NULL; the `DELIVERY`, `ROOM_SERVICE` and `TAKEAWAY` channels are active; a second post with the three switches 0 turns the channels off and keeps the other fields |
| ARP-08-D08 | Input validation; atomicity (ARP-D24) | The same body with one bad field each: `restaurantEmail` `not-an-email`, an email over 255 characters, GST of 14 characters, FSSAI `bad`, empty name, `taxPercent` 101, `serviceChargePercent` -1, `kotDisplayName` of 101 characters, `enableDelivery` `maybe` | 422 with the error under that field | nothing changed in either table, and no channel changed |
| ARP-08-D09 | Over-posting; isolation (ARP-D24) | Unknown 32-hex `restaurantId`; `restaurantId` `nope`; no `restaurantId`; valid body plus `isApproved: 2, status: 0, restaurantCode: HACKED, qr: x` | 404; 422; 422; 200 | `isApproved`, `status`, `restaurantCode`, `qr` unchanged |
| ARP-08-D10 | Business rule (ARP-D24) | A restaurant with no `restaurant_configs` row; `POST …/settings` `{ enableDiscount: 1, taxPercent: 5 }` | 200 | one config row exists with the values |
| ARP-08-D11 | Auth (ARP-D24) | No session; API bearer token only | 302 → `/` | no change |
| ARP-08-D12 | Business rule (ARP-D24) | `POST …/settings` `{ restaurantId, restaurantEmail: "owner@example.test" }`, then `restaurantEmail: ""` | 200 each; the page shows the saved email in its field | `restaurantEmail` is the address, then NULL |
