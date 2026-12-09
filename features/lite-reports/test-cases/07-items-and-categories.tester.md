# 07 — View the Item-wise and Category-wise Sales reports — tester cases

Use case: [07-items-and-categories.md](../07-items-and-categories.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-07-T01 | AC1–AC3 | DAY-A | Open Item-wise on `Today`. | 1 Paneer Tikka · Starters · 5 · ₹1,250.00 · 66.49 %; 2 Masala Dosa · Mains · 3 · ₹600.00 · 31.91 %; 3 Lassi · Drinks · 1 · ₹30.00 · 1.60 %. Revenues add up to Gross sales ₹1,880.00. |
| LRP-07-T02 | AC4 | ITEMS-25 | Scroll to the end; tap `Load More`. | Decided 2026-12-09 (LRP-Q8): 20 rows, then 5 more. |
| LRP-07-T03 | AC5, AC6 (accepted LRP-D16) | DAY-A | Open Category-wise; tap Starters. | Two-line rows: Starters ₹1,250.00 `1 item sold · 5 qty sold · 66.49% of revenue`; Mains ₹600.00 `1 item sold · 3 qty sold · 31.91% of revenue`; Drinks ₹30.00 `1 item sold · 1 qty sold · 1.60% of revenue`; Total ₹1,880.00 `3 items sold · 9 qty sold`. Starters expands to Paneer Tikka 5 · ₹1,250.00, the chevron rotates. |
| LRP-07-T04 | AC7 | ITEM-MOVED | Category-wise for yesterday. | Paneer Tikka is under Mains, its current category (LRP-Q3, decided 2026-12-09). |
