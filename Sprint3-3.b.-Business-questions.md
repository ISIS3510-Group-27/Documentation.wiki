# 3.b. Business questions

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

---


## Kotlin frontend — BQ11

| Item | Description |
|---|---|
| Question | Which screens have the highest average load time, broken down by device model and OS version? |
| Type | Type 1 — App telemetry |
| Responsible | Camilo Castilla |
| Rationale | Identify slow screens and determine whether the problem is concentrated on particular devices or Android versions. |

The Kotlin app measures loading in Discover and Group Detail. Timing ends after the first meaningful frame containing the requested content. The app sends the duration as `load_time_ms` in a `screen_view` event, together with the screen, device model and OS version.

The existing analytics outbox keeps the event when delivery fails and retries it later. The backend's BQ11 query calculates average and 90th-percentile load time by screen, plus a breakdown by device model and OS version.

API: `GET /api/v1/analytics/bq/11?days=7&app=kotlin`
Dashboard: `https://35-170-175-16.sslip.io/dashboard`

Implementation evidence: PR #33.
Result evidence: [Add a screenshot of the BQ11 response with real Kotlin app data.]
## Flutter frontend

| BQ | Type | Question | Made by | Rationale |
|---|---|---|---|---|
| BQ4 | 3 | Which fields of a group profile are most correlated with students saving or joining the group? | Daniel Vargas | Until now the answer was only on the admin dashboard. Daniel added a leader-facing endpoint (`/groups/{id}/insights/profile`) and the *Profile tips* screen, so the people who can fill those fields see which ones matter and which their group is missing. |
| BQ10 | 5 | Which active student groups show a decline in participation (attendance down more than 30% over four consecutive weeks), and which re-engagement feature brings more members back: event reminders or group messages? | Nicolas Salazar | Attendance, the input of BQ10, comes from QR check-ins, which happen at venues with poor signal. A check-in without signal used to fail and only counted if the student remembered to scan again later, under-counting attendance. Check-ins are now kept on the phone and sent when the connection returns, so the decline BQ10 detects is real and not a coverage gap. |
| BQ1 | 1 | In which SENECApp features or screens do crashes and errors happen most often? | José Fonseca | Publishing an event can now fail in new ways (offline, an answer lost on the way). José's event drafts report every publishing failure to analytics under the Create event screen, so BQ1 shows how often publishing fails, separately from the rest of the Events feature. |

### Analytics pipeline and data

Both questions use the same pipeline as every other SENECApp question: the app produces the data, the backend stores it in the one PostgreSQL database, and a SQL query answers it on demand.

| BQ | Data the app produces | Stored as | Answered by |
|---|---|---|---|
| BQ4 | Every group page opened records which profile fields were filled at that moment; saves and joins are recorded with the group | `group_viewed` (with `profile`), `group_saved`, `group_joined` in `analytics_events` | `bq4_profile_fields` in `app/analytics/questions.py`. The same query feeds the dashboard and the leader endpoint `GET /groups/{id}/insights/profile` (Daniel), which compares it with the group's own profile |
| BQ1 | Every screen view, and every error a student sees, with its screen; event-publishing failures from the drafts are reported under `create_event` (Events feature) | `screen_view` and `app_error` in `analytics_events` | `bq1_errors_by_screen` in `app/analytics/questions.py`: errors per 1,000 screen views, per screen and per feature |
| BQ10 | QR check-ins (attendance), event reminders and group messages sent to declining groups | `event_attendance` rows; `reengagement_cases` (one per declining group, randomly assigned to reminders or messages) | `bq10_declining_groups` in `app/analytics/questions.py`, with the nightly re-engagement job |

### Some dashboard images
<img width="469" height="627" alt="image" src="https://github.com/user-attachments/assets/7c523d7a-c109-43ac-b84b-e42e314daa1b" />
<img width="462" height="478" alt="image" src="https://github.com/user-attachments/assets/66cd7a6b-b5b7-4d1e-89d5-578a6d1be459" />


