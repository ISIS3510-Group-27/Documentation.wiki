# 8. Caching strategies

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

_Responsible: Flutter team. To be completed by the Flutter team._
