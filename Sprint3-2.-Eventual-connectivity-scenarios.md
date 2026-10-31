# 2. Eventual connectivity scenarios

## Kotlin frontend

| Scenario | Offline event | Application behavior | When connection returns | Strategy | Responsible |
|---|---|---|---|---|---|
| **EC1 – Events** | Student loses internet after loading events | Display saved events, cached timestamp and Retry; allow browsing the existing list | Refresh events and replace the stored snapshot | Network-first + SharedPreferences | Daniel Vergara |
| **EC2 – Discover** | Student loses internet after opening Discover | Show saved organization results and categories for the same user and filters; show offline information | Refresh from backend and update the snapshot | Network-first + SharedPreferences | Camilo Castilla |
| **EC3 – My RSOs** | Student loses internet after loading joined/saved groups | Show the last saved groups and a connection warning | Refresh group lists | Persistent local group snapshots | Luciana Bacci T|
| **EC4 – BQ1 analytics** | Screen visits/errors are recorded offline or the app crashes | Store pending events or a fatal crash marker without blocking the UI | Retry events in batches; recover crash markers on restart | Persistent outbox + retry | Daniel Vergara |

### Why these scenarios?

Without an offline strategy, a connectivity failure could produce blank lists, lose telemetry or prevent users from seeing recently loaded information. The app keeps read-only snapshots where appropriate and clearly indicates when content is not fresh. Online mutations such as check-in, joining groups and account creation are not falsely marked as successful.

**Important limits:** An offline cold start can stop at Firebase session validation. Event Detail previews depend on recent in-memory data, not persistent detail storage. Profile has no persistent offline snapshot. Registration and email verification require Firebase connectivity and show errors/retry rather than offline completion. These limits should also be shown during testing.

---

## Flutter frontend

Students use SENECApp where the connection is worst: ML basement and auditoriums at event venues, campus Wi-Fi that drops between buildings, and mobile data that runs out at the end of the month. The rule we designed around: **the app never shows a blank screen or an endless spinner, nor loses something the student created, and says what works and what doesn't on the screen they're on.** There is no single "no connection" message for the whole app, thus, each view has its own behavior.

### How the app knows

```mermaid
flowchart LR
    plugin["connectivity_plus<br/>(network on/off)"] --> svc["ConnectivityService<br/>(Adapter)"]
    svc --> status["ConnectionStatus<br/>online · offlineSince ·<br/>reconnected (Stream)"]
    api["ApiClient<br/>timeout 15 s, no network,<br/>5xx = unreachable"] --> cache["OfflineCache<br/>network first,<br/>phone's copy when unreachable"]
    cache --> fresh["DataFreshness<br/>which data is a saved copy,<br/>and how old"]
    status --> ui["Banner · per-view notes ·<br/>checks before actions ·<br/>refresh on reconnect"]
    fresh --> ui
```

- **Two signals, because "Wi-Fi on" doesn't mean "backend reachable".** The network signal (`connectivity_plus`) lets screens react *before* a request fails. Requests that fail anyway (captive portal, backend down, timeout) are caught where they're made: the data layer answers with the phone's copy and records how old it is.
- **One stream for coming back.** `ConnectionStatus.reconnected` fires once per return; every screen that showed saved or missing data, and every queue (check-ins, cover photos, analytics), listens to it.

### Scenarios we manage

| # | Scenario | What the app does |
|---|---|---|
| S1 | **Opening the app with no connection** | It opens with the last profile, groups, events and inbox the student saw (saved per account in SQLite). A banner says "You're offline. You can still browse what you saw last." |
| S2 | **First launch ever, offline** (nothing saved yet) | "The first time you sign in on this phone needs a connection. After that, SENECApp opens offline with what you saw last." It retries by itself when the network comes back. |
| S3 | **Losing the connection while browsing** | The banner appears; every list and page keeps working from the phone's copy, with "Saved 2h ago" and what still works on that screen. |
| S4 | **Wi-Fi on but the backend unreachable** (captive portal, server down, timeout) | Same as S3, with "Can't reach SENECApp. Showing what you saw last." |
| S5 | **An action that needs the backend, while offline** | The action is stopped *before* sending, with a dialog saying why it needs a connection (slide "warn the user that they need a connection"). Nothing typed is lost. |
| S6 | **Something created offline that must reach the backend later** | It is kept on the phone and sent by itself on reconnection: a scanned check-in, a new cover photo, an event draft. |
| S7 | **The connection drops in the middle of a request** | Check-ins keep the scan for a retry. Event publishing is marked as uncertain before it's sent, so a lost answer never publishes the event twice. |
| S8 | **Coming back online** | "Back online. Updating your groups and events." Shared data reloads, every screen that showed a saved copy refreshes, and the queues (check-ins, photos, analytics) are sent. |

### How each view behaves

| View | Offline behaviour | Scenarios | Responsible |
|---|---|---|---|
| **Whole app** | Banner above every tab; snack bar and refresh on reconnection | S3, S4, S8 | Nicolas Salazar |
| **Sign-in / profile loading** | Opens from the saved profile; first launch explains and retries by itself | S1, S2 | Nicolas Salazar |
| **Discover** | Saved Explore list with its age. Typing a search sends nothing and says "Search and filters need a connection"; recommendations fall back to the saved *Featured* groups | S1, S3, S5 | Nicolas Salazar |
| **Events** | Saved lists. Search, date filters, *Saved* and the itinerary keep working (they run on the phone). The *Free right now* card says why it needs a connection | S3, S5 | Nicolas Salazar |
| **Free right now** | Doesn't read the GPS or send anything; explains why, offers "Browse saved events", loads by itself on reconnection | S5, S8 | Nicolas Salazar |
| **Event detail** | Saved page. Saving the event, copying its details, the class-conflict warning, the leave reminder and the organizer's QR code all work offline | S3 | Nicolas Salazar |
| **QR check-in** | The scan and the GPS position at the venue are kept; "Scan saved" until the connection returns, then sent by itself. Also when the connection drops mid-send | S6, S7 | Nicolas Salazar |
| **Group (RSO) page** | Saved profile. Join, save and request admin are stopped with a reason before the join form even opens | S3, S5 | Nicolas Salazar |
| **My RSOs** | Saved memberships and semester summary; cover photos were downloaded ahead of time | S1, S3 | Nicolas Salazar |
| **Notifications** | The inbox can be read offline. Opening one doesn't record it (so BQ8 counts it correctly later); clearing waits for the connection | S3, S5 | Nicolas Salazar |
| **Profile, Schedule** | Location consent and schedule edits explain that they're stored on the backend; edits stay on screen | S5 | Nicolas Salazar |
| **Create event** | Drafts are saved on the phone (SQLite) and survive closing the app. Offline, "Drafts stay on this device; publishing waits for a connection". Publishing is marked as uncertain *before* it's sent, so a lost answer asks the organizer to check instead of publishing twice | S5, S6, S7 | José Fonseca |
| **Directions to an event** | The distance to the venue is computed from the GPS offline; a note says Google Maps may need a connection for the route | S3 | José Fonseca |
| **Change cover photo** | The photo is compressed and saved on the phone (SQLite outbox): "Saved on this phone. It uploads when you are online." The group page shows "A new cover photo is waiting for a connection" until it's sent by itself on reconnection; then the new photo appears everywhere without reloading | S6, S8 | Daniel Vargas |
| **Leader insights** (best times, audience, profile tips) | Shown from the phone's copy with its age when the backend can't be reached | S3, S4 | Daniel Vargas |
| **Create RSO, Admin requests** | Sending is stopped with a reason; the form keeps everything typed | S5 | Nicolas Salazar |

### Some examples of the app reacting
Here you can see **scenarios 1 and 3** when opening the app without internet (airplane mode)
<img width="381" height="827" alt="image" src="https://github.com/user-attachments/assets/3c043ec9-4de6-4597-a60e-428a790055ba" />

**Scenario 5:**  
<img width="368" height="131" alt="image" src="https://github.com/user-attachments/assets/ef832cd0-c701-42a0-aa35-7a4a6afb0083" />  

<img width="283" height="376" alt="image" src="https://github.com/user-attachments/assets/4af252c2-6185-4c4f-b500-15e93fe65c41" />



