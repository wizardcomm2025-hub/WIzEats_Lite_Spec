# 06 — View the Day-wise Sales and Tax reports

## Summary

The **Day-wise Sales Report** has one row per day of the range, for reconciling sales, tax and collections, including days with no orders. The **Tax Report** shows the GST collected, split equally into CGST and SGST, at the rate each order was billed at. It has summary cards, a by-rate block when there is more than one rate, and a by-day table. Day-wise downloads as CSV. Tax downloads as PDF or CSV, for the restaurant's accountant.

## Prerequisites

- **Backend:** `POST /api/reports/day-wise-sales` and `POST /api/reports/tax` (proposed, [api-contract.md](./api-contract.md#post-apireportsday-wise-sales)).
- **Data:** the saved order values `subTotal`, `discountAmount`, `taxPercent`, `taxAmount` and `roundOff`, and the payment legs ([data-model.md](./data-model.md#bill-terms)).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the report's row, or `View report ›` on the Sales Summary's Tax and Discount card.
- **Preconditions:** signed in as the owner.

## Main flow

**Day-wise Sales Report:**

1. **Columns:** `Date | Orders | Gross sales | Discount | Taxable value | CGST | SGST | Rounding | Total Revenue | Cash | UPI`, one row per IST day of the range, oldest first, then a `Total` row.
2. **Days with no orders** are listed with zeros, so the number of rows equals the number of days.
3. **Phone:** one card per day shows Date, Orders and Total Revenue. Tapping it expands the rest. **Tablet:** the full table, with the first column sticky when it scrolls sideways.

**Tax Report:**

4. **Summary cards:** `Taxable value`, `CGST`, `SGST` and `Total GST`.
5. **By tax rate:** shown only when the range has more than one `taxPercent`. Columns: `Rate | Orders | Taxable value | CGST (half the rate) | SGST (half the rate) | Total GST`.
6. **By day** (`Tax by day`): `Date | Orders | Taxable value | CGST | SGST | Total GST`, plus a `Total` row.
7. **0 % orders** count in Orders and Taxable value, with zero tax.

## Alternative flows

- **A rate changed in setup during the range (RATES-2).** Each order keeps its saved rate. The by-rate block shows both rates.
- **An odd number of paise.** The document says each is half, which doesn't divide ₹0.05 evenly. *Rule (changed 2026-12-10, same as the admin panel — ARP-D13):* the GST of the group (the whole range, a day or a rate) is added up first; then CGST = SGST = round(GST ÷ 2, 2) (₹0.05 → ₹0.03 and ₹0.03). The two are always equal, so together they can be a paisa more than Total GST, which stays the exact sum. *Since 2026-12-11 new bills save an even-paise GST (BILL-D5), so for them the halves add up exactly; the gap remains only for older orders.* *Before (2026-12-08 to 2026-12-10):* SGST = GST − CGST (₹0.03 and ₹0.02).
- **Total Revenue = Taxable value + GST ± Rounding for every day,** because Total Revenue is the bill total (LRP-D4). Cash + UPI can be lower for orders paid short, from data stored before 2026-12-04.
- **Tax by day for days with no orders.** The document doesn't say. *Assumed:* listed with zeros, as in Day-wise.
- **Empty range.** The empty state.

## Acceptance criteria

Fixture DAY-A, range `Today`:

1. Day-wise: one row for today: 3 orders, gross ₹1,880.00, discount ₹40.00, taxable ₹1,840.00, CGST ₹46.00, SGST ₹46.00, rounding −₹4.00, Total Revenue ₹1,928.00, Cash ₹1,350.00, UPI ₹578.00. The Total row is the same.
2. Given `7 days` with orders on today only, then Day-wise has 7 rows, 6 of them with zeros.
3. Given a phone, then each day is a card showing Date, Orders and Total Revenue, and a tap expands the other columns.
4. Tax summary: `Taxable value ₹1,840.00`, `CGST ₹46.00`, `SGST ₹46.00`, `Total GST ₹92.00`. No `By tax rate` block (one rate, 5 %).
5. Given RATES-2 (one order at 0 % and others at 5 % in the range), then `By tax rate` shows a `0%` row (CGST and SGST ₹0.00) and a `5%` row, with the CGST and SGST headings `2.5%`.
6. Given RATES-2, then the 0 % order counts in Orders and Taxable value.
7. Given any range, then the By day Total row equals the summary cards.
8. Given any day, then CGST + SGST = Total GST to the paisa.

## Platform notes

### POS API

Two proposed endpoints ([api-contract.md](./api-contract.md#post-apireportsday-wise-sales)).

### Data — MySQL

Read only. `orders.taxPercent` is the rate the order was billed at. BILL works out the totals on the server since 2026-12-04 (BILL-D1).

### POS app

The expandable row and the data table are shared components ([ui-ux.md §14](./ui-ux.md#14-components)). Texts are in [ui-ux.md §9–§10](./ui-ux.md#9-day-wise-sales-report).

### Super-admin panel

The panel shows the same reports.

### Integrations

PDF and CSV: [09](./09-download-a-report.md).

## Configuration

The tax rate in restaurant settings affects new orders only (LRP-D12).

## Out of scope

- The HSN summary.
- Item-level tax rates. The report uses the order's rate.

## Open questions

- LRP-Q2 and LRP-Q4. See the [README](./README.md#cross-cutting-open-questions).
