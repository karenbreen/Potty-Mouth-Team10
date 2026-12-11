# Verification Plan

## Core slice

A student submits a new bathroom location, a Facilities Reviewer approves it, and the student finds the approved bathroom with its exact floor and location.

## Acceptance tests

| Test | Expected result | Status |
|---|---|---|
| Search Library | MLK Library, second floor, Room 252 appears | PASS |
| Search Demo Hall 913 before submission | No result appears | PASS |
| Student submits a bathroom | Submission becomes Pending | PASS |
| Student attempts to publish | Student cannot approve or publish | PASS |
| Reviewer approves submission | Bathroom becomes searchable | PASS |
| Student submits a review | Review remains Pending | PASS |
| Reviewer approves review | Review appears in bathroom details | PASS |

## Known limitations

- SJSU login is simulated.
- Location and distance are simulated.
- Data is stored in browser storage.
- The app does not yet have a shared production database.
- Server-side authorization cannot be fully verified.

## Sources

- SJSU PRIDE Center bathroom map
- SJSU Campus Utilization Report

## AI disclosure

ChatGBT helped build the prototype, but the running app does not use AI to generate bathroom data or make approval decisions.
