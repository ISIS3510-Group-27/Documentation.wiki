# 5. Eventual connectivity strategies

## Kotlin frontend

| Strategy | Feature / view | Implementation (file / class) | Why here | Responsible |
|---|---|---|---|---|
| Network falling back to cache | Events list | `CampusEventsRepository`, `CachedEventsStore`, `CampusEventsViewModel` | Users can browse previously loaded events without internet. | Daniel Vergara |
| Memory preview + network retry | Event Details | `CampusEventsViewModel`, `EventFeedScreen` | Keep available details visible if a refresh fails; server operations remain online-only. | Daniel Vergara |
| Persistent queue and retry | BQ1 analytics | `AnalyticsPipeline`, `AnalyticsOutboxStore`, `AppTelemetry` | Events recorded offline are sent after reconnection without blocking users. | Daniel Vergara |
| Safe network-only behavior | Registration and verification | `RegistrationViewModel` | Firebase operations require a connection; failures show a retryable error. | Daniel Vergara |

**Limitation:** Offline cold startup can fail during session validation. Profile does not yet have persistent offline storage.

## Flutter frontend

_To be completed by the Flutter team._

**Contributors:** Daniel Vergara (Kotlin).
