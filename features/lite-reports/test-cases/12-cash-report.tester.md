# 12 — Cash Report — tester cases

Use case: [12-cash-report.md](../12-cash-report.md). Run in the super-admin panel (Reports tab) with the KZC-DAY data of the developer file; the app screen is not built yet.

| ID | Covers | Steps | Expected |
|---|---|---|---|
| LRP-12-T01 | AC1, AC2 | Reports → `Cash Report`, `Today` | Four cards (₹1,425.00, ₹175.00, ₹1,250.00, 3); a green line `Net cash matches Cash in Payment Mode Report`; no `Cash by day` (one day) |
| LRP-12-T02 | AC3 | Pick `7 days` | `Cash by day` appears with a Total row |
| LRP-12-T03 | AC3 | Cash payments list | A/3 has a `Split` tag and a cash part below its bill total; clicking a bill number opens the order detail |
| LRP-12-T04 | AC4 | Sales Summary | A `Cash box` card after Revenue Breakdown with the same three figures and a `Cash Report ›` link |
