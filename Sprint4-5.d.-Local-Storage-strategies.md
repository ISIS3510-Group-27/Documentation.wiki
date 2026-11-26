# 5.d. Local storage strategies

## Daniel Vergara (Kotlin)

| Storage | Used in | Reason |
|---|---|---|
| **ObjectBox (NoSQL)** | **Compare Recommended Groups — Sprint 4** | Reuses a per-Firebase-UID recommendations snapshot, valid for 24 hours, to compare groups offline. |
| SharedPreferences | Events — Sprint 3 | Save event lists for fallback when the connection fails. |
| SQLite (relational) | Event Details — Sprint 3 update | Save related event and organizer information for offline details. |
| Private JSON file | Saved Itinerary — Sprint 3 update | Save and reopen a planned itinerary, using atomic file writes. |

**Why ObjectBox for Sprint 4?** The comparison uses the same recommendation data as Profile. We reuse the store instead of adding another database, and keep network results as the source of truth. Data is separated by user ID and the stored snapshot expires after 24 hours.

**Code:** [`ProfileRecommendationsStore.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/data/ProfileRecommendationsStore.kt). Tested online/offline on a physical Xiaomi.

*Other teammates should add their respective storage strategies.*
