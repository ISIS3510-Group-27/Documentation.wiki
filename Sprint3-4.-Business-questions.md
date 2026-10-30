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

<img width="956" height="564" alt="Captura de pantalla 2026-10-28 210654" src="https://github.com/user-attachments/assets/6073e79a-086f-4313-970a-494f4982f6bf" />

<img width="956" height="564" alt="Captura de pantalla 2026-10-29 112136" src="https://github.com/user-attachments/assets/c1468882-f51e-47b8-a4ef-b03718d67b2d" />

<img width="959" height="640" alt="Captura de pantalla 2026-10-29 152240" src="https://github.com/user-attachments/assets/e68e7021-bcf3-4397-a5d6-33180ae04b6c" />




The Android phone recorded `QUEUED`, `RECOVERED fatal records=1` and backend acknowledgments (`ACK accepted=1`). This confirms accepted event ingestion, **not yet** that the admin dashboard query was successfully displayed.

Luciana Bacci T: 
**BQ7 (Type 3):** *In the join flow, at which step do students abandon: after opening a group profile, or after opening the join form?*

- **Decision it supports:** where to improve the join flow (profile content vs. the form itself).
- **Events:** `group_viewed` (server, `is_member = false`) → `join_form_opened` (app, `group_id`, `join_attempt_id`) → `group_joined` (server, same `join_attempt_id`).
- **How they are linked:** the app generates a UUID when the "Join RSO" dialog opens and sends it both in the event and in `POST /groups/{id}/join`.
- **Implementation detail:** the analytics queue sends events without a session, but the BQ7 query matches the steps by user, so `join_form_opened` is first sent with the signed-in API client; the anonymous queue is only the fallback (same `event_id`, so no duplicates).
- **Dashboard:** `/analytics/bq` → BQ7.



## Flutter frontend

_Responsible: Flutter team. To be completed with its own new BQ and dashboard evidence._
