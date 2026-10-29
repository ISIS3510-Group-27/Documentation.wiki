# 1. Sprint 2 updates

## Kotlin frontend (SENECApp-Frontend-Kotlin)

No changes to Sprint 2 features were required.

## Flutter frontend (SENECApp-Frontend-Flutter)

_To be completed by the Flutter team, if applicable._

## Architecture update

### Consolidated architecture diagram

```mermaid
flowchart LR
    K[Kotlin mobile app] --> VM[ViewModels]
    VM --> REPO[Repositories]
    REPO --> API[SENECApp backend API]
    REPO <--> STORE[(Events SharedPreferences)]
    VM <--> LRU[LruCache: event details]
    K --> TEL[AppTelemetry]
    TEL <--> OUT[(Analytics outbox)]
    TEL -->|POST /analytics/events| API
    F[Flutter mobile app] --> API
    API --> DB[(Backend database)]
    DB --> BQ[BQ analytics queries]
    BQ --> DASH[Dashboard]
```

The Kotlin app uses the backend for live data, SharedPreferences for offline event lists and pending analytics, and LruCache for recent event details. The backend stores analytics events and computes BQ results.

_The Flutter team should confirm its branch of this shared diagram._

**Contributors:** Daniel Vergara (Kotlin)