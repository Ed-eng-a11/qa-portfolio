# 06 · Server log analysis and SQL queries

**Linux command line + PostgreSQL · October 2026 · Approved**

> **Summary:** I used `grep` and regular expressions on a remote server to find the requests from an IP range and to isolate a day's `400` and `500` errors into separate files, as the first step of a bug investigation. I then wrote four PostgreSQL queries (aggregation, `HAVING`, `CASE`, `JOIN` and date ranges) against a Chicago taxi database.

| | |
|---|---|
| **Environment** | Remote server with web logs (`logs/2019/12`) and a PostgreSQL database of Chicago taxi trips |
| **Tools** | Bash (`grep`, `mkdir`, output redirection), SQL |
| **Course module** | Sprint 7: Database Fundamentals |

## Context

The project had two parts:

1. **Console.** Find the requests from IP addresses that start with `233.201` in a remote server's logs. Then isolate the records from December 30, 2019, and split the `400` and `500` errors into separate files, the way you would when investigating a production bug.
2. **Database.** Answer four questions with queries on taxi companies, trips and weather in Chicago.

## Console

```bash
# Exercise 1: requests from IPs starting with 233.201 (the dot is escaped to match it literally)
grep -rh "^233\.201" ~/logs/2019/12

# Exercise 2: isolate one day's requests and split them by status code
mkdir bug1
mkdir bug1/events
grep -rh "\[30/12/2019:" logs/2019/12 > bug1/main.txt
grep 'HTTP/1.1" 400 ' bug1/main.txt > bug1/events/400.txt
grep 'HTTP/1.1" 500 ' bug1/main.txt > bug1/events/500.txt
```

Exercise 1 returned 2 requests (a `DELETE /events` with `403` and a `PATCH /users` with `400`). The status-code patterns are anchored to `HTTP/1.1"`, so a `400` or `500` inside the response size isn't matched.

## SQL

```sql
-- 1. Number of cars
SELECT COUNT(DISTINCT vehicle_id) AS cnt
FROM cabs;

-- 2. Companies with fewer than 100 cars
SELECT company_name, COUNT(DISTINCT vehicle_id) AS cnt
FROM cabs
GROUP BY company_name
HAVING COUNT(DISTINCT vehicle_id) < 100
ORDER BY cnt DESC;

-- 3. Weather on November 5, 2017, labeled Bad (rain or storm) or Good
SELECT ts,
       CASE
           WHEN description ILIKE '%rain%' OR description ILIKE '%storm%' THEN 'Bad'
           ELSE 'Good'
       END AS weather_conditions
FROM weather_records
WHERE ts >= '2017-11-05 00:00:00'
  AND ts <  '2017-11-06 00:00:00'
ORDER BY ts;

-- 4. Trips per company on November 15–16, 2017
SELECT cabs.company_name AS company_name,
       COUNT(trips.trip_id) AS trips_amount
FROM trips
INNER JOIN cabs ON trips.cab_id = cabs.cab_id
WHERE trips.start_ts >= '2017-11-15 00:00:00'
  AND trips.start_ts <  '2017-11-17 00:00:00'
GROUP BY cabs.company_name
ORDER BY trips_amount DESC;
```

| Query | Result |
|---|---|
| 1 · Number of cars | 5,500 |
| 2 · Companies with fewer than 100 cars | 51 companies (the largest, Nova Taxi Affiliation Llc, with 97) |
| 3 · Weather on Nov 5, 2017 | 24 hourly records: 16 Good, 8 Bad |
| 4 · Trips per company, Nov 15–16, 2017 | 64 companies (top: Flash Cab, 19,558 trips) |

| Query 3 result | Query 4 result |
|---|---|
| <img src="evidence/query3-weather-result.png" alt="Query 3 result" width="480"> | <img src="evidence/query4-trips-per-company-result.png" alt="Query 4 result" width="300"> |

Queries 3 and 4 use half-open date ranges (`>=` start, `<` next day), so the whole last day is included without boundary errors.

## Reviewer feedback (summary)

- Console: the IP pattern is correct because the dot is escaped, and the `400`/`500` filters are well anchored.
- SQL: good choices with `COUNT(DISTINCT)`, `ILIKE` and the date range that includes all of the 16th. The reviewer described the work as more refined than usual at this stage.
- To improve: filter as early as possible in a command chain, use `wc`, `head` or `tail` on long outputs, and check that pasted rows match the count the console reports.

## Skills shown

Linux command line on a remote server · log analysis with `grep` and regular expressions · SQL aggregation, `GROUP BY`/`HAVING`, `CASE`, `JOIN` · date and time ranges

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| Commands, log output and query results | [PDF](deliverables/commands-and-queries_ES.pdf) | [docx](deliverables/commands-and-queries_ES.docx) |
