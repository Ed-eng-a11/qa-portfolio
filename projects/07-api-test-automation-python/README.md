# 07 · API test automation with Python and pytest

**Automated API testing · October 2026 · Approved**

> **Summary:** I automated a 9-case checklist for a grocery-delivery API in Python with `pytest` and `requests`. Each test creates its own user and authenticates with a Bearer token, and the code is split into configuration, data, request and test layers. All 4 negative tests fail because the API doesn't reject invalid kit names with `400`.

**Code:** [urban-grocers-api-tests](https://github.com/Ed-eng-a11/urban-grocers-api-tests)

| | |
|---|---|
| **Endpoint** | Urban Grocers `POST /api/v1/kits` (each kit belongs to a freshly created user, authenticated with a Bearer token) |
| **Tools** | Python 3, `requests`, `pytest`, PyCharm, Git, GitHub; GitHub Actions added after the review |
| **Course module** | Sprint 8: Introduction to Automated Testing |

## Context

Another QA engineer had written a 9-case checklist for the kit `name` field. The task was to automate it in Python, push the code to GitHub and submit the repository for review.

## What I built

- **A layered structure:**
  - `configuration.py` holds the URL and paths;
  - `data.py` holds the headers and bodies;
  - `sender_stand_request.py` holds the HTTP calls;
  - the test module holds the assertions.

  A change to the URL or a payload needs one edit.
- **Reusable helpers:** `get_kit_body`, `get_new_user_token`, `positive_assert` and `negative_assert_code_400`.
- **Positive tests** check for `201` and that the `name` in the response matches the one sent. **Negative tests** check for `400`.
- **Boundary and equivalence coverage:**
  - 1 and 511 characters (valid), 0 and 512 (invalid);
  - special characters, spaces and digits;
  - a missing parameter;
  - a number instead of a string (`123` vs `"123"`).
- Tests work on **copies** of the shared data, so they never change each other's input.

```python
def positive_assert(kit_body):
    kit_response = sender_stand_request.post_new_client_kit(kit_body, get_new_user_token())
    assert kit_response.status_code == 201
    assert kit_response.json()["name"] == kit_body["name"]


# Test 2. Maximum allowed length (511 characters)
def test_create_kit_511_letters_in_name_get_success_response():
    assert len(NAME_511_CHARS) == 511
    positive_assert(get_kit_body(NAME_511_CHARS))
```

## Results

| Metric | Value |
|---|---|
| Automated tests | 9 (5 positive, 4 negative) |
| Failing tests (last local run) | 4: empty name, 512 characters, missing `name`, numeric `name` |

The project brief says some tests are expected to fail. The 4 failures show that the API does not reject these invalid `name` values with `400`.

## Reviewer feedback (summary)

- The authentication flow is correct: create a user, get the `authToken` and send it in the right format.
- All nine scenarios are covered with exact lengths, `"123"` is distinguished from `123`, and the `name` key is removed to test its absence.
- The code is well organized, with request logic separate from assertions and copies of the data and headers.
- Suggestion: build the boundary strings with string multiplication so they're easier to read. The current version of the repository applies it.

## Skills shown

API test automation with Python, `requests` and `pytest` · maintainable test project structure · token authentication in tests · Git and GitHub · CI with GitHub Actions · technical documentation
