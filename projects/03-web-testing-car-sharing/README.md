# 03 · Web testing of the Urban Routes car-sharing feature

**Manual web testing · UI, functional and cross-browser · July 2026 · Approved after revisions**

> **Summary:** I designed 63 tests for a car-sharing booking flow and ran 52 of them, covering layout against Figma mockups in two browsers, card validation with boundary values, and the booking logic. I logged 22 defects in Jira and recommended not releasing the feature: a car could be booked with no payment method, and the trip couldn't be canceled during the free waiting time.

| | |
|---|---|
| **Feature under test** | Urban Routes car-sharing booking form |
| **Environments** | Google Chrome at 800×600 and Firefox at 1920×1080 |
| **Techniques** | Checklists, test cases, equivalence partitioning, boundary values, layout and responsive checks |
| **Tools** | Figma (designs), Google Sheets, Jira, browser DevTools |
| **Course module** | Sprint 3: Web Application Testing |

## Context

The task was to write the test documentation for the car-sharing feature and run the tests. It had five required parts:

1. A layout checklist for the booking form.
2. A checklist for the "Payment method" and "Add card" windows.
3. Test cases for the "Book" button.
4. Test cases for the car booking flow.
5. Execution, with every defect logged in Jira.

An optional sixth part, a summary with a release recommendation, was also delivered.

## Approach

- Compared the UI against the **Figma** mockups and the requirements document.
- Ran the **layout checklist** (spelling, alignment, appearance, map, pop-ups) in both environments. The "Book" button cases ran in Firefox 1920×1080 and the booking cases in Chrome 800×600.
- **Card validation** with equivalence classes and boundaries:
  - card number: 12 digits is the valid class, with 11 and 13 as boundary values; letters, symbols, extra spaces and non-Latin characters are invalid;
  - security code: 2 digits is the valid class, with 1 and 3 as boundary values.
- Wrote **positive and negative test cases** for the "Book" button and the booking flow, including the free waiting time countdown and cancellation.
- Logged **every failure in Jira** and linked each issue ID in the results sheet for traceability.

## Results

| Part | Tests | Passed | Failed | Skipped |
|---|---|---|---|---|
| Layout checklist (each check in both browsers) | 37 | 20 | 7 | 10 |
| "Payment method" and "Add card" checklist | 17 | 5 | 12 | 0 |
| "Book" button test cases | 5 | 3 | 2 | 0 |
| Booking test cases | 4 | 2 | 1 | 1 |
| **Total** | **63** | **30** | **22** | **11** |

52 tests were executed. The 11 skipped tests (including the 8 checks for the trip cancellation windows) were skipped because of UI or layout defects. Each of the 22 failures has its own Jira issue.

**Release recommendation (from my report):** don't release the feature as it is. The layout and overall flow work, but the payment and cancellation defects affect users' money directly. The most serious: a car can be booked with no payment method, and the trip can't be canceled during the free waiting time. The recommendation was to fix those points and retest them, leaving the final release decision to management.

## Bugs found

Each row is the check or test case that failed. The full defect reports are in Jira.

| ID | Failed check | Expected result or note |
|---|---|---|
| DES-001 | Map shows the available-vehicle icons without overlaps or clipping | Failed in Chrome and Firefox |
| DES-002 | Bottom-left button keeps its position, size, color and full text without overflow | Failed in Chrome and Firefox |
| DES-003 | "Order requirements" panel expands and collapses without shifting the button or content | Failed in Chrome and Firefox |
| DES-004 | "Add driver's license" field shows a visible ">" arrow on the right | Failed in Chrome and Firefox |
| DES-005 | "Car booked" window shows the car brand | Failed in Chrome and Firefox |
| DES-006 | "Car booked" window shows the license plate | Failed in Chrome and Firefox |
| DES-007 | "Car booked" window shows the trip price | Failed in Chrome and Firefox |
| PAY-001 | Card number: lower boundary (11 digits) | "Add" button disabled |
| PAY-002 | Card number: upper boundary (13 characters) | "Add" button disabled |
| PAY-003 | Card number: letters | Rejected |
| PAY-004 | Card number: symbols only | Rejected |
| PAY-005 | Security code: lower boundary (1 digit) | Button disabled |
| PAY-006 | Security code: upper boundary (3 digits) | Button disabled |
| PAY-007 | Security code: non-numeric | Rejected |
| PAY-008 | Closing the window without saving | Window closes, nothing is saved |
| PAY-009 | Display of the added card | Last 4 digits shown correctly |
| PAY-010 | Card number: extra space typed manually | Rejected |
| PAY-011 | Card number: non-Latin letters (e.g., Cyrillic or Chinese) | Rejected |
| PAY-012 | Card number: "nnnn nnnn nnnn" grouping format | Spaces inserted automatically every 4 digits |
| BTN-001 | "Book" button when the payment method is missing | Shows "Add payment method and book" and doesn't create the trip. **Note: the trip was processed** |
| BTN-002 | "Book" button with no addresses | Shows "Add addresses and book" and stays disabled |
| RES-001 | Free waiting time counts down and lets the user cancel at no cost | Countdown starts on "Book" and the trip can be canceled. **Note: cancellation isn't possible** |

## Evidence

**RES-001: the trip can't be canceled during the free waiting time**

![RES-001](evidence/RES-001-free-wait-cancel.gif)

**PAY-001: the "Add" button stays enabled with an 11-digit card number (expected: disabled)**

![PAY-001](evidence/PAY-001-card-number-11-digits.jpg)

**DES-002: button text is cut off**

![DES-002](evidence/DES-002-button-text-cut-off.jpg)

**DES-005: the "Car booked" window doesn't show the car brand**

![DES-005](evidence/DES-005-car-brand-missing.jpg)

## Reviewer feedback (summary)

The first submission came back with corrections, and the revised version was approved. The reviewer highlighted the detailed environment description (browser and resolution), well-defined criteria, and results that make clear what works and what needs fixing. The conclusion noted that the test cases and bug reports were well structured with clear steps, and that functional analysis and attention to detail had improved.

## Skills shown

UI testing against Figma mockups · cross-browser and responsive testing · equivalence partitioning and boundary values · positive and negative test cases · defect tracking in Jira · test summary report with a release recommendation

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| Checklists and test cases with results | [PDF](deliverables/checklists-and-test-cases_ES.pdf) | [xlsx](deliverables/checklists-and-test-cases_ES.xlsx) |
| Submission document and conclusions | [PDF](deliverables/submission-and-conclusions_ES.pdf) | [docx](deliverables/submission-and-conclusions_ES.docx) |
