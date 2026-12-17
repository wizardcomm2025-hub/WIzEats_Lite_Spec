# WhizEats Lite reports — test cases

Rules: [conventions.md → Test cases](../../../conventions.md#test-cases-test-cases). Results go in `laravel-pos-api/api/specs/lite-reports/test-results.md`, never here.

**Status: API built 2026-12-08; app built 2026-12-09 (`POS_APP` commit `25d6a1e`).**

- **Since 2026-12-08 the API is built:** the developer cases are automated in `laravel-pos-api/api/tests/Feature/LiteReports/LiteReportsTest.php` and pass (results in `laravel-pos-api/api/specs/lite-reports/test-results.md`). Cases marked Blocked behave as the open question's proposal.
- **The tester cases can be run** (app built 2026-12-09). 09-D01 and 09-D02 are app unit tests; `__tests__/liteReports.test.tsx` has the CSV tests (quoting, plain numbers, `=HYPERLINK`). Cases that check an accepted difference from the design cite it (LRP-D14 to LRP-D18).
- No case is blocked now: LRP-Q1–Q4 and Q7–Q9 were decided on 2026-12-09. LRP-Q5 (80 mm print) and LRP-Q6 (where files are made) are open, to be addressed later, and no case depends on them.
- Tester cases run on an Android phone and a tablet with the owner signed in.
- Developer cases send HTTP requests with a Sanctum token. Endpoints are as proposed in [api-contract.md](../api-contract.md) (LRP-Q6).

## Fixtures

The AUTH, ORD, BILL and RPT fixtures apply ([RPT](../../reports/test-cases/README.md#fixtures)): OWN-A, WTR-A, CHEF-A, REST-A (4 tables), REST-B, and ORDER-LIVE.

Additional fixtures:

| Fixture | State |
|---|---|
| PAID-D1 | REST-A Dine In order today on Table 1: Paneer Tikka × 4 @ 250 (`subTotal` 1000.00), no discount, tax 5 % (`taxAmount` 50.00), `roundOff` 0.00, `grandTotal` 1050.00. Paid CASH 1050 |
| PAID-T1 | REST-A Takeaway order today: Masala Dosa × 2 @ 200 (`subTotal` 400.00), 10 % discount (`discountAmount` 40.00), tax 5 % (18.00), `roundOff` 0.00, `grandTotal` 378.00. Paid UPI 378 |
| PAID-SPLIT | REST-A Dine In order today on Table 2: Paneer Tikka × 1 (250), Masala Dosa × 1 (200), Lassi × 1 (30) (`subTotal` 480.00), no discount, tax 5 % (24.00), `roundOff` −4.00, `grandTotal` 500.00. Paid CASH 300 + UPI 200 |
| DAY-A | PAID-D1 + PAID-T1 + PAID-SPLIT + ORDER-LIVE. Categories: Paneer Tikka → Starters, Masala Dosa → Mains, Lassi → Drinks |
| DAY-B | A REST-B paid order today (isolation) |
| CH-ALL | REST-A with all four channels enabled and one counted order today on each of Dine In, Takeaway, Delivery and Room Service |
| CH-OFF | CH-ALL, then Delivery switched off in settings |
| RATES-2 | REST-A: one order paid 2 days ago at 0 % tax (`taxAmount` 0), then the rate changed to 5 % and DAY-A today |
| ITEMS-25 | 25 different REST-A items sold today in paid orders |
| DISC-25 | 25 REST-A paid orders today with a discount |
| ITEM-MOVED | Paneer Tikka sold yesterday while in Starters, then moved to Mains |
| ITEM-LINK | A REST-A item named `=HYPERLINK("x")`, sold today in a paid order |
| ITEM-COMMA | RPT's item `Tikka, Paneer`, sold today in a paid order |
| SHORT-PAID | A REST-A order with `orderStatus` 2 and `grandTotal` 500.00 but one CASH payment of 450 (stored by SQL; the API refuses it since BILL-D1) |
| LATE-NIGHT | A REST-A order created at 23:50 IST yesterday and paid at 00:10 IST today (times set by SQL) |
| NO-DINEIN | A restaurant whose only counted orders today are Takeaway |

**Expected DAY-A figures for `Today`:**

- **Orders:** 3. **Gross sales:** ₹1,880.00. **Discount:** ₹40.00. **Taxable value:** ₹1,840.00.
- **Tax:** CGST ₹46.00, SGST ₹46.00, GST ₹92.00. **Rounding:** −₹4.00.
- **Revenue:** Total Revenue ₹1,928.00, Avg Order Value ₹642.67.
- **Payments:** Cash ₹1,350.00, UPI ₹578.00, 1 split order.
- **Turnover:** 2 Dine In orders with a table ÷ 4 tables = 0.5x.

"Today" means the IST date. Dates below assume today is 8 Dec 2026 (a Tuesday). Adjust them to the test day.

## Coverage matrix

| Use case | Acceptance criterion / alternative flow | Tester IDs | Developer IDs |
|---|---|---|---|
| 01 | AC1 / AC2 navigation | T01, T02 | — |
| 01 | AC3 list | T03 | — |
| 01 | AC4 / AC5 phone and tablet open | T04, T05 | — |
| 01 | AC6 roles; alt tablet first selection | T06, T07 | D01 |
| 01 | AC7 tablet: one request per report choice (regression) | T08 | — |
| 02 | AC1 / AC2 chips, default | T01 | D01 |
| 02 | AC3 / AC4 presets, Custom one day | T02, T03 | D02 |
| 02 | AC5 paid only | T04 | D03 |
| 02 | AC6 empty | T05 | D04 |
| 02 | AC7 offline / error | T06 | D05 |
| 02 | AC8 number format | T07 | — |
| 02 | AC10–AC13 shared range across reports (LRP-D21, fixed in the app 2026-12-15) | T08–T11 | — |
| 02 | AC14 / AC15 tappable items show a cue (LRP-D22: T12 partly passes, T13 fails until the chart hints are decided and built) | T12, T13 | — |
| 02 | AC9 roles; auth; account state; isolation; input; injection | — | D06, D07, D08, D09, D10 |
| 02 | Alt: payment time vs created_at; business day | — | D11, D12 |
| 03 | AC1–AC5 figures | T01, T02, T03 | D01 |
| 03 | AC6 links; AC7 one day | T04, T05 | — |
| 03 | AC8 all channels | T06 | D02 |
| 03 | AC11 four KPI cards, five figures (LRP-D28, fixed in the app 2026-12-17) | T09 | — |
| 03 | Alt: no Dine In; short-paid | T07 | D03, D04 |
| 03 | AC9 / AC10 Items Sold and Cash box; no `cash_box` | T08 | D05 |
| 04 | AC1 / AC2 toggle availability | T01, T02 | D01 |
| 04 | AC3 one day | T03 | D02 |
| 04 | AC4 week edges | T04 | D03 |
| 04 | AC5 / AC8 table sums, revenue | T05 | D04 |
| 04 | AC6 / AC7 tooltips | T06 | — |
| 04 | Alt: invalid group | — | D05 |
| 05 | AC1–AC3 payment mode | T01, T02 | D01, D02 |
| 05 | AC4 channel table | T03 | D03 |
| 05 | AC5 / AC6 all channels, switched off | T04 | D04 |
| 05 | AC7 donut colours | T05 | — |
| 06 | AC1 / AC2 day-wise, zero days | T01, T02 | D01 |
| 06 | AC3 phone cards | T03 | — |
| 06 | AC9 / AC10 tappable date opens Item-wise on that day, phone and tablet (LRP-D23, to fix); also 07 AC8 | T06, T07 | — |
| 06 | AC4–AC7 tax | T04, T05 | D02, D03 |
| 06 | AC8 odd paise | — | D04 |
| 07 | AC1–AC3 item-wise | T01 | D01 |
| 07 | AC4 paging | T02 | D02 |
| 07 | AC5 / AC6 categories | T03 | D03 |
| 07 | AC7 moved item; alt no category | T04 | D04, D05 |
| 08 | AC1 / AC2 cards and list | T01 | D01 |
| 08 | AC3 paging | T02 | D02 |
| 08 | AC4 detail | T03 | — |
| 08 | AC5 no discounts | T04 | D03 |
| 10 | AC1–AC4 KOT list, paging, no status | T01–T04 | D01–D05 |
| 10 | AC6 / AC7 channel filter (LRP-D25, to fix) | T06 | D06, D07 |
| 11 | AC1–AC4 zones, idle tables, turnover | T01–T03 | D01–D03 |
| 12 | AC1–AC4 cash totals, check, split, one source | T01–T04 | D01–D04 |
| 09 | AC1 / AC2 file name | T01 | — |
| 09 | AC3 / AC4 formats | T02 | — |
| 09 | AC5 / AC7 PDF | T03 | — |
| 09 | AC6 CSV | T04 | D01 |
| 09 | AC8 toasts; AC9 empty | T05, T06 | — |
| 09 | AC11 Sales Summary sheet; AC12 request; AC13 PDF | T02, T08, T12 | D03 |
| 09 | AC14 fallback; AC15–AC17 My Downloads | T09–T12 | D04–D08 |
| 09 | AC18 `My Downloads` grouped by day (LRP-D26, to fix) | T13 | — |
| 09 | AC19 `Download as` sheet: `✕`, no `Cancel`, side by side (LRP-D27, fixed in the app 2026-12-17) | T14 | — |
| 09 | AC10 formula-safe; alt comma | T07 | D02 |

## Developer endpoint checklist

The nine proposed endpoints share one request rule, so the shared categories are tested once through `sales-summary` and `tax` in 02. Each report's own D-cases cover its figures.

| Endpoint | Auth | Account state | Restaurant isolation | Role | Input validation | Business-rule bypass | Over-posting | Concurrency | Rate limit | Injection | Error hygiene |
|---|---|---|---|---|---|---|---|---|---|---|---|
| All nine `POST /api/reports/<report>` | 02-D06 | 02-D07 | 02-D08 | 02-D06 | 02-D09 | 02-D03 (live orders not counted) | 02-D10 (a `restaurantId` in the body is ignored) | n/a: read only | n/a: no limiter (as RPT) | 02-D10 | 02-D05 |
| `sales-trend` (`group`) | via 02 | via 02 | via 02 | via 02 | 04-D05 | n/a | n/a | n/a | n/a | 04-D05 | via 02 |
| `item-wise-sales`, `discount` (`page`, `all`) | via 02 | via 02 | 07-D01, 08-D01 | via 02 | 07-D02 | n/a | n/a | n/a | n/a | n/a | via 02 |

## How to run the developer cases

These are PHPUnit feature tests in `laravel-pos-api/api/tests/Feature/LiteReports/`: one class per use case, and one method per case ID (`test_LRP_03_D01`). Use `Sanctum::actingAs()` with OWN-A, and set dates with `Carbon::setTestNow()` in IST. Fixtures paid through the API use BILL's endpoints. SHORT-PAID and LATE-NIGHT are set by SQL.
