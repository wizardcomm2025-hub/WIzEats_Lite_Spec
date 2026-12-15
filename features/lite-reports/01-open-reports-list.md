# 01 — Open the Reports list

## Summary

The owner opens **Reports** from the Analytics menu (phone) or the left rail (tablet). The page lists the 9 reports in four sections, each with a one-line description. Tapping a report opens it full screen on a phone, or on the right of the list on a tablet. Reports replaces the Dashboard.

## Prerequisites

- **Backend:** none for the list itself. Each report reads its endpoint ([api-contract.md](./api-contract.md)).
- **Data:** none.
- **Depends on:** [AUTH](../auth/README.md) (signed-in owner). The page template is in [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** drawer `Analytics` → `Reports` (phone), or the rail item `Reports` (tablet).
- **Preconditions:** signed in as the owner.

## Main flow

1. **Phone:** the owner opens the drawer (`☰`), expands `Analytics`, and sees `Reports` and `Order History`. The `Dashboard` entry no longer exists.
2. **Tablet:** the left rail shows `Orders` and `Reports`. `Reports` replaces `Dashboard`.
3. The Reports page shows four sections, `SALES`, `PAYMENTS AND CHANNELS`, `MENU` and `TAX AND DISCOUNTS`, with the rows of [ui-ux.md §2](./ui-ux.md#2-reports-list) in that order.
4. Each row shows the report name, its description and a chevron.
5. **Phone:** tapping a row opens the report full screen, and the back arrow returns to the list.
6. **Tablet:** tapping a row opens the report on the right. The row gets the `primary-soft` fill and a 3 px `primary` bar on its left. The report loads once: one request, never first on a different range. Until 2026-12-14 it opened on `Today`; **since 2026-12-15 (LRP-D21, fixed in the app):** it opens on the range the owner already chose. *Original text: "on `Today`: one request with its own range, never first with the previous report's range."*

## Alternative flows

- **Tablet, first open.** Which report is selected first is Decided 2026-12-09 (LRP-Q8): Sales Summary, as in the mock-up.
- **Waiter or chef.** Their menus have no Reports entry (LRP-D1). A direct API call is refused ([02](./02-pick-a-date-range.md)).
- **Pressed row.** The row fills `page-bg` while it is pressed.
- **Rotating a tablet to portrait.** The layout follows today's Order History breakpoint (list and detail on a tablet, a single screen on a phone).

## Acceptance criteria

1. Given the owner on a phone, when the drawer's `Analytics` is expanded, then it holds `Reports` and `Order History` only.
2. Given the owner on a tablet, then the rail has `Reports` and no `Dashboard`.
3. Given the Reports page, then it shows the 4 section labels and 9 rows with the names and descriptions of [ui-ux.md §2](./ui-ux.md#2-reports-list), in that order.
4. Given a phone, when `Tax Report` is tapped, then the Tax Report opens full screen. Back returns to the list.
5. Given a tablet, when `Tax Report` is tapped, then it opens on the right and its row is highlighted, while the list stays visible.
6. Given a waiter or chef, then no menu shows Reports.
7. **(LRP-D21, fixed in the app 2026-12-15)** Given a tablet with a report on `30 days`, when another report is tapped, then exactly one request is sent: the new report, on `30 days`. *(Until LRP-D21 the expected range was `Today`.)*

## Platform notes

### POS API

None for the list.

### Data — MySQL

None.

### POS app

This replaced the Dashboard screen (`src/app/main/analytics/analyticsScreen.tsx`, removed 2026-12-09) and the drawer and rail entries. Built in `reports/ReportsScreen.tsx` (the list; on a tablet, list and detail, with the report view keyed by its report so each choice starts fresh) and `reports/ReportDetailScreen.tsx` (phone). The tablet layout follows Order History's list-and-detail pattern. Texts are in [ui-ux.md §1–§2](./ui-ux.md#1-navigation).

### Super-admin panel

Not affected. The panel's reports are [ARP](../admin-restaurant-profile/README.md).

### Integrations

None.

## Configuration

None.

## Out of scope

- Order History ([HIST](../order-history/README.md)), which is unchanged.

## Open questions

- LRP-Q8 (the tablet's first selection). See the [README](./README.md#cross-cutting-open-questions).
