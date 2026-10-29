# 2. Eventual connectivity scenarios

## Kotlin frontend

### EC1 — Browse Events without internet

| Field | Description |
|---|---|
| **Responsible** | Daniel Vergara |
| **Feature / view** | Events |
| **Event description** | The student loads events online, then loses connectivity. |
| **System response** | Keep showing saved events, show a cache warning and last update time, and offer Retry. |
| **Possible antipatterns** | Blank screen, lost content, or presenting old data as current. |
| **Caching and retrieving strategy** | Network falling back to cache. |
| **Storage type** | SharedPreferences, separated by Firebase UID and query. |
| **Stored data type** | Complete event list, total, and update time. |
| **Behavior when connection returns** | Refresh from the backend and replace the saved snapshot. |

**Evidence:**

![Events offline](images/sprint3/events-offline.png)

![Event detail preview offline](images/sprint3/event-detail-offline.png)

**Limit:** A full app restart without internet can be blocked by the existing session validation. Event detail updates and check-ins still need the backend.

### EC2 — Send analytics after reconnecting

| Field | Description |
|---|---|
| **Responsible** | Daniel Vergara |
| **Feature / view** | BQ1 telemetry in Events, Event Details, Profile, Registration |
| **Event description** | The app records a screen visit or an error while the device is offline. |
| **System response** | Save the analytics event locally without interrupting the screen. |
| **Possible antipatterns** | Lost analytics data, blocked UI, or duplicate events on retry. |
| **Caching and retrieving strategy** | Persistent queue and retry. |
| **Storage type** | Separate SharedPreferences analytics outbox. |
| **Stored data type** | Event UUID, timestamp, screen, technical metadata, and error category (no personal data). |
| **Behavior when connection returns** | Send batches to `/analytics/events`; delete acknowledged UUIDs. |

**Evidence:**

![Offline queued events and successful ACK](images/sprint3/bq1-logcat.png)

**Other views:** Profile can keep an already loaded profile during a failed refresh, but has no persistent profile cache. Registration and email verification require Firebase connectivity and show an error instead of pretending the operation succeeded. These are not full offline workflows.

## Flutter frontend

_To be completed by the Flutter team._

**Contributors:** Daniel Vergara (Kotlin).
