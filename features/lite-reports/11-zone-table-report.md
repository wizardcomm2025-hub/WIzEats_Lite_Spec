# 11 — View the Zone/Table Wise Report

## Summary

Dine In sales by zone, each zone with its tables, so the owner can see which areas earn and which tables sit idle.

## Prerequisites

- **Backend:** `POST /api/reports/zone-table` ([api-contract.md](./api-contract.md#post-apireportszone-table)). Built 2026-12-11 (LRP-D19).
- **Data:** see [data-model.md](./data-model.md).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner (the super admin sees the same report in the panel, ARP-D17).
- **Preconditions:** signed in as the owner. App screen built 2026-12-14 (LRP-D19).

## Main flow

1. **Summary:** `Dine In revenue`, `Dine In orders`, `Avg order value`, `Avg time occupied` (always `null`: not recorded).
2. **Zones**, highest revenue first: `Tables`, `Orders`, `Revenue`, `% of Dine In revenue`, `Avg order value`, `Table turnover`; each with its `table_rows` (`Seats`, `Orders`, `Revenue`, `Avg order value`, `Table turnover`, `idle`).
3. **Total** row.
4. Table turnover = orders ÷ (tables × days in the range), 2 decimals.

## Alternative flows

- **Idle table:** an active table with no orders shows zeros, `avg_order_value` `null`, `idle` true.
- **Zone with no active tables:** left out, unless it has orders in the range.
- **Dine In order without a table:** under a `No table` zone.
- **No Dine In orders:** zeros and idle tables.

## Acceptance criteria

1. Given 2 paid Dine In orders at Main Hall 1 (₹1,050.00 together), then Main Hall shows 2 orders, ₹1,050.00, `100.00` % and turnover `1.00` (2 ÷ (2 tables × 1 day)).
2. Given Main Hall 2 has no orders, then its row is `idle` with `avg_order_value` `null`.
3. Given Balcony (1 table, no orders), then it is listed with zeros; the Total turnover is `0.67` (2 ÷ 3 tables).
4. Takeaway orders are never counted.

## Platform notes

- **POS API:** `ProfileReports::zoneTable`, shared with the panel (ARP-D17).
- **Data — MySQL:** `orders.tableId` → `tables.zoneId` → `zones`; zone and table names are today's names.
- **POS app:** CSV `zone_table_report`: one row per table, a `(zone total)` row per zone, and a `Total` row ([ui-ux.md §12a](./ui-ux.md#12a-kot-zonetable-and-cash-reports-lrp-d19)).
- **Super-admin panel:** `/admin/restaurants/<id>/reports/zone-table`, CSV `zone_table_report` with a subtotal per zone and a Total row.

## Out of scope

PDF files, and any change to an order, a KOT or a payment (view only).
