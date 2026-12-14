# 05 · Mobile testing of Urban.Lunch (Android)

**Manual mobile testing · Android emulator · September 2026 · Approved**

> **Summary:** I wrote a 51-check list that follows the user's path through the first Android version of a food-ordering app, ran it on an Android Studio emulator, and logged 5 defects in Jira. The failures cluster around information the user needs to decide and pick up: delivery time, the order total, costs on the tracking map, the pickup point on the map, and the flow after feedback.

| | |
|---|---|
| **App under test** | Urban.Lunch: food orders from several restaurants, delivered to pickup points |
| **Device** | Galaxy A3 emulator (API 28) in Android Studio |
| **Tools** | Android Studio, Google Sheets, Jira |
| **Course module** | Sprint 6: Mobile Application Testing |

## Context

The development team had built the first Android version of Urban.Lunch. My job was to analyze the requirements, write a checklist for the key (bold) requirements, test the app on an emulator, and log the defects in Jira.

## Approach

- Organized the checklist **by screen, in flow order**:
  1. pickup point selection
  2. dish list
  3. dish details
  4. order confirmation
  5. tracking and pickup
  6. order sent
- Added the **error scenarios**: location permission denied and an empty order. Both behaved as required.
- Installed the app on the Android Studio emulator, ran every check and marked it PASSED or FAILED.
- Logged each failure in Jira and linked it from the results sheet, with emulator screenshots and recordings as evidence.

## Results

| Metric | Value |
|---|---|
| Checks executed | 51 (49 across the 6 screens, 2 error scenarios) |
| Passed | 46 |
| Failed | 5 |
| Jira bug reports | 5 (AMUL-001 to AMUL-005) |

## Bugs found

Each row is the requirement check that failed.

| ID | Failed check |
|---|---|
| AMUL-001 | "Order confirmation" screen shows the estimated delivery time at the pickup point |
| AMUL-002 | "Order confirmation" screen: the total includes the price of each dish and the delivery fee |
| AMUL-003 | "Order tracking" screen: the map shows the cost of the dishes ordered at each restaurant |
| AMUL-004 | "Order sent" screen: the map shows the selected pickup point |
| AMUL-005 | "Order sent" screen: after the feedback page, the user is taken to pickup point selection to start a new order |

## Evidence

| AMUL-001 · Order confirmation | AMUL-004 · Order sent |
|---|---|
| ![AMUL-001](evidence/AMUL-001-order-confirmation.jpg) | ![AMUL-004](evidence/AMUL-004-order-sent-map.jpg) |

**AMUL-005: flow after the feedback page**

![AMUL-005](evidence/AMUL-005-feedback-flow.gif)

## Reviewer feedback (summary)

- All bold requirements are covered in detail and accurately.
- The checklist is well structured and split by requirement, so each aspect can be checked efficiently.
- Defects are documented precisely in Jira, and each validation is broken down step by step.

## Skills shown

Functional testing of Android apps · Android Studio emulators · checklists organized by screen and user flow · permission testing (location) · defect logging in Jira

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| Checklist and results | [PDF](deliverables/checklist-and-results_ES.pdf) | [xlsx](deliverables/checklist-and-results_ES.xlsx) |
