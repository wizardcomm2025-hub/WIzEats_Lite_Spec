# 19 — How to Setup guide: tester UI test cases

**Screens:** How to Setup. · **Spec:** [19-How-to-Setup](../../Frontend-Specifications/19-How-to-Setup/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **5 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## FE-04 (new frontend use case)

Use case: [19-How-to-Setup spec](../../Frontend-Specifications/19-How-to-Setup/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-04-T01 | FE-04 | How to Setup | AC1 — open the guide (phone) | Signed in as OWN-A (phone) | — | Drawer → `Setup` → `How to Setup` (under `Guide`). | Title `How to Setup`; text `Follow these steps to get your restaurant up and running on WhizEats Lite.`; six numbered steps, each with a `STEP n` label: `Complete Your Restaurant Profile`, `Set Up Hospitality (Optional)`, `Configure Dining Zones & Tables`, `Add Menu Categories`, `Add Menu Items`, `You're Ready!`. | Medium |
| FE-04-T02 | FE-04 | How to Setup | AC2 — step text | As T01 | — | Read each step's description. | The texts match [06 → FE-04](../../Frontend-Specifications/19-How-to-Setup/README.md#fe-04--read-the-how-to-setup-guide) word for word. Note: the steps write `Set-up → Hospitality`, `Dine-in → …` and `Menu → …`; the drawer labels are `Setup → Hospitality / Dine-in / Menu` (FE-Q7). | Low |
| FE-04-T03 | FE-04 | How to Setup | AC3 — tablet | Tablet, OWN-A | — | Rail → `Setup` → `How to Setup` in the settings list. | The guide opens beside the settings list. The list stays visible. | Low |
| FE-04-T04 | FE-04 | How to Setup | AC4 — not for staff | Signed in as WTR-A, then CHF-A | — | Look through the drawer / rail. | No `How to Setup` entry for either. | Medium |
| FE-04-T05 | FE-04 | How to Setup | AC5 — read-only | As T01 | — | Tap each step. | Nothing happens: the steps are text only, with no links. | Low |
