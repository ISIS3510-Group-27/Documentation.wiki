# 1. Updates from Sprint 3

After the Sprint 3 Viva Voce, **Daniel Vergara** improved the Kotlin implementation in Events and Profile to cover the strategies that were missing.

| Improvement | Implementation | Why |
|---|---|---|
| Image caching | Coil memory/disk caching in Profile recommendations | Avoid repeated image downloads |
| Relational storage | SQLite for saved Event Details | Retrieve event details offline |
| Non-relational storage | ObjectBox for Profile recommendations | Keep a per-user snapshot for offline access |
| Files | Private JSON file for Saved Itinerary | Save and reopen an itinerary |
| Nested coroutines | `supervisorScope` and `async/await` for network and local recommendations | Run independent I/O tasks concurrently |

The original Events `LruCache` and offline snapshots were also kept. These improvements are in [Kotlin PR #40](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/40).

**Testing:** debug build and 229 unit tests passed when these changes were implemented. Instrumented storage tests were compiled then and verified on a physical device in later tests.

> **Optional screenshot to add:** Offline Events or Profile recommendations on Xiaomi.

<!-- IMAGE SLOT: Add one Android screenshot of offline Event Details or offline Profile Recommendations. Upload it in GitHub Wiki's editor and paste the GitHub-generated image link here. -->

*Other teammates should add their own Sprint 3 fixes, if applicable.*

## Camilo Castilla — Discover and image caching (Kotlin)

| Improvement | Implementation | Verification |
| --- | --- | --- |
| Relational storage | Discover saves account-specific snapshots, organizations and categories in SQLite for offline use. | Kotlin PR #45 adds storage instrumentation. |
| Local files | Discover writes a private JSON copy of the organization list per account using Android AtomicFile. | Kotlin PR #45 covers the file store in storage instrumentation. |
| Nested coroutines | A coroutineScope starts organization search and category loading in parallel with async. | Kotlin PR #45 adds repository unit tests. |
| Image caching | The shared Coil loader caches organization images in memory and on disk. | Kotlin PR #46 adds cache instrumentation. |

[Discover corrections, Kotlin PR #45](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/45) · [Image caching, Kotlin PR #46](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/46)
