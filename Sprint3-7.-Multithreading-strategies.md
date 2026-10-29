# 7. Multi-threading strategies

## Kotlin frontend

| Strategy | Function / component | Scope and dispatcher | Why it is useful | Responsible |
|---|---|---|---|---|
| Main → IO → Main | `CampusEventsViewModel.load()` / `CampusEventsRepository.load()` | `viewModelScope.launch` on Main, `withContext(Dispatchers.IO)` in repository | Fetch, parse and save Events without blocking the UI; publish `CampusEventsResult` on Main | Daniel Vergara |
| Main Safety in Profile | `SessionViewModel.loadProfile()` / `ProfileRepository.load()` | ViewModel's `viewModelScope` (Main), injected IO dispatcher for request and JSON parsing | Keep network work and parsing off the UI thread | Daniel Vergara |
| Concurrent child coroutines | `CampusHomeViewModel.refresh()` | Parent `viewModelScope.launch`, nested `coroutineScope` with five `launch` children | Load notices, schedule, interests, buildings and attendance concurrently | Daniel Vergara (shared ViewModel) |
| Application-level background tasks | `AppTelemetry` | `CoroutineScope(SupervisorJob() + Dispatchers.IO)` | Recover crashes, enqueue analytics and retry delivery across screens | Daniel Vergara |
| Synchronization | `AnalyticsPipeline` | Two coroutine `Mutex` locks, IO | Protect the outbox and prevent concurrent duplicate flushes | Daniel Vergara |
| Recovery ordering | `AppTelemetry` | `CompletableDeferred<Unit>` barrier | Normal analytics waits until crash records are recovered | Daniel Vergara |

**Cancellation and results:** ViewModel jobs are cancelled when no longer needed; Events avoids outdated responses. Repositories return typed results (`CampusEventsResult`, `UserProfile`). `SupervisorJob` isolates failed background analytics tasks. Firebase registration uses suspendable SDK callbacks rather than blocking Main.

**Evidence:** [Profile concurrency PR #31](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/31), [BQ1 PR #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/28). ProfileRepository tests cover dispatcher execution, cancellation and error propagation. No `async/await` is claimed.

## Flutter frontend

_Responsible: Flutter team. To be completed by the Flutter team._
