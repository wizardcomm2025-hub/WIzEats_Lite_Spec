# Super-admin restaurant profile — test cases

Rules: [conventions.md → Test cases](../../../conventions.md#test-cases-test-cases). Results go in `laravel-pos-api/api/specs/admin-restaurant-profile/test-results.md`, never here.

**Status: designed, not built (2026-12-08).** Every case fails until the feature is built. That is a feature-wide note instead of per-case `Fails until` tags ([README](../README.md)). Cases marked `Blocked: ARP-Qn` wait for that question's answer. Tester cases use a desktop browser at 1440 px. Developer cases send HTTP requests with a panel session cookie (and the CSRF token for POSTs).

## Fixtures

The ADM fixtures apply ([admin-panel/test-cases/README.md](../../admin-panel/test-cases/README.md#fixtures)): ADM-1, SESS, REST-MANY, ORDER-LIVE, ORDER-PAID, PAID-AT(x). Through them so do the AUTH, ONB, ORD and RPT fixtures (REST-A, REST-B, REST-P, REST-R, REST-OFF, OWN-A, WTR-A …). Additional:

| Fixture | State |
|---|---|
| REST-30 | 30 onboarded restaurants (REST-MANY plus 18 more) and REST-LEG (not onboarded) |
| ORDER-STALE | A REST-A Dine In order on a table, unpaid (`orderStatus` 0), with `created_at` moved by SQL to 2 days ago |
| ORDER-ZERO | A REST-A order paid today with `grandTotal` 0.00 (stored by SQL; BILL refuses it through the API) |
| ORDER-DISC | A REST-A order paid today with a 10 % discount, billed and paid through the API |
| ORDER-SPLIT | A REST-A order paid today with a CASH and a UPI leg |
| ORDER-DUP | Two REST-A paid orders with the same `orderNumber` on different IST days (by SQL) |
| ORDERS-30P | 30 REST-A orders paid today |
| CH-ALL | REST-A with counted orders today on Dine In, Takeaway, Delivery and Room Service |
| CH-OFF | CH-ALL, then Delivery switched off in Settings |
| ITEMS-60 | 60 different REST-A items sold today in paid orders |
| MENU-A | REST-A with categories C1 (4 items), C2 (2 items), C3 (0 items) |
| ZONES-A | REST-A with zone `Main Hall` (tables T1, T2, 4 seats each), zone `Balcony` (no tables), and a second zone named `Main Hall` |
| NAME-SYM | A restaurant named `The Wooddy Pizza!` |
| ITEM-FORMULA | A REST-A item named `=HYPERLINK("x")`, sold today in a paid order |
| SESS-B | A second signed-in super admin session (for the download log) |
| TOKEN-OWN-A | A Sanctum token of OWN-A (for the super-admin boundary) |

"Today" means the IST date.

## Coverage matrix

| Use case | Acceptance criterion / alternative flow | Tester IDs | Developer IDs |
|---|---|---|---|
| 01 | AC1 paging, onboarding filter | T01 | D01 |
| 01 | AC2 last-order sort | T02 | D02 |
| 01 | AC3 / AC4 counts and count filter | T03 | D03 |
| 01 | AC5 / AC6 server search, ID search | T04 | D04, D05 |
| 01 | AC7 / AC8 / AC9 row click, copy, short ID | T05, T06 | — |
| 01 | AC10 row numbers; AC11 no details row | T01, T05 | — |
| 01 | Alt: name sort, unknown query values, injection, guest | T07 | D06, D07, D08, D09 |
| 01 | AC12 – AC15 status switch and popup (ARP-D19) | T08, T09 | D10, D11, D12, D13 |
| 02 | AC1 default tab; AC9 / AC10 layout | T01, T08 | D01 |
| 02 | AC2 / AC3 header facts, `Not added` | T02, T03 | — |
| 02 | AC4 / AC5 At a glance | T04 | D02 |
| 02 | AC6 tab counts | T05 | — |
| 02 | AC7 pending banner | T06 | — |
| 02 | AC8 old URL redirects | T07 | D03 |
| 02 | Alt: unknown ID, guest, API token | — | D04, D05, D06 |
| 03 | AC1 / AC2 / AC3 range in the URL | T01, T02, T03 | D01, D02 |
| 03 | AC4 / AC5 paid only, same as owner | T04 | D03 |
| 03 | AC6 / AC7 channels | T05, T06 | — |
| 03 | AC8 turnover; AC12 number format | T07 | — |
| 03 | AC9 item-wise paging and search | T08 | D04 |
| 03 | AC10 / AC11 empty, pending; alt loading / error | T09, T10, T11 | — |
| 03 | Alt: bad range, unknown slug | — | D05, D06 |
| 03 | Restaurant dropdown (ARP-D14), day-wise date → Item-wise (ARP-D15), sign-in page (ARP-D16) | — | D07, D08, D09 |
| 03 | AC13 / AC14 / AC15 KOT, Zone/Table, Cash reports and the Cash box card (ARP-D17) | T12, T13, T14 | D10, D11 |
| 04 | AC1 / AC2 file name | T01, T02 | D01 |
| 04 | AC3 / AC4 formats | T03 | D02, D03 |
| 04 | AC5 / AC10 CSV content | — | D04, D05 |
| 04 | AC6 PDF header | T04 | — |
| 04 | AC7 request row and background file (ARP-D20) | T05 | D06, D10, D11, D12 |
| 04 | AC11 / AC12 own rows only, live progress (ARP-D20) | — | D13, D14, D18 |
| 04 | AC8 / AC9 empty, failure, retry | T06 | D07, D08, D15, D16, D17 |
| 04 | Alt: guest | — | D09 |
| 05 | AC1 / AC2 order, stale | T01, T02 | D01 |
| 05 | AC3 paid excluded | T03 | D02 |
| 05 | AC4 / AC5 summary and chips | T04, T05 | D03 |
| 05 | AC6 detail panel, view only | T06 | D04 |
| 05 | AC7 refresh; AC8 no filter; AC9 empty | T07, T08, T09 | D05 |
| 05 | Alt: other restaurant's order | — | D06 |
| 06 | AC1 / AC2 paid only, paging | T01, T02 | D01 |
| 06 | AC3 ₹0 bill tag | T03 | — |
| 06 | AC4 / AC5 duplicates, ID search | T04, T05 | D02 |
| 06 | AC6 / AC7 detail panel | T06, T07 | D03 |
| 06 | AC8 CSV | T08 | D04 |
| 06 | AC9 / AC10 range, Esc | T09 | — |
| 06 | Alt: Cancelled / All | T10 | D05 |
| 06 | Alt: other restaurant's order, injection | — | D06, D07 |
| 06 | CGST = SGST on an odd-paise tax (ARP-D13 fixed) | — | D08 |
| 07 | AC1 / AC2 menu counts, filter | T01, T02 | D01 |
| 07 | AC3 / AC4 tables by zone | T03, T04 | — |
| 07 | AC5 / AC6 users, owner pinned | T05, T06 | D02 |
| 07 | AC7 state kept after save; AC8 no filter | T07, T08 | — |
| 08 | AC1 / AC2 cards save only their fields | T01, T02 | D01, D02 |
| 08 | AC3 / AC4 GST / FSSAI checks | T03, T04 | D03, D04 |
| 08 | AC5 header updates | T05 | — |
| 08 | AC6 / AC7 turn-off confirmation | T06, T07 | — |
| 08 | AC8 / AC9 product line, no filter | T08 | — |
| 08 | Alt: over-posting, CSRF | — | D05, D06 |

## Developer endpoint checklist

| Endpoint | Auth | Account state | Restaurant isolation | Role | Super-admin boundary | Input validation | Business-rule bypass | Over-posting | Concurrency | Rate limit | Injection | Error hygiene |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `GET /admin` | 01-D08 | n/a: super admins have no restaurant state (ADM-D1) | n/a: sees all restaurants | n/a: no admin roles (ADM-D1) | 01-D09 | 01-D06 | n/a: read only | n/a: GET | n/a: read only | n/a: no limiter | 01-D07 | 01-D07 |
| `GET …/restaurants/{id}` and tabs | 02-D05 | n/a (ADM-D1) | 02-D04 (unknown ID) | n/a | 02-D06 | 02-D04 | n/a | n/a | n/a | n/a | n/a: no text input | 02-D04 |
| `GET …/reports/{report}` | 03-D01 (via 02-D05) | n/a | 03-D03 (figures of the URL's restaurant only) | n/a | 02-D06 | 03-D05, 03-D06 | n/a | n/a | n/a | n/a | 03-D04 | 03-D05 |
| `POST …/reports/{report}/download` (ARP-D20) | 04-D09 | n/a | 04-D01 | n/a | 04-D09 | 04-D03 | 04-D07 | n/a | 04-D06 (two sessions) | n/a | 04-D05 | 04-D08 |
| `GET /admin/downloads`, `GET /admin/downloads/{id}/file`, `POST /admin/downloads/{id}/retry` (ARP-D20) | 04-D18 | n/a | 04-D13 (own rows only) | n/a | 04-D18 | 04-D14 | 04-D14, 04-D15 | n/a | 04-D12 | n/a | n/a: no text input | 04-D15 |
| `GET …/orders/live` (HTML / JSON) | 05-D05 | n/a | 05-D02 | n/a | 05-D05 | n/a: `channel` only | n/a | n/a | n/a | n/a | n/a | 05-D05 |
| `GET …/orders/history` and `/download` | 06-D04 | n/a | 06-D06 | n/a | 06-D04 | 06-D05 | n/a | n/a | n/a | n/a | 06-D07 | 06-D07 |
| `GET …/orders/{orderId}` | 05-D04 | n/a | 05-D06, 06-D06 | n/a | 05-D04 | 05-D06 | n/a | n/a | n/a | n/a | n/a | 05-D06 |
| Old URLs (redirects) | 02-D05 | n/a | n/a | n/a | 02-D06 | 02-D03 | n/a | n/a | n/a | n/a | n/a | n/a |
| `POST /admin/user/update` (owner rule) | STAFF-04 cases | n/a | STAFF-04 cases | n/a | STAFF-04 cases | 07-D02 | 07-D02 | STAFF-04 cases | n/a | n/a | STAFF-04 cases | STAFF-04 cases |
| `POST /admin/restaurant/settings` (ARP-D24) | 08-D11 | n/a | 08-D09 | n/a | 08-D11 | 08-D08 | 08-D10 | 08-D09 | 08-D07 | n/a | 08-D08 | 08-D08 |
| `POST /admin/restaurant/update` (changed rules) | RST-03 cases | n/a | RST-03 cases | n/a | RST-03 cases | 08-D03, 08-D04 | n/a | 08-D05 | 08-D02 | n/a | RST-03 cases | RST-03 cases |
| `POST /admin/restaurant/config/update` (changed rules) | RST-03 cases | n/a | RST-03 cases | n/a | RST-03 cases | 08-D01 | n/a | 08-D05 | 08-D02 | n/a | n/a | RST-03 cases |
| `POST /admin/restaurants/{id}/status` (ARP-D19) | 01-D12 | n/a (ADM-D1) | 01-D10 (only the URL's restaurant) | n/a: no admin roles (ADM-D1) | 01-D12 | 01-D11 | 01-D13 | n/a: only `isActive` is read | n/a: last write wins | n/a: no limiter | n/a: boolean only | 01-D11 |

## How to run the developer cases

These are PHPUnit feature tests in `laravel-pos-api/api/tests/Feature/AdminRestaurantProfile/`: one class per use case, and one method per case ID (`test_ARP_03_D01`). Sign in with `$this->actingAs($admin, 'admin')`, or send `POST /admin/login` and keep the cookie. Check the database with assertions, using `HEX()` for IDs.
