# 13 — Profile (restaurant details & settings)

**Screens:** Profile.

**Use cases:** RST-01, RST-02 · **Test cases:** [developer](../../Frontend-Test-Cases/13-Profile-Restaurant-Settings/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/13-Profile-Restaurant-Settings/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `ProfileScreen` | Drawer `Account` → `Profile` | Rail `Profile` | ✓ | — | — | RST |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [RST-01](../../features/restaurant-settings/01-view-restaurant-profile.md) | View the restaurant profile | O (any role on a phone) | Profile | Details, settings, zones and tables from one endpoint. | 10 | 12 |
| [RST-02](../../features/restaurant-settings/02-edit-profile-and-settings.md) | Edit profile and settings | O | Profile | Change fields and switches; `Save Changes`. | 22 | 28 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-RST-01 | Show the restaurant profile: name, address, contact, GSTIN, FSSAI, Tax Rate, UPI ID (`QR ID`). No logo or image upload in the app. | O (phone: any role reaching Profile, RST-D3) | In app | [RST-01](../../features/restaurant-settings/01-view-restaurant-profile.md) |
| FR-RST-02 | Edit and save the profile. `Save Changes` turns active only after a change. GSTIN is optional but must be valid when filled in. | O | In app; server checks *To fix* RST-D3 … D6 | [RST-02](../../features/restaurant-settings/02-edit-profile-and-settings.md) |
| FR-RST-03 | Business switches: Takeaway, Delivery and Room Service channels (Home tiles and the Hospitality menu follow them), KOT on/off and grouping, discount on/off. | O | In app (RST-D1 fixed) | [RST-02](../../features/restaurant-settings/02-edit-profile-and-settings.md) |
| FR-RST-04 | Tax configuration: one Tax Rate (%) for the restaurant, copied onto each **new** order. No per-item tax. The bill shows the tax as equal SGST and CGST rows at half the rate (FE-06). | O | In app. No range check in the app or the server (target `0–100`, RST); FE-Q8 | [Ordering and billing rules](../../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13) |
| FR-RST-05 | Service charge and invoice prefix: stored but unused. An app save leaves both out, so it keeps the service charge. | O | In app since 2026-12-03 (RST-D2 fixed) | [RST README](../../features/restaurant-settings/README.md#decisions) |
| FR-RST-06 | Currency and language: ₹ only, English only. | — | In app (fixed; no setting) | [project-overview.md](../../project-overview.md#resolved-platform-decisions) |
| FR-RST-08 | Bulk import / export of floors, menu and zones from Profile. | O | Not in app: the card is commented out (IMPEX-D1, accepted). API only | [IMPEX](../../features/import-export/) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Profile | Restaurant name | Required (spaces only count as empty) | toast `Restaurant name is required` | RST-02 | [RST ui-ux](../../features/restaurant-settings/ui-ux.md) |
| Profile | GSTIN | Optional; when filled in, 15-character GSTIN pattern (checked in capitals) | `Enter a valid 15-character GSTIN, e.g. 22AAAAA0000A1Z5` + toast `Please fix the highlighted fields` | — | RST-02 |
| Profile | Tax Rate (%) | **No check** | — | No type check today; target `numeric 0–100` | RST-02; gap C1 |
| Profile | Save Changes | Active only after a change | — | — | RST-02-T02 |

## 6. API calls

| Screen / trigger | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Signed in (start, return), Pending approval, Profile | `POST /api/restaurants/showDetails` | T | Start, every return to the app, `Check Approval Status`, opening Profile | any (exempt from the approval check, X-D2) | [RST](../../features/restaurant-settings/api-contract.md) |

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Profile — save | `POST /api/restaurants/updateDetails` | T | `Save Changes` | owner | RST |
| Profile — import / export card | `POST /api/data/import`, `POST /api/export/<zones \| menu \| floors>` | T | **Not called: the card is commented out (IMPEX-D1)** | owner | [IMPEX](../../features/import-export/api-contract.md) |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

- [FE-Q8](../../Frontend-Review/Open-Questions.md#fe-q8--price-and-tax-checks-in-the-app-m)
- [FE-Q10](../../Frontend-Review/Open-Questions.md#fe-q10--api-base-url-m)
