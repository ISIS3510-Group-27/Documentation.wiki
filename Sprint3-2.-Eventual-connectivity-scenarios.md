# 2. Eventual connectivity scenarios

## Kotlin frontend

| Scenario | Offline event | Application behavior | When connection returns | Strategy | Responsible |
|---|---|---|---|---|---|
| **EC1 – Events** | Student loses internet after loading events | Display saved events, cached timestamp and Retry; allow browsing the existing list | Refresh events and replace the stored snapshot | Network-first + SharedPreferences | Daniel Vergara |
| **EC2 – Discover** | Student loses internet after opening Discover | Show saved organization results and categories for the same user and filters; show offline information | Refresh from backend and update the snapshot | Network-first + SharedPreferences | Camilo Castilla |
| **EC3 – My RSOs** | Student loses internet after loading joined/saved groups | Show the last saved groups and a connection warning | Refresh group lists | Persistent local group snapshots | `lbaccit` |
| **EC4 – BQ1 analytics** | Screen visits/errors are recorded offline or the app crashes | Store pending events or a fatal crash marker without blocking the UI | Retry events in batches; recover crash markers on restart | Persistent outbox + retry | Daniel Vergara |

### Why these scenarios?

Without an offline strategy, a connectivity failure could produce blank lists, lose telemetry or prevent users from seeing recently loaded information. The app keeps read-only snapshots where appropriate and clearly indicates when content is not fresh. Online mutations such as check-in, joining groups and account creation are not falsely marked as successful.

### Evidence from a physical Android phone

**EC1 — Events offline:**

![Cached Events shown offline](images/sprint3/events-offline.png)

![Previously loaded Event Detail](images/sprint3/event-detail-offline.png)

**EC4 — queued events delivered after reconnecting:**

![Analytics delivery after reconnecting](images/sprint3/bq1-logcat.png)

**Important limits:** An offline cold start can stop at Firebase session validation. Event Detail previews depend on recent in-memory data, not persistent detail storage. Profile has no persistent offline snapshot. Registration and email verification require Firebase connectivity and show errors/retry rather than offline completion. These limits should also be shown during testing.

## Flutter frontend

_Responsible: Flutter team. To be completed with its own scenarios and evidence._
