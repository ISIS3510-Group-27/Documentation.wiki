# 5.b. Business questions

| BQ | Type | Responsible | Sprint | Purpose |
|---|---|---|---|---|
| BQ12 — Search filters | Type 2 | Daniel Vergara (Kotlin) | 2 | Find which filters students use before opening/joining groups |
| BQ1 — Errors and crashes | Type 1 | Daniel Vergara (Kotlin) | 3 | Locate app screens with more failures |
| **BQ6 — Entry points and joins** | **Type 3** | **Daniel Vergara (Kotlin)** | **4** | Compare joins from personalized recommendations vs. search |
| BQ2 — Recommended groups joined / BQ3 — Free-block suggestions | Type 2 | Nicolas Salazar (Flutter) | 2 | Measure whether recommendations and "Free right now" suggestions lead to joins and interaction |
| BQ10 — Declining groups and re-engagement | Type 5 | Nicolas Salazar (Flutter) | 3 | Detect groups losing attendance and compare event reminders vs. group messages |
| **BQ6 — Entry points and joins, per group** | **Type 3** | **Nicolas Salazar (Flutter + backend)** | **4** | Show each group's leaders which entry points bring them their joins |
| BQ3 — Free-block interactions (leader view) | Type 2 | Daniel Vargas (Flutter + backend) | 2 | Show leaders when and where students with a free block interact with nearby events |
| BQ4 — Profile fields and joins | Type 3 | Daniel Vargas (Flutter + backend) | 3 | Tell leaders which profile fields are linked to more saves and joins |
| **BQ10 — Declining attendance, per group** | **Type 5** | **Daniel Vargas (Flutter + backend)** | **4** | Show each group's leaders whether their attendance is dropping and which re-engagement strategy brings members back |

## Daniel Vergara — BQ6 (new in Sprint 4)

**Question:** *Which entry point produces more joins: personalized recommendations, or search and filters?*

**Collection → processing → visualization:**

1. Kotlin sends `entry_point = recommendation` when a student opens a group from Profile/Compare; `search` when opened from Discover search/filters.
2. The backend records `group_viewed` and confirmed `group_joined` events.
3. `bq6_entry_points()` groups views and joins by entry point and calculates `joins / profile_views`.
4. `/dashboard` displays the comparison.

**Observed dashboard snapshot (November 26):**

| Source | Views | Joins | Joins / views |
|---|---:|---:|---:|
| Recommendations | 2,856 | 219 | **7.67%** |
| Search and filters | 902 | 31 | **3.44%** |

Recommendations had **188 more joins** and a **4.23 percentage-point higher** rate in this snapshot. **Limitations:** the screenshot did not show the date range or selected filters; the backend includes simulated/seeded analytics, and this aggregate rate is not a causal estimate. The deployed BQ6 query currently returns aggregate results even when a platform is selected in the dashboard.

**Code and evidence:** [Kotlin PR #44](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/44), [BQ6 implementation guide](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/sprint4/bq6.md), [backend query](https://github.com/ISIS3510-Group-27/SENECApp-Backend/blob/main/app/analytics/questions.py).

**Testing:** real group-detail navigation on a physical Xiaomi; join attribution verified with dedicated accounts in isolated PostgreSQL. The deployed AWS backend was not modified for this sprint.

<img width="1406" height="652" alt="bq6-production-results" src="https://github.com/user-attachments/assets/497dd991-879b-4113-98ed-5e26d277ca26" />

## Jose Fonseca — BQ6 frontend integration (Flutter)

**Type 3 question:** Which entry point produces more joins: personalized recommendations, or search and filters?

Live comparison opens details with `EntryPoint.recommendation` and the request ID belonging to that exact recommendations response. The existing detail and join repositories preserve those fields. Persisted/offline snapshots contain no request ID and cannot initiate attributed detail actions; reconnection must first obtain a live response.

**Contribution:** a new Flutter frontend entry point feeding the existing `group_viewed` / confirmed `group_joined` pipeline. The backend BQ6 aggregation and dashboard already existed; they are not newly implemented by this contribution. [Navigation code](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/features/compare_groups/compare_groups_screen.dart), [existing repository](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/data/repositories/groups_repository.dart).

**Production check (November 27):** AWS `/api/v1/health/db` returned HTTP 200 with database status OK. BQ6 without authentication returned HTTP 401. No verified test account or administrator dashboard session was available, so authenticated production ingestion/dashboard validation remains pending. Controlled requests must not be reported as real memberships or adoption. The Kotlin dashboard totals above are not Flutter test measurements.

**Controlled Android result:** native SQLite/offline/reconnect session passed; both captured detail and join requests used `recommendation` and the current fixture request ID. [Verification](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/verification.json). This proves frontend request construction, not production dashboard increments.

## Camilo Castilla — Group-level BQ6 (Kotlin)

**Where your members come from** lets an administrator of an approved group see which entry points brought students to that group before joining. The screen shows 90-day profile views, joins, share of joins and view-to-join rates by entry point. It also shows the campus rate for the corresponding entry point and increases since the previous eligible visit when both snapshots use the same reporting window.

The group view uses the shared BQ6 data through the group join-sources endpoint. The numbers describe recorded activity in the selected group and period. The comparison with campus is descriptive.

[New view](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#camilo-castilla--where-your-members-come-from-kotlin) · [Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47)

## Nicolas Salazar: BQ6 for one group (backend + Flutter)

**Type 3 question:** *Which entry point produces more joins: personalized recommendations, or search and filters?*

**Contribution.** Until Sprint 4 the answer existed only campus-wide on the admin dashboard. I made it answerable **for one group**, and put it in front of the people who can act on it, the group's leaders:

1. **Backend** ([PR #14](https://github.com/ISIS3510-Group-27/SENECApp-Backend/pull/14)): `entry_point_counts()` in `app/analytics/questions.py` is the BQ6 SQL extracted into one function with an optional `group_id` filter. The dashboard's `bq6_entry_points()` and the new leader endpoint **`GET /api/v1/groups/{id}/insights/join-sources`** (group admins only, 7–365 days, default 90) both use it, so they always count the same way. The endpoint returns views, joins, view-to-join rate and share of joins per entry point, the campus rate for the same entry point, and a one-sentence answer for the leader. This is the endpoint the Kotlin mirror view also uses.
2. **Flutter** ([PR #23](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/23)): the new view *Where your members come from* ([wiki 4](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#nicolas-salazar--where-your-members-come-from-flutter)).

**Collection → processing → visualization:** opening a group page sends its `entry_point` (and `rec_request_id` from a recommendation) → the backend records `group_viewed`, and a confirmed join records `group_joined` with the same entry point → `entry_point_counts()` groups them by entry point, filtered to the group → the leader's view shows them next to the campus rate.

**Example (local backend, seeded data, group AI & Machine Learning, 90 days):** 19 joins from 430 profile views. Recommendations brought 11 of the 19 joins (58%, view-to-join 7% vs. 8% campus), Explore 4 (2%, campus 2%) and search and filters 4 (5%, campus 3%). The seeded data is simulated, so this demonstrates the pipeline and the view, not real adoption.

**Testing:** backend tests check that one group's counts don't include other groups' traffic, the empty answer, and admin-only access (133 backend tests pass); 12 Flutter tests cover the view, its storage and its offline behavior.

## Daniel Vargas: BQ10 for one group (backend + Flutter)

**Type 5 question:** *Which active student groups show a decline in participation (>30% over four consecutive weeks), and which re-engagement feature produces the higher return to attendance rate: event reminders or group messages?*

**Contribution.** In Sprint 3 the BQ10 pipeline answered this campus-wide on the admin dashboard (decline detection, re-engagement jobs and `bq10_declining_groups()`, by Nicolas Salazar). I made it answerable **for one group**, for the people who can act on it, the group's leaders:

1. **Backend** ([PR #15](https://github.com/ISIS3510-Group-27/SENECApp-Backend/pull/15)): new endpoint **`GET /api/v1/groups/{id}/insights/health`** (group admins only). It reuses `weekly_attendance()`, `is_declining()` and `case_summary()` from the re-engagement service and `bq10_declining_groups()` from the analytics pipeline. It returns the group's last 8 weeks of check-ins, the average before and after, the decline percentage, whether the group is declining, its re-engagement case when there is one, and the campus-wide return rate of each strategy.
2. **Flutter** ([PR #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/28)): the new view *Group health* ([wiki 4](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#daniel-vargas--group-health-flutter)).

**Collection → processing → visualization:** students check in to events with QR and GPS → each check-in is stored as attendance → the backend counts attendance per week for the group and checks the decline rule (each of the last 4 weeks below the average of the 4 before, and more than 30% lower) → the leader sees the weekly chart, the status, the group's re-engagement case and which strategy works better on campus.

**Example (local backend, demo attendance data I created for testing, group Tennis Uniandes):** weekly check-ins 8, 8, 8, 8, 3, 3, 2, 2. The average went from 8 to 2.5 per week, a 69% drop, so the view shows "Attendance is dropping". The data is made up for the test, so this demonstrates the pipeline and the view, not real adoption.

**Testing:** 4 backend tests (decline detected, steady group, open re-engagement case, admin-only access) and 13 Flutter tests for the view, its Hive storage, its cache and its offline behavior. Tested on a physical Samsung Galaxy A51.
