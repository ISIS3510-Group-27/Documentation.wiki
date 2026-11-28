# 5.b. Business questions

| BQ | Type | Responsible | Sprint | Purpose |
|---|---|---|---|---|
| BQ12 — Search filters | Type 2 | Daniel Vergara (Kotlin) | 2 | Find which filters students use before opening/joining groups |
| BQ1 — Errors and crashes | Type 1 | Daniel Vergara (Kotlin) | 3 | Locate app screens with more failures |
| **BQ6 — Entry points and joins** | **Type 3** | **Daniel Vergara (Kotlin)** | **4** | Compare joins from personalized recommendations vs. search |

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
