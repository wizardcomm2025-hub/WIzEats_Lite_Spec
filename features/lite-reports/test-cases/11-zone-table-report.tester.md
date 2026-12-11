# 11 — Zone/Table Wise Report — tester cases

Use case: [11-zone-table-report.md](../11-zone-table-report.md). Run in the super-admin panel (Reports tab) with the KZC-DAY data of the developer file; the app screen is not built yet.

| ID | Covers | Steps | Expected |
|---|---|---|---|
| LRP-11-T01 | AC1–AC3 | Reports → `Zone/Table Wise Report`, `Today` | Main Hall (first zone open) with 2 orders and ₹1,050.00; Balcony closed with zeros; the idle table greyed and tagged `idle`; Total row |
| LRP-11-T02 | AC1 | Click Balcony | Its tables show; clicking again hides them |
| LRP-11-T03 | AC1 | `Download CSV` | One row per table, a `(zone total)` row per zone, and `Total` |
