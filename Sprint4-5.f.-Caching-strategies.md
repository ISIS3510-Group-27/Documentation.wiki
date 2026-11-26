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
