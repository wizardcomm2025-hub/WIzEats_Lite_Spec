# 04 — View a running order — developer cases

Use case: [04-view-running-order.md](../04-view-running-order.md). Contract: [api-contract.md](../api-contract.md#post-apiordersorderid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/orders/<orderId>`, no body, OWN-A's token. No case is tagged: ORD-D1, ORD-D4, ORD-D5 and the server part of ORD-D3 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| ORD-04-D01 | — (happy path) | ORDER-RUN with two KOTs | 200 `data.source` `live`; `kots` = 2 entries with `kotNumber` and items (`totalQuantity`, `total`, `taxAmount`); `menuItemName` = current menu name |
| ORD-04-D02 | — (billed) | ORDER-BILLED | 200 `source` `bill`; `billNumber`, `billStatus`, `grandTotal`, `items` from the bill |
| ORD-04-D03 | Restaurant isolation | ORDER-B | 404 `{ status: false, message: "Order not found" }` |
| ORD-04-D04 | Authentication / Account state / Role / Super-admin | no token → 401; panel cookie → 401; `GET /api/orders/<id>` → 405; CHF-A → 403 `{ status: false, message: "You do not have permission to perform this action", data: null }`; NOREST → 403 | as listed |
| ORD-04-D05 | Input validation / Injection / Error hygiene | `<orderId>` = `NaN` (what the app sent before the ORD-D2 fix); `xyz`; `' OR 1=1 --` | 404 `{ status: false, message: "Order not found", data: null }` — no PHP text |
| ORD-04-D06 | Business rule / Rate limit | Rename ITEM-1 in the DB, then view ORDER-RUN; delete ITEM-2's row, view again; 60 calls/min | name shows the **new** name; the ITEM-2 lines disappear (inner join); no 429 |
| ORD-04-D08 | Business rule (ORD-D6 fixed) | A Dine In order and a Takeaway order, each given five more KOTs one second apart (six in all) | For both, `data.kots` is oldest first: `kotNumber` ends `/KO-1` … `/KO-6` in that order, never 3, 2, 1 |
| ORD-04-D07 | Business rule | Create, through the API, (a) a Dine In order on `Table 1` (CH-DINE) (b) a Takeaway order (basic) (c) a Room Service order on room `101` (CH-ROOM); view each; then generate (a)'s bill and view it again | (a) `tableName` `Table 1`, `zoneName` `Main Hall`, `orderChannelName` `Dine In` — also after the bill (`source` `bill`) (b) `tableName` / `zoneName` `null`, `orderChannelName` `Takeaway` (c) `tableName` / `zoneName` `null`, `orderChannelName` `Room Service`, `roomName` `101`, `floorName` `Ground Floor`; (a)(b) `roomName` / `floorName` `null` |
