# Frontend test cases — POS Lite

Use-case-based test cases for the POS app (`POS_APP`, React Native), **one folder per screen feature**. Each folder holds two separate sets:

- `Developer-Test-Cases.md`: for developers. API, integration and security cases: changed tokens, IDs and payloads, faked server replies, and how the app reacts.
- `Tester-UI-Test-Cases.md`: for QA testers. Cases run through the app's screens only.

Each feature's spec has the same number in [../Frontend-Specifications/](../Frontend-Specifications/README.md).

| # | Screen feature | Developer cases | Tester cases |
|---|---|---|---|
| 01 | [App start & version check](./01-App-Start-and-Version-Check/) — [dev](./01-App-Start-and-Version-Check/Developer-Test-Cases.md) · [tester](./01-App-Start-and-Version-Check/Tester-UI-Test-Cases.md) | 20 | 13 |
| 02 | [Login, PIN & session](./02-Login-and-Session/) — [dev](./02-Login-and-Session/Developer-Test-Cases.md) · [tester](./02-Login-and-Session/Tester-UI-Test-Cases.md) | 84 | 66 |
| 03 | [Registration & approval](./03-Registration-and-Approval/) — [dev](./03-Registration-and-Approval/Developer-Test-Cases.md) · [tester](./03-Registration-and-Approval/Tester-UI-Test-Cases.md) | 23 | 30 |
| 04 | [App shell, banner & errors](./04-App-Shell-Navigation-and-Errors/) — [dev](./04-App-Shell-Navigation-and-Errors/Developer-Test-Cases.md) · [tester](./04-App-Shell-Navigation-and-Errors/Tester-UI-Test-Cases.md) | 14 | 25 |
| 05 | [Home & table / room grids](./05-Home-and-Table-Room-Selection/) — [dev](./05-Home-and-Table-Room-Selection/Developer-Test-Cases.md) · [tester](./05-Home-and-Table-Room-Selection/Tester-UI-Test-Cases.md) | 9 | 8 |
| 06 | [Menu, cart & KOT](./06-Menu-Cart-and-KOT/) — [dev](./06-Menu-Cart-and-KOT/Developer-Test-Cases.md) · [tester](./06-Menu-Cart-and-KOT/Tester-UI-Test-Cases.md) | 40 | 17 |
| 07 | [Bill & payment](./07-Bill-and-Payment/) — [dev](./07-Bill-and-Payment/Developer-Test-Cases.md) · [tester](./07-Bill-and-Payment/Tester-UI-Test-Cases.md) | 40 | 15 |
| 08 | [Kitchen](./08-Kitchen/) — [dev](./08-Kitchen/Developer-Test-Cases.md) · [tester](./08-Kitchen/Tester-UI-Test-Cases.md) | 36 | 16 |
| 09 | [Waiter dashboard & ready orders](./09-Waiter-Dashboard-and-Ready-Orders/) — [dev](./09-Waiter-Dashboard-and-Ready-Orders/Developer-Test-Cases.md) · [tester](./09-Waiter-Dashboard-and-Ready-Orders/Tester-UI-Test-Cases.md) | 33 | 13 |
| 10 | [Delivery board](./10-Delivery-Board/) — [dev](./10-Delivery-Board/Developer-Test-Cases.md) · [tester](./10-Delivery-Board/Tester-UI-Test-Cases.md) | 24 | 9 |
| 11 | [Order History](./11-Order-History/) — [dev](./11-Order-History/Developer-Test-Cases.md) · [tester](./11-Order-History/Tester-UI-Test-Cases.md) | 31 | 18 |
| 12 | [Reports (Lite reports; replaced the Owner Dashboard 2026-12-09)](./12-Owner-Dashboard-Reports/) — [dev](./12-Owner-Dashboard-Reports/Developer-Test-Cases.md) · [tester](./12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md) | 40 | 53 |
| 13 | [Profile](./13-Profile-Restaurant-Settings/) — [dev](./13-Profile-Restaurant-Settings/Developer-Test-Cases.md) · [tester](./13-Profile-Restaurant-Settings/Tester-UI-Test-Cases.md) | 40 | 32 |
| 14 | [User Management](./14-User-Management/) — [dev](./14-User-Management/Developer-Test-Cases.md) · [tester](./14-User-Management/Tester-UI-Test-Cases.md) | 45 | 26 |
| 15 | [Zone & Table Management](./15-Zone-and-Table-Management/) — [dev](./15-Zone-and-Table-Management/Developer-Test-Cases.md) · [tester](./15-Zone-and-Table-Management/Tester-UI-Test-Cases.md) | 37 | 21 |
| 16 | [Floor & Room Management](./16-Floor-and-Room-Management/) — [dev](./16-Floor-and-Room-Management/Developer-Test-Cases.md) · [tester](./16-Floor-and-Room-Management/Tester-UI-Test-Cases.md) | 35 | 17 |
| 17 | [Category & Item Management](./17-Category-and-Item-Management/) — [dev](./17-Category-and-Item-Management/Developer-Test-Cases.md) · [tester](./17-Category-and-Item-Management/Tester-UI-Test-Cases.md) | 38 | 20 |
| 18 | [Printer & printing](./18-Printer-and-Printing/) — [dev](./18-Printer-and-Printing/Developer-Test-Cases.md) · [tester](./18-Printer-and-Printing/Tester-UI-Test-Cases.md) | 0 (device only) | 45 |
| 19 | [How to Setup](./19-How-to-Setup/) — [dev](./19-How-to-Setup/Developer-Test-Cases.md) · [tester](./19-How-to-Setup/Tester-UI-Test-Cases.md) | 0 (no API) | 5 |
| | **Total** (562 + 27 FE developer, 399 + 50 FE tester) | **589** | **449** |

Shared across features:

| File | For | What it holds |
|---|---|---|
| [End-to-End-Test-Cases.md](./End-to-End-Test-Cases.md) | QA testers (with a developer for marked steps) | 13 business flows across screens, each step linked to its source case |
| [Security-and-Negative-Test-Cases.md](./Security-and-Negative-Test-Cases.md) | Developers, security review | All developer cases grouped by security category (an index; no new cases except the FE summary) |

## How to read the columns

**Developer cases:**

| Column | Where it comes from |
|---|---|
| Test Case ID | The source ID (`<CODE>-<NN>-D<nn>`), stable and never reused |
| Use Case ID | `<CODE>-<NN>`; listed in the feature's spec file, section 2 |
| Module | The screen feature |
| Test Scenario | The use-case title plus the source *Category* |
| Preconditions | The source *Caller*, or the shared setup quoted above each table; plus the **Fails until `<ID>` is fixed** tag |
| API / Endpoint | The endpoint named in the row, else the one in the source file's header |
| Test Input | The source *Request / manipulation*, unchanged |
| Execution Steps | The standard procedure for that endpoint |
| Expected API Response | The source *Expected*, unchanged; "(today: …)" gives today's result for a *To fix* decision |
| Expected System Behavior | The source *Database after* (or *Files after* / *After*) |
| Security Category | Mapped to the 12 categories in [conventions.md](../conventions.md#test-cases-test-cases) |
| Priority | By the [priority rule](#priority-rule) |

**Tester cases:**

| Column | Where it comes from |
|---|---|
| Test Case ID | The source ID (`<CODE>-<NN>-T<nn>`) |
| Use Case ID | `<CODE>-<NN>` |
| Module | The screen feature |
| Test Scenario | The source *Covers* (acceptance criterion `AC3` or alternative flow) |
| Preconditions | The source *Precondition* / *User*, or the shared setup; plus the **Fails until** tag |
| Test Data | The values the steps use, taken from the steps; fixtures are in the shared setup |
| Execution Steps | The source *Steps*, unchanged |
| Expected Result | The source *Expected*, unchanged; on-screen text `in code style`, exactly as the app shows it |
| Priority | By the [priority rule](#priority-rule) |

Fixtures (REST-A, OWN-A, WTR-A, CHF-A, …) are defined in each feature's `features/<feature>/test-cases/README.md`, linked from the shared setup above each table. Devices: "phone" = phone layout (drawer); "tablet" = landscape, at least 900 px wide with a short side of at least 550 px (rail and order panel).

## Where the cases come from

- **Copied cases** (`AUTH-…`, `ORD-…`, `BILL-…` and the rest): copied from `features/<feature>/test-cases/` at spec commit `9b23b64` (branch `backend`, 2026-12-09; first copied at `71a27a7`, re-synced for the AUTH-D2 app fix, the app fixes of STAFF, TBL, MENU, ROOM and RST, the ORD-D3 app fix, the DLV, KITCH and WAIT app fixes, the HIST-D2 and RPT-D3 app fixes, and HIST-D5 (server and app) in `11-Order-History` and the security index, at `2c834ed`). The text is unchanged; only the columns are rearranged. **The feature files are the source of truth.**
- **New cases** (`FE-…`): written 2026-12-02 from the app code (branch `kot`, v1.0.7, commit `191faee`). They cover app behaviour no feature spec has yet: version check, connection banner, role navigation, How to Setup, error handling. FE-06 (GST as equal SGST and CGST on the bill, 3 tester cases), FE-07 (the cash button shows the cash received, 2 tester cases) and FE-08 (discount on Bill Payment opened from Order History on a phone, 2 tester cases) were added 2026-12-09 from `POS_APP` branch `dev_spec` (commit `fb3e6d2`). FE-09 (forced logout from `force_logout_timestamp`, 3 tester cases) was added 2026-12-10 as the target of CFG-D3 (not in the app yet). They exist only here until moved into a feature folder (see [Open-Questions.md](../Frontend-Review/Open-Questions.md) FE-Q18).
- **E2E cases** (`E2E-…`): new flows that chain the cases above. They add no behaviour.

### What is not copied, and why

The copies hold only use cases that the **POS app** drives. These are left out, with the reason:

| Left out | Reason |
|---|---|
| ADM-01 … ADM-05, ONB-03, MENU-03, RST-03, STAFF-04, TBL-03 | Super-admin web panel pages, not the POS app |
| AUTH-07, ONB-04 | Legacy OTP / token endpoints used only by old app versions. The current app doesn't call them |
| PUB-01 … PUB-03 | Public QR ordering has no screen in the app |
| IMPEX-01 | The app's import / export card is commented out in Profile (IMPEX-D1). The endpoint is API-only today |
| MENU-04 | Image upload endpoint; the app doesn't call it (checked 2026-12-02) |

These cases are still valid. They stay in their feature folders.

## IDs

| Pattern | Meaning |
|---|---|
| `<CODE>-<NN>-T<nn>` | Tester case of use case `<CODE>-<NN>` (e.g. `ORD-02-T03`) |
| `<CODE>-<NN>-D<nn>` | Developer case (e.g. `ORD-02-D05`) |
| `FE-<NN>-T<nn>` / `FE-<NN>-D<nn>` | New frontend cases (e.g. `FE-01-T04`) |
| `E2E-<NN>` | End-to-end flow |

IDs are stable and never reused. A case that no longer applies stays, marked `Removed YYYY-MM-DD: <reason>`.

## Statuses inside the cases

| Mark | Meaning |
|---|---|
| **Fails until `<ID>` is fixed** | The case expects the **target** behaviour of decision `<ID>` (see the feature README and [project-overview.md → Known gaps and targets](../project-overview.md#known-gaps-and-targets)). A failure today is expected. "(today: …)" gives today's result. |
| **Blocked: FE-Qn** | The expected result depends on an open question in [Open-Questions.md](../Frontend-Review/Open-Questions.md). Don't record Pass or Fail until it's answered. |
| *(accepted X-Dn)* | Today's behaviour is an accepted risk; the case asserts today's behaviour. |

## Priority rule

The feature specs don't set priorities. They were assigned here by the rule below (2026-12-02). Change the rule, not single rows, and regenerate.

**Developer cases**, by security category:

| Priority | Categories |
|---|---|
| Critical | Authentication, Restaurant isolation, Business-rule bypass, Over-posting (price / total / identity manipulation) |
| High | Role / permission, Account state, Concurrency / replay, happy path |
| Medium | Input validation, Error hygiene, Injection / encoding, Rate limiting, Super-admin boundary, other business rules |
| Low | anything else |

A case with several categories takes the highest.

**Tester cases:**

| Priority | Rule |
|---|---|
| Critical | Covers an acceptance criterion of a money or order-path use case: CFG-01, AUTH-02, AUTH-06, ORD-02, ORD-03, BILL-01, BILL-02, KITCH-02, PRN-03 |
| High | Covers any other acceptance criterion; or an alternative flow about roles, no network, no reply or double taps |
| Medium | Other alternative flows |
| Low | Screen size, layout or wording checks |

FE and E2E cases have their priority set by hand, using the same rule.

## Recording results

Results are **not** recorded in these files (decided 2026-12-02, as in [conventions.md](../conventions.md)). Record them in `laravel-pos-api/api/specs/<feature>/test-results.md` (`FE` and `E2E` results: `laravel-pos-api/api/specs/frontend/test-results.md`), one row per run:

| Test Case ID | Build (app version / API commit) | Device | Date | Tester | Actual Result | Status | Remarks |
|---|---|---|---|---|---|---|---|
| ORD-02-T03 | app 1.0.7 / api `<sha>` | DEV-1 phone | 2026-12-03 | <name> | <what happened> | Not Run / Pass / Fail / Blocked | <observations> |

## Keeping the copies in step

The copies go stale whenever a feature's test cases change. **Rule:** a change to any `features/<feature>/test-cases/*.md` file in scope updates the matching rows here in the same change, and adds a line to [Documentation-Change-Log.md](../Frontend-Review/Documentation-Change-Log.md).

The copies were built by a small script, kept **outside** this folder because this folder holds no code. It reads the in-scope feature test files, rearranges the columns, applies the priority rule and appends the FE parts. Ask for it to be rerun after feature test files change, rather than editing rows by hand. Whether to keep it in the API repo or the app repo is FE-Q18.

## How to run

- **Tester and E2E cases:** manual, on a phone (phone layout) and a tablet in landscape (tablet layout), against the stage API. The fixtures are set up by a developer from the feature `test-cases/README.md` files.
- **Developer cases:** PHPUnit 11 feature tests in `laravel-pos-api/api/tests/Feature/<FeatureFolder>/`, one class per use case and one method per case ID (`test_ORD_02_D05`), as decided in [CLAUDE.md](../CLAUDE.md). The FE developer cases fake server replies, so they need the app plus an intercepting proxy (Charles, mitmproxy) or a stub server. They can't be PHPUnit tests.
