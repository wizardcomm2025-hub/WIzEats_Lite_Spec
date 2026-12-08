# 07 — View the Item-wise and Category-wise Sales reports — tester cases

Use case: [07-items-and-categories.md](../07-items-and-categories.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-07-T01 | AC1–AC3 | DAY-A | Open Item-wise on `Today`. | 1 Paneer Tikka · Starters · 5 · ₹1,250.00 · 66.49 %; 2 Masala Dosa · Mains · 3 · ₹600.00 · 31.91 %; 3 Lassi · Drinks · 1 · ₹30.00 · 1.60 %. Revenues add up to Gross sales ₹1,880.00. |
| LRP-07-T02 | AC4 | ITEMS-25 | Scroll to the end; tap `Load More`. | Blocked: LRP-Q8 (proposed: 20 rows, then 5 more). |
| LRP-07-T03 | AC5, AC6 | DAY-A | Open Category-wise; tap Starters. | Starters 1 · 5 · ₹1,250.00, Mains 1 · 3 · ₹600.00, Drinks 1 · 1 · ₹30.00, Total 3 · 9 · ₹1,880.00. Starters expands to Paneer Tikka 5 · ₹1,250.00, the chevron rotates. |
| LRP-07-T04 | AC7 | ITEM-MOVED | Category-wise for yesterday. | Blocked: LRP-Q3 (under Starters if the category is saved on the line; under Mains otherwise). |
