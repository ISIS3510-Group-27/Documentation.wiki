# 5.c. Eventual connectivity strategies

## Daniel Vergara (Kotlin)

| Feature | Strategy | Why |
|---|---|---|
| **Compare Recommended Groups — Sprint 4** | Load fresh recommendations when online; fall back to a valid ObjectBox snapshot offline, with a warning and `Retry`. Compare remains readable; opening/joining a group requires online data. Refresh on reconnection. | Students can compare communities even with unstable Internet without sending unsafe actions. |
| Events — Sprint 3 | Show stored Events when a network request fails; show when the list is cached and allow Retry. | Students can still consult previously loaded events. |
| Event Details — Sprint 3 update | Read saved details from SQLite when offline; disable backend-dependent actions. | Avoid showing an empty page while preventing unconfirmed check-ins. |
| Registration — Sprint 2 | Requires Firebase/network connectivity; show a failure and let the user retry. | Account creation and verification cannot be safely confirmed offline. |

**Viva Voce:** Open Compare online, load two groups, disable network, press Retry, show the offline warning and disabled actions, reconnect and refresh. This flow was tested on a physical Xiaomi. [Implementation guide](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/sprint4/compare-recommended-groups.md).

*Other teammates should describe connectivity strategies for their new features.*

## Jose Fonseca — Flutter comparison

| Scenario | Behavior and reason |
|---|---|
| Online | Prefer the live response and save a reduced account-scoped snapshot. |
| Offline with usable snapshot | Restore it, show its age, allow reading and selecting two groups; disable server-dependent detail actions. |
| Offline without a usable copy | Show an error and Retry; do not invent recommendations. |
| Reconnection | Refresh; preserve selections still present; enable actions only after a successful live response. |
| 401/403 and other non-server HTTP failures | Do not conceal authentication/authorization errors behind saved results. |
| Account/session change | Reject pending old-session results and use the new account's database. |

The saved copy is valid for less than 24 hours. No offline joins are queued. This deliberately separates readable saved information from actions requiring current server attribution. [State machine](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/blob/feature/Jose/lib/features/compare_groups/compare_groups_view_model.dart).

**Observed on Android emulator:** online load → disable emulator Wi-Fi/mobile data → close/reopen comparison from native SQLite → disabled details → restore network → live refresh → enabled details; subsequent fixture join attribution passed. [Actual offline screen](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/offline.png), [reconnected screen](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/reconnected.png). No physical device or production test account was available.

## Camilo Castilla — Join-source insights offline (Kotlin)

When the phone is offline, the screen opens the most recent saved snapshot for the signed-in account and group and shows its age. Pull-to-refresh displays a snackbar explaining that the saved copy will update when connectivity returns. A first visit with no snapshot shows a Retry action. If an online refresh fails, an existing snapshot stays visible with an update status. When connectivity returns, the ViewModel automatically reloads the data. Repository and ViewModel tests cover offline fallback, an empty offline history and reconnection.

[Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47)

## Nicolas Salazar: Where your members come from, and reconnection for the whole app (Flutter)

**The new view**

| Scenario | Behavior | Why |
|---|---|---|
| Offline, answer saved before | Opens the last answer from SQLite with "Saved … ago on this phone. New joins show up here once you are back online; it refreshes by itself." | The numbers cover 90 days and change slowly, so a few hours old is still useful to a leader. |
| Pull-to-refresh while offline | A snackbar explains the copy updates when the connection is back; nothing fails. | No dead-end error for an action that can't work yet. |
| Offline, first visit | Explains that the answer is worked out from what students do in the app, so the first look needs a connection, with Retry. | Says *why*, not a generic error. |
| Online, request failed | Keeps the saved answer with "Saved … · could not update". | A failure doesn't erase what the leader already had. |
| Connection returns | Reloads by itself. | The leader doesn't have to remember to refresh. |
| Backend refuses (401/403, e.g. no longer an admin) | Clears the saved history for that account and stops showing it. | A saved copy must never outlive the permission to see it. |

**Reconnection fix for the whole app** ([PR #30](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/30)). Testing this view showed that after the app **started offline**, the "Can't reach SENECApp" banner stayed until a restart, even though the data was live again. There were three causes, each now fixed:

1. Reloads fired the instant Android reported a network, a moment before requests got through. `ConnectionStatus` now waits until the backend answers (`GET /health`, retrying after 0.5, 1, 2, 4 and 8 s) before announcing the return.
2. The profile, class schedule, interests and buildings are loaded at start-up, not by a screen, so nothing refreshed them. The home shell now refreshes them on reconnection and re-registers the phone for push notifications.
3. The first request right after a return can still fail. If a screen still shows the saved copy 5 s later, the return is announced again (up to twice); each screen reloads only what it needs.

Verified on the emulator: start in airplane mode → open the view (saved copy) → turn the network on → the view and every screen reload, and the banner clears. 4 new tests in `test/eventual_connectivity_test.dart`.

Screenshots of each state: [wiki 4](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-4.-New-views#nicolas-salazar--where-your-members-come-from-flutter).
