# 3.d. Local storage strategies

## Kotlin frontend

| Storage type | Used for | Implementation | Reason | Responsible |
|---|---|---|---|---|
| SharedPreferences (JSON key/value) | Events snapshots | `CachedEventsStore` | Keep complete event lists by Firebase UID and `mine` filter | Daniel Vergara |
| SharedPreferences (JSON key/value) | Discover results | `CachedOrganizationsStore` | Keep a bounded number of saved searches per account | Camilo Castilla |
| SharedPreferences | My RSOs | `MyRsosCache` | Store joined/saved organization lists and timestamps | `lbaccit` |
| SharedPreferences | BQ1 pending telemetry | `AnalyticsOutboxStore` | Preserve up to 500 events for retry | Daniel Vergara |
| SharedPreferences | Fatal crashes | `PendingCrashStore` in `TelemetryCrashHandler.kt` | Save a minimal crash record synchronously | Daniel Vergara |
| SharedPreferences | Saved events, display mode | `CampusHomeViewModel` | Keep simple settings and favorites across sessions | Daniel Vergara (shared component) |
| Temporary local files | Organization cover camera photo | `GroupDetailsScreen` | Store a captured image in the app cache before upload | Kotlin team (shared UI) |

## Flutter frontend

> Classes are in `SENECApp-Frontend-Flutter/lib/`.

| # | Type | Where | Why | Responsible |
|---|---|---|---|---|
| L1 | **Relational database (SQLite, `sqflite`)** | `SqliteLocalStore`: the offline copy, one database file per account | Groups and events appear in several lists (My RSOs, Explore, all events, my events) and on their own pages. Tables `groups` and `events` store each one once; the lists are join tables (`group_lists`, `event_lists`) that keep their order and are read with a JOIN. `snapshots` records when each list was saved, for "Saved 2h ago". Rows that no list points to are pruned after 14 days, and sign-out deletes the account's file. | Nicolas Salazar |
| L2 | **Relational database (SQLite)** | `SqliteEventDraftStore`: table `event_drafts (account, group_id, body)` | A draft must survive the app closing, and it is committed to the database before the screen says "saved". One draft per account and group. | José Fonseca |
| L3 | **Relational database (SQLite)** | `SqliteCoverOutboxStore`: table `pending_covers (account, group_id, bytes BLOB, saved_at)` | The photo waiting to be uploaded is binary and must survive a restart; one row per account and group means a newer photo replaces an older pending one. | Daniel Vargas |
| L4 | **Local files** | `FileInsightStore`: one JSON file per account and insight, in the app's support folder | Insights are independent documents read whole; files are simple, and each write goes to a temporary file that is then renamed, so a crash never leaves a half-written file. | Daniel Vargas |
| L5 | **Key-value (`SharedPreferences`)** | Analytics queue (Nicolas), saved events per student (José), leave reminders and outdoor-mode setting (Daniel) | Small values read at start-up; no queries needed. | Nicolas Salazar, José Fonseca, Daniel Vargas |
