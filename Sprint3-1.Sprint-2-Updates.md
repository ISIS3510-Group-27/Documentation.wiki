# 1. Sprint 2 updates

## Kotlin frontend

The Sprint 2 features are still included: sensor interactions, context-aware recommendations, smart recommendations, Firebase authentication and external backend services. In Sprint 3, we added offline support, caching, BQ1 telemetry and improvements to concurrency. No major redesign of Sprint 2 screens was necessary.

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

**Kotlin repository:** [SENECApp-Frontend-Kotlin](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin).

## Flutter frontend

All Sprint 2 features are delivered (see [3. Implemented features](Sprint3-3.a.-Implemented-features)). The Sprint 2 viva feedback led to these changes:

| Feedback | Change | Responsible |
|---|---|---|
| The architectural pattern was fixed | **MVVM**: View (widgets in `lib/features/`), ViewModel (`ChangeNotifier`), Model (repositories and models in `lib/data/`). Six screens got their own ViewModel: Discover, Events, Free right now, Group page, Event page and Check-in, alongside the shared `SessionController` and `AppState`. The backend is documented as MVC adapted to a REST API, with a service layer. | Nicolas Salazar |
| Facade changed to adapter | I replaced it to **Adapter**: each plugin is wrapped by a class implementing one of our interfaces (`FirebaseAuthService` -> `AuthService`, `GeolocatorLocationService` -> `LocationService`, `FirebasePushService` -> `PushService`, `PlatformAmbientLightSensor`, `DevicePhotoPicker`, and in Sprint 3 `PlusConnectivityService` -> `ConnectivityService`). | Nicolas Salazar |
| Text boxes changed colour when filled | Fixed. | Nicolas Salazar |


### Updated architecture

```mermaid
flowchart LR
    view["View<br/>screens and widgets"] --> vm["ViewModels<br/>(ChangeNotifier)"]
    vm --> repos["Repositories"]
    repos --> api["ApiClient<br/>(JSON decoded on an isolate)"]
    api --> backend["FastAPI backend<br/>PostgreSQL"]
    repos <--> offline["OfflineCache<br/>network first"]
    offline <--> sqlite[("SQLite<br/>per account")]
    repos <--> lru["LruCache<br/>group and event pages"]
    vm --> insights["InsightsRepository<br/>cache first"]
    insights <--> ttl["TtlCache"]
    insights <--> files[("JSON files")]
    vm --> outboxes["Outboxes<br/>check-ins · cover photos ·<br/>event drafts"]
    outboxes <--> outboxdb[("SQLite")]
    status["ConnectionStatus<br/>(connectivity_plus)"] -. "reconnected stream" .-> vm
    status -. "reconnected stream" .-> outboxes
```

Sprint 3 adds a local layer under the repositories without changing the screens' contract: ViewModels still ask repositories for data, and the repositories decide whether it comes from the backend, the phone's copy or memory.

