# 3.e. Multi-threading strategies

## Kotlin frontend

| Strategy | Function / component | Scope and dispatcher | Why it is useful | Responsible |
|---|---|---|---|---|
| Main → IO → Main | `CampusEventsViewModel.load()` / `CampusEventsRepository.load()` | `viewModelScope.launch` on Main, `withContext(Dispatchers.IO)` in repository | Fetch, parse and save Events without blocking the UI; publish `CampusEventsResult` on Main | Daniel Vergara |
| Main Safety in Profile | `SessionViewModel.loadProfile()` / `ProfileRepository.load()` | ViewModel's `viewModelScope` (Main), injected IO dispatcher for request and JSON parsing | Keep network work and parsing off the UI thread | Daniel Vergara |
| Concurrent child coroutines | `CampusHomeViewModel.refresh()` | Parent `viewModelScope.launch`, nested `coroutineScope` with five `launch` children | Load notices, schedule, interests, buildings and attendance concurrently | Daniel Vergara (shared ViewModel) |
| Application-level background tasks | `AppTelemetry` | `CoroutineScope(SupervisorJob() + Dispatchers.IO)` | Recover crashes, enqueue analytics and retry delivery across screens | Daniel Vergara |
| Synchronization | `AnalyticsPipeline` | Two coroutine `Mutex` locks, IO | Protect the outbox and prevent concurrent duplicate flushes | Daniel Vergara |
| Recovery ordering | `AppTelemetry` | `CompletableDeferred<Unit>` barrier | Normal analytics waits until crash records are recovered | Daniel Vergara |
| Main → IO → Main | `OrganizationsViewModel.search()` / `OrganizationsRepository.load()` | The ViewModel starts a coroutine for the selected search. The repository performs paginated requests, JSON parsing and snapshot storage on its IO dispatcher. The resulting state is then published to Compose on Main. A previous search job is cancelled when the user changes the query. | Keep network and storage work away from the UI thread and avoid displaying an outdated search response. | Camilo Castilla |

**Cancellation and results:** ViewModel jobs are cancelled when no longer needed; Events avoids outdated responses. Repositories return typed results (`CampusEventsResult`, `UserProfile`). `SupervisorJob` isolates failed background analytics tasks. Firebase registration uses suspendable SDK callbacks rather than blocking Main.

**Evidence:** [Profile concurrency PR #31](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/31), [BQ1 PR #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/28). ProfileRepository tests cover dispatcher execution, cancellation and error propagation. No `async/await` is claimed.

## Flutter frontend

> Classes are in `SENECApp-Frontend-Flutter/lib/`.

| # | Type | Where | Why | Responsible |
|---|---|---|---|---|
| M1 | **Isolates** (`compute`, `Isolate.run` on phones) | `BackgroundJson`: backend answers over 16 KB, and cached lists read from or written to SQLite | Flutter draws a frame every 16 ms on the main isolate; decoding a long list there makes scrolling stutter. Below 16 KB the work stays inline, because starting an isolate costs about a millisecond. The result comes back with `Isolate.exit`, without copying. | Nicolas Salazar |
| M2 | **Isolates** (`compute`) | `CoverCompressor` (photo resized to 1,280 px, JPEG quality 80) and `FileInsightStore` (decoding stored insights) | Re-encoding a camera photo takes far longer than a frame. | Daniel Vargas |
| M3 | **Future with handlers + async/await** | `CoverCache.prefetch` | Each cover download is a Future with `then` (count it) and `catchError` (one missing photo doesn't stop the rest); batches of 3 are awaited one after another, so at most 3 downloads run at once. My RSOs shows immediately while this runs in the background. | Nicolas Salazar |
| M4 | **Streams** | `ConnectionStatus.reconnected` (Nicolas); `CoverOutbox.results` and its upload on reconnection (Daniel); ambient light sensor for outdoor mode (Daniel); push taps and arrivals (Nicolas) | Events that happen over time and that several listeners react to. | Nicolas Salazar, Daniel Vargas |
| M5 | **Futures with async/await** | Every repository call; `Future.wait` loads memberships, inbox, attendance and saved events in parallel at start-up; drafts are awaited into SQLite before the screen confirms | Network and disk never block the screen. | Nicolas Salazar, José Fonseca, Daniel Vargas |
