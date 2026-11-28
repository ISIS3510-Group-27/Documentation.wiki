# 5.d. Local storage strategies

## Daniel Vergara (Kotlin)

| Storage | Used in | Reason |
|---|---|---|
| **ObjectBox (NoSQL)** | **Compare Recommended Groups — Sprint 4** | Reuses a per-Firebase-UID recommendations snapshot, valid for 24 hours, to compare groups offline. |
| SharedPreferences | Events — Sprint 3 | Save event lists for fallback when the connection fails. |
| SQLite (relational) | Event Details — Sprint 3 update | Save related event and organizer information for offline details. |
| Private JSON file | Saved Itinerary — Sprint 3 update | Save and reopen a planned itinerary, using atomic file writes. |

**Why ObjectBox for Sprint 4?** The comparison uses the same recommendation data as Profile. We reuse the store instead of adding another database, and keep network results as the source of truth. Data is separated by user ID and the stored snapshot expires after 24 hours.

**Code:** [`ProfileRecommendationsStore.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/data/ProfileRecommendationsStore.kt). Tested online/offline on a physical Xiaomi.

*Other teammates should add their respective storage strategies.*

## Jose Fonseca — Flutter comparison snapshot

Reuses the existing **SQLite (`sqflite`) database per account**, through `LocalStore` document storage; no second database dependency is introduced. [RecommendationSnapshotStore](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/data/local/recommendation_snapshot_store.dart) stores schema v1, at most ten recommendations and 128 KiB, valid for less than 24 hours. It persists only comparison fields and reasons, excludes request IDs and strips signed/credential-bearing image references. Invalid, future-dated, expired or incompatible copies are ignored; a failed cache write does not replace a successful live response with an error.

Sign-out wipes the account database. Expiration is a validity check, **not immediate physical erasure or encryption**. The web's `NoLocalStore` does not provide native SQLite persistence. Persistence, account isolation and logout wipe are covered by native-SQLite-FFI tests.

## Camilo Castilla — Join-source snapshots (Kotlin)

ObjectBox stores a snapshot record and its ordered source records as linked entities. The store writes both in one transaction and removes the source records alongside any deleted snapshot. The history is scoped to the signed-in account and group, replaces the latest snapshot when it is less than six hours old, and keeps up to 12 snapshots. The newest snapshot at least six hours old can serve as the comparison baseline. Store tests cover replacement, retention and account isolation.

[Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47)

## Nicolas Salazar: Join-source history in relational SQLite (Flutter)

**Storage:** a dedicated **relational SQLite** database (`sqflite`), `join_history_v1.db`, with two related tables:

| Table | One row per | Columns |
|---|---|---|
| `join_snapshots` | Visit to the view | `id`, `account`, `group_id`, `taken_at`, `days`, `views`, `joins`, `question`, `answer`, `campus_answer` (index on `account, group_id, taken_at DESC`) |
| `join_snapshot_sources` | Entry point in that visit | `snapshot_id` → `join_snapshots(id)` **`ON DELETE CASCADE`**, `position`, `entry_point`, `views`, `joins`, `view_to_join_rate`, `share_of_joins`, `campus_view_to_join_rate` |

**Rules:**
- A snapshot and its sources are written in **one transaction**, so a snapshot is never left without its sources.
- A visit within **6 hours** of the newest snapshot replaces it, so refreshing doesn't fill the history with copies of the same answer.
- Only the last **12** snapshots per account and group are kept; deleting one removes its sources through the cascade.
- Data is **per account**: one leader never sees another's, even on a shared phone.

**Why relational, and why keep history?** The history is what lets the view open offline and say "+3 joins since your visit" (comparing with the newest snapshot at least 6 hours old). Storing each entry point as its own row, rather than one JSON blob, makes the comparison a lookup per entry point and lets pruning a snapshot remove its rows in the same statement.

**Code:** [`join_history_store.dart`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/main/lib/data/local/join_history_store.dart). Tests run the same checks against an in-memory store and the real SQLite store (through `sqflite_common_ffi`), including that the history survives closing the app.
