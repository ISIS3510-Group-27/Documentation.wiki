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
