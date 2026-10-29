# 7. Multi-threading strategies

## Kotlin frontend

| Strategy | Feature / view | Implementation (file / class) | Why here | Responsible |
|---|---|---|---|---|
| `viewModelScope.launch` + `Dispatchers.IO` | Events | `CampusEventsViewModel`, `CampusEventsRepository` | Network and disk work run off the main thread; UI state is updated in the ViewModel. | Daniel Vergara |
| `SupervisorJob` + `Dispatchers.IO` + `Mutex` | BQ1 analytics | `AppTelemetry`, `AnalyticsPipeline` | Send queued events asynchronously and prevent concurrent flushes from losing data. | Daniel Vergara |
| `coroutineScope` with parallel `launch` | Home data loading | `CampusHomeViewModel.refresh()` | Fetch independent datasets concurrently, handling individual failures. | Shared Kotlin architecture |

**Evidence:** The BQ1 queue was flushed after reconnection (`ACK accepted=5`), while the app remained responsive. Tests also cover concurrent insertion during delivery.

## Flutter frontend

_To be completed by the Flutter team._

**Contributors:** Daniel Vergara (Kotlin); shared ViewModel architecture.
