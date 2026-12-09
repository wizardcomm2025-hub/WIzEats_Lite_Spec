# 04 — App shell: role menus, connection banner & error handling

**Screens:** Phone drawer and header, tablet nav rail and order panel, connection banner, toasts and dialogs on every screen.

**Use cases:** FE-03, FE-02, FE-05 · **Test cases:** [developer](../../Frontend-Test-Cases/04-App-Shell-Navigation-and-Errors/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/04-App-Shell-Navigation-and-Errors/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

The shell is on every screen. The drawer (phone) and rail (tablet) of each role are listed in full in [FE-03](#fe-03--open-the-right-screens-for-the-role) below; the banner in [FE-02](#fe-02--show-the-connection-banner).

## 2. Use cases

- **FE-03**: specified in full below, in [FE-03](#fe-03--open-the-right-screens-for-the-role).

- **FE-02**: specified in full below, in [FE-02](#fe-02--show-the-connection-banner).

- **FE-05**: specified in full below, in [FE-05](#fe-05--show-server-and-network-errors).

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-10 | Show each role only its own screens: landing screen, phone drawer, tablet rail. An unknown role gets no menus. | all | **New (FE-03)**. The server doesn't enforce roles (X-D1 *To fix*) | [FE-03](../04-App-Shell-Navigation-and-Errors/README.md#fe-03--open-the-right-screens-for-the-role) |

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-NET-01 | Connection banner on every screen: `No Internet Connection` / `Back Online`. | all | **New (FE-02)** | [FE-02](../04-App-Shell-Navigation-and-Errors/README.md#fe-02--show-the-connection-banner) |
| FR-NET-02 | Consistent error display: show the server's message, never raw technical text; the no-reply warning on order and payment sends; failed calls logged centrally. | all | **New (FE-05)** | [FE-05](../04-App-Shell-Navigation-and-Errors/README.md#fe-05--show-server-and-network-errors) |
| FR-NET-03 | Taking orders while offline (queue and sync later) | — | Not in app (there is an app branch `offline_dev`: FE-Q14) | gap §4 |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Call | Where | Contract |
|---|---|---|
| Google Apps Script web app (failed-call log) | Every failed call, batched | [FE-05](../04-App-Shell-Navigation-and-Errors/README.md#fe-05--show-server-and-network-errors) |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Role-based screens are real security | 403 outside the role | X-D1 | Not fixed |

## 8. App-wide rules (all screens)

### Error handling rules (all screens)

| # | Situation | What the app does | Where |
|---|---|---|---|
| B1 | Success with `status: true` | Uses `data`. A toast or dialog where the spec says so. | each `ui-ux.md` |
| B2 | Business failure (4xx with `{ status: false, message }`) | Shows `message` as is (toast or inline). Nothing is treated as saved. | `getApiErrorMessage` |
| B3 | Validation failure (422) | Shows `message` (the first error). The `errors` object isn't shown. | same |
| B4 | HTTP 200 with `status: false` | The cart and table modules show `message` and treat the call as failed. **Other modules treat it as success** (FE-Q15). | `unwrapResponse` (cart, table only) |
| B5 | 500 | Shows `message` (e.g. `Something went wrong`), never the `error` field. | `getApiErrorMessage` |
| B6 | Reply that isn't JSON (proxy page) or has no `message` | Shows the screen's fallback text (e.g. `Failed to create order`, `Failed to fetch zones`). Raw axios text like `Network Error` is never shown. | thunks |
| B7 | No reply (timeout after 30 s, dropped connection) | Order / KOT: `No reply from the server. The KOT may already have reached the kitchen — check before sending it again.` Payment: `No reply from the server. The payment may already be recorded — the bill is being re-checked.`, then the order is re-read. Elsewhere: the fallback text. | `cart.thunks`, `useBillPayment` |
| B8 | 401 on a call outside `/auth/` | Ends the session once: cancel requests, clear storage, reset state, Login with `Your session has ended. Please log in again.` | AUTH-06 |
| B9 | 401 on an `/auth/` call | That call's own error (e.g. `Invalid PIN`, `Current PIN is incorrect`). The session stays. | AUTH-06 |
| B10 | 401 with code `SESSION_OUTDATED` (any URL) | Same as B8. The API never sends it today (FE-Q3). | `axiosInstance` |
| B11 | 403 `Restaurant context missing` | The calling screen's error. The session stays. | AUTH-06 |
| B12 | 403 account / restaurant states (X-D2) | `Your account is inactive.` / `Your restaurant is inactive.`: ends the session once, as B8, and Login shows that message in red. `Your restaurant is not approved.`: keeps the session and opens Pending approval. Matched by exact text on any URL. In app since 2026-12-02 (AUTH-D2). | AUTH-06 |
| B13 | 426, or code `APP_UPDATE_REQUIRED` | Update Required screen at once. The API never sends it today (FE-Q3). | FE-01 |
| B14 | 429 | Shows `Too Many Attempts.` | AUTH |
| B15 | Request made during logout | Cancelled before it's sent. Home ignores it; other screens are unspecified (FE-Q16). | `axiosInstance` |
| B16 | Device offline | Connection banner (FE-02). Requests fail as B7. Nothing is queued. | FE-02 |
| B17 | Every failed call | Logged to the error sheet (no request body, at most 30 a minute). | FE-05 |
| B18 | Printing fails | `Printer not reachable` (Wi-Fi) and the Android print screen. Titles `Share Failed` (bill) / `Print Failed` (KOT). | PRN-03 |

### Gaps (frontend)

| # | Gap | Effect | Proposed (needs approval) |
|---|---|---|---|
| C1 | Item price and Tax Rate aren't checked in the app (number, range) | The user learns only from the server's message (price), or not at all (tax: no server check yet) | Match the server rules in the form: price > 0 and ≤ 99 999 999.99; tax 0–100. FE-Q8 |
| C2 | ~~Room capacity `0` passes~~ | Closed 2026-12-03: ROOM-D3 fixed in the app (`Capacity must be at least 1`) | Same rule as tables: `Capacity must be at least 1` |
| C3 | Printer port not checked | Silent fallback to 9100, or prints that always fail (PRN-D2) | Already a PRN decision. No new rule here |
| C4 | `status: false` inside HTTP 200 is checked only in cart and table (B4) | A future server change could make a failed save look done | One rule for all modules. FE-Q15 |
| C5 | The version check fails open on a non-JSON reply | A captive portal or proxy skips a forced update | FE-Q2 / FE-Q3 |
| C6 | ~~No messages for the X-D2 403s yet~~ | Closed 2026-12-02: AUTH-D2 fixed in the app (B12) | AUTH-D2 (existing) |

Proposals here are **not** requirements until the open question is answered and the owning feature spec is updated.

### States every screen must handle

Each feature's `ui-ux.md` → *Feedback states* lists them per screen. The app-wide rules are in [04-App-Shell-Navigation-and-Errors.md#8-app-wide-rules-all-screens](../04-App-Shell-Navigation-and-Errors/README.md#8-app-wide-rules-all-screens):

| State | App-wide behaviour |
|---|---|
| Loading | Spinner on the button pressed, or a loader with text (e.g. `Loading KOTs...`). Other actions are disabled while a send is in progress. |
| Empty | `EmptyState` with a title and a hint (e.g. `No Orders Here` · `No orders in this section. Pull down to refresh.`) |
| Error | Toast or inline text with the server's message, else the screen's fallback |
| Offline | Connection banner (FE-02). Lists keep their last data. Sends fail with the screen's message (no queue) |
| Success | Toast, or a success dialog for payment |
| Session ended | Login with `Your session has ended. Please log in again.` |
| Outdated app | Update Required replaces everything (FE-01) |

### Client rules

| Rule | Requirement |
|---|---|
| Base URL | One base URL per build. Today `https://lite.whizeats.com/api` (the spec says `https://pos.wizardcomm.org/api`: FE-Q10). |
| Method | `POST` with a JSON body for everything except `GET /app-configuration`. Reads are `POST` too (platform decision). |
| Identity | `restaurantId` and `userId` are **never** taken from the body by the server. The app may still send them (e.g. `restaurants/updateDetails`), and the server must ignore them (over-posting cases). |
| Token | `Authorization: Bearer <AUTH_TOKEN>` on every call once signed in. Public calls work without it. |
| Version headers | `X-App-Version` and `X-App-Platform` on every call (FE-01). |
| Idempotency | `Idempotency-Key` on create order, add KOT, generate bill and create payment. The same key on an unchanged retry. The server ignores it today (ORD-D4, BILL-D3, *To fix*). |
| Timeout | 30 s. Then the no-reply handling (B7 above). |
| Responses | `{ status, message, data }`. PIN endpoints use `success` instead of `status` (X-D9); the app doesn't read either flag. |
| IDs | 32-character hex GUID strings, sent and kept as strings (never `Number(...)`). |

### Outside the API

| Call | Where | Contract |
|---|---|---|
| Google Apps Script web app (failed-call log) | Every failed call, batched | [FE-05](../04-App-Shell-Navigation-and-Errors/README.md#fe-05--show-server-and-network-errors) |
| Printer on the local network (TCP 9100), Sunmi / USB native modules | Printing | [PRN api-contract](../../features/printer/api-contract.md) |
| Play Store link | `Update Now` | FE-01 |
| WhatsApp / phone link | Pending approval `Contact Support` (hidden while `SUPPORT_PHONE` is empty) | ONB-02 |

## 9. Open questions

- [FE-Q6](../../Frontend-Review/Open-Questions.md#fe-q6--role-changed-while-signed-in-m)
- [FE-Q9](../../Frontend-Review/Open-Questions.md#fe-q9--failed-call-log-h-privacy)
- [FE-Q12](../../Frontend-Review/Open-Questions.md#fe-q12--unknown-role-m)
- [FE-Q14](../../Frontend-Review/Open-Questions.md#fe-q14--offline-ordering-m)
- [FE-Q15](../../Frontend-Review/Open-Questions.md#fe-q15--status-false-inside-http-200-l)
- [FE-Q16](../../Frontend-Review/Open-Questions.md#fe-q16--screens-during-logout-l)
- [FE-Q17](../../Frontend-Review/Open-Questions.md#fe-q17--connection-banner-position-l)

---

## FE-03 — Open the right screens for the role

### Summary

After sign-in, each role sees only its own part of the app. Owners get set-up, reports and ordering; waiters get ordering, pick-up and history; chefs get the kitchen. The phone shows these in a drawer; a landscape tablet shows a side rail and keeps the cart in a panel beside the menu. This keeps staff in their own work, but **it is not a security control**: the API doesn't check roles yet (X-D1), and the role comes from device storage.

### Prerequisites

- **Depends on:** [AUTH-02](../../features/auth/02-sign-in-with-pin.md) (role returned at sign-in), [project-overview.md → What each role may do](../../project-overview.md#what-each-role-may-do-decided-2026-11-13), X-D1 (server-side enforcement, *To fix*).

### Actors & preconditions

- **Actor:** owner, waiter or chef.
- **Trigger:** sign-in; app start with a stored session; opening the drawer or rail.
- **Preconditions:** signed in, restaurant approved, PIN changed.

### Main flow

1. The app reads the role from the stored user (`USER.role`, any letter case).
2. It opens the role's start screen: chef → Kitchen Orders; owner and waiter → Home.
3. **Phone:** the drawer shows the role's menu (below), the restaurant name at the top and Logout at the bottom.
4. **Tablet (landscape, ≥ 900 wide, short side ≥ 550):** the side rail shows the role's items. On Home, the table and room grids and the menu, the cart stays in a panel on the right, and Bill Breakdown and Bill Payment open inside it. Set-up screens show the settings list beside them.
5. Changing who is signed in rebuilds the menus from scratch.

**Phone drawer:**

| Role | Items, in order |
|---|---|
| Owner | `Home` · **`Setup`** (collapsed; tap to expand) → *Hospitality* (only when Room Service is on): `Floor Management`, `Room Management` · *Dine-in*: `Zone Management`, `Table Management` · *Menu*: `Category Management`, `Item Management` · *Guide*: `How to Setup` · **Account**: `Profile`, `User Management`, `Printer` · **`Analytics`** (collapsed; tap to expand) → `Reports`, `Order History` (`Reports` replaced `Dashboard` 2026-12-09, LRP) · Logout |
| Waiter | `Home` · **Operations**: `Dashboard`, `Ready Orders`, `Order History`, `Printer`, `User Management` · Logout |
| Chef | **Kitchen**: `KOT`, `Dashboard` · Logout |
| Unknown role | Logout only |

**Tablet rail:**

| Role | Main | Bottom |
|---|---|---|
| Owner | `Home`, `Tables` (if Dine In is active), `Menu`, `Orders`, `Reports` (was `Dashboard` until 2026-12-09), `Setup` | `Printer`, `Profile`, `Logout` |
| Waiter | `Home`, `Tables` (if Dine In is active), `Menu`, `Orders`, `Dashboard`, `Ready` | `Printer`, `Users`, `Logout` |
| Chef | `KOT`, `Dashboard` | `Users`, `Logout` |
| Unknown role | none | `Logout` |

### Alternative flows

- **Role not owner / waiter / chef** (e.g. `manager`, which `staff/create` accepts today). No destinations; lands on Home. FE-Q12.
- **Role changed on the server while signed in.** The menus stay as they were until sign-out. FE-Q6.
- **Role edited in device storage.** The menus follow it; only the server can refuse the actions (X-D1).
- **Portrait tablet or a small tablet.** The phone layout.
- **Dine In channel inactive.** No `Tables` rail item.

### Acceptance criteria

1. Given each role signs in, then the chef lands on Kitchen Orders and the owner and waiter on Home.
2. Given an owner on a phone with Room Service on, then the drawer shows exactly the owner list above, with `Setup` and `Analytics` collapsed until tapped.
3. Given an owner, when Room Service is switched off (or on), then the `Hospitality` section under `Setup` disappears (or appears).
4. Given a waiter on a phone, then the drawer shows exactly the waiter list.
5. Given a chef on a phone, then the drawer shows exactly the chef list.
6. Given an owner on a tablet, then the rail shows the owner items, and `Setup` opens the settings list.
7. Given a waiter on a tablet, then the rail shows the waiter items.
8. Given a chef on a tablet, then the rail shows the chef items.
9. Given a tablet on an ordering screen, then the cart stays in the right panel, and Bill Breakdown and Bill Payment open inside it.
10. Given a tablet, when it is turned to portrait, then the phone layout shows; turned back, the rail and panel return.
11. Given one user logs out and another signs in on the same device, then only the new role's menus show and nothing of the earlier session remains.

### Platform notes

#### POS API
No endpoint of its own. Role checks on every endpoint: **target X-D1** (403 `You do not have permission to perform this action`).

#### Data — MySQL
`users.role` (free text today; STAFF-D3).

#### POS app
`resolveRole` (`src/shared/utils/roles.ts`): anything other than owner / waiter / chef gives no menus. `DrawerContent.tsx` (phone), `NavRail.tsx`, `tabletRoutes.ts`, `useTabletLayout.ts` (tablet). `MainStack` is keyed by role and picks the start screen. **Screens aren't guarded by role**: only the menus are.

#### Super-admin panel
The panel can change a user's role (STAFF-04); the app picks it up only at the next sign-in.

#### Integrations
None.

### Configuration
Hard-coded: menus per role, tablet size limits. Data-driven: Room Service (Hospitality section), active channels (`Tables` item, Home tiles).

### Out of scope
Custom roles and permissions. Server-side enforcement is X-D1.

### Open questions
- FE-Q6, FE-Q12.

---

## FE-02 — Show the connection banner

### Summary

When the device loses its connection, a banner near the bottom of every screen tells staff `No Internet Connection` / `Check your network and try again`, so they know why sends fail. When the connection returns, the banner shows `Back Online` briefly and hides. The app doesn't queue orders while offline. The banner only informs.

### Prerequisites

- none (device only).

### Actors & preconditions

- **Actor:** system, for every user, on every screen including Login and the update screen.
- **Trigger:** a change in the device's network state.
- **Preconditions:** none.

### Main flow

1. The app watches the device's connection from launch.
2. When the device has no connection, or reports the internet unreachable, the banner slides up: Wi-Fi-off icon, `No Internet Connection`, `Check your network and try again`.
3. The banner stays while offline, whatever screen is open.
4. When the connection returns, the banner changes to `Back Online` (Wi-Fi icon, one line).
5. After about 2.5 seconds it slides away.

### Alternative flows

- **Offline at launch.** The banner appears at once (over `Unable to connect`, FE-01).
- **Online at launch.** No banner.
- **Connection drops again during `Back Online`.** The offline banner returns at once; the hide timer is cancelled.
- **Sending while offline.** The banner stays; the screen shows its own failure or no-reply message (FE-05). Nothing is queued.

### Acceptance criteria

1. Given the app is open, when the connection is lost, then the offline banner with both lines shows and stays on every screen until the connection returns.
2. Given the offline banner, when the connection returns, then `Back Online` shows for about 2.5 s and the banner hides.
3. Given no connection at launch, then the offline banner shows at once.
4. Given Wi-Fi without internet access, when the device reports the internet unreachable, then the offline banner shows.
5. The banner floats 72 pt above the bottom safe area. Whether it may cover action buttons is open (FE-Q17).

### Platform notes

#### POS API
Not touched.

#### Data — MySQL
Not touched.

#### POS app
`NetworkSnackbar` (`src/shared/components/`), mounted in `App.tsx` after `RootNavigator`, so it shows over every screen. Uses NetInfo `isConnected` and `isInternetReachable`.

#### Super-admin panel
Not touched.

#### Integrations
None.

### Configuration
Hard-coded: the texts and the 2.5 s display time.

### Out of scope
Offline ordering and sync (there is an app branch `offline_dev`; FE-Q14).

### Open questions
- FE-Q14, FE-Q17.

---

## FE-05 — Show server and network errors

### Summary

Whatever goes wrong with a request, staff see one clear message: the server's own text when it gave one, the screen's fallback text otherwise, and never technical text. For orders and payments, where a lost reply can mean the action happened, the app warns before a resend and reuses the same idempotency key so the server can refuse a duplicate. Every failure is also logged centrally for support.

### Prerequisites

- **Backend:** the response shapes in [project-overview.md → Response shapes](../../project-overview.md#response-shapes); `Idempotency-Key` support (ORD-D4, BILL-D3, *To fix*).
- **Depends on:** [AUTH-06](../../features/auth/06-resume-or-end-session.md) (401 handling).

### Actors & preconditions

- **Actor:** system, for every user.
- **Trigger:** any API call that fails or gets no reply.
- **Preconditions:** none.

### Main flow

1. The screen sends its request (30 s timeout).
2. On a reply with a `message` (4xx, 5xx), the screen shows that message as is.
3. On a reply without a usable message (non-JSON, empty), the screen shows its own fallback text.
4. On no reply, order and KOT sends show the KOT no-reply text, and payment shows the payment no-reply text and re-reads the order. Other screens show their fallback.
5. A resend of the unchanged order, KOT, bill or payment carries the same `Idempotency-Key`. A changed request or a success starts a new one.
6. The failure is queued for the error log sheet (at most 30 rows a minute, 50 queued, without request bodies).

### Alternative flows

- **401 outside `/auth/`.** The session ends once (AUTH-06).
- **429.** `Too Many Attempts.`
- **500 with an `error` field.** Only `message` shows.
- **HTTP 200 with `status: false`.** Cart and table modules show the message. Other modules treat it as success (FE-Q15).
- **During logout.** Requests are cancelled before they're sent (FE-Q16 for the screens' reaction).

### Acceptance criteria

1. Given the server refuses an action with a message, then that exact message shows and nothing is treated as saved.
2. Given the server can't be reached, then the screen shows its fallback or empty state, never `Network Error` or other raw text.
3. Given a KOT send gets no reply within 30 s, then `No reply from the server. The KOT may already have reached the kitchen — check before sending it again.` shows and the items stay in the cart.
4. Given (3), when the same unchanged KOT is sent again, then it carries the same `Idempotency-Key`, and (once ORD-D4 is fixed) the kitchen gets one KOT.
5. Given a payment gets no reply, then `No reply from the server. The payment may already be recorded — the bill is being re-checked.` shows and the bill is re-read.
6. Given the token is dead, when any list loads, then Login shows `Your session has ended. Please log in again.`

### Platform notes

#### POS API
Shapes as in [project-overview.md](../../project-overview.md#response-shapes). Exception text in `error`: X-D5 (*To fix*). Idempotency: ORD-D4 / BILL-D3 (*To fix*).

#### Data — MySQL
Not touched by the app's handling. Duplicates are the server's concern.

#### POS app
`apiResponse.ts` (`unwrapResponse`, `getApiErrorMessage`, `isNoResponseError`), `axiosInstance.ts` (401 / 426 / logout handling), `idempotency.ts`, `cart.thunks.ts`, `useBillPayment.ts`, `apiLog*.ts`.

#### Super-admin panel
Not touched.

#### Integrations
Google Apps Script web app that appends rows to an "ApiErrors" sheet: time, restaurant ID, role, device, app version (`package.json`), status, method, path, message, server `detail`. The shared secret is compiled into the app (FE-Q9).

### Configuration
Hard-coded: timeout, messages, log limits, log URL.

### Out of scope
Retrying automatically; offline queues.

### Open questions
- FE-Q9, FE-Q15, FE-Q16.
