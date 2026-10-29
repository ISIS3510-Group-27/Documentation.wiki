# 3. Implemented features

## Kotlin frontend (SENECApp-Frontend-Kotlin)

### Views

| View | Description | Responsible |
|---|---|---|
| Events / Event Details | Browse events, filter, save, view details, and use check-in when online. | Daniel Vergara |
| Profile | Student profile, settings, and recommendations. | Daniel Vergara |
| Registration / Email Verification | Create a university account and verify the email through Firebase. | Daniel Vergara |

### Features

| Feature | Description | Category | Sprint | Responsible |
|---|---|---|---|---|
| Shake refresh | Refresh event suggestions using the device sensor. | Sensor | 2 | Daniel Vergara |
| Search tracking | Track search-filter use and organization opens (BQ12). | Type 2 BQ | 2 | Daniel Vergara |
| Nearby events | Suggest events using location context. | Context-aware | 2 | Daniel Vergara |
| Profile recommendations | Load personalized group recommendations. | Smart feature | 2 | Daniel Vergara |
| Account registration | Firebase registration and email verification. | Authentication | 2 | Daniel Vergara |
| Live Events | Fetch events from the backend and filter by membership. | External services | 2 | Daniel Vergara |
| Offline Events | Network-first loading with persistent offline fallback. | EC / Local storage | 3 | Daniel Vergara |
| Event detail cache | In-memory LruCache: 20 entries, 60-second TTL. | Caching | 3 | Daniel Vergara |
| BQ1 telemetry | Track views and nonfatal errors; queue and send analytics in the background. | BQ / EC / Threading | 3 | Daniel Vergara |

**Code evidence:** [Offline Events PR #26](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/26), [LruCache PR #27](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/27), [BQ1 PR #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/28) (review pending).

## Flutter frontend (SENECApp-Frontend-Flutter)

_To be completed by the Flutter team._

## Backend (SENECApp-Backend)

| Feature / endpoint | Description | Responsible |
|---|---|---|
| `GET /events` and `GET /events/{id}` | Provide live event lists and details used by the Kotlin client. | Backend team |
| `POST /analytics/events` | Accept client analytics batches and deduplicate by UUID. | Backend team |
| `GET /analytics/bq/1` | Calculate screen views, errors, crashes, and error rates. | Backend team |
| `/dashboard` | Display BQ charts and tables (admin access required for data). | Backend team |

**Contributors:** Daniel Vergara (Kotlin); other entries pending.
