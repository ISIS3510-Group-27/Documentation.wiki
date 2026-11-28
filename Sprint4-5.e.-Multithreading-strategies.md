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
