# 3. Implemented features

## Kotlin frontend — Sprint 2 and Sprint 3

### Sprint 2

| Responsible | View / feature | Purpose |
|---|---|---|
| Daniel Vergara | Events and Event Details; live backend events | Browse events, filters and details |
| Daniel Vergara | Profile, group recommendations | View profile and get suggested student groups |
| Daniel Vergara | Registration and email verification | Create Firebase account and verify university email |
| Daniel Vergara | Shake-to-refresh | Use the accelerometer to refresh suggestions |
| Daniel Vergara | Location-aware nearby events | Suggest events based on location context |
| Daniel Vergara | BQ12 search and organization-open tracking | Record search/filter interactions |
| Camilo Castilla | Discover and Organization Detail | Explore organizations and their profiles |
| Camilo Castilla | Adaptive contrast, free-now suggestions, personalized groups | Sensor, context-aware and smart functionality |
| Camilo Castilla | Login / Firebase authentication | User sign-in and password recovery |

### Sprint 3

| Responsible | Feature | Implementation | Evidence |
|---|---|---|---|
| Daniel Vergara | Offline Events | User-scoped event snapshots using SharedPreferences | [PR #26](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/26) |
| Daniel Vergara | Event Detail LRU cache | 20 entries, 60-second TTL | [PR #27](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/27) |
| Daniel Vergara | BQ1 Analytics | Visits and nonfatal errors, persistent outbox and asynchronous delivery | [PR #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/28) |
| Camilo Castilla | Offline Discover | Saved organizations and categories by account and filters | [PR #29](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/29) |
| Daniel Vergara | Fatal Crash Tracking | Durable fatal error markers recovered and sent after restart | [PR #30](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/30) |
| Daniel Vergara | Profile Main Safety | Profile network and JSON parsing use IO dispatcher | [PR #31](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/31) |
| Camilo Castilla | Organization Details LRU | 20 entries, 60-second TTL; preview and refresh | [PR #32](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/32) |
| Luciana Bacci | My RSOs offline storage | Previously loaded saved and joined groups are available offline | MyRsosRepository / MyRsosCache |
|Luciana Bacci | Pending submissions | New screen (from My RSOs) listing offline proposals and check-ins with Send now / Discard. |
| Luciana Bacci|Create RSO offline | Saved catalogue, send later, automatic resend, restored draft. |
| Luciana Bacci |Check-in offline | QR + GPS without internet, queued and resent. |
| Luciana Bacci|BQ7 | `join_form_opened` + `join_attempt_id` on the join form. |
| Luciana Bacci |Telemetry | `screen_view` / `app_error` for My RSOs, Create RSO and check-in. |

All PRs listed above are merged into `main` as of October 29, 2026.


## Flutter frontend

_Responsible: Flutter team. Retain its existing contributions when merging this page._
