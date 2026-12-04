# 04 — App shell: role menus, connection banner & error handling: tester UI test cases

**Screens:** Phone drawer and header, tablet nav rail and order panel, connection banner, toasts and dialogs on every screen. · **Spec:** [04-App-Shell-Navigation-and-Errors](../../Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **25 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## FE-03 (new frontend use case)

Use case: [04-App-Shell-Navigation-and-Errors spec](../../Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-03-T01 | FE-03 | Role navigation (app shell) | AC1 — landing screen | Approved restaurant, PINs changed | OWN-A, WTR-A, CHF-A | Sign in as each user in turn (phone). | Owner and waiter land on Home (order channels). Chef lands on the KOT screen. | Critical |
| FE-03-T02 | FE-03 | Role navigation (app shell) | AC2 — owner drawer (phone) | Signed in as OWN-A, **Room Service on** in Profile | — | Open the drawer; tap `Setup`; tap `Analytics`. | Collapsed: `Home`, `Setup`, section `Account` (`Profile`, `User Management`, `Printer`), `Analytics`, Logout. `Setup` expanded: `Hospitality` (`Floor Management`, `Room Management`), `Dine-in` (`Zone Management`, `Table Management`), `Menu` (`Category Management`, `Item Management`), `Guide` (`How to Setup`). `Analytics` expanded: `Dashboard`, `Order History`. The header shows the restaurant name. | High |
| FE-03-T03 | FE-03 | Role navigation (app shell) | AC3 — Hospitality follows Room Service | Signed in as OWN-A | — | In Profile, switch Room Service off and save. Open the drawer → `Setup`. Switch it on again and reopen the drawer → `Setup`. | Off: no `Hospitality` section. On: `Hospitality` with `Floor Management` and `Room Management`. | Medium |
| FE-03-T04 | FE-03 | Role navigation (app shell) | AC4 — waiter drawer (phone) | Signed in as WTR-A | — | Open the drawer. | `Home`; section `Operations` with `Dashboard`, `Ready Orders`, `Order History`, `Printer`, `User Management`; and Logout. No setup, Profile, owner Dashboard or How to Setup. | High |
| FE-03-T05 | FE-03 | Role navigation (app shell) | AC5 — chef drawer (phone) | Signed in as CHF-A | — | Open the drawer. | Section `Kitchen` with `KOT` and `Dashboard`; and Logout. Nothing else. | High |
| FE-03-T06 | FE-03 | Role navigation (app shell) | AC6 — owner rail (tablet) | Tablet in landscape, signed in as OWN-A, Dine In channel active | — | Look at the left rail. | Main: `Home`, `Tables`, `Menu`, `Orders`, `Dashboard`, `Setup`. Bottom: `Printer`, `Profile`, `Logout`. `Setup` opens the settings list beside the screen. | High |
| FE-03-T07 | FE-03 | Role navigation (app shell) | AC7 — waiter rail (tablet) | Tablet, signed in as WTR-A | — | Look at the rail. | Main: `Home`, `Tables`, `Menu`, `Orders`, `Dashboard`, `Ready`. Bottom: `Printer`, `Users`, `Logout`. | High |
| FE-03-T08 | FE-03 | Role navigation (app shell) | AC8 — chef rail (tablet) | Tablet, signed in as CHF-A | — | Look at the rail. | Main: `KOT`, `Dashboard`. Bottom: `Users`, `Logout`. | High |
| FE-03-T09 | FE-03 | Role navigation (app shell) | AC9 — order panel on tablet | Tablet, signed in as WTR-A | `Paneer Tikka` | Tap `Tables`, pick a table, add an item. | The order panel (cart) stays on the right beside the menu. Bill Breakdown and Bill Payment open inside that panel, not full screen. | Medium |
| FE-03-T10 | FE-03 | Role navigation (app shell) | AC10 — layout switch | Tablet signed in as OWN-A | — | Rotate the tablet to portrait. Rotate back. | Portrait: phone layout (header menu button and drawer, no rail). Landscape: rail and panel again. | Medium |
| FE-03-T11 | FE-03 | Role navigation (app shell) | AC11 — switching user on one device | Signed in as OWN-A (phone) | WTR-A | Log out. Sign in as WTR-A. Open the drawer. | Only the waiter menu shows. Nothing from the owner session (screens, drawer items, cart) remains. | High |
| FE-03-T12 | FE-03 | Role navigation (app shell) | Alt — no Dine In channel | Tablet, OWN-A; Dine In channel inactive (developer) | — | Look at the rail. | No `Tables` item. The others stay. | Low |

## FE-02 (new frontend use case)

Use case: [04-App-Shell-Navigation-and-Errors spec](../../Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-02-T01 | FE-02 | Connection banner | AC1 — connection lost | Signed in as WTR-A on Home | — | Turn off Wi-Fi and mobile data. | A dark banner slides up near the bottom: Wi-Fi-off icon, `No Internet Connection`, and below it `Check your network and try again`. It stays while offline, on every screen you open. | High |
| FE-02-T02 | FE-02 | Connection banner | AC2 — connection back | As T01, offline banner showing | — | Turn Wi-Fi back on. | The banner changes to `Back Online` (Wi-Fi icon, no second line) and disappears after about 2.5 seconds. | Medium |
| FE-02-T03 | FE-02 | Connection banner | AC3 — start offline | Airplane mode on | — | Open the app. | `No Internet Connection` banner appears at once (over the `Unable to connect` screen, see FE-01-T04). | Medium |
| FE-02-T04 | FE-02 | Connection banner | AC4 — Wi-Fi without internet | Phone joined to a Wi-Fi network with no internet (e.g. a router with its uplink unplugged) | — | Wait a few seconds on Home. | `No Internet Connection` shows once the phone reports the internet unreachable. | Medium |
| FE-02-T05 | FE-02 | Connection banner | AC5 — the banner doesn't hide actions | Offline, on the cart with items (phone) | — | Look at the cart's bottom buttons and the footer. | The banner floats about 72 pt above the bottom safe area, over the content. **Blocked: FE-Q17** (whether it may cover the cart's action buttons is not specified). Note in Remarks which buttons it covers, if any. | Medium |
| FE-02-T06 | FE-02 | Connection banner | Alt — send while offline | Offline, cart with items | `Paneer Tikka` | Tap send KOT. | The banner stays. The cart shows its no-reply or failure message (see ORD-02-T08). The items stay in the cart. | High |
| FE-02-T07 | FE-02 | Connection banner | Alt — flapping network | Online on Home | — | Toggle Wi-Fi off and on three times quickly. | The banner follows the last state: offline shows `No Internet Connection`; online shows `Back Online` once and then hides. No banners pile up. | Low |

## FE-05 (new frontend use case)

Use case: [04-App-Shell-Navigation-and-Errors spec](../../Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-05-T01 | FE-05 | Error handling (cross-cutting) | AC1 — server message is shown as is | Signed in as OWN-A on Zone Management; a zone `Garden` exists | `Garden` | Add a zone named `garden`. | The server's message shows (target TBL-D2: `Zone name already exists.`). Nothing technical (no codes, no `Network Error`). | High |
| FE-05-T02 | FE-05 | Error handling (cross-cutting) | AC2 — server unreachable | Signed in as WTR-A. Developer stops the API, or the phone is on a Wi-Fi with no internet. | — | Open Order History. Pull to refresh. | The screen shows its own failure text or empty state, as in [HIST ui-ux](../../features/order-history/ui-ux.md). No raw error text. The banner shows if the phone is offline. | High |
| FE-05-T03 | FE-05 | Error handling (cross-cutting) | AC3 — slow server | Developer delays replies to 35 s | — | Send a KOT. | After about 30 s: `No reply from the server. The KOT may already have reached the kitchen — check before sending it again.` The items stay in the cart. | Critical |
| FE-05-T04 | FE-05 | Error handling (cross-cutting) | AC4 — resend after no reply | After T03, the server is back | — | Tap send again without changing the cart. | One KOT in the kitchen once ORD-D4 is fixed. Today two may arrive. **Fails until ORD-D4 is fixed** (same as ORD-02-T08). | Critical |
| FE-05-T05 | FE-05 | Error handling (cross-cutting) | AC5 — payment with no reply | On Bill Payment; developer drops the reply to the payment call | `CASH` | Take a cash payment. | `No reply from the server. The payment may already be recorded — the bill is being re-checked.` The app re-reads the bill and shows it paid or unpaid. No second payment is taken without the user tapping again. | Critical |
| FE-05-T06 | FE-05 | Error handling (cross-cutting) | AC6 — session ended by the server | Signed in as WTR-A. Developer deletes the token on the server. | — | Pull to refresh on any list. | Back on Login, phone step: `Your session has ended. Please log in again.` (as AUTH-06). | High |
