# 5.f. Caching strategies

## Daniel Vergara (Kotlin)

| Feature | Cache | Reason |
|---|---|---|
| **Compare Recommended Groups — Sprint 4** | Coil memory and disk image cache through `OrganizationImage()` | Reuse previously loaded organization photos and reduce image requests. |
| Event Details — Sprint 3 | `LruCache` for up to 20 details, with a 60-second TTL | Reuse recently opened details and avoid repeated requests. |

The new comparison view uses `ComparedGroup()` and `OrganizationImage()` rather than building a separate image cache. The existing debug logs can show whether an image came from `NETWORK`, `MEMORY` or `DISK` when the same image is available.

**Code:** [`CompareRecommendedGroupsScreen.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/CompareRecommendedGroupsScreen.kt) and [`ViewComponents.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/ViewComponents.kt).

> **Optional screenshot to add:** Real Coil MEMORY/DISK cache hit in Logcat.

<!-- OPTIONAL IMAGE SLOT: Upload a Logcat screenshot of image loading from MEMORY or DISK, if it was actually captured on the Xiaomi. -->

*Other teammates should add their new-feature caching strategies.*

## Jose Fonseca — Flutter comparison caches

- **Data:** network-preferred, persistent fallback snapshot in the account's SQLite database. Validity <24 hours, maximum ten recommendations and 128 KiB. Details stay disabled for a cached response, preventing stale attribution.
- **Images:** reuse the existing [OrgImage](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/core/widgets/org_image.dart), `CachedNetworkImage` and shared `CoverCache`; existing bundled images/fallbacks remain available. This contribution does not claim authorship of the shared image cache or image decode-size optimization. Not every remote image is guaranteed to be available offline.
- **Requests:** an in-flight Future deduplicates simultaneous loads; this is request coalescing, separate from persistent storage.

Read-only offline comparison was chosen instead of queuing membership changes because joining needs current server confirmation and a live recommendation request ID.

## Camilo Castilla — Join-source insights cache (Kotlin)

An Android LruCache holds up to eight account-and-group entries. On an ordinary online open, an entry younger than two minutes is served without a network request. On a miss or expiry, the saved snapshot can appear immediately while the network refresh runs. A forced refresh bypasses the memory cache. A repository unit test verifies that a memory hit makes no second request.

[Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47)

## Nicolas Salazar: Stale-while-revalidate for join sources, and covers at drawn size (Flutter)

**1. Join sources: stale-while-revalidate in three layers**

| Layer | What | Rule |
|---|---|---|
| Memory | `LruCache<int, JoinSourcesView>` (the LRU written for Sprint 3, on a `LinkedHashMap`) | **8** groups, **2-minute** expiration. A reopen within 2 minutes is answered with **no request**. Cleared when the account changes. |
| Phone | The SQLite history (5.d) | After the memory entry expires, the saved answer is shown **at once** while the request runs. |
| Backend | `GET /groups/{id}/insights/join-sources` | The fresh answer replaces the saved one on screen and in both layers above. Pull-to-refresh skips the memory layer. |

*Why these values:* leaders go back and forth between the group page and this view, so 2 minutes avoids repeating the same request within one visit, while the 90-day numbers still update soon enough. Eight entries cover every group a leader runs. Showing the stale answer while revalidating removes the loading spinner without hiding fresh data.

**2. Cover photos decoded at the size they are drawn** (Sprint 4 micro-optimization, [wiki 3](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-3.-Micro-optimization-strategies#nicolas-salazar--covers-events-rebuilds-and-filtering-flutter)). `OrgImage` passes `memCacheWidth` / `cacheWidth` (the drawn width in physical pixels, rounded up to 64 px) to `CachedNetworkImage` and `Image.asset`. The image cache keeps small bitmaps instead of full 900×600 ones: **32.2 MB → 10.1 MB** after scrolling Discover, with one more image cached. The disk cache (`CoverCache`: 30 days, 200 files, Sprint 3) is unchanged.

**Code:** [`join_sources_repository.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/data/repositories/join_sources_repository.dart), [`lru_cache.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/core/cache/lru_cache.dart), [`org_image.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/core/widgets/org_image.dart). A repository test verifies that a reopen within 2 minutes makes no second request.

## Daniel Vargas: Cache first for Group health, in three layers (Flutter)

**1. Group health: cache first with an expiration policy**

| Layer | What | Rule |
|---|---|---|
| Memory | `TtlCache<int, HealthResult>` (my own cache from Sprint 3, a `LinkedHashMap` kept in LRU order with a time to live) | **10** groups, **2-minute** expiration. A reopen within 2 minutes is answered with **no request**. Cleared when the account changes. |
| Phone | The Hive copy (5.d) | A copy younger than **30 minutes** is shown **without calling the backend**, with "Saved … ago". Older copies are still used offline for up to **14 days**, then deleted. |
| Backend | `GET /groups/{id}/insights/health` | Asked only when there is no fresh copy, or with pull to refresh, which skips both layers above. The answer is saved in both. |

*Why these values:* attendance only changes after an event, and the view counts it per week, so an answer from 30 minutes ago almost always says the same thing. Serving it without a request saves data and battery. Two minutes in memory covers going back and forth between the group page and the view. Ten entries cover every group a leader runs. Fourteen days covers two weekly points, and after that the trend is too old to act on.

*How it differs from Where your members come from:* that view shows the saved answer and asks the backend at the same time (stale while revalidate). Group health does not ask at all while the copy is fresh (cache first). Both are valid. I chose cache first because the weekly numbers change less often than join sources.

**2. The chart (rendering)**

The chart is drawn with a `CustomPainter` inside a `RepaintBoundary`, and `shouldRepaint` only returns true when the data changes. Other parts of the screen can redraw (the saved note, pull to refresh) without repainting the chart.

**Sprint 3 (still in place):** the same `TtlCache` (20 entries, 60 seconds) in front of JSON files (fresh 15 minutes, kept 7 days) for Profile tips and the Create event suggestions.

**Code:** [`group_health_repository.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/data/repositories/group_health_repository.dart), [`ttl_cache.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/core/cache/ttl_cache.dart). Tests check that a second open makes no request, that a fresh Hive copy skips the network after a restart, that a copy older than 30 minutes is refreshed, and that pull to refresh always goes to the network.