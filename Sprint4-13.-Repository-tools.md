# 13. Repository tools
## All issues closed
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/d6b1657f-95fa-4f1b-9a60-c9a69d3308ee" />


## Daniel Vergara — Sprint 4 (Kotlin)

Each task was managed with an Issue in **Documentation** and a Pull Request in **SENECApp-Frontend-Kotlin**.

| Task | Issue | PR |
|---|---|---|
| Events BEFORE profiling | [Documentation #68](https://github.com/ISIS3510-Group-27/Documentation/issues/68) | [Kotlin #41](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/41) |
| Events LazyColumn optimization | [Documentation #69](https://github.com/ISIS3510-Group-27/Documentation/issues/69) | [Kotlin #42](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/42) |
| Compare Recommended Groups | [Documentation #70](https://github.com/ISIS3510-Group-27/Documentation/issues/70) | [Kotlin #43](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/43) |
| BQ6 validation | [Documentation #71](https://github.com/ISIS3510-Group-27/Documentation/issues/71) | [Kotlin #44](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/44) |

All four PRs were merged into Kotlin `main` on **November 26, 2026**. This provides a history of separate changes and evidence. **Before submission**, check that each Issue has the right assignee and Sprint 4 milestone, link each PR and close the Issues after verification. Do not claim a review or approval without checking the PR history.

**Repo practices:** feature branches, descriptive commits, separate PRs, Issues and reviewer feedback. Use the group's Sprint 4 milestone and Kanban board when available.

*Other teammates should add their Issue and PR links.*

## Jose Fonseca & Nicolas Salazar — Flutter implementation history

Work is on `feature/Jose`. [Flutter PR #24](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/24) contains the comparison loading/state block; [PR #25](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/25) contains the screen/navigation block. The offline snapshot block is commit `20ac47f` on `feature/Jose`; verify its merge status before the final hand-in. No review, issue assignment or physical-device validation is implied by a commit alone.

### Jose — build and remaining delivery checks

The real Flutter `lib/main.dart` release APK was built on November 27 (59,824,744 bytes, package `co.edu.uniandes.senecapp`, version 1.0.0 / code 1), installed on the temporary ARM emulator and opened the university sign-in screen. API uses AWS and Firebase project `senecapp`. This is a **local artifact**, not an uploaded Firebase distribution. It uses the existing debug-signing configuration, which needs team review before distribution. No real sign-in was tested. [Build provenance](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/release-build.json), [actual startup screenshot](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/release-startup.png).

APK SHA-256: `dbc93f10e71a780228682fd5d7970bc0a60848df4f57581a91af09307f7efc4a`.

The temporary emulator/SDK/system image and isolated build/cache were removed after preserving evidence, reclaiming approximately 15.29 GiB of allocated files. [Cleanup report](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/android-cleanup.json).

**Still required:** physical-phone comparison/profiling, authenticated BQ6/dashboard validation, the visible personal ethics recording/final team video link, and authorized Firebase App Distribution upload/tester invitations followed by the course team notification. No distribution invitations or team messages were sent. The Flutter optimization/source changes remain uncommitted and unstaged for the student's review; wiki documentation publication does not commit that code.

## Camilo Castilla — Kotlin implementation history

| Work | GitHub evidence |
| --- | --- |
| Sprint 3 Discover storage and coroutine corrections | [Kotlin PR #45](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/45) |
| Sprint 3 organization image caching | [Kotlin PR #46](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/46) |
| Sprint 4 group join-source insights | [Kotlin PR #47](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/47) |
| Sprint 4 event date parsing optimization | [Commit 926ce88](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/commit/926ce8890334d2542c646d804d9df97068948433) · [Benchmark results](https://github.com/ISIS3510-Group-27/Documentation/wiki/Sprint4-3.-Micro-optimization-strategies#camilo-castilla--event-date-parsing-kotlin) |


## Daniel Vargas — Sprint 4 (Flutter + backend)

| Task | PR | Commit |
|---|---|---|
| BQ10 group health endpoint | [Backend #15](https://github.com/ISIS3510-Group-27/SENECApp-Backend/pull/15) | `feat: add BQ10 group health endpoint for group leaders` |
| Group health view (Hive, isolate, cache, offline) | [Flutter #28](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Flutter/pull/28) | `feat: add group health view for leaders with BQ10 trend, Hive copy and isolate` |

Both PRs were opened from my branch `feature/Daniel`, as the course asks, and merged into `main` before the delivery. Before opening the Flutter PR I brought the latest `main` into my branch and resolved the conflicts with Nicolas's join sources and Jose's comparison work, keeping both. **Repo practices:** one branch per member, descriptive conventional commits (`feat:`), separate backend and Flutter PRs, and tests in the same PR as the code (4 backend tests, 13 Flutter tests).