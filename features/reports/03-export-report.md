# 03 — Export the report

> **Replaced 2026-12-09.** The app no longer has the Dashboard: it was replaced by the Lite reports ([LRP](../lite-reports/README.md), `POS_APP` commit `25d6a1e`). This use case is kept as history; its tests can no longer be run in the app.

## Summary

`Export Report (CSV)` saves two files to the device's Downloads folder: today's items sold, and today's orders. Since 2026-11-18/19 the orders file is written too. Since 2026-12-07 the items file counts fully paid orders only (RPT-D1) and totals have no thousands comma (RPT-D3, server). Since 2026-12-09 both files are fully quoted (RFC 4180) and formula-safe (RPT-D3, app).

## Prerequisites

- **Backend:** `POST /api/reports/get-all-items`, `POST /api/reports/get-all-orders` — [api-contract.md](./api-contract.md#post-apireportsget-all-items)
- **Data:** `order_items`, `orders`, `order_channels`, `payments`
- **Device:** storage permission on Android below 10

## Actors & preconditions

- **Actor:** owner. The API refuses waiters and chefs (since 2026-12-07, RPT-D3 / X-D1).
- **Preconditions:** Dashboard open.

## Main flow

1. The owner taps `Export Report (CSV)` (at the bottom of the Dashboard). On Android 9 or lower the app asks for storage permission first.
2. The app posts `{}` to both endpoints, so both use today: both today's IST date (`get-all-items` since 2026-12-07 — RPT-D2).
3. `get-all-items`: the lines of the day's fully paid orders (since 2026-12-07, RPT-D1), grouped by item name — `menuItemName`, `quantity`, `total`, `last_created`, newest first.
4. `get-all-orders`: the day's orders with channel name, table / room (hex), `grandTotal` (plain, e.g. `1050.00`, since 2026-12-07), `paymentStatus` (`Paid` / `Unpaid`), `created_at` in IST.
5. The app writes `reports_<timestamp>.csv` (header `"Item Name","Quantity","Total"`, rows like `"Paneer Tikka","2","500.00"`) and `orders_<timestamp>.csv` (header `"Order ID","Channel","Grand Total","Payment Status","Created At"`; `"Table ID"` and `"Room ID"` follow `"Channel"` only when some row has them), then shows `Files saved to Downloads folder`. Every field is in double quotes with inner quotes doubled (RFC 4180), and a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe, so a spreadsheet shows it as text (RPT-D3, since 2026-12-09).

## Alternative flows

- **Nothing today.** Both lists empty: toast `No data available`.
- **Storage permission refused.** Toast `Storage permission denied`.
- **Write fails.** Still `Files saved to Downloads folder` (each save's failure is ignored); an exception before that gives `Export failed!`.
- **Item name with a comma, quote or leading `=`.** `Tikka, Paneer` stays in one cell; `=1+1` is written as `"'=1+1"` and shows as text (RPT-D3, since 2026-12-09). A total of ₹1,000 or more no longer shifts columns (plain `grandTotal` since 2026-12-07).
- **API with dates.** `startDate` / `endDate` (dates; end ≥ start) choose the range.

## Acceptance criteria

1. Given today one running order and ORDER-PAID (`Paneer Tikka` × 2 each), when exported, then `reports_<ts>.csv` holds the row `Paneer Tikka`, `2`, `500.00` — the running order not counted (RPT-D1, fixed 2026-12-07); quoted: `"Item Name","Quantity","Total"` and `"Paneer Tikka","2","500.00"` (RPT-D3, fixed 2026-12-09).
2. Given no orders today, then the toast `No data available` and no file.
3. Given today's ORDER-PAID, when exported, then `orders_<ts>.csv` has one row with its hex order ID, `Takeaway`, `525.00`, `Paid` and today's IST time.
4. Given a paid order of ₹1,050 today, then its `orders_` row keeps 5 columns with `"1050.00"` in `Grand Total` (since 2026-12-07; quoted since 2026-12-09 — RPT-D3).

## Platform notes

### POS API

`ReportController::getAllItems` / `getAllOrders` (`ReportOrderRequest`) → `ReportService`.

### Data — MySQL

Read only.

### POS app

`analyticsScreen.handleReportExport`, `reportItemsCsv` / `reportOrdersCsv` in `analytics/csv.ts` (quoted, formula-safe — since 2026-12-09), `react-native-blob-util` (Downloads, MediaStore on Android). Since 2026-12-09 the quoting rule (`csvCell`, `toCsv`) is in `reports/reports.csv.ts` (LRP, `POS_APP` commit `25d6a1e`); the Dashboard and this export were removed from the app.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- PDF or emailed reports — not offered.

## Open questions

- None open. Related decisions: RPT-D1, RPT-D2 (fixed 2026-12-07), RPT-D3 (fixed).
