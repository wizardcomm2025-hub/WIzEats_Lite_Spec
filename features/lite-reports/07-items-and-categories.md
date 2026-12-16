# 07 — View the Item-wise and Category-wise Sales reports

## Summary

The **Item-wise Sales Report** lists every item sold in the period, best sellers first, a page at a time. The **Category-wise Sales Report** groups the same figures by menu category, and each category expands to show its items. Item revenue is before the order-level discount, so the totals match Gross sales (LRP-D8). Both download as CSV.

## Prerequisites

- **Backend:** `POST /api/reports/item-wise-sales` and `POST /api/reports/category-wise-sales` (proposed, [api-contract.md](./api-contract.md#post-apireportsitem-wise-sales)).
- **Data:** the counted orders' `order_items`, `menu_items.categoryId` and `item_categories` ([data-model.md](./data-model.md#items-and-categories)).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the report's row, or `View report ›` on Top Selling. *To fix (LRP-D23, asked 2026-12-16):* or a tap on a day's date in the Day-wise report (an expanded card on a phone, the `Date` cell on a tablet) ([06](./06-day-wise-and-tax.md)).
- **Preconditions:** signed in as the owner.

## Main flow

**Item-wise Sales Report:**

1. **Columns:** `Rank | Item | Category | Qty sold | Revenue | % of revenue`.
2. Ranked by quantity sold, ties broken by revenue.
3. % of revenue = the item's revenue ÷ the range's item revenue (= Gross sales).
4. Items with no sales are not listed.
5. Long lists load a page at a time with `Load More`, as in Order History.

**Category-wise Sales Report:**

6. **Columns:** `Category | Items sold | Qty sold | Revenue | % of revenue`. Items sold = the number of different items that sold at least once. *Built (LRP-D16, accepted):* a list of expandable two-line rows instead: the category and its revenue, then `<n> items sold · <n> qty sold · <x>% of revenue`.
7. Sorted by revenue, highest first, with a `Total` row.
8. Tapping a category expands its items (`Item | Qty sold | Revenue`), sorted by quantity. The chevron rotates 90° in 200 ms.

## Alternative flows

- **An item moved to another category after it was sold (ITEM-MOVED).** It counts under its current category, so its past sales move with it (LRP-Q3, decided 2026-12-09: remains as it is; saving the category on each order line is not built).
- **An item deleted, or with no category.** The API returns the category as `null` (`categoryId` and `name`), with the name saved on the line (`menuItemName`). *Proposed:* the app shows it as `Uncategorised`.
- **The same item sold under two names** (renamed between orders). Lines are grouped by `menuItemId` (lines without one, by name), and the alphabetically last of the saved names is shown (as built 2026-12-08, shared with the panel).
- **Opened from a Day-wise date (LRP-D23, to fix).** The report covers that one day. Everything else is as above. What the chips show, and whether the shared range changes, are open (LRP-Q14).
- **Fewer items than a page.** No `Load More`.
- **Empty range.** The empty state.
- **Orders paid short (data before 2026-12-04).** Their lines count, so item revenue still adds up to Gross sales (LRP-Q2, decided 2026-12-09).

## Acceptance criteria

Fixture DAY-A, range `Today`:

1. Item-wise:
   - 1 Paneer Tikka (Starters): 5, ₹1,250.00, 66.49 %;
   - 2 Masala Dosa (Mains): 3, ₹600.00, 31.91 %;
   - 3 Lassi (Drinks): 1, ₹30.00, 1.60 %.
2. Given any range, then the item revenues add up to the Sales Summary's Gross sales.
3. Given two items with the same quantity, then the one with more revenue ranks first.
4. Given ITEMS-25 (25 items sold today), then 20 rows show with `Load More`, and tapping it shows the other 5 (page size 20, LRP-Q8 decided 2026-12-09).
5. Category-wise: Starters (1 item, 5, ₹1,250.00), Mains (1, 3, ₹600.00), Drinks (1, 1, ₹30.00), Total (3, 9, ₹1,880.00).
6. Given a tap on Starters, then its item list shows Paneer Tikka 5, ₹1,250.00.
7. Given ITEM-MOVED, then the item counts under its current category, Mains (LRP-Q3, decided 2026-12-09).
8. **(LRP-D23, to fix)** Given the owner opens Item-wise by tapping a day's date in Day-wise, then the report shows only that day's items and the range line reads that day; see [06](./06-day-wise-and-tax.md) AC9 and AC10.

## Platform notes

### POS API

Two proposed endpoints ([api-contract.md](./api-contract.md#post-apireportsitem-wise-sales)). They replace `top-selling-items` and `get-all-items`.

### Data — MySQL

Read only ([data-model.md](./data-model.md#items-and-categories)).

### POS app

Texts are in [ui-ux.md §11](./ui-ux.md#11-item-wise-and-category-wise-sales-reports).

### Super-admin panel

The panel shows the same reports, with an item search that is an admin difference (ARP).

### Integrations

CSV: [09](./09-download-a-report.md). The Category-wise CSV has one row per category plus Total. Item detail is in the Item-wise CSV.

## Configuration

None.

## Out of scope

- Stock and inventory figures.

## Open questions

- LRP-Q2, LRP-Q3, LRP-Q8 and LRP-Q14. See the [README](./README.md#cross-cutting-open-questions).
