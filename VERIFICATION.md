# Verification Plan

## Core slice

A student searches for a bathroom, submits a new bathroom discovery when no result exists, a Facilities Reviewer approves it, and the student searches again to find the approved bathroom with its exact floor and location.

## Acceptance tests

| Test | Expected result | Status |
|---|---|---|
| Search for Library | MLK Library appears with second-floor and Room 252 details | PASS |
| Search for Demo Hall 913 before submission | No matching bathroom appears | PASS |
| Student submits a bathroom discovery | The submission is recorded as Pending review | PASS |
| Student searches again before approval | The bathroom still does not appear | PASS |
| Student attempts to approve the submission | Reviewer controls are unavailable to the student | PASS |
| Reviewer opens the review queue | The pending discovery appears for review | PASS |
| Reviewer approves the discovery | The bathroom becomes searchable in the same browser profile | PASS |
| Student searches after approval | Demo Hall 913 appears with its submitted floor and exact location | PASS |
| Student rates a bathroom | The rating is saved in the demo browser | PASS |
| Student reports an issue | The report is submitted for reviewer review and does not automatically change the listing | PASS |

## Controls

The main control is that student discoveries do not publish automatically. A submission remains Pending until an authorized Facilities Reviewer approves it.

The student cannot approve, reject, or publish a bathroom through the visible interface.

## Known limitations

- Campus sign-in is simulated with demo accounts.
- Device location and distance are simulated.
- Data is stored in browser storage.
- The student and reviewer must use the same browser profile for the approval handoff.
- The application does not have a shared production database.
- Server-side authorization cannot be fully verified in this prototype.
- The bathroom data is a fixed snapshot and is not automatically updated when campus conditions change.
- Real-time bathroom availability and live walking directions are not included.

## Build verdicts

- **BUILD:** Search, filters, bathroom details, ratings, issue reports, bathroom discoveries, and reviewer approval.
- **STUB:** Demo sign-in, simulated location, and fixed SJSU bathroom dataset behind real search interfaces.
- **FAKE:** Hard-coded distance and map-style visual elements.
- **CUT:** Live SJSU single sign-on, live GPS, indoor navigation, campus-wide publishing, and shared backend persistence.

## Authorization limitation

The prototype hides reviewer controls from students, but it does not have a real backend API. Therefore, we cannot prove that a student could not bypass the interface by changing an ID in the address bar or sending a direct request.

A production version would require server-side role authorization and should return `403 Forbidden` without changing the database when a student attempts to approve a submission.

## AI disclosure

ChatGPT/Codex assisted with implementation, styling, testing, and documentation. The running application does not use AI to generate bathroom data, approve submissions, or make decisions.

## Sources

- [SJSU PRIDE Center bathroom map](https://www.sjsu.edu/pride/resources/trans-intersex/bathroom-map.php)
- [SJSU Campus Utilization Report](https://www.sjsu.edu/fdo/docs/SJSU_Campus_Utilization_Report.pdf)

The project team modeled and verified the bathroom records used in the prototype, but official campus conditions can change.
ChatGPT helped build the prototype, but the running app does not use AI to generate bathroom data or make approval decisions.
