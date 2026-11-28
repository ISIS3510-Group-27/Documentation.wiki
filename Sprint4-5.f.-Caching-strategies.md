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
