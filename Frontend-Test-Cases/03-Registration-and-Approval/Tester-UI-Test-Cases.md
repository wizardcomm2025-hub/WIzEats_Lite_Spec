# 03 — Restaurant registration & approval: tester UI test cases

**Screens:** Restaurant Profile (onboarding), Registration Submitted, Pending approval / Rejected. · **Spec:** [03-Registration-and-Approval](../../Frontend-Specifications/03-Registration-and-Approval/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **30 cases**

> Copied from `features/*/test-cases/` at spec commit `71a27a7` (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## ONB-01 — Register a new restaurant

Use case: [01-register-restaurant.md](../../features/onboarding/01-register-restaurant.md) · Source of these rows: [01-register-restaurant.tester.md](../../features/onboarding/test-cases/01-register-restaurant.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-register-restaurant.md](../../features/onboarding/01-register-restaurant.md). Screen text: [ui-ux.md](../../features/onboarding/ui-ux.md). Fixtures: [README.md](../../features/onboarding/test-cases/README.md#fixtures).
> Each case starts signed out: on Login enter a fresh PH-NEW number and tap `Continue`, which opens Restaurant Profile. Run on a phone and a tablet.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ONB-01-T01 | ONB-01 | Restaurant registration & approval | AC1, AC2, AC10 | As in the shared setup above | `Takeaway Service`, `Save & Continue` | Fill PROFILE-OK, switch `Takeaway Service` on, tap `Save & Continue`. | Spinner; `Success!` / `Restaurant submitted for approval`; after about 3 seconds `Waiting for\nApproval` with `… We have emailed your login PIN to <your e-mail>. Once you are approved, log in with your mobile number and that PIN.` The restaurant inbox gets `Your login PIN` with a 6-digit PIN and the line `Your restaurant is pending approval.` | High |
| ONB-01-T02 | ONB-01 | Restaurant registration & approval | AC5 | As in the shared setup above | Fixtures in the shared setup | Leave one field empty (try each of the four in turn). | `Save & Continue` stays grey and can't be tapped. | High |
| ONB-01-T03 | ONB-01 | Restaurant registration & approval | AC5 | As in the shared setup above | `Restaurant Name` | Type in `Restaurant Name`, then delete it; repeat for each field. | `Restaurant Name is required` / `Owner Name is required` / `Email Address is required` / `Business Address is required` under the field, which turns red. | High |
| ONB-01-T04 | ONB-01 | Restaurant registration & approval | AC6 | As in the shared setup above | `owner@cafe.co`, `owner@cafe`, `owner@cafe.in` | Enter e-mail `owner@cafe.co`; then `owner@cafe`; then `owner@cafe.in`. | First two: `Email must end with .com, .net, .org, .in` and the button stays disabled. `.in`: message goes away. | High |
| ONB-01-T05 | ONB-01 | Restaurant registration & approval | AC5 | As in the shared setup above | `Owner Name` | Enter only spaces in `Owner Name`, fill the rest. | Button stays disabled. | High |
| ONB-01-T06 | ONB-01 | Restaurant registration & approval | AC7 | As in the shared setup above | Fixtures in the shared setup | On DEV-1 open Restaurant Profile for PH-NEW. On DEV-2 complete registration with the same number. Back on DEV-1, fill the form and submit. | Alert `Error` / `This phone number is already registered. Please log in.`; tap `OK`; stays on the form. | High |
| ONB-01-T07 | ONB-01 | Restaurant registration & approval | Alt: long name | As in the shared setup above | Fixtures in the shared setup | Paste a 300-character restaurant name, fill the rest, submit. | Alert `Error` / `Failed to onboard restaurant`. Logging in with the number later: it is still unknown (goes to onboarding again). | Low |
| ONB-01-T08 | ONB-01 | Restaurant registration & approval | Alt: no network | As in the shared setup above | Fixtures in the shared setup | Fill PROFILE-OK, airplane mode on, submit. | Alert `Error` / `Failed to setup restaurant`; the fields keep their values. Airplane off, submit again → success. | High |
| ONB-01-T09 | ONB-01 | Restaurant registration & approval | AC9 | As in the shared setup above | `Save & Continue` | Slow network; tap `Save & Continue` several times quickly. | One spinner; one success; only one PIN e-mail. | High |
| ONB-01-T10 | ONB-01 | Restaurant registration & approval | Alt: back | As in the shared setup above | Fixtures in the shared setup | On Restaurant Profile press back. | Login screen; the number has no account (entering it again opens Restaurant Profile). | Medium |
| ONB-01-T11 | ONB-01 | Restaurant registration & approval | Registration Submitted | As in the shared setup above | `Go to Login` | After T01, tap `Go to Login`; then try swipe-back / Android back on Registration Submitted (repeat T01 for this). | `Go to Login` opens an empty Login. Swipe-back does nothing; Android back leaves the app. | Medium |
| ONB-01-T12 | ONB-01 | Restaurant registration & approval | While saving | As in the shared setup above | Fixtures in the shared setup | Slow network; while the spinner shows, try to edit a field. | Fields can't be edited. | High |
| ONB-01-T13 | ONB-01 | Restaurant registration & approval | AC4 | As in the shared setup above | Fixtures in the shared setup | After T01 (not yet approved), sign in with the number and the e-mailed PIN. | `Verification\nin Progress` screen ([02](../../features/onboarding/test-cases/02-wait-for-approval.tester.md)). | High |
| ONB-01-T14 | ONB-01 | Restaurant registration & approval | AC10 | As in the shared setup above | `Takeaway Service` | Register with `Takeaway Service` off; after approval (ONB-03-T01) and PIN change, open Profile, then Home. | Profile: `Enable Takeaway` is off. Home offers **no** Takeaway option (only Dine In — Room Service and Delivery are off too). (Changed 2026-11-24: the switch now really controls the channel; RST-D1 fixed.) | High |
| ONB-01-T15 | ONB-01 | Restaurant registration & approval | Encoding | As in the shared setup above | `রেস্তোরাঁ 🍛 Café` | Register with name `রেস্তোরাঁ 🍛 Café`. | Success; the PIN e-mail and the panel list show the name exactly. | Medium |
| ONB-01-T16 | ONB-01 | Restaurant registration & approval | Sizes | As in the shared setup above | `Business Address` | Tablet portrait and landscape; open the keyboard in `Business Address`. | Form centred, max width; `Save & Continue` stays visible above the keyboard. | Low |
| ONB-01-T17 | ONB-01 | Restaurant registration & approval | AC10 | As in the shared setup above | `Takeaway Service` | Register with `Takeaway Service` **on**; after approval and PIN change, open Profile, then Home. | Profile: `Enable Takeaway` is on. Home offers Dine In and Takeaway; no Room Service or Delivery. | High |

## ONB-02 — Wait for approval

Use case: [02-wait-for-approval.md](../../features/onboarding/02-wait-for-approval.md) · Source of these rows: [02-wait-for-approval.tester.md](../../features/onboarding/test-cases/02-wait-for-approval.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-wait-for-approval.md](../../features/onboarding/02-wait-for-approval.md). Screen text: [ui-ux.md §4](../../features/onboarding/ui-ux.md#4-pending-approval). Fixtures: [README.md](../../features/onboarding/test-cases/README.md#fixtures).
> Approval changes are made by a second tester in the super-admin panel ([03](../../features/onboarding/test-cases/03-approve-or-reject.tester.md)). Reset fixtures after each case.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ONB-02-T01 | ONB-02 | Restaurant registration & approval | AC1 | REST-P Pending | Fixtures in the shared setup | Sign in as OWN-P. | `Verification\nin Progress` with the review text, `Check Approval Status`, `LOGOUT FROM SYSTEM`, footer `WhizEats Lite v1.0`. No menu, header or other screen can be reached. | High |
| ONB-02-T02 | ONB-02 | Restaurant registration & approval | AC2 | T01 | `Check Approval Status` | Tap `Check Approval Status`. | Spinner, then `Checked just now — still under review.` | High |
| ONB-02-T03 | ONB-02 | Restaurant registration & approval | AC2 | T01 | Fixtures in the shared setup | Pull the screen down. | Same as T02. | High |
| ONB-02-T04 | ONB-02 | Restaurant registration & approval | AC3 | T01, OWN-P has never changed the PIN | `Check Approval Status` | Panel: Accept REST-P. App: tap `Check Approval Status`. | The app leaves the screen by itself and shows `Set a new PIN`; after changing, Home. | High |
| ONB-02-T05 | ONB-02 | Restaurant registration & approval | AC3 | T01 | Fixtures in the shared setup | Send the app to the background. Panel: Accept REST-P. Bring the app back. | The app moves on without a tap. | High |
| ONB-02-T06 | ONB-02 | Restaurant registration & approval | AC4 | REST-R Rejected | Fixtures in the shared setup | Sign in as OWN-R. | `Account Access\nDenied` with the decline text; red cross; no `Check Approval Status`; dark `LOGOUT FROM SYSTEM`. | High |
| ONB-02-T07 | ONB-02 | Restaurant registration & approval | AC4 | T01 | `Check Approval Status` | Panel: Reject REST-P. App: tap `Check Approval Status`. | Screen switches to `Account Access\nDenied`. | High |
| ONB-02-T08 | ONB-02 | Restaurant registration & approval | AC5 | T01 | `Check Approval Status` | Airplane mode on; tap `Check Approval Status`. | `Could not reach the server. Check the connection and try again.` | High |
| ONB-02-T09 | ONB-02 | Restaurant registration & approval | AC6 | T01 | `LOGOUT FROM SYSTEM` | Tap `LOGOUT FROM SYSTEM`. | Login screen right away, no confirmation dialog. | High |
| ONB-02-T10 | ONB-02 | Restaurant registration & approval | AC7 | REST-P has a waiter (created by a developer) | Fixtures in the shared setup | Sign in as that waiter. | Same Pending screen as the owner. | High |
| ONB-02-T11 | ONB-02 | Restaurant registration & approval | AC8 | T01 | `Contact Support` | Look for `Contact Support`. | Not shown (no support number configured). | High |
| ONB-02-T12 | ONB-02 | Restaurant registration & approval | Alt: legacy owner (ONB-D4) | OWN-LEG | `Check Approval Status` | Sign in; tap `Check Approval Status`. | Pending screen; the check always says `Could not reach the server. Check the connection and try again.`, even with a good connection. | Medium |
| ONB-02-T13 | ONB-02 | Restaurant registration & approval | AC10 | T01<br>**Fails until AUTH-D2 is fixed** — expected result is the target | `Check Approval Status` | Ask a super admin to switch REST-P off. App: tap `Check Approval Status`. | Login screen with `Your restaurant is inactive.` in red; nothing of the session remains. (Today: `Checked just now — still under review.`) Restore REST-P afterwards. | High |
