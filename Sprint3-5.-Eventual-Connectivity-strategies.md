# 5. Eventual connectivity strategies

## Kotlin frontend

| Feature | Strategy | Code | Decision / limitation | Responsible |
|---|---|---|---|---|
| Events list | Network-first, cache fallback | `CampusEventsRepository`, `CachedEventsStore` | Preserve read-only event browsing when offline; show stale-data warning | Daniel Vergara |
| Discover list | Network-first, cache fallback | `OrganizationsRepository`, `CachedOrganizationsStore` | Preserve saved results for account and filters; show last update | Camilo Castilla |
| My RSOs | Persistent fallback | `MyRsosRepository`, `MyRsosCache` | Show joined/saved groups when offline | `lbaccit` |
| Event Detail | Recent in-memory preview | `EventDetailsMemoryCache`, `CampusEventsViewModel` | Reopen a recently loaded detail; unavailable after memory cache is cleared | Daniel Vergara |
| Group Detail | Recent in-memory preview | `GroupDetailsMemoryCache`, `CampusHomeViewModel` | Show recent details while refreshing; actions still need backend | Camilo Castilla |
| BQ1 Analytics | Durable outbox and retry | `AnalyticsOutboxStore`, `AnalyticsPipeline`, `AppTelemetry` | Queue offline events, retry on reconnect, deduplicate by UUID | Daniel Vergara |
| Fatal crash | Synchronous marker and deferred upload | `TelemetryCrashHandler`, `PendingCrashStore` | Save before termination; recover on next app launch | Daniel Vergara |
| Registration | Explicit network-required error | `RegistrationViewModel` | Firebase cannot register accounts offline; offer retry, no false success | Daniel Vergara |

**Limits:** New login and session validation need connectivity; an offline cold start may block protected navigation. Profile has no persistent offline copy. Write operations like joining a group or check-in are not queued for later execution.

## Flutter frontend

_Responsible: Flutter team. To be completed by the Flutter team._
