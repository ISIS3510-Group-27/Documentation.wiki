# 3.c. Eventual connectivity strategies

## Kotlin frontend

| Feature | Strategy | Code | Decision / limitation | Responsible |
|---|---|---|---|---|
| Events list | Network-first, cache fallback | `CampusEventsRepository`, `CachedEventsStore` | Preserve read-only event browsing when offline; show stale-data warning | Daniel Vergara |
| Discover list | Network-first, cache fallback | `OrganizationsRepository`, `CachedOrganizationsStore` | Preserve saved results for account and filters; show last update | Camilo Castilla |
| My RSOs | Network falling back to cache | `MyRsosRepository`, `RsosLocalStore` | Show joined/saved groups when offline | Luciana Bacci T |
| Event Detail | Recent in-memory preview | `EventDetailsMemoryCache`, `CampusEventsViewModel` | Reopen a recently loaded detail; unavailable after memory cache is cleared | Daniel Vergara |
| Group Detail | Recent in-memory preview | `GroupDetailsMemoryCache`, `CampusHomeViewModel` | Show recent details while refreshing; actions still need backend | Camilo Castilla |
| BQ1 Analytics | Durable outbox and retry | `AnalyticsOutboxStore`, `AnalyticsPipeline`, `AppTelemetry` | Queue offline events, retry on reconnect, deduplicate by UUID | Daniel Vergara |
| Fatal crash | Synchronous marker and deferred upload | `TelemetryCrashHandler`, `PendingCrashStore` | Save before termination; recover on next app launch | Daniel Vergara |
| Registration | Explicit network-required error | `RegistrationViewModel` | Firebase cannot register accounts offline; offer retry, no false success | Daniel Vergara |
| Network falling back to cache | Create RSO | `CreateGroupRepository.catalogue()`, `CatalogueLocalStore` |Show and save the new group request when offline|Luciana Bacci T |
| Generic fallback (queue) | Event detail / check-in | `PendingCheckInsStore`, `EventCheckInViewModel.watchPending` |Check-in for events also works without network|Luciana Bacci T |

## Flutter frontend

| # | Strategy | Where | Why | Responsible |
|---|---|---|---|---|
| E1 | **Detect the connection early** | `ConnectivityService` (Adapter over `connectivity_plus`) and `ConnectionStatus` (online, offline since, `reconnected` stream) | Screens can adapt before a request fails, instead of making the student wait 15 s for a timeout. | Nicolas Salazar |
| E2 | **Network first, the phone's copy as fallback** | `OfflineCache.networkFirst` in every repository read; `DataFreshness` records which data is a saved copy and how old | A live answer always wins; when the backend can't be reached (no network, timeout, 5xx) the last answer is shown with its age. A real refusal (403, 404) is never hidden behind an old copy. | Nicolas Salazar, José Fonseca |
| E3 | **Cache first, with a freshness window** | `InsightsRepository` (best times, audience, profile tips) | Leader insights change slowly; a copy younger than 15 minutes is shown without asking the backend, an older one is refreshed, and an old copy is still shown if the backend can't be reached. | Daniel Vargas |
| E4 | **Check before acting** | `ensureOnline` before join, save, request admin, location consent, clearing notifications, Free right now, schedule save, create RSO, admin requests | The student is told *why* an action needs the backend before anything is sent, and nothing typed is lost. | Nicolas Salazar |
| E5 | **Keep it and send it later (outbox)** | Check-ins (`CheckInViewModel`), cover photos (`CoverOutbox`), analytics events (`Analytics` queue), event drafts (`EventDraftViewModel`) | What the student creates offline is real work: a check-in at the venue, a photo, an event. It is stored on the phone and delivered when the connection returns. | Nicolas Salazar (check-ins, analytics), Daniel Vargas (covers), José Fonseca (drafts) |
| E6 | **At most once when an answer is lost** | Event publishing marks the draft as uncertain before sending; the backend treats repeated check-ins as one | A request that reached the server but whose answer was lost must not create a second event. The organizer is asked to check the group's events before retrying. | José Fonseca |
| E7 | **Refresh on reconnection** | Every screen that showed a saved copy, plus the queues, listen to `ConnectionStatus.reconnected` | The saved copy is replaced as soon as possible, with no pull-to-refresh needed. | Nicolas Salazar, Daniel Vargas |
| E8 | **Features that don't need the backend keep working** | Event search, date filters, saved events and itinerary, class-conflict warning, leave reminders, outdoor mode, distance to the venue | They run on the phone; offline they're not blocked. | José Fonseca, Daniel Vargas, Nicolas Salazar |
