# 6. Local storage strategies

## Kotlin frontend

| Strategy | Feature / view | Implementation (file / class) | Why here | Responsible |
|---|---|---|---|---|
| SharedPreferences (key–value JSON) | Offline Events | `CachedEventsStore` | Keep complete event snapshots across app restarts, separated by user UID and `mine` filter. | Daniel Vergara |
| SharedPreferences (persistent outbox) | BQ1 analytics | `AnalyticsOutboxStore` | Save up to 500 pending telemetry events for reliable later delivery. | Daniel Vergara |
| SharedPreferences (key–value) | Saved Events / outdoor mode | `CampusHomeViewModel` | Remember bookmarks per user and display preferences. | Daniel Vergara |

**Decision:** These are small key–value datasets, so SharedPreferences is sufficient. We did not implement a relational local database. LruCache is RAM caching, not persistent storage.

## Flutter frontend

_To be completed by the Flutter team._

**Contributors:** Daniel Vergara (Kotlin).
