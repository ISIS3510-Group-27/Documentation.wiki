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

> **Screenshot to add:** BQ6 dashboard counts (219 vs. 31), after cropping any admin token. Upload to GitHub Wiki and paste the generated image link here.

<!-- IMAGE SLOT: Upload the BQ6 dashboard screenshot showing counts for 'recommendation' and 'search'. Crop/redact any administrator token, account details or sensitive fields before uploading to GitHub Wiki. -->

*Other team members must add their new Sprint 4 BQs (one different BQ per person) and identify their Sprint 1 BQ where possible.*
