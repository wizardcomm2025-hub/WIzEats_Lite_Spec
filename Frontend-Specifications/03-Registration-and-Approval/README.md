# 03 — Restaurant registration & approval

**Screens:** Restaurant Profile (onboarding), Registration Submitted, Pending approval / Rejected.

**Use cases:** ONB-01, ONB-02 · **Test cases:** [developer](../../Frontend-Test-Cases/03-Registration-and-Approval/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/03-Registration-and-Approval/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

```
App start
├── Force Update ............ Update Required / Unable to connect        (FE-01)
├── Splash
├── Login ................... phone step → PIN step (Forgot PIN)          (AUTH-01/02/03)
│   └── Restaurant registration (new number)                           (ONB-01)
├── Pending approval / Rejected                                         (ONB-02)
├── Change PIN (forced) .................................................(AUTH-04)
└── Main app (by role) ↓
```

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [ONB-01](../../features/onboarding/01-register-restaurant.md) | Register a new restaurant | new owner | Restaurant Profile (onboarding) | A new number fills in the restaurant profile and submits it for approval. | 17 | 17 |
| [ONB-02](../../features/onboarding/02-wait-for-approval.md) | Wait for approval | O, W, C of a pending / rejected restaurant | Pending approval | `Verification in Progress` (or `Account Access Denied`) until accepted. | 13 | 6 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-13 | New restaurant: register from the app, wait on the Pending-approval screen (re-checked on demand and on return to the app), continue when approved. | O | In app | [ONB-01](../../features/onboarding/01-register-restaurant.md), [ONB-02](../../features/onboarding/02-wait-for-approval.md) |

## 4. Workflow

### W2. Register a restaurant (new owner)

Phone step with a new number → registration form (name, address, contact, e-mail, channels) → `Save & Continue` → `Restaurant submitted for approval` → waiting screen → sign in with the e-mailed PIN → Pending approval (`Check Approval Status`) → approved → Change PIN → Home. Spec: [ONB-01](../../features/onboarding/01-register-restaurant.md), [ONB-02](../../features/onboarding/02-wait-for-approval.md).

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Restaurant registration | Restaurant Name, Owner Name, Email Address, Business Address | All required; e-mail must end `.com` / `.net` / `.org` / `.in`; `Save & Continue` disabled until valid | `<Label> is required` · `Email must end with .com, .net, .org, .in` | See ONB api-contract | [ONB ui-ux](../../features/onboarding/ui-ux.md) |

## 6. API calls

| Screen / trigger | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Restaurant registration | `POST /api/restaurants/setup` | P (token optional) | `Save & Continue` | new owner | [ONB](../../features/onboarding/api-contract.md) |
| Signed in (start, return), Pending approval, Profile | `POST /api/restaurants/showDetails` | T | Start, every return to the app, `Check Approval Status`, opening Profile | any (exempt from the approval check, X-D2) | [RST](../../features/restaurant-settings/api-contract.md) |

| Call | Where | Contract |
|---|---|---|
| WhatsApp / phone link | Pending approval `Contact Support` (hidden while `SUPPORT_PHONE` is empty) | ONB-02 |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
