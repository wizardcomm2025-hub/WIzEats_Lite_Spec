# Public QR ordering — data model

Sources:

- `db_script/pos_stage.sql` (re-checked 2026-11-24: unchanged)
- `app/Services/Public/PublicService.php`, `app/Http/Controllers/Public/PublicController.php`, `app/Services/Order/KotService.php` (`forActor()`, since 2026-12-07)

Since 2026-12-07 (PUB-D1) the public flow reuses ORD's order code: `KotService::forActor(<restaurant>, 'customer', null, public)` acts for the requested restaurant as `createdBy` `customer` with no user (`createdByUserId` NULL). The staff flow is unchanged. The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

## Menu reads (use case 01)

| Table | Filter | Columns returned |
|---|---|---|
| `restaurants` | `restaurantId` = `hex2bin(id)`, `isApproved` 1, `status` 1 (else 404) | `restaurantName` |
| `restaurant_configs` | the restaurant | `taxPercent` → `restaurantConfig` |
| `order_channels` | the restaurant, `isActive` 1, `isDelete` 0 | `channelCode`, joined with `,` → `orderChannel` |
| `menu_items` ⋈ `item_categories` | the restaurant; item and category `isActive` 1 and `isDelete` 0 | `menuItemId`, `categoryId` (hex), `name`, `description`, `price`, `isVeg`, `imageUrl`, `itemCategoryName`, `itemCategoryDescription` |

## Create writes (use case 02)

One transaction, under the restaurant-row lock ORD uses for numbering.

| Table | Written |
|---|---|
| `orders` | new GUID; `orderNumber` `<restaurantCode>/<n>` as ORD; `orderChannelId` from `channelCode`; `tableId` / `roomId` (hex → binary); `orderStatus` 0; `taxPercent` from the config; `subTotal` from menu prices; `createdBy` `customer`, `createdByUserId` NULL; `customerName`, `customerPhone`, `customerAddress` |
| `kots` | new GUID; the restaurant's next numeric `kotNumber` as ORD; `kotNote`; `createdBy` `customer` |
| `order_items` | new GUIDs; the menu's name and price; tax at the order's % |
| `tables` / `rooms` | `status` 2 for the order's table / room |

## Add writes (use case 03)

| Step | Behaviour |
|---|---|
| Lookup | `hex2bin(orderId)`, the restaurant, `createdBy` `customer`, `FOR UPDATE`; not found → 404; billed / paid → 409 |
| KOT and lines | as ORD 03 (menu lines, the next KOT number under the lock) |
| Totals | `subTotal` raised by the new lines |

Every failure rolls the transaction back, so nothing is written.
