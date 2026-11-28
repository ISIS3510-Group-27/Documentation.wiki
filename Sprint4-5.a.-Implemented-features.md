# 5.a. Implemented features

| Feature | Type | Owner | Sprint |
| --- | --- | --- | --- |
| Leader tools: best event times and audience (BQ3) | Smart / BQ type 2 | Daniel Vargas | 2 |
| Leave reminders | Context-aware | Daniel Vargas | 2 |
| Outdoor mode with light sensor | Sensor | Daniel Vargas | 2 |
| Microsoft sign-in | Authentication | Daniel Vargas | 2 |
| Group cover photos | External service | Daniel Vargas | 2 |
| Profile tips (BQ4) | BQ | Daniel Vargas | 3 |
| Offline cover photo queue | Eventual connectivity | Daniel Vargas | 3 |
| Group health (BQ10) | BQ / new view | Daniel Vargas | 4 |
| Events list and Event Details | View / external service | Daniel Vergara (Kotlin) | 2 |
| Profile and Firebase registration / verification | View / authentication | Daniel Vergara (Kotlin) | 2 |
| Location-aware events and profile recommendations | Context-aware / smart feature | Daniel Vergara (Kotlin) | 2 |
| BQ12: search-filter usage | BQ Type 2 | Daniel Vergara (Kotlin) | 2 |
| Events offline snapshots and Event Details LRU | Storage / connectivity / cache | Daniel Vergara (Kotlin) | 3 |
| BQ1: screen errors and crashes | BQ Type 1 / telemetry | Daniel Vergara (Kotlin) | 3 |
| Profile Main Safety using Dispatchers.IO | Concurrency | Daniel Vergara (Kotlin) | 3 |
| Sprint 3 improvements: event details SQLite, itinerary JSON, profile recommendations ObjectBox and Coil images | Local storage / caching | Daniel Vergara (Kotlin) | 3 updates |
| Events LazyColumn and performance profiling | Micro-optimization | Daniel Vergara (Kotlin) | 4 |
| Compare Recommended Groups | **New view + new feature** | Daniel Vergara (Kotlin) | 4 |
| BQ6: recommendation vs. search joins | **New BQ, Type 3** | Daniel Vergara (Kotlin) | 4 |
| Compare Recommended Groups | New Flutter view, account-scoped SQLite snapshot and read-only offline comparison | Jose Fonseca (Flutter) | 4 |
| BQ6 comparison entry point | Type 3 frontend integration with existing view/join pipeline | Jose Fonseca (Flutter) | 4 |
| [Where your members come from](Sprint4-4.-New-views#camilo-castilla--where-your-members-come-from-kotlin) | New admin view for BQ6 with offline snapshots, caching and automatic refresh | Camilo Castilla (Kotlin) | 4 |
| [Event date parsing](Sprint4-3.-Micro-optimization-strategies#camilo-castilla--event-date-parsing-kotlin) | Micro-optimization of event filtering, search and itinerary generation | Camilo Castilla (Kotlin) | 4 |

**Note:** The table retains the teammate entries from the original wiki draft. Other team members should add or confirm their own Sprint 4 contributions, including Flutter mirror features.

## Camilo Castilla — Where your members come from (Kotlin)

From **Group details → Leader tools → Where your members come from**, administrators of approved groups can see how students found their group before joining. The view shows 90-day profile views, joins and conversion, with a breakdown by entry point, campus conversion rates and increases since the previous eligible visit.

**Implemented strategies.** A two-minute, eight-group memory cache serves fresh results without a request. When it expires, the repository starts the network request while reading the saved snapshot and shows the saved results first. ObjectBox stores account-scoped snapshots and their related source rows. Visits within six hours replace the most recent snapshot, and the app keeps up to 12 snapshots per account and group. The screen supports pull-to-refresh, opens offline when a copy exists and refreshes automatically when connectivity returns.

**Verification.** Unit tests cover snapshot retention and account isolation, saved-to-live results, cache hits, offline behavior and reconnection. The app records screen load times and errors using the existing telemetry.

**Code:** [Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47).
