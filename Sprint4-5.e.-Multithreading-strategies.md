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
