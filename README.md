# Eduardo Anaya · QA Engineer Portfolio

QA Engineer trained in the **TripleTen QA Engineering bootcamp** (2026), with hands-on work in manual testing of web, mobile and API products and in API test automation with Python. Bilingual in English and Spanish. Based in the Mexico City area and open to remote work.

This repository collects the graded projects from the bootcamp. Each project has an English write-up covering the context, my approach and the results, plus the bugs I found and the evidence where the project involved test execution, and a summary of the reviewer's feedback. The original deliverables are included in Spanish, the language of the course, each with a PDF copy you can read in the browser.

## Projects

| # | Project | Type | Tools | Highlights |
|---|---------|------|-------|------------|
| 07 | [API test automation with Python](projects/07-api-test-automation-python/) | Automation · API | Python, pytest, requests, Git, GitHub Actions | 9 automated tests for kit `name` validation, layered code, CI; 4 tests expose validation defects |
| 06 | [Server log analysis and SQL](projects/06-linux-logs-and-sql/) | Linux · SQL | Bash, grep, PostgreSQL | Log triage by IP range, date and status code; 4 SQL queries (`JOIN`, `HAVING`, `CASE`, date ranges) |
| 05 | [Mobile testing of Urban.Lunch](projects/05-mobile-testing-urban-lunch/) | Manual · Android | Android Studio, Jira | 51 checks along the user flow on an emulator; 5 bugs in Jira |
| 04 | [API testing of Urban Grocers](projects/04-api-testing-urban-grocers/) | Manual · REST API | Postman, apiDoc, Jira | 34 cases; 19 failures in 12 Jira reports (`500` on malformed input, delivery rules not enforced) |
| 03 | [Web testing of a car-sharing feature](projects/03-web-testing-car-sharing/) | Manual · Web | Figma, Jira, DevTools | 63 tests designed, 52 run in Chrome and Firefox; 22 bugs in Jira; no-go release recommendation |
| 02 | [Test design for a car-sharing feature](projects/02-test-design-car-sharing/) | Test design | draw.io, Sheets | Mind map, flowchart, equivalence classes, boundary values, 7 test cases with calculated prices |
| 01 | [Regression testing of Urban Routes](projects/01-urban-routes-regression-testing/) | Manual · Web | Sheets, Chrome | 24 regression cases; 5 bugs (3 critical) with video and screenshot evidence |

**In progress:** web UI automation with Selenium WebDriver and the Page Object Model (Python), and the bootcamp's final project, which covers test theory, web, mobile and API testing.

## Skills

| Area | What I've practiced |
|---|---|
| Test design | Requirements analysis, gray-area detection, equivalence partitioning, boundary value analysis, checklists, test cases, mind maps, flowcharts |
| Manual testing | Regression, functional, UI/layout against Figma, cross-browser and responsive, mobile (Android emulator), app permissions |
| API testing | REST, Postman, apiDoc, status codes, JSON body validation, token authentication |
| Automation | Python, `pytest`, `requests`, reusable helpers, layered test structure |
| Defect management | Jira, reproducible bug reports, severity and priority, video and screenshot evidence, traceability between test cases and defects |
| Data and tools | SQL (PostgreSQL), Linux command line, log analysis with `grep`, Git, GitHub, GitHub Actions, Chrome DevTools |

## Other repositories

- [urban-grocers-api-tests](https://github.com/Ed-eng-a11/urban-grocers-api-tests): code for project 07
- [api_stand_tests](https://github.com/Ed-eng-a11/api_stand_tests): practice suite for user creation (`firstName` validation)

---

*Apps under test (Urban Routes, Urban Grocers, Urban.Lunch) are training applications provided by TripleTen.*
