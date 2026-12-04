# Delivery board — data model

Sources:

- `db_script/pos_stage.sql` (`orders`, `order_items`, `kots`, `order_channels`; re-checked 2026-11-24: unchanged)
- `app/Services/Order/OrderService.php` (`getOrdersList`), `app/Services/Order/KotService.php` (`updateOrderKOTStatus`)

## Columns the board reads

| Table | Columns |
|---|---|
| `orders` | `orderId`, `orderNumber`, `restaurantId`, `orderChannelId`, (the old `orderChannel` column is no longer used since 2026-12-04 — DLV-D1; the channel is checked through `order_channels.channelCode`), `customerName`, `customerPhone`, `customerAddress`, `grandTotal`, `created_at` |
| `order_items` | `kotId`, `menuItemName`, `quantity` |
| `kots` | `status` (as `kotStatus`), `kotNumber` |
| `order_channels` | `channelCode = 'DELIVERY'` of the path channel, the caller's restaurant, not deleted |

## List query

Since 2026-12-04: the path channel is first checked to be the restaurant's `DELIVERY` channel (else 404). Then `orders` ⋈ `order_items` ⟕ `kots`, where restaurant = caller's, `orderChannelId` = path, `kots.status != 3`, ordered by `orders.created_at` DESC. Grouped by `orderId`; each order takes `kotId`, `kotStatus`, `kotNumber` from its first line; `items` = all its lines (status 3 lines excluded). IDs are returned as hex.

Before 2026-12-04 the query also filtered on `orders.orderChannel = 'DELIVERY'` (the column doesn't exist, so it always failed) and sorted by the random `orderId`.

## Status update (DLV-D2)

| Step | Since 2026-12-04 | Before |
|---|---|---|
| Lookup | by the hex path (dashes allowed), joined to an `order_items` row of the restaurant whose order is on the `DELIVERY` channel; locked `FOR UPDATE` in a transaction | `SELECT * FROM kots WHERE kotId = <int> LIMIT 1` — binary IDs compared as numbers |
| Update | `status`, `updated_at` of that KOT, after the allowed-change check | `UPDATE kots SET status = ?, updated_at = now WHERE kotId = <int>` — failed in strict mode when IDs didn't read as numbers |

No other column (`chefId`, stage times, `isPickedUp`) is touched.

## WhatsApp (DLV-D3)

Since 2026-12-04 `App\Services\Delivery\DeliveryNotifier` sends to `orders.customerPhone` of the KOT's order, exactly as stored (skipped and logged when empty; a send failure is only logged). It is also called when a fully paid Delivery-channel order's KOTs are completed by BILL's payment. Before, the text went to a number fixed in `KotService::sendKOTStatusWhatsAppMessage`. `WHATSAPP_API_URL` / `WHATSAPP_ACCESS_TOKEN` are read with `env()`, so with a cached config every send fails (logged) — noted, not changed.
