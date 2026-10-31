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

#### Previous Sprint 2 features (mandatory)

| Requirement | Feature | Description | Responsible |
|---|---|---|---|
| (a) Uses phone sensors | QR check-in | The camera scans the venue's QR code; GPS (with consent) confirms the student is within 500 m. Organizers show the QR from the event page; codes can also be typed. | Nicolas Salazar |
| (b) Answers type 2 BQs | Personalized recommendations, Explore search and filters, "Free right now" | Recommendations answer BQ2, search and filters answer BQ12 and BQ13, and "Free right now" suggestions answer BQ3. | Nicolas Salazar |
| (c) Context-aware | "Free right now" | Events that fit the student's current or next free block, from their class schedule, the time of day and their location | Nicolas Salazar |
| (d) Smart feature | Learning recommender | The backend ranks groups with a logistic-regression model retrained nightly on its own results; the app shows why each group was picked | Nicolas Salazar |
| (e) Authentication | Firebase email/password sign-in | For verified `@uniandes.edu.co` accounts (account creation, email verification, session restore, sign-out), plus a dev sign-in for local work | Nicolas Salazar |
| (f) External services | Firebase Authentication and Firebase Cloud Messaging | Sign-in and push notifications; the app's groups, events, recommendations, notifications, check-in, schedule and analytics use the SENECApp backend | Nicolas Salazar |
| (a) Uses phone sensors | Outdoor mode | The ambient light sensor (read through `MainActivity` with an EventChannel) turns on stronger contrast, bold and slightly larger text in direct sunlight (QS8). It switches on after 3 s above 10,000 lux and off after 3 s below 3,000 lux, so shadows don't make it flicker. The sensor is only read while the app is open. Profile lets the student choose Auto, On or Off. | Daniel Vargas |
| (b) Answers type 2 BQs | BQ3 when creating an event | The Create event screen shows group leaders the hours and campus buildings where free-block event suggestions get the most interaction (BQ3). Tapping one fills the start time and building of the form. Served by `GET /groups/{id}/insights/audience`, which reuses the BQ3 query for group admins. | Daniel Vargas |
| (c) Context-aware | Leave-time reminder | On an event page, the student turns on a local notification that tells them when to leave. It counts the walk from their GPS position (if the event is within 3 hours and location is allowed) or from the building of their previous class, and waits for a class to end. No reminder if they are in class when the event starts. Planned again every time the app comes back to the foreground. Tapping it opens the event. | Daniel Vargas |
| (d) Smart feature | Suggested event times | "Your members can make it" proposes the 3 weekly times when most members are out of class, weighted by the attendance of the group's past events at that weekday and hour. Leaders only see how many members are free, never anyone's schedule. Served by `GET /groups/{id}/insights/best-times`. | Daniel Vargas |
| (e) Authentication | Sign in with Microsoft | "Continue with Microsoft" signs in with the student's Uniandes Microsoft account through Firebase (`MicrosoftAuthProvider`, Uniandes tenant). Non-Uniandes accounts are rejected, and unverified ones go through the usual verification email. | Daniel Vargas |
| (f) External services | Group cover photos | Group admins change the cover photo from the camera or gallery. The photo is resized and uploaded to the SENECApp backend (`POST /groups/{id}/cover`), which removes its metadata (including GPS) and serves it. Uploaded photos take priority over the bundled art. *(Updated: the first version stored photos in Firebase Storage; they now go through the backend.)* | Daniel Vargas |

#### Previous Sprint 2 features (additional)

| Feature | Description | Responsible |
|---|---|---|
| Project setup, theme and brand assets | Flutter project, colour palette, typography, app icons and images | Nicolas Salazar |
| Shared widgets | Cards, chips, badges, list tiles used across screens | Daniel Vargas |
| Navigation shell | Bottom navigation with a navigator per tab, system back handling | José Fonseca |
| App bootstrap | App state provider, theme and phone frame wiring, asset catalog loading, first widget tests | José Fonseca |
| Discover screen (UI) | Search field, category chips, featured carousel | José Fonseca |
| My RSOs screen (UI) | Memberships and semester summary | José Fonseca |
| Group detail screen (UI) | Cover, stats, about, events, members, join button | Daniel Vargas |
| Profile screen (UI) | Identity card, interests, account settings | Daniel Vargas |
| Notifications screen (UI) | Inbox with "Mark all read" | Daniel Vargas |
| Create RSO form (UI) | Proposal form with category picker and confirmation | Nicolas Salazar |
| Events screen (UI) | Upcoming events with "My RSOs" filter | Nicolas Salazar |
| Sign-in and session | Firebase sign-in, account creation, email verification, session restore, sign-out, profile from the backend | Nicolas Salazar |
| Backend connection | API client with tokens, device and session headers, token refresh and readable errors | Nicolas Salazar |
| Groups, events and notifications from the backend | Real data on every screen, with loading, error and pull-to-refresh states | Nicolas Salazar |
| Explore search and filters | Server-side search (debounced), sort, official only, upcoming events, interests, building | Nicolas Salazar |
| Save and join | Saves and joins sent with where the student came from; join form with optional note | Nicolas Salazar |
| Personalized recommendations | "Recommended for you" carousel with reasons, "See all" list, popular groups as fallback | Nicolas Salazar |
| "Free right now" | Location consent, GPS with fallbacks, free-block banner, suggestions with walking time | Nicolas Salazar |
| Class schedule | Add, edit and remove weekly classes | Nicolas Salazar |
| Event detail | Event page with host, time, place and check-in status | Nicolas Salazar |
| QR check-in | Camera scanner, GPS distance check, typed-code fallback, organizer QR | Nicolas Salazar |
| Analytics | Screen views with load times, errors, join form; offline queue sent in batches | Nicolas Salazar |
| Push notifications | Device registration, tapping a push opens its event or group, in-app banner, swipe to dismiss | Nicolas Salazar |
| Create RSO proposals | Real submission with optional interests; "Pending review" and "Not approved" statuses | Nicolas Salazar |
| Location consent setting | Turn location use on or off from Profile | Nicolas Salazar |
| Event search | Case-insensitive local search by title, organization and place, combining search words and sorting by start time. | José Fonseca |
| Event date filters | Any date, Today and Next 7 days (today plus six days), using local-day boundaries; date filters exclude cancelled events. | José Fonseca |
| Saved events | Save and 'unsave' events persistently on the device, separated by student, with a Saved view in Events. | José Fonseca |
| Class conflict warning | Warns in event details when the event overlaps recurring classes from the existing schedule, interpreted in Bogota time; consecutive intervals do not conflict. | José Fonseca |
| Copy event details | Copies title, organization, date, time, place, cancellation status and description to the clipboard, with confirmation. | José Fonseca |
| Saved-event itinerary | Maximizes the number of complete non-overlapping saved events using earliest-finish selection. Excludes cancelled, already-started and invalid-duration events; does not account for travel time or classes. | José Fonseca |

### New in Sprint 3

| Feature | Description | Responsible |
|---|---|---|
| **Offline copy of the app** | The profile, schedule, catalog, My RSOs, the Explore page, both event lists, every group and event page opened, the inbox, organizers' QR codes and the attendance count are kept per account in SQLite. The app opens and can be browsed without a connection; sign-out deletes the copy. | Nicolas Salazar |
| **Connection awareness** | Offline banner, "Saved … ago" notes, checks before online-only actions, and refresh on reconnection, with a specific behavior per view. | Nicolas Salazar |
| **Check-ins without signal** | A QR scanned offline is kept with the position read at the venue and sent by itself when the connection returns. | Nicolas Salazar |
| **Faster lists** | Long answers from the backend and long cached lists are decoded on a background isolate; recently opened group and event pages show instantly from memory. | Nicolas Salazar |
| **Covers ready offline** | Group photos are stored on disk; the photos of the student's own groups are downloaded in the background. | Nicolas Salazar |
| **"Admin" in My RSOs** | The membership card says *Admin* for groups the student leads (backend now sends the role in group lists). | Nicolas Salazar |
| **Shared cached data per session** | Cached answers can no longer leak into the next account signed in on the same phone, and a check-in updates the attendance in every saved list. | José Fonseca |
| **Event drafts** | Organizers' event forms are saved on the phone (SQLite) and survive closing the app. Publishing waits for a connection and is protected against duplicates when an answer is lost. | José Fonseca |
| **Directions to the venue** | Straight-line distance from the GPS (works offline) and Google Maps walking directions. The position is only read when asked and only shared when opening a route. | José Fonseca |
| **Leave reminders respect permissions** | Reminders are only turned on once notifications are allowed. | José Fonseca |
| **Profile tips for leaders (BQ4)** | Group admins see which profile fields students' saves and joins depend on most, and which ones their group is missing. | Daniel Vargas |
| **Cover photos without signal** | A new cover photo is compressed and kept on the phone, then uploaded by itself when the connection returns; it then shows everywhere without reloading. | Daniel Vargas |
| **Leader insights offline** | Best times, audience and profile tips are cached in memory and on disk, and shown with their age when the backend can't be reached. | Daniel Vargas |
| **Outdoor mode fixes** | Corrected light threshold, location permission and web start-up. | Daniel Vargas |
