# 5.e. Multithreading strategies

## Daniel Vergara — Compare Recommended Groups (Sprint 4, Kotlin)

| Component | Strategy | Why |
|---|---|---|
| `GroupRecommendationsViewModel.loadForComparison()` | Avoids starting another load while one is already running. | Prevent duplicated requests and inconsistent UI updates. |
| `loadProfileRecommendations()` | Parent coroutine uses `supervisorScope` with child `async` tasks for network and ObjectBox; results are collected with `await()`. | Network and local reading can run concurrently. |
| `GroupRecommendationsRepository.load()` and `ProfileRecommendationsStore` | I/O operations run with `Dispatchers.IO`. | Database/network work does not block the Main thread. |
| Compose UI | ViewModel publishes state back on Main. | UI remains responsive. |

This pattern began in the Sprint 3 improvements and is **reused by the new Sprint 4 comparison feature**; it is not a second artificial concurrency implementation.

**Code:** [`GroupRecommendationsViewModel.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/GroupRecommendationsViewModel.kt). [Guide and device verification](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/sprint4/compare-recommended-groups.md).

**Viva Voce:** Show the two `async` tasks, explain `await()` and cancellation, and demonstrate an offline result on the Xiaomi.

*Other teammates should add their new-feature concurrency strategies.*

## Jose Fonseca — Flutter asynchronous loading

[CompareGroupsViewModel](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/features/compare_groups/compare_groups_view_model.dart) uses Dart Futures and `async`/`await`. `_fetch()` starts the local read alongside the network operation, prefers live results and uses a valid copy only under the supported failure/offline conditions. `load()` shares one in-flight Future, preventing duplicated requests even with synchronous listeners. Session generation and disposal guards discard late results; reconnection waits for a pending restore before refreshing when necessary.

This is concurrent asynchronous I/O, **not new parallel CPU threads or Kotlin coroutines**. It reuses existing asynchronous SQLite infrastructure; this comparison introduces no isolate. The reconnect subscription is cancelled when the view is disposed.

## Camilo Castilla — Concurrent join-source loading (Kotlin)

On an online cache miss or refresh, the repository Flow starts the network call with async and reads local history in a second async task inside the same coroutine scope on Dispatchers.IO. It emits the saved snapshot first when one is available, then emits the network result. The ViewModel cancels the previous collection job when reloading. Tests cover saved-to-fresh delivery and reload on reconnection.

[Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47)

## Nicolas Salazar - Stream with concurrent I/O for join sources (Flutter)

| Component | Strategy | Why |
|---|---|---|
| `JoinSourcesRepository.watch()` | An **`async*` generator returning a `Stream`**. It starts the network request **first**, then reads the SQLite history while the request is in flight, and `yield`s up to two answers: the saved one at once, then the fresh one. | The screen never waits for the network to show something, and the database read costs no extra time because it overlaps the request. A Future can answer only once; this needs two answers. |
| Request error handling | The request's Future gets an error handler attached immediately (`unawaited(fetching.then((_) {}, onError: …))`), and the real error is still caught where it is awaited. | Otherwise a request failing while SQLite is still being read would be reported as an unhandled error. |
| `JoinSourcesViewModel` | Listens with a `StreamSubscription`; a new load **cancels** the previous subscription, and the screen's `dispose` cancels both it and the reconnection subscription. A superseded load's caller (pull-to-refresh) is released. | No stale answer can overwrite a newer one, and nothing keeps running after the screen closes. |
| Reconnection | Listens to the app's `ConnectionStatus.reconnected` **broadcast stream**. | Reloads by itself when the connection returns. |

This is concurrent asynchronous I/O on Dart's event loop (network and disk wait at the same time), not a new isolate: neither step is CPU-heavy. The app's isolates for decoding large JSON (Sprint 3) still apply to every backend response, including this one.

**Code:** [`join_sources_repository.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/data/repositories/join_sources_repository.dart), [`join_sources_view_model.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/features/join_sources/join_sources_view_model.dart). Tests check the order of answers (saved, then fresh), the memory hit with no request, and the offline fallback.

## Daniel Vargas: Isolate and Future handlers for Group health (Flutter)

| Component | Strategy | Why |
|---|---|---|
| `runIsolated()` in `lib/core/concurrency/` | **`Isolate.run`** on Android and iOS, chosen with a conditional export. On the web, where there are no isolates, the same function runs inline. | The screen code calls one function and works on every platform. |
| Trend of the chart (`HealthTrend.of`) | The 3-week average, the peak and the change from last week are computed on a **short-lived background isolate**. I pass a static function and the list of weekly counts, not a closure. | A closure created inside the screen could capture the `State` and its `BuildContext`, which cannot be sent to another isolate. A static function plus its input sends only the numbers. |
| `GroupHealthScreen._load()` | **Future with handlers**: `load(...).then(...)` runs the isolate and updates the screen. `.catchError(..., test: (e) => e is ApiException)` handles only backend errors. | Backend errors become a message with Retry. Any other error is not hidden, so a real bug still shows up. |
| `GroupHealthRepository.load()` | `async`/`await` in order: memory, then the Hive copy, then the network. | Each step is only needed when the previous one had no valid answer, so they don't run at the same time on purpose. |
| `mounted` checks | After every `await`, the screen checks that it is still open before calling `setState`. | A late answer never updates a screen the leader already closed. |

**Honest note on the isolate.** For 8 weeks the computation is tiny, and starting an isolate costs about a millisecond, more than the work itself. I kept it because it keeps any chart calculation off the UI thread as the history grows, and because it shows a different isolate API from the one I used in Sprint 3 (`compute`).

**Sprint 3 (still in place):** `compute` to resize and encode cover photos (`CoverCompressor`) and to decode saved insight files (`FileInsightStore`). The cover queue listens to the app's `reconnected` broadcast stream and publishes upload results on its own broadcast `StreamController`.

**Code:** [`run_isolated_io.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/core/concurrency/run_isolated_io.dart), [`group_health_screen.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/features/group_health/group_health_screen.dart). Tests check the trend values (average, peak and last change). The screen tests replace the isolate with an inline function through a test hook (`GroupHealthScreen.computeTrend`).
