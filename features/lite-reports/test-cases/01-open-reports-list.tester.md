# 01 — Open the Reports list — tester cases

Use case: [01-open-reports-list.md](../01-open-reports-list.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-01-T01 | AC1 | Phone | Open the drawer, expand `Analytics`. | `Reports` and `Order History`; no `Dashboard`. |
| LRP-01-T02 | AC2 | Tablet | Look at the left rail. | `Orders` and `Reports`; no `Dashboard`. |
| LRP-01-T03 | AC3 | Phone | Open `Reports`. | Sections `SALES`, `PAYMENTS AND CHANNELS`, `MENU`, `TAX AND DISCOUNTS` with the 9 rows, names and descriptions of ui-ux §2, in order, each with a chevron. |
| LRP-01-T04 | AC4 | Phone | Tap `Tax Report`, then back. | The Tax Report opens full screen; back returns to the list. |
| LRP-01-T05 | AC5 | Tablet | Tap `Tax Report`. | It opens on the right; the list stays; the row has the soft orange fill and a bar on its left. |
| LRP-01-T06 | AC6 | Sign in as WTR-A, then as CHEF-A | Look through every menu. | No `Reports` entry. |
| LRP-01-T07 | Alt: first selection | Tablet | Open `Reports`. | Decided 2026-12-09 (LRP-Q8): Sales Summary is selected and shown. |
| LRP-01-T08 | AC7 (regression); **Fails until LRP-D21 is fixed** | Tablet; DAY-A; the app's requests visible (API log or a proxy) | Open `Order Channel Report`, tap `30 days`. Then tap `Tax Report`. | Exactly one request after the tap: `POST /api/reports/tax` with the 30-day range (today and the 29 days before); none with `Today` first. The Tax Report shows `30 days` active. *(Until LRP-D21 the expected range was `Today`.)* |
