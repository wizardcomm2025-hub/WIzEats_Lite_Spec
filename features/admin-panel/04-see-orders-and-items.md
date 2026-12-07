# 04 — See orders and items

## Summary

From a restaurant's sidebar, `Order History` lists the period's orders and `Item History` the period's sales per item name. Item History can be sorted by quantity or amount. Since 2026-12-07 both follow the header's period in IST, 25 rows a page, and Item History counts paid orders only (ADM-D2 fixed).

## Prerequisites

- **Backend:** `GET /admin/orders/{restaurantId}?filter=&page=`, `GET /admin/items/{restaurantId}?filter=&page=&sort_by=&sort_order=`; see [api-contract.md](./api-contract.md#restaurant-pages)

## Actors & preconditions

- **Actor:** a signed-in super admin.

## Main flow

1. **Order History:** the page title stays `Dashboard Overview` (ADM-D3). The table has these columns, always in English:
   - `Order No.`: `orders.orderNumber` (e.g. `CODE-A/12`);
   - `Order ID`: upper-case hex;
   - `Channel`: the channel name;
   - `Total Amount`: `₹ <grandTotal>`, as stored, e.g. `₹ 525.00`;
   - `Payment Status`: `Paid` (green) or `Unpaid` (red);
   - `Date & Time`: `d M Y, h:i A`, IST.

   Every order (paid or not) of the header's period (IST days), newest first, 25 a page.
2. **Item History:** columns `SL No`, `Item Name`, `Quantity`, `Amount` with sort arrows. One row per item name, with summed quantity and `₹ <sum>`. Lines of paid orders in the period, sorted by quantity, highest first (`⬇️` on `Quantity`), 25 a page.
3. Clicking the arrow next to `Quantity` or `Amount` sorts by it. The arrow then shows ⬆️ or ⬇️, and the next click reverses it. The first click sorts ascending when the current order is descending (the default).

## Alternative flows

- **`?sort_order=` other than `asc` / `desc`** (any case allowed): back to the previous page with `The selected sort order is invalid.` shown above the table (Laravel's validation response; `Accept: application/json` → 422) (ADM-D2).
- **`?sort_by=menuItemName`:** sorts by name; there is no link for it in the UI. An unknown `sort_by`: the same, with `The selected sort by is invalid.`
- **Header period dropdown:** filters this page (`?filter=`; Item History keeps its sort) (ADM-D2).
- **Orders made 00:00–05:29 IST today:** listed under `Today`.
- **More than 25 rows:** `Showing 1 to 25 of <n> results` and pages. `?page=abc` → page 1; past the last page → an empty table with the footer.
- **Two different items with the same name:** one row (ADM-D2).
- **Unknown restaurant ID:** empty tables (ADM-D3).

## Acceptance criteria

1. Given ORDER-LIVE and ORDER-PAID today, then Order History lists both, newest first:
   - ORDER-PAID: `Takeaway`, `₹ 525.00`, `Paid`;
   - ORDER-LIVE: `Unpaid`;
   - each with its `Order No.` and an IST time.
2. Given those orders, then Item History shows one row: `Paneer Tikka`, `2`, `₹ 500.00` (paid lines only).
3. Given ITEM-1 × 1 and ITEM-2 × 3 today, when `Quantity` is clicked, then `Paneer Tikka` comes first (ascending) with ⬆️, and a second click puts `Chicken 65` first with ⬇️.
4. Given ORDER-OLD (yesterday), then it appears on neither page under `Today`; under `Yesterday` it appears on Order History.
5. Given 30 orders today, then Order History shows 25 and a second page with 5.

## Platform notes

### Super-admin panel

`AdminController::orderhistory`, `itemhistory` (`orderBy($column, $sortOrder)`); `admin/order-history.blade.php`, `admin/item-history.blade.php`.

### Data — MySQL

Read only.

### POS app, POS API

None.

## Configuration

None.

## Out of scope

- Order details, bills, refunds.

## Open questions

- None open. Related decisions: ADM-D2, ADM-D3.
