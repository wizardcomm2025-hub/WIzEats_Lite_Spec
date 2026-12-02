# 19 — How to Setup guide

**Screens:** How to Setup.

**Use cases:** FE-04 · **Test cases:** [developer](../../Frontend-Test-Cases/19-How-to-Setup/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/19-How-to-Setup/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `SetupGuideScreen` (How to Setup) | Drawer `Setup` → `Guide` → `How to Setup` | `Setup` → `Guide` | ✓ | — | — | FE-04 |

## 2. Use cases

- **FE-04**: specified in full below, in [FE-04](#fe-04--read-the-how-to-setup-guide).

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-RST-07 | How to Setup guide for the owner. | O | **New (FE-04)** | [FE-04](../19-How-to-Setup/README.md#fe-04--read-the-how-to-setup-guide) |

## 4. Workflow

### W3. Set up the restaurant (owner)

The order the How to Setup guide suggests (FE-04):

| # | Step | Screen | Spec |
|---|---|---|---|
| 1 | Restaurant details, GSTIN, Tax Rate, UPI ID, channel and KOT / discount switches; `Save Changes` | Profile | RST-02 |
| 2 | Floors, then rooms (only if Room Service is on) | Floor / Room Management | ROOM |
| 3 | Zones, then tables with capacity | Zone / Table Management | TBL |
| 4 | Categories | Category Management | MENU-01 |
| 5 | Items with price and veg flag | Item Management | MENU-02 |
| 6 | Staff: one waiter, one chef | User Management | STAFF-02 |
| 7 | Printer for this device | Printer | PRN-01 |

## 5. Field validation

No input fields on these screens.

## 6. API calls

None: these screens make no API call.

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

- [FE-Q7](../../Frontend-Review/Open-Questions.md#fe-q7--how-to-setup-wording-l)

---

## FE-04 — Read the How to Setup guide

### Summary

A new owner opens **How to Setup** to see, in six steps, what to configure before staff can take orders: profile, hospitality, zones and tables, categories, items. The guide is static text with no links or progress tracking.

### Prerequisites

- none.

### Actors & preconditions

- **Actor:** owner.
- **Trigger:** drawer `Setup` → *Guide* → `How to Setup` (phone), or rail `Setup` → *Guide* → `How to Setup` (tablet).
- **Preconditions:** signed in as owner.

### Main flow

1. The owner opens the guide.
2. The screen shows `How to Setup` and `Follow these steps to get your restaurant up and running on WhizEats Lite.`
3. Six steps follow, each labelled `STEP n` with a title and text, joined by a line:

| Step | Title | Text |
|---|---|---|
| 1 | `Complete Your Restaurant Profile` | `Go to Profile and fill in your restaurant name, address, contact details, and configure your preferences such as room service.` |
| 2 | `Set Up Hospitality (Optional)` | `If you offer room service, enable it in Profile settings. Then create floors and rooms under Set-up → Hospitality.` |
| 3 | `Configure Dining Zones & Tables` | `Create zones (e.g. Indoor, Outdoor, Terrace) under Dine-in → Zone Management, then add tables to each zone.` |
| 4 | `Add Menu Categories` | `Organise your menu by creating categories like Starters, Mains, Desserts, and Beverages under Menu → Category Management.` |
| 5 | `Add Menu Items` | `Add individual dishes or drinks under their respective categories, including prices and descriptions, via Menu → Item Management.` |
| 6 | `You're Ready!` | `Once setup is complete your staff can start taking orders, firing KOTs to the kitchen, and processing payments.` |

### Alternative flows

- **Waiter or chef.** No entry to the guide.
- **Tablet.** The guide opens beside the settings list.

### Acceptance criteria

1. Given an owner, when they open How to Setup, then the title, subtitle and six step titles show in order.
2. The step texts match the table above word for word.
3. Given a tablet, then the guide opens beside the settings list.
4. Given a waiter or chef, then no How to Setup entry exists.
5. Tapping a step does nothing.

### Platform notes

#### POS API
Not touched.

#### Data — MySQL
Not touched.

#### POS app
`SetupGuideScreen` (`src/app/main/setupGuide/`), in `SETUP_ROUTES` (tablet settings list, section `Guide`).

#### Super-admin panel
Not touched.

#### Integrations
None.

### Configuration
Hard-coded text.

### Out of scope
Progress tracking, links to the screens.

### Open questions
- FE-Q7: the steps name menu paths that differ slightly from the labels: `Set-up → Hospitality` (the label is `Setup`), and `Dine-in → …` / `Menu → …` (both sit under `Setup`). `Profile` is under `Account`.
