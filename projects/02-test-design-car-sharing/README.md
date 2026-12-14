# 02 · Test design for the Urban Routes car-sharing feature

**Requirements analysis and test design · July 2026 · Approved**

> **Summary:** Before any testing began, I turned the car-sharing requirements into a mind map, a flowchart, equivalence classes with boundary values, and 7 test cases with calculated expected times and prices. Along the way I flagged requirement gaps as open questions instead of defects: accented letters and "ñ", and values made only of spaces or hyphens.

| | |
|---|---|
| **Feature** | Urban Routes car-sharing |
| **Work type** | Requirements analysis and test design (no execution) |
| **Techniques** | Mind mapping, flowcharts, equivalence partitioning, boundary value analysis |
| **Tools** | draw.io, Google Sheets, Google Docs |
| **Course module** | Sprint 2: Test Design |

## Context

The goal was to break down the car-sharing requirements and design the tests before running any of them. There were four deliverables:

1. A **mind map** of the "Add driver's license" field and its pop-up window.
2. **Equivalence classes and boundary values** for the "First name" and "Last name" fields.
3. A **flowchart** that picks the car's speed from the departure time.
4. **Test cases** that check the calculated trip duration and price.

## Approach

**Mind map (draw.io).** Split into *Interface* and *Functionality* branches and broke each element down:

- the pop-up's fields (first name, last name, date of birth, license number) and its buttons;
- the confirmation window and the 30-second timer;
- both outcomes: a license that is added (green outline, check mark) and one that isn't (red outline, red cross, rejection message);
- the rules once a license is added: it can't be edited, and a second one can't be added.

![Mind map: Add driver's license](evidence/mind-map-driving-license.png)

*The diagram labels are in Spanish, the language of the course.*

**First and last name fields.**

| Class | Test data |
|---|---|
| Valid: 2–14 characters, Latin letters | Inside: `Carlos` · boundaries: `Jo` (2), `Ana` (3), `Anacleto-Jesu` (13), `Anacleto-Jesus` (14) · extra cases in the same class: `Juan Pablo` (space), `Jose-Luis` (hyphen) |
| Invalid: below the minimum (0–1) | `""`, `a` |
| Invalid: above the maximum (15+) | `Anacleto-Jesuss` (15), `Constantinopolitano` |
| Invalid: digits | `Carlos123` |
| Invalid: symbols other than a hyphen | `Carlos@` |
| Invalid: non-Latin characters | `Владимир`, `王芳` |
| Edge case: only spaces or only hyphens | `" "`, `--` (to confirm whether invalid) |
| Ambiguous: accented letters or "ñ" | `José`, `Ibáñez` (a question for the PO/dev team, not a defect) |

The last name field uses the same classes with its own data (`Wu`, `Fernandez-Ruiz`, `Muñoz`, and so on): 16 class rows in total.

**Flowchart and speed classes.** The car's speed depends on when the trip starts. I tested each slot inside and at both edges:

| Departure time | Speed |
|---|---|
| 00:01–08:00 | 45 km/h |
| 08:01–12:00 | 30 km/h |
| 12:01–18:00 | 40 km/h |
| 18:01–22:00 | 25 km/h |
| 22:01–00:00 | 45 km/h |

If a trip spans several time slots, the speed of the slot in which it started applies.

<img src="evidence/flowchart-speed-selection.png" alt="Flowchart: speed selection by departure time" width="360">

Distance has two classes: 0 (empty or identical addresses, so the app shows a per-minute price) and greater than 0 (address pairs from the distance matrix).

**Test cases.** 7 cases (one per time slot, one for distance 0, and one for a departure exactly on a slot edge) with an expected result calculated from the $6.00 hourly rate. Example for 18:01–22:00 at 25 km/h, East 2nd St 601 → 1300 1st St (1.4 km): $6.00 / 25 km = $0.24 per km, so the price is about $0.34 and the duration 3.36 min.

## Results

| Deliverable | Output |
|---|---|
| Mind map | 1 (PDF) |
| Flowchart | 1 (PDF) |
| Equivalence classes, part 1 (first and last name) | 16 rows |
| Equivalence classes, part 2 (distance and departure time) | 7 classes |
| Time and cost test cases | 7 |

## Reviewer feedback (summary)

- The mind map branches cover the interface and functionality paths consistently.
- The equivalence classes and boundary values for the name fields are correct, with both positive and negative cases.
- The flowchart captures the trip calculation logic in good detail.
- The test cases are complete, with the time and cost in every expected result.
- Reminder: for a boundary, test one value below it, the value itself and one above it.

## Skills shown

Requirements analysis and gray-area detection · equivalence partitioning · boundary value analysis · mind maps and flowcharts · test cases with calculated expected results

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| Mind map: Add driver's license | [PDF](deliverables/mind-map-driving-license_ES.pdf) | Same PDF |
| Flowchart: speed selection | [PDF](deliverables/flowchart-speed-selection_ES.pdf) | Same PDF |
| Equivalence classes and test cases | [PDF](deliverables/equivalence-classes-and-test-cases_ES.pdf) | [xlsx](deliverables/equivalence-classes-and-test-cases_ES.xlsx) |
| Submission document | [PDF](deliverables/submission_ES.pdf) | [docx](deliverables/submission_ES.docx) |
