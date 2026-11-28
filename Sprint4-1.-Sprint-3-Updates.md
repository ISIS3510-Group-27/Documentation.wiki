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


## Camilo Castilla - Discover and image caching (Kotlin)

| Improvement | Implementation | Verification |
| --- | --- | --- |
| Relational storage | Discover saves account-specific snapshots, organizations and categories in SQLite for offline use. | Kotlin PR #45 adds storage instrumentation. |
| Local files | Discover writes a private JSON copy of the organization list per account using Android AtomicFile. | Kotlin PR #45 covers the file store in storage instrumentation. |
| Nested coroutines | A coroutineScope starts organization search and category loading in parallel with async. | Kotlin PR #45 adds repository unit tests. |
| Image caching | The shared Coil loader caches organization images in memory and on disk. | Kotlin PR #46 adds cache instrumentation. |

## Luciana Bacci 

Feedback | Fix
-- | --
Saving a group offline showed the technical exception text | The change is rolled back and the user sees "You are offline. Connect to save this group." (OrganizationsViewModel.toggleSave)
Group detail opened from My RSOs showed nothing offline | If the detail cannot load, the screen shows a read-only copy of the group from the SQLite rsos table, with a notice and Retry (GroupDetailsScreen)
Threading was not explained clearly | Profile tips code labels the three patterns: coroutine with explicit dispatcher, nested coroutines on IO, and Main → IO → Main in the ViewModel
Caching needed deeper explanation and a library | LruCache with sizeOf, entryRemoved and expiration, plus Coil (memory + disk) for the group cover



## Nicolas Salazar (Flutter) - Fixed image cache library from previous sprint. 
I reviewed the cache after the oral exam, and fixed the issue where images where not being cached when in airplane mode. 

