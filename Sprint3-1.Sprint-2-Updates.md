# 1. Sprint 2 updates

## Kotlin frontend

The Sprint 2 features are still included: sensor interactions, context-aware recommendations, smart recommendations, Firebase authentication and external backend services. In Sprint 3, we added offline support, caching, BQ1 telemetry and improvements to concurrency. No major redesign of Daniel's Sprint 2 screens was necessary.

### Updated architecture

```mermaid
flowchart LR
    UI[Compose screens] --> VM[Kotlin ViewModels]
    VM --> REPO[Repositories]
    REPO --> API[Backend API]
    REPO <--> PREFS[(Local SharedPreferences)]
    VM <--> LRU[LruCache: event / group details]
    UI --> TEL[AppTelemetry]
    TEL <--> OUT[(Persistent analytics outbox)]
    TEL -->|POST analytics/events| API
    API --> DB[(Backend PostgreSQL)]
    DB --> BQ[BQ SQL queries]
    BQ --> DASH[Shared dashboard]
    COIL[Coil image cache] --- UI
```

- Network-first repositories use local snapshots when connectivity fails.
- ViewModels coordinate Main-thread UI state and IO work using Kotlin coroutines.
- The analytics pipeline stores events and crash records locally until they can be delivered.
- Images are loaded and cached using Coil; detailed event and group data use LruCache.

### Component responsibilities

| Component | Responsible |
|---|---|
| Events, Event Details, Profile and Registration | Daniel Vergara |
| Discover and Organization Detail | Camilo Castilla |
| My RSOs offline data | `lbaccit` |
| Events offline storage, Event LRU cache and BQ1 client telemetry | Daniel Vergara |
| Discover offline storage and Organization Details LRU cache | Camilo Castilla |
| Shared backend API, PostgreSQL queries and dashboard | Backend team |

**Kotlin repository:** [SENECApp-Frontend-Kotlin](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin).

## Flutter frontend

_Responsible: Flutter team. To be completed or checked by the Flutter team. The diagram above covers the Kotlin frontend and shared backend only._
