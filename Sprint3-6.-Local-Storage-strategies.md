# 6. Local storage strategies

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

**Decision:** SharedPreferences is appropriate for small key/value snapshots and settings. Large structured datasets would be better served by a local database. The app does **not** claim to have implemented a relational offline database. `LruCache` is in-memory caching, not persistent storage.

## Flutter frontend

_Responsible: Flutter team. To be completed by the Flutter team._
