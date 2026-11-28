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
| QR check-in with camera and GPS distance check | Sensor | Nicolas Salazar (Flutter) | 2 |
| Personalized recommendations (learning recommender with reasons) | Smart feature / BQ2 Type 2 | Nicolas Salazar (Flutter) | 2 |
| "Free right now": events that fit the student's free block and location | Context-aware / BQ3 Type 2 | Nicolas Salazar (Flutter) | 2 |
| Explore search and filters | View / BQ12 and BQ13 tracking | Nicolas Salazar (Flutter) | 2 |
| Firebase email sign-in with verification | Authentication | Nicolas Salazar (Flutter) | 2 |
| Push notifications (Firebase Cloud Messaging) | External service | Nicolas Salazar (Flutter) | 2 |
| Backend (FastAPI + PostgreSQL), analytics pipeline and dashboard for all BQs | Backend / analytics | Nicolas Salazar | 2 |
| Class schedule, event detail, save and join, Create RSO proposals | Views | Nicolas Salazar (Flutter) | 2 |
| Offline copy of the app: relational SQLite per account | Local storage | Nicolas Salazar (Flutter) | 3 |
| Connection awareness per view and check-ins without signal (outbox) | Eventual connectivity | Nicolas Salazar (Flutter) | 3 |
| Big JSON decoded on isolates; cover prefetch with Futures in batches | Multithreading | Nicolas Salazar (Flutter) | 3 |
| LRU cache with expiration for group and event pages; `cached_network_image` for covers | Caching | Nicolas Salazar (Flutter) | 3 |
| BQ10: declining groups and re-engagement (reminders vs messages) | BQ Type 5 | Nicolas Salazar (Flutter) | 3 |
| [Where your members come from](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#nicolas-salazar--where-your-members-come-from-flutter) | **New view + new feature**: leader view for BQ6 with stale-while-revalidate cache, relational SQLite history, Stream concurrency and offline copy with auto-refresh | Nicolas Salazar (Flutter) | 4 |
| BQ6 for one group: `GET /groups/{id}/insights/join-sources` | **New BQ, Type 3** (backend endpoint reusing the dashboard's BQ6 query) | Nicolas Salazar | 4 |
| [Cover decode size, Events rebuilds and filtering](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-3.-Micro-optimization-strategies#nicolas-salazar--covers-events-rebuilds-and-filtering-flutter) | Micro-optimization: image cache 32.2 MB → 10.1 MB; one save rebuilds 1 card instead of all | Nicolas Salazar (Flutter) | 4 |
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
| [Where your members come from](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#camilo-castilla--where-your-members-come-from-kotlin) | New admin view for BQ6 with offline snapshots, caching and automatic refresh | Camilo Castilla (Kotlin) | 4 |
| [Event date parsing](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-3.-Micro-optimization-strategies#camilo-castilla--event-date-parsing-kotlin) | Micro-optimization of event filtering, search and itinerary generation | Camilo Castilla (Kotlin) | 4 |
