# 8. Caching strategies

## Kotlin frontend

| Strategy | Feature / view | Implementation (file / class) | Why here | Responsible |
|---|---|---|---|---|
| `android.util.LruCache` | Event Details opened from Events | `EventDetailsMemoryCache`, `CampusEventsViewModel` | Reuse recently fetched details and reduce repeated backend requests. | Daniel Vergara |

### Cache parameters

| Cache | Max size | Eviction policy | Invalidation | Why these values |
|---|---|---|---|---|
| Event details | 20 events | Least Recently Used (LRU) | 60-second TTL, confirmed check-in, or session end | Limit RAM usage while avoiding stale event information. |

**Behavior:** First access = `MISS` and network request; reopen within 60 seconds = `HIT`; older entry = `EXPIRED` and network request; full cache = `EVICTION` of the least recently used entry. Other entry points still use the backend.

**Evidence:** Debug logs use `tag:EventDetailsCache` (`HIT`, `MISS`, `EXPIRED`, `EVICTION`). _Add a Logcat screenshot showing these statuses._

## Flutter frontend

_To be completed by the Flutter team._

**Contributors:** Daniel Vergara (Kotlin).
