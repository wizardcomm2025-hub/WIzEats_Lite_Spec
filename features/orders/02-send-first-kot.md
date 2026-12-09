# 02 — Send the first KOT (create the order)

## Summary

From the menu, staff add items to the cart, tick the ones to send, add an optional KOT note, and tap to generate the KOT. The first KOT creates the order with its number and the restaurant's current tax rate, and marks the table or room as ordered. The app shows the KOT and keeps the order open in the cart for further KOTs. Since 2026-12-04 the server takes names and prices from the menu (ORD-D1), honours the app's retry key (ORD-D4) and saves customer details (ORD-D3); the cart asks for them by channel code (ORD-D3, app part since 2026-12-04).

## Prerequisites

- **Backend:** `POST /api/orders/createOrder` — [api-contract.md](./api-contract.md#post-apiorderscreateorder)
- **Data:** `orders`, `kots`, `order_items`, `restaurant_configs` (tax %, code), `tables` / `rooms` (status) — [data-model.md](./data-model.md)
- **Depends on:** [01](./01-choose-channel-and-table.md), MENU (ordering menu)

## Actors & preconditions

- **Actor:** owner or waiter (the API refuses chefs since 2026-12-04 — X-D1).
- **Preconditions:** a channel is chosen. For Dine In a table, for Room Service a room is chosen.

## Main flow

1. The ordering screen lists the active menu items of active categories. Tapping adds an item to the cart. In the cart, quantities can be changed and each item ticked for this KOT.
2. With nothing ticked, the toast says `Tick at least one item to send on this KOT.`
3. On send, the app posts `{ orderChannelId: <channel hex>, tableId: <table hex or null>, roomId: <room hex or null>, kotNote, customerName, customerPhone, items: [ { menuItemId, menuItemName, quantity, price } ] }` with an `Idempotency-Key` header (the same key when the same items are retried). The server requires `tableId` for Dine In and `roomId` for Room Service (422 `Table is required for dine in orders` / `Room is required for room service orders`; ORD-D7, since 2026-12-09).
4. The server (one transaction):
   1. Checks the role (X-D1), the `Idempotency-Key` (ORD-D4), then the fields, the channel, the table / room and the items (the restaurant's and active — ORD-D1), the customer fields for Delivery (ORD-D3), and that the table / room has no running order (ORD-D4). Since 2026-12-04.
   2. Reads the tax %; null counts as 0.
   3. Locks the restaurant row and picks the next order number `<restaurantCode>/<n>` from today's latest order by `created_at` (lock since 2026-12-04 — ORD-D3).
   4. Creates the order: status 0, `tableId` / `roomId`, tax %, subtotal = Σ quantity × menu price, `createdBy` = the role, `createdByUserId`, and the customer fields when sent.
   5. Sets the table / room `status` to 2 (since 2026-11-16).
   6. Creates KOT `<n>` with the note.
   7. Creates one order line per item, with the menu's name and price and the tax amount = round(total × tax % / 100, 2).
5. It answers 201 `Order created successfully` with `{ orderId, orderNumber, kotId, kotNumber, subTotal }`.
6. The app removes the sent items from the cart (held items stay), shows the KOT card / modal, and the toast `KOT generated successfully!`. If items are held, the toast adds `<n> held item(s) still in the cart.`

## Alternative flows

- **Takeaway.** Same, with no table. In the tablet panel, `New Order` starts the next customer and the toast says `Order #<number> saved — collect it from Order History.` The first KOT's cart shows the customer block `Customer Information (Optional)` (`Enter customer name...` / `Enter phone number...`); it may stay empty (ORD-D3, since 2026-12-04).
- **Delivery.** The first KOT's cart shows the customer block as required: empty fields show `Customer name is required` / `Customer phone is required` and nothing is sent. A filled-in phone must have 10 digits (`Please enter a valid 10-digit phone number`), on Takeaway too.
- **Dine In, Room Service, or adding a KOT.** No customer block (ORD-D3).
- **No channel set.** The app sends `orderChannelId: ""` → 422 `The order channel id field is required.`
- **No network / timeout.** The toast says `No reply from the server. The KOT may already have reached the kitchen — check before sending it again.` The retry carries the same key and gets the first answer back (ORD-D4, since 2026-12-04).
- **Price 0, another restaurant's item, or an inactive item, through the API.** The price is ignored (the menu's is used); another restaurant's or an inactive item → 422 `Menu item not available` (ORD-D1, since 2026-12-04).
- **The same table ordered twice** (direct API, or a stale grid). 409 `This table already has a running order` with its `orderId` (ORD-D4, since 2026-12-04).

## Acceptance criteria

1. Given Dine In on Table 1 with `Paneer Tikka` × 2 ticked, when the KOT is sent, then the toast `KOT generated successfully!` shows and the KOT card shows the order number and KOT number. A new order exists with subtotal 500.00 and tax % 5.00.
2. Given (1), then the order's `tableId` is Table 1, Table 1 is `Ordered` in the grid, and tapping it opens this order (ORD-D2 fixed).
3. Given two items with one ticked, then only that one is sent, and the toast mentions 1 held item.
4. Given nothing ticked, then `Tick at least one item to send on this KOT.` shows and nothing is sent.
5. *(ORD-D3, fixed 2026-12-04)* Given Delivery with customer name `Ravi` and phone `9876543210`, then the order holds them; without them, the cart asks for them and the API answers 422.
6. *(ORD-D1)* Given the API is sent `price: 0` for `Paneer Tikka`, then the line costs 250.00 (the menu price).
7. *(ORD-D4)* Given the same request is sent twice with the same `Idempotency-Key`, then one order exists and both answers are the same.

## Platform notes

### POS API

- `OrderController::createOrder` validates with `CreateOrderRequest`, then calls `KotService::createOrderWithKot`.
- Unexpected errors give 500 `{ status: false, message: "Something went wrong", data: null }` (since 2026-12-04; before, with an `error` key holding the exception text).

### Data — MySQL

- Inserts into `orders`, `kots` and `order_items`; updates `tables.status` / `rooms.status`.
- `orders.grandTotal`, `taxAmount` and `roundOff` stay 0 until the bill is generated (BILL).

### POS app

- `cart.tsx` `submitKot` → `createNewOrder`. The cart keeps the returned hex `orderId`, so later KOTs go to 03.
- `getCustomerInfoRequirement(channelCode)` in `OrderForm.tsx` picks the customer block by channel code: `TAKEAWAY` optional, `DELIVERY` required, otherwise none (ORD-D3, since 2026-12-04; before, it compared the channel ID with `'0'`–`'2'` and never matched).
- `cart.tsx` passes the channel code only while the cart has no order yet (the first KOT), and sends the name and phone trimmed, empty as `null`. The tablet panel (`PanelOrderDetails.tsx`) uses the same rule.

### Super-admin panel

None.

### Integrations

None. KOT printing / sharing is device-side (PRN).

## Configuration

`restaurant_configs.taxPercent`, `restaurantCode`.

## Out of scope

- The kitchen receiving the KOT — KITCH.

## Open questions

- None open. Related decisions: ORD-D1 (fixed), ORD-D2 (fixed), ORD-D3 (fixed), ORD-D4 (fixed).
