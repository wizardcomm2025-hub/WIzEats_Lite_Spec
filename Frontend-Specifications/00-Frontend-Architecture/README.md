# 01 — Frontend architecture

What the POS app is built from and how its parts fit together, for developers and testers who need to know where behaviour lives. This is a description of **today's app**, not a design proposal.

> **Verified against:** `POS_APP`, branch `kot`, v1.0.7 (`versionName`), commit `191faee` (2026-12-02). The app's own guide is `POS_APP/CLAUDE.md`. Where this file and the code disagree, the code shows today's behaviour, and the feature specs say whether that behaviour is the target.

## 1. Technology

| Concern | Choice |
|---|---|
| Framework | React Native 0.82, React 19, TypeScript 5.9. Android is the main target; iOS builds exist (see FE-Q4). |
| State | Redux Toolkit: 18 slices registered in `src/store/index.ts`, async work in `createAsyncThunk`. User role and name also live in a React context (`UserContext`), read from device storage. |
| Navigation | React Navigation 7, native stack. Phone: header, drawer and footer. Tablet: side rail, workspace and order panel. |
| Styling | NativeWind 4 (Tailwind classes). Colours come only from `src/theme/palette.js`. |
| Forms | react-hook-form (`Controller` + `rules`). |
| HTTP | axios, one instance (`src/shared/utils/services/axiosInstance.ts`). |
| Device storage | AsyncStorage. |
| Other libraries | NetInfo (connection banner), react-native-chart-kit and react-native-svg (Reports), react-native-qrcode-svg (UPI QR), react-native-html-to-pdf + native print modules (receipts and KOTs), react-native-share (share sheet), react-native-blob-util (report files to Downloads), document picker (import, disabled), image picker + resizer (item images). |
| Native modules (Android) | `AppInfo` (installed version), `WifiPrinter`, `SunmiPrinter`, `UsbPrinter`, `PdfPrint`, `CustomerDisplay` |
| Languages | English only. All texts are in the code; there is no translation library (decided 2026-11-13). Amounts in ₹. |

## 2. Source layout

```
POS_APP/src/
├── app/
│   ├── App.tsx                    ← Provider + RootNavigator + NetworkSnackbar
│   ├── splash/                    ← splash screen
│   ├── auth/                      ← Login (phone, PIN), Change PIN, Force Update; auth slice/thunks/api
│   ├── on-boarding/restaurant/    ← restaurant registration form; restaurant slice (record + cache)
│   ├── on-boarding/pending/       ← Pending / Rejected approval screen
│   ├── Navigation-stack/          ← AuthStack, MainStack (role-keyed)
│   ├── Layout/                    ← MainLayout (phone) and tablet shell (NavRail, OrderPanel, SetupSidebar)
│   └── main/<module>/             ← one folder per module: <m>.api.ts, <m>.thunks.ts, <m>.slice.ts, screen, components/, hooks/
├── models/                        ← shared TypeScript types
├── shared/components/             ← Toast, Loader, BottomSheetModal, ConfirmDialog, EmptyState, Drawer, NetworkSnackbar …
├── shared/hooks/                  ← typed Redux hooks, usePolling, useLiveRefresh, useActionLock, useTabletLayout …
├── shared/utils/                  ← constants (API paths), roles, currency, printer settings, print, customer display, services/
├── store/                         ← store, RootNavigator (rootReducer.tsx), appInitializer
└── theme/                         ← palette
```

Modules under `src/app/main/`, and the feature spec that owns each:

| Folder | Screen(s) | Feature |
|---|---|---|
| `home` | Home (order channels) | [ORD](../../features/orders/) |
| `Order` | Dine In table grid | [ORD](../../features/orders/), [TBL](../../features/tables/) |
| `roomOrder` | Room Service room grid | [ORD](../../features/orders/), [ROOM](../../features/rooms/) |
| `menuOrderFlow` | Ordering menu (categories, items, search) | [ORD](../../features/orders/), [MENU](../../features/menu/) |
| `cart` | Cart, KOT sheet / banner, customer block, receipt and KOT print/share | [ORD](../../features/orders/), [BILL](../../features/billing/), [PRN](../../features/printer/) |
| `billBreakdown` | Bill Breakdown (discount) | [BILL](../../features/billing/) |
| `billPayment` | Bill Payment (cash, UPI, split; customer display) | [BILL](../../features/billing/) |
| `KOT` | Kitchen KOT screen (stages) | [KITCH](../../features/kitchen/) |
| `waiterDashboard` | Waiter / Chef Dashboard, Ready Orders | [WAIT](../../features/waiter/), [KITCH](../../features/kitchen/) |
| `delivery` | Delivery board | [DLV](../../features/delivery/) |
| `orderHistory` | Order History (Live, History) | [HIST](../../features/order-history/) |
| `reports` | Reports: 9 Lite reports, PDF and CSV downloads (replaced `analytics`, the Owner Dashboard, 2026-12-09) | [LRP](../../features/lite-reports/) |
| `zone`, `table` | Zone Management, Table Management | [TBL](../../features/tables/) |
| `floor`, `room` | Floor Management, Room Management | [ROOM](../../features/rooms/) |
| `menuCategory`, `menuItem` | Category Management, Item Management | [MENU](../../features/menu/) |
| `profile` | Profile (restaurant details, settings, tax; import card disabled) | [RST](../../features/restaurant-settings/), [IMPEX](../../features/import-export/) |
| `userManagement` | User Management | [STAFF](../../features/staff/) |
| `printer` | Printer settings | [PRN](../../features/printer/) |
| `setupGuide` | How to Setup | [FE-04](../19-How-to-Setup/README.md#fe-04--read-the-how-to-setup-guide) |

## 3. Start-up and the top-level switch

`RootNavigator` (`src/store/rootReducer.tsx`) decides what the whole app shows. In order:

| # | Condition | Shows | Spec |
|---|---|---|---|
| 1 | The version check says outdated, or the **first** check failed | Force Update screen (`Update Required` / `Unable to connect`) | [FE-01](../01-App-Start-and-Version-Check/README.md#fe-01--check-the-app-version-at-start-and-on-return) |
| 2 | Session restore still running, or version check running | Splash | [AUTH-06](../../features/auth/06-resume-or-end-session.md) |
| 3 | Not signed in | Auth stack (Login, registration) | [AUTH](../../features/auth/), [ONB-01](../../features/onboarding/01-register-restaurant.md) |
| 4 | Signed in, restaurant not approved | Pending-approval / Rejected screen | [ONB-02](../../features/onboarding/02-wait-for-approval.md) |
| 5 | Approved, `mustChangePin` | Change PIN only | [AUTH-04](../../features/auth/04-change-pin.md) |
| 6 | Approved, PIN changed | Main stack (by role) | [FE-03](../04-App-Shell-Navigation-and-Errors/README.md#fe-03--open-the-right-screens-for-the-role) |

Start-up sequence (`appInitializer.ts`):

1. Start the version check (`GET /app-configuration`). It runs alongside the next steps.
2. Read `USER` from storage. If there is a user, load the cached restaurant record for that restaurant only; otherwise clear the cache.
3. Wait 2 seconds (fixed delay, listed as tech debt in `POS_APP/CLAUDE.md`).
4. Restore the session flags from `USER` (or none). Show the cached restaurant record at once.
5. While signed in with onboarding done, fetch the restaurant record and re-read approval (`restaurants/showDetails`) now and **every time the app returns to the foreground**. The version check also re-runs on every return to the foreground.

## 4. Layouts: phone and tablet

| Layout | When | Shell |
|---|---|---|
| Phone | Anything that is not "tablet" (all portrait screens) | `MainLayout`: header (menu button, restaurant name), screen, footer; drawer menu |
| Tablet | Landscape **and** short side ≥ 550 **and** width ≥ 900 (`useTabletLayout`) | Left nav rail; workspace; on POS screens (Home, Dine In grid, Room grid, Menu) a right **order panel** with the cart; Cart, Bill Breakdown and Bill Payment open **inside** the panel; setup screens get the settings list beside them |

Rotating a tablet switches between the two at once. Some tablet screens are kept mounted when you leave them (Home, Menu, Dine In grid, Room grid, Order History, Reports), so returning to them is instant. Menus by role: [FE-03](../04-App-Shell-Navigation-and-Errors/README.md#fe-03--open-the-right-screens-for-the-role).

## 5. Talking to the API

| Rule | Detail |
|---|---|
| Base URL | `https://lite.whizeats.com/api` in the code. `project-overview.md` says `https://pos.wizardcomm.org/api` (FE-Q10). |
| Method | Every app call is `POST`, except `GET /app-configuration`. |
| Headers | `Content-Type: application/json`, `X-App-Version` (installed `versionName`), `X-App-Platform` (`android` / `ios`), `Authorization: Bearer <token>` when a token is stored. Order, KOT, bill and payment calls add `Idempotency-Key`. |
| Timeout | 30 s per request. |
| Replies | The client returns the JSON body. Screens read `data` and show `message` on failure. |
| 401 | On any call outside `/auth/` (or any call with code `SESSION_OUTDATED`): sign out on the device, clear storage, reset all state, show Login with `Your session has ended. Please log in again.` |
| 426 / `APP_UPDATE_REQUIRED` | Show the Update Required screen at once. |
| During logout | Every request except `/auth/logout` is cancelled before it's sent. |
| Error log | Failed calls (HTTP error, no reply, or `status: false`) are batched to a Google Sheet through an Apps Script URL: at most 30 a minute, 50 queued, no request bodies. |

Endpoint list per screen: [README.md#screen-features](../README.md#screen-features).

## 6. Device storage

| Key | Holds | Cleared on sign-out? |
|---|---|---|
| `AUTH_TOKEN` | Sanctum token | Yes |
| `USER` | `restaurantId`, `isOnboardingDone`, `isApproved`, phone, name, **role**, `userId`, `mustChangePin` | Yes |
| `RESTAURANT_DATA` | Last restaurant record (shown at start, then refreshed) | Yes |
| `BILLING_SETTINGS` | Billing preferences on this device | Yes |
| `WIFI_PRINTER` | Saved printer `{ type: wifi / sunmi / usb, … }` | **No**: it belongs to the device (PRN-D3) |

The role that drives the menus is read from `USER`. It is not re-read from the server while signed in (FE-Q6). Editing it on a rooted device changes the menus, not the server's rules (FE-03-D02).

## 7. Shared behaviour

| Behaviour | Where | Detail |
|---|---|---|
| Live refresh of grids | `useLiveRefresh` | Dine In table grid and Room grid refresh on focus, every 30 s, and when the app returns |
| Polling | `usePolling` | KOT screen, Ready Orders and Delivery board poll every 15 s while the screen is focused and the app is in the foreground |
| One tap only | `useActionLock` | Buttons that open another page (View Bill, New Order, Continue Order) take one tap. The lock lifts when the screen shows again, or after 3 s |
| Duplicate-safe sends | Idempotency keys | One key per request body. Retrying the same body reuses it; a changed body or a success clears it |
| Global reset | `RESET_APP_STATE` | Every slice returns to its initial state on sign-out |
| Connection banner | `NetworkSnackbar` | [FE-02](../04-App-Shell-Navigation-and-Errors/README.md#fe-02--show-the-connection-banner) |
| Toasts, dialogs, sheets | `Toast`, `ConfirmDialog`, `StatusConfirmDialog`, `BottomSheetModal`, `LeaveConfirmationModal` | Texts in each feature's `ui-ux.md` |
| Money | `shared/utils/currency.ts` | ₹ with two decimals; grand totals rounded to the rupee (see [Bill arithmetic](../../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13)) |

## 8. Printing and devices

Receipts and KOTs are built as HTML, turned into a PDF, and sent to the saved printer: Wi-Fi (port 9100), the Sunmi built-in printer, or a USB printer. With no saved printer, or when printing fails, the Android print screen (iOS: share sheet) opens. A customer-facing display, if the terminal has one, shows the amount due, the amount collected and the change on Bill Payment. Details: [PRN](../../features/printer/), [BILL ui-ux](../../features/billing/ui-ux.md).

## 9. What the frontend does not decide

Prices, totals, tax and discounts are **computed in the app**, and the server stores them as sent (ORD-D1, BILL-D1, *To fix*). Role rules are **only** in the app's menus today (X-D1, *To fix*). Until those decisions are fixed, the app is the only place these rules hold. That's why the developer cases test the server directly: [Security-and-Negative-Test-Cases.md](../../Frontend-Test-Cases/Security-and-Negative-Test-Cases.md).
