# 4. New views

## Daniel Vergara — Compare Recommended Groups (Sprint 4, Kotlin)

From **Profile → Compare recommended groups**, students can select **two different recommended organizations** and compare their names, images, categories, member counts, descriptions and recommendation reasons. Returning from a group detail keeps the selections when possible.

**Why this view?** Students can make a more informed choice instead of opening recommendations one by one. It is different from the Profile and recommendation views of Sprint 2.

**Quality strategies:** coroutines for network/local loading; ObjectBox for a per-user offline snapshot; Coil image caching; offline comparison in read-only mode with a `Retry` option. Actions that need the backend remain disabled when offline.

**Code:** [`CompareRecommendedGroupsScreen.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/CompareRecommendedGroupsScreen.kt). **Evidence:** [PR #43](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/43) and [test guide](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/sprint4/compare-recommended-groups.md).

**Testing:** physical Xiaomi 25078RA3EL, online/offline navigation, two selections, return from detail and reconnection; debug build, 231 unit tests and seven instrumented tests passed at implementation time.

<img width="360" alt="Two recommended groups compared on the Xiaomi" src="https://github.com/user-attachments/assets/378e4c81-36ed-4882-8093-0df0682bb252" />

**Mirror requirement:** The Flutter subgroup must implement the equivalent view and behavior. Do not mark the mirror as complete without checking it.

*Other team members: add one new view per member, including screenshots and responsible person.*

## Jose Fonseca — Compare Recommended Groups (Flutter)

Flutter mirror of Daniel Vergara's Kotlin comparison: **Profile → Compare recommended groups**. Select two different recommended organizations and compare names, category, members, description, images and recommendation reasons. Returning from detail preserves available selections. The screen follows the existing Flutter theme and components, including narrow-screen layouts.

**Code:** [screen](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/features/compare_groups/compare_groups_screen.dart), [view model](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/features/compare_groups/compare_groups_view_model.dart). Implementation blocks: `5b4a063`, `1ab0d3f`, `20ac47f`. This is a new Flutter view using existing recommendations and detail/join services, without backend modifications.

**Flutter verification (November 27):** 338 unit/widget tests passed, static analysis clean, plus a successful profile-mode Android emulator session with real SQLite and connectivity toggles. An in-memory controlled backend verified detail/join attribution without production writes. This is **not physical-phone or authenticated AWS validation**. [Verification JSON](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/verification.json).

<img width="300" alt="Flutter comparison online — emulator and controlled data" src="https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/online.png" />
<img width="300" alt="Flutter comparison offline — disabled details" src="https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/offline.png" />
<img width="300" alt="Flutter comparison reconnected — enabled details after live refresh" src="https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/reconnected.png" />

## Camilo Castilla — Where your members come from (Kotlin)

From **Group details → Leader tools → Where your members come from**, administrators of approved groups can see how students found their group before joining. The view shows 90-day profile views, joins and conversion, with a breakdown by entry point, campus conversion rates and increases since the previous eligible visit.

**Implemented strategies.** A two-minute, eight-group memory cache serves fresh results without a request. When it expires, the repository starts the network request while reading the saved snapshot and shows the saved results first. ObjectBox stores account-scoped snapshots and their related source rows. Visits within six hours replace the most recent snapshot, and the app keeps up to 12 snapshots per account and group. The screen supports pull-to-refresh, opens offline when a copy exists and refreshes automatically when connectivity returns.

**Verification.** Unit tests cover snapshot retention and account isolation, saved-to-live results, cache hits, offline behavior and reconnection. The app records screen load times and errors using the existing telemetry.

**Group administrator account to see and test new screen:** (`n.salazars@uniandes.edu.co`).

**Code:** [Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47).

**Android emulator screenshots (demo data)**

<img width="350" alt="Join-source insights overview on the Pixel 4a emulator" src="https://github.com/user-attachments/assets/38a50ae3-62bc-4780-b1da-bf9010f56978" />
<img width="350" alt="Join sources by entry point with demo data" src="https://github.com/user-attachments/assets/c246c4da-4cd8-4243-a36c-66b5cdf9e808" />

## Nicolas Salazar - Where your members come from (Flutter)

**What it is.** A new view for group leaders that answers **BQ6** for their own group: which entry points (recommendations, search and filters, Explore, notifications, event pages, direct links) bring the group its joins, and how well each one converts compared with the whole campus.

**How to reach it.** Group page of a group you lead → *You lead this group* → **Where your members come from**.

**What it shows**

- Joins, profile views and the share of views that end in a join, for the last 90 days.
- The BQ6 answer for the group, and the campus-wide answer under it.
- One card per entry point: its joins, its share of the group's joins (bar), its views, and its view-to-join rate next to the campus rate for the same entry point.
- "+N" next to an entry point when it brought new joins since the leader's previous visit, and "Compared with your visit … ago".

**Code.** `lib/features/join_sources/` (screen and view model), `lib/data/repositories/join_sources_repository.dart`, `lib/data/local/join_history_store.dart`, `lib/data/models/join_sources.dart`. Backend: `GET /api/v1/groups/{id}/insights/join-sources` (group admins only), which reuses the dashboard's BQ6 query filtered to the group.

**Strategies in this view**

| Strategy | How |
|---|---|
| Caching | Stale-while-revalidate: an `LruCache` in memory (8 groups, 2-minute expiry) answers a quick reopen with no request; otherwise the saved answer shows at once while the backend refreshes it. |
| Local storage | Relational SQLite (`join_history_v1.db`): `join_snapshots` and `join_snapshot_sources` (foreign key, `ON DELETE CASCADE`), written in one transaction; visits within 6 h merged, last 12 kept, per account. |
| Multithreading | `JoinSourcesRepository.watch` is an `async*` Stream: the request starts first, the database is read while it's in flight, and the screen gets the saved answer, then the fresh one. |
| Eventual connectivity | Offline: the saved answer with its age; pull-to-refresh explains instead of failing; the view refreshes by itself when the connection returns; a first visit offline explains why it needs a connection. |

| 1. Entry point | 2. Online | 3. Offline: saved copy |
|---|---|---|
| <img width="540" height="1200" alt="nicolas-1-entry-leader-tools" src="https://github.com/user-attachments/assets/f5d760b6-54e7-4dca-be92-06a3c9d3f912" /> | <img width="540" height="1200" alt="nicolas-2-online" src="https://github.com/user-attachments/assets/c48713c5-1589-4716-91b2-24656285c9b8" /> | <img width="540" height="1200" alt="nicolas-3-offline-saved-copy" src="https://github.com/user-attachments/assets/cbeed6dd-775f-4dbc-a7b3-885fd109a0db" />|

| 4. Offline: pull to refresh | 5. Back online: refreshed by itself |
|---|---|
| <img width="540" height="1200" alt="nicolas-4-offline-pull-to-refresh" src="https://github.com/user-attachments/assets/cec22fc3-8130-45c8-91d0-2094a459b208" /> | <img width="540" height="1200" alt="nicolas-5-back-online-refreshed" src="https://github.com/user-attachments/assets/663fadfb-f99d-4b6e-b4e1-5f09d1694148" />|

In 3 the app was restarted in airplane mode, so the view opened from SQLite ("Saved … on this phone"). In 5 the network came back while the view was open: it reloaded by itself and the saved-copy notes went away.

