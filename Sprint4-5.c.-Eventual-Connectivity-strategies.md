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
