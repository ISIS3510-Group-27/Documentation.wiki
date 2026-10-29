# 4. Business questions (BQs)

**Dashboard:** https://35-170-175-16.sslip.io/dashboard  
**Backend endpoint:** `GET /api/v1/analytics/bq/1?days=1&app=kotlin` (admin access required).

## Kotlin frontend

| BQ | Type | Question | Made by |
|---|---|---|---|
| BQ1 | Type 1 — App Telemetry | In which SENECApp features or screens do crashes and errors occur most frequently? | Daniel Vergara |

**Rationale:** Screen views and error counts help identify which parts of the app need reliability improvements. BQ12 belonged to Sprint 2; BQ1 is the new Sprint 3 question.

## Flutter frontend

_To be completed by the Flutter team._

## Data collected per BQ

| BQ | Event / data sent by the app | Screen that sends it |
|---|---|---|
| BQ1 | `screen_view`: screen name and technical metadata. | Events, Event Details, Profile, Registration, Email Verification |
| BQ1 | `app_error`: feature, exception type, `fatal=false`. | Events, Event Details, Registration, Email Verification |

**Pipeline:** Android app → persistent outbox → `POST /analytics/events` → backend database → `bq1_errors_by_screen()` → dashboard. Every event has a UUID to avoid duplicates; no personal data is sent.

**Evidence:** The phone showed `QUEUED` and `ACK accepted=1/5`; the Android instrumented tests passed.

![BQ1 delivery in Logcat](images/sprint3/bq1-logcat.png)

![Android instrumented tests](images/sprint3/android-tests.png)

**Pending:** Confirm new records in `analytics_events` and capture the BQ1 dashboard chart. Fatal crash tracking and Profile error attribution are not implemented yet; the current BQ1 data covers nonfatal errors only.

**Contributors:** Daniel Vergara (Kotlin); backend integration by the backend team.
