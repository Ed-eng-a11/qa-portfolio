# 04 · API testing of Urban Grocers

**Manual REST API testing with Postman · August 2026 · Approved on the third submission**

> **Summary:** I turned two new backend requirements into 34 Postman test cases, built from equivalence classes and boundary values for every parameter. 19 cases failed, which I logged as 12 Jira reports. The "add products to a kit" endpoint answers malformed input with `500` instead of `400`. The "Order and Go" delivery service approves orders that are out of hours, overweight, over the product limit or missing required fields.

| | |
|---|---|
| **API under test** | Urban Grocers: `POST /api/v1/kits/:id/products` and `POST /order-and-go/v1/delivery` |
| **Techniques** | Equivalence partitioning, boundary values, positive and negative tests, status-code and response-body validation |
| **Tools** | Postman, apiDoc, backend requirements document, Jira |
| **Course module** | Sprint 4: API Testing |

## Context

Urban Grocers issued new backend requirements. I designed and ran tests for two of them:

- **Requirement 1, adding existing products to a kit.**
  - A kit holds at most 30 unique products.
  - A nonexistent product or a malformed body must return `400`.
  - A nonexistent kit must return `404`.
- **Requirement 2, the "Order and Go" delivery service.** It decides whether an order can be delivered (`isItPossibleToDeliver`) and calculates the host's and the client's delivery costs from:
  - the delivery time (accepted window: 8 to 22);
  - the number of products (up to 15, with a cost tier change at 9);
  - the products' weight (up to 6).

## Approach

1. Took the endpoint, method, headers and a sample body from **apiDoc**, and used the backend requirements to decide what to test.
2. Grouped the cases **by parameter**:
   - Requirement 1: kit ID, product ID, `quantity`, `productsList`, and the unique-product limit (29, 30 and 31 products).
   - Requirement 2: `deliveryTime`, `productsCount` and `productsWeight`, with their ranges and boundaries.
3. Where the requirements didn't define the expected status code, I wrote down my assumption in the test case. For example, a non-numeric kit ID should be rejected with `400`, and `quantity` must be a positive integer.
4. Sent each request in **Postman** (Requirement 1 cases on a newly created kit) and compared the status code, the message and the response fields with the expected values.
5. Logged each failure in **Jira** with steps, expected and actual results, priority, environment and video evidence.
6. Went through **two review cycles**:
   - added the missing cases;
   - stopped using `500` as an expected result;
   - reordered the classes by parameter;
   - validated both delivery costs;
   - gave the reviewers access to Jira.

## Results

| Requirement | Cases | Passed | Failed |
|---|---|---|---|
| 1 · Add products to a kit | 16 | 8 | 8 |
| 2 · Order and Go | 18 | 7 | 11 |
| **Total** | **34** | **15** | **19** |

What worked as specified:

- adding an existing product;
- a nonexistent kit (`404`);
- a nonexistent product, a string `quantity` and malformed JSON (`400`);
- 29 and 30 unique products accepted, and 31 rejected with `400` and the 30-item limit message;
- valid delivery times, weights and product counts at their boundaries, with the correct costs.

## Defects found

Some reports cover several cases with the same root cause, so the 19 failed cases map to 12 Jira reports (API-001 to API-012).

**Requirement 1: `POST /api/v1/kits/:id/products`**

| ID | Case | Request data | Expected | Actual |
|---|---|---|---|---|
| API-007 | Non-numeric kit ID | kit `id=abc` | Rejected, `400` (assumed) | `500 Internal Server Error` |
| API-008 | Product ID with the wrong data type | `"id": "tres"` | `400` | `500 Internal Server Error` |
| API-001 | `quantity` = 0 | `"quantity": 0` | Rejected (assumed: positive integers only) | Order accepted with quantity 0 |
| API-002 | Negative `quantity` | `"quantity": -3` | Rejected | Order accepted with a negative quantity |
| API-009 | `quantity` missing | `{"id": 3}` | `400` | `500 Internal Server Error` |
| API-010 | `productsList` is not an array | an object instead of an array | `400` | `500 Internal Server Error` |
| API-011 | Empty `productsList` | `"productsList": []` | `400` | `500 Internal Server Error` |
| API-012 | Body without `productsList` | `{}` | `400` | `500 Internal Server Error` |

**Requirement 2: `POST /order-and-go/v1/delivery`** (base body: `deliveryTime` 9, `productsCount` 5, `productsWeight` 2). In the Actual column, `true` is the value of `isItPossibleToDeliver`, and the costs are `hostDeliveryCost` and `clientDeliveryCost`.

| ID | Case | Changed value | Expected | Actual |
|---|---|---|---|---|
| API-003 | `deliveryTime` before the window | `7` | `200`, `isItPossibleToDeliver: false` | `200`, `true`, host cost 3, client cost 5 |
| API-003 | `deliveryTime` after the window | `23` | `200`, `isItPossibleToDeliver: false` | `200`, `true`, host cost 3, client cost 5 |
| API-005 | `deliveryTime` with the wrong data type | `"nueve"` (sent with `productsWeight` 6) | `400` | `200`, `true`, host cost 5, client cost 0 |
| API-004 | `deliveryTime` missing | *(omitted)* | `400` | `200`, `true`, host cost 3, client cost 0 |
| API-006 | `productsWeight` above the maximum | `6.1` | `200`, `isItPossibleToDeliver: false` | `200`, `true`, host cost 5, client cost 0 |
| API-006 | Negative `productsWeight` | `-2` | `200`, `isItPossibleToDeliver: false` | `200`, `true`, host cost 3, client cost 0 |
| API-005 | `productsWeight` with the wrong data type | `"dos"` | `400` | `200`, `true`, host cost 3, client cost 0 |
| API-004 | `productsWeight` missing | *(omitted)* | `400` | `200`, `true`, host cost 3, client cost 0 |
| API-003 | `productsCount` above the maximum | `16` | `200`, `isItPossibleToDeliver: false` | `200`, `true`, host cost 5, client cost 5 |
| API-005 | `productsCount` with the wrong data type | `"cinco"` | `400` | `200`, `true`, host cost 3, client cost 0 |
| API-004 | `productsCount` missing | *(omitted)* | `400` | `200`, `true`, host cost 3, client cost 0 |

Two patterns stand out:

- **Requirement 1:** the API returns `500` instead of `400` for malformed input, which means the server isn't validating it.
- **Requirement 2:** the delivery service didn't reject a single order in these tests. It accepts missing, out-of-range and wrongly typed values, and still reports that the order can be delivered.

## Reviewer feedback (summary)

- **Submission 1:** Jira wasn't accessible to the reviewer, and some required Requirement 2 cases were missing (missing `deliveryTime`, the `productsWeight` ranges, the `productsCount` boundaries).
- **Submission 2:** good progress and good reports with video evidence. Requested changes: don't use `500` as an expected result, review a case that expected `405`, group the classes by parameter, validate `clientDeliveryCost` and `hostDeliveryCost`, and review duplicated reports.
- **Submission 3:** all earlier comments addressed. Approved; the reviewer described the project as very complete.

## Skills shown

REST API testing with Postman · reading apiDoc and backend requirements · equivalence partitioning and boundaries for URL parameters and JSON bodies · documenting assumptions where requirements are silent · HTTP status codes (200, 400, 404, 500) · API bug reports in Jira · iterating on review feedback

## Deliverables (in Spanish)

The PDF opens in the browser, so you can read each file without downloading it. The original is the file I submitted.

| Deliverable | Read online | Original file |
|---|---|---|
| API test cases with results (Requirements 1 and 2) | [PDF](deliverables/api-test-cases_ES.pdf) | [xlsx](deliverables/api-test-cases_ES.xlsx) |
