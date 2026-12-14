# 01 · Regression testing of Urban Routes

**Manual regression testing · Web · June 2026 · Approved**

> **Summary:** I worked through a 24-case regression suite for a route-planning web app, gave each case a status (17 passed, 5 failed, 2 skipped), and wrote reproducible bug reports with video or screenshot evidence. I found 5 defects, 3 of them critical: the address fields showed no suggestions, and the map didn't place a pin or zoom to the entered address.

| | |
|---|---|
| **App under test** | Urban Routes, a web app that builds routes and calculates trip duration and price |
| **Test type** | Manual regression testing against test cases provided by the QA team |
| **Environment** | Google Chrome (latest), TripleTen test server |
| **Tools** | Google Sheets, Chrome, screen recordings and screenshots |
| **Course module** | Sprint 1: Introduction to QA Engineering |

## Context

Urban Routes has two address fields ("From" and "To"), three trip modes (Optimal, Flash and Personal) and several transport types. The QA team handed over a regression suite that covers the map (scrolling, zoom, labels, 3D objects, map modes, Street View), the address fields and the app logo. My job was to run every case, give each one a status, and file a bug report for each gap between the expected and actual results.

## Approach

1. Ran each case in Chrome, step by step, against its expected result.
2. Gave each case a status: **Passed**, **Failed** or **Skipped** (when a precondition couldn't be met).
3. Wrote a bug report for every failed case, with a unique ID, title, steps, expected result, actual result and severity (Blocker, Critical, Major, Minor or Trivial).
4. Captured every defect on video or in a screenshot, linked the evidence from its report, and cross-referenced each bug ID with its test case.

## Results

| Metric | Value |
|---|---|
| Test cases | 24 |
| Passed | 17 |
| Failed | 5 |
| Skipped | 2 (clearing the "From" and "To" fields: their precondition, a filled-in field, couldn't be met) |
| Bug reports | 5 (3 critical, 2 minor) |

## Bugs found

| ID | Summary | Expected | Actual | Severity |
|---|---|---|---|---|
| BR1 | Map area labels (e.g., "Hollywood") are clickable | Nothing happens; area labels aren't interactive | An info window opens with the place name, the city and a "View on Google Maps" link | Minor |
| BR2 | Subway station list is not shown in the "To" field | Clicking the field shows the list of subway stations; typing "Subway" filters it | The field is selected but no list appears, and typing "Subway" returns no results | Critical |
| BR3 | No pin or zoom after entering an address in the "From" field | The map zooms to a pin on the selected address | No suggestions appear while typing; no zoom and no pin | Critical |
| BR4 | No pin or zoom after entering an address in the "To" field | The map zooms to a pin on the selected address | No suggestions appear while typing; no zoom and no pin | Critical |
| BR5 | Clicking the app logo shows no information | Information about the app is shown | Nothing happens | Minor |

## Evidence

**BR2: subway stations are not listed in the "To" field (critical)**

![BR2](evidence/BR2-subway-stations-not-listed.gif)

**BR1: an area label opens an info window (minor)**

![BR1](evidence/BR1-map-area-headers-clickable.jpg)

## Reviewer feedback (summary)

- Strengths: the bug reports include all the key parts, cases were marked Failed whenever the actual result differed from the expected one, and several of the most important expected defects were found (the "From"/"To" search fields and the logo).
- To improve: write titles that answer *what, where and when*, and align severity more closely with user impact.

## Skills shown

Regression test execution · test status criteria · reproducible bug reports · severity classification · video and screenshot evidence

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| Test cases and bug reports | [PDF](deliverables/test-cases-and-bug-reports_ES.pdf) | [xlsx](deliverables/test-cases-and-bug-reports_ES.xlsx) |
