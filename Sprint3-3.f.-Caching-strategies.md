# 3.f. Caching strategies

## Kotlin frontend

| Strategy | Cache | Parameters | Why / when to invalidate | Responsible |
|---|---|---|---|---|
| `android.util.LruCache` | Event details (`EventDetailsMemoryCache`) | 20 entries; 60-second TTL; LRU eviction | Faster repeated access; invalidate after confirmed check-in and on session end | Daniel Vergara |
| `android.util.LruCache` | Organization details (`GroupDetailsMemoryCache`) | 20 entries; 60-second TTL; LRU eviction | Show recent details immediately while refreshing from backend; invalidate after modifications and on session end | Camilo Castilla |
| Coil image caching | Organization and group images (`OrganizationImage`) | Coil 3 image loading | Reuse loaded remote images through the image library's caching | Daniel Vergara (shared UI component) |

**Events behavior:** A first detail open is `MISS` and loads the backend; reopening within 60 seconds is `HIT`; expired data triggers `EXPIRED`. The LRU policy removes the least recently used entry if capacity is exceeded. This cache applies to event details opened from Events.
<img width="400" alt="Captura de pantalla 2026-10-28 190812" src="https://github.com/user-attachments/assets/9342767a-368c-40b7-93a4-e54265d64182" />



**Organization behavior:** A cached detail can appear immediately, but the app still requests a fresh server response to keep analytics and server state up to date.
<img width="400" lt="Captura de pantalla 2026-10-29 150434" src="https://github.com/user-attachments/assets/c9a174bf-d46e-46e3-b3d7-6dac5835c86a" />



**Evidence:** [Event LRU PR #27](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/27), [Organization LRU PR #32](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/32). Additional recommended screenshot: Logcat filtered by `tag:EventDetailsCache`, showing `MISS`, `HIT` and `EXPIRED`.

**Note:** LruCache entries are RAM-only and are not a substitute for SharedPreferences offline storage.

## Flutter frontend

> Classes are in `SENECApp-Frontend-Flutter/lib/`.

| # | Type | Where | Parameters and decisions | Responsible |
|---|---|---|---|---|
| K1 | **LRU cache with expiration** (`LruCache`) | Group and event pages opened in this session (`GroupsRepository.recentDetail`, `EventsRepository.recentDetail`) | Built on a `LinkedHashMap`: a read moves the key to the end, so the first key is always the least recently used and eviction is O(1). Two limits: **size**, `capacity: 30` per kind (a few KB each, well under 1 MB), and **expiration**, `maxAge: 10 minutes`. Each entry remembers when it was stored; a read after 10 minutes drops it (lazily, no background timer) and counts it as `expired`, because a page opened long ago may show a member count, an event or a cover that has changed. Counts hits, misses and expired reads. A write to that group or event (join, save, upload, check-in) removes its entry. Going back to a page shows it at once while the live copy loads. | Nicolas Salazar, José Fonseca |
| K2 | **LRU cache with expiration** (`TtlCache`) | Leader insights in memory (`InsightsRepository`) | Same `LinkedHashMap` structure plus an expiration policy: `capacity: 20`, `ttl: 60 s`. An entry older than the TTL is dropped on read and counted as `expired`. Insights are recomputed on the backend, so a minute is enough to avoid repeated requests while the leader moves between screens. | Daniel Vargas |
| K3 | **Image cache library** (`cached_network_image` + `flutter_cache_manager`) | Group cover photos (`CoverCache`, `OrgImage`) | Own cache `senecapp_covers`: `stalePeriod: 30 days`, `maxNrOfCacheObjects: 200` (about 30 MB). Every upload gets a new URL, so a stored photo is never out of date. The covers of the student's own groups are downloaded ahead of time. | Nicolas Salazar |
| K4 | **Disk cache with freshness windows** | Insight files (`InsightsRepository` over `FileInsightStore`) | Fresh for 15 minutes (shown without asking the backend), kept for 7 days (shown with its age when the backend can't be reached), per account. | Daniel Vargas |
| K5 | **Offline copy as a cache** | `OfflineCache` over the SQLite store (L1) | Network first; the copy is used when the backend can't be reached. José made each copy belong to one session (`sessionVersion`), so an answer that arrives after sign-out is never stored for the next account, and made a check-in update the attendance in every saved list. | Nicolas Salazar, José Fonseca |
