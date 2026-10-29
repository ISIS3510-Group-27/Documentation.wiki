# 4. Business questions

## Kotlin frontend — BQ1

| Item | Description | Responsible |
|---|---|---|
| **Question** | In which SENECApp features or screens do crashes and errors occur most frequently? | Daniel Vergara |
| **Type** | Type 1 — App Telemetry | Daniel Vergara |
| **Sprint** | Sprint 3 (BQ12 was the Sprint 2 BQ) | Daniel Vergara |
| **Why** | Compare errors and crashes by screen to prioritize reliability improvements. | Daniel Vergara |

### Analytics pipeline and data

`Kotlin app → SharedPreferences outbox → POST /api/v1/analytics/events → PostgreSQL analytics_events → bq1_errors_by_screen() → dashboard`

| Part | Responsible |
|---|---|
| Kotlin screen/error events, outbox, crash recovery and retries | Daniel Vergara |
| Backend ingestion, PostgreSQL queries and shared dashboard | Backend team |

- `screen_view`: Events, Event Details, Profile, Registration and Email Verification.
- `app_error` with `fatal=false`: nonfatal failures captured in Events, Event Details and Registration/Email Verification.
- `app_error` with `fatal=true`: uncaught JVM exceptions; original UUID and timestamp survive a restart. The screen is `unknown` if it cannot be determined reliably.
- Every event includes a UUID for server-side deduplication. No passwords, emails, messages or stack traces are sent.
- The query returns views, errors, crashes and errors per 1,000 views, grouped by screen.

**Dashboard:** https://35-170-175-16.sslip.io/dashboard  
**API:** `GET /api/v1/analytics/bq/1?days=7&app=kotlin` (admin Firebase token required).

### Verified evidence

The Android phone recorded `QUEUED`, `RECOVERED fatal records=1` and backend acknowledgments (`ACK accepted=1`). This confirms accepted event ingestion, **not yet** that the admin dashboard query was successfully displayed.

![BQ1 event delivery](images/sprint3/bq1-logcat.png)

![Fatal crash recovered and accepted after restart](images/sprint3/fatal-crash-recovery.png)

![Previously completed Android instrumented tests](images/sprint3/android-tests.png)

**Pending final evidence:** Open the real admin dashboard, filter BQ1 and `kotlin`, confirm data and add a screenshot. Profile errors are not currently attributed as nonfatal BQ1 events. Do not claim complete coverage of every screen.

## Flutter frontend

_Responsible: Flutter team. To be completed with its own new BQ and dashboard evidence._
