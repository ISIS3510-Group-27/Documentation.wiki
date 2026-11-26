# 3. Micro-optimization strategies

## Daniel Vergara — Events list (Kotlin)

**Problem:** Events rendered all rows using `forEach` inside a scrollable `Column`. This was costly when the list was large.

**Change:** Replaced that list with `LazyColumn` and stable event IDs (`items(events, key = { it.id })`). Compose now creates visible rows on demand. The design, search, filters and navigation were preserved. No date-parsing optimization was included, so the impact of the list change could be measured separately.

**Profiling:** Three BEFORE and three AFTER rounds on a **physical Xiaomi 25078RA3EL**, Android 16, with **160 deterministic debug-only events**. The connected production account returned zero events, so the real Events composable was tested with a fixed local fixture; no fake events were added to the backend. Measurements used Android `gfxinfo`, `dumpsys meminfo` and a Perfetto trace.

| Metric | BEFORE | AFTER | Result |
|---|---:|---:|---|
| Longest frame when opening Events | 8,568 ms | 1,101 ms | **87.16% lower** |
| Longest frame when removing a filter | 4,233 ms | 347 ms | **91.81% lower** |
| CPU time while opening | 7,900 ms | 2,253 ms | 71.48% lower |
| Final memory PSS | 195.63 MiB | 160.12 MiB | **18.15% lower** |
| Initial scroll p95 | 41.22 ms | 42.14 ms | 2.23% higher |
| Final scroll p95 | 19.04 ms | 24.41 ms | 28.21% higher |

**Conclusion:** opening and rebuilding the full list became much faster and final memory use was lower. Some scroll p95 values increased, so the change does **not** improve every metric. Maximum frame times are observed frame durations, **not** full screen-load times.

**Code:** [`EventFeedScreen.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/EventFeedScreen.kt). **Reports:** [BEFORE](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/performance/sprint4/baseline/README.md) / [AFTER](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/performance/sprint4/after-lazycolumn/README.md). PRs [#41](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/41) and [#42](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/42).

### Profiling evidence — images to add

> **Screenshot BEFORE to add:** Perfetto/Android Studio frame timeline with the original Events list.

<!-- IMAGE SLOT 1: Upload a readable BEFORE profiler screenshot: Perfetto / Android Studio Frame Timeline showing Events opening or filter removal. The trace is in the local BEFORE ZIP. Paste the GitHub-uploaded image URL here. -->

> **Screenshot AFTER to add:** The equivalent profiling view after LazyColumn.

<!-- IMAGE SLOT 2: Upload the corresponding AFTER profiler screenshot, same timeline and workload. Paste the GitHub-uploaded image URL here. -->

<!-- IMAGE SLOT 3 (optional): Upload before-events.png and after-events.png from docs/performance/sprint4/after-lazycolumn/ to illustrate visual parity. These are UI screenshots, NOT proof of measured performance. -->

**Viva Voce:** show the code BEFORE vs. AFTER in PR #42, describe lazy composition, open both profiler captures, and explain the results and the scroll p95 trade-off.

*Other teammates should add their own micro-optimizations, with profiler evidence.*
