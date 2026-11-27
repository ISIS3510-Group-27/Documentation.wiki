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

### Profiling evidence

> **Screenshot BEFORE to add:** Perfetto/Android Studio frame timeline with the original Events list.
<img width="1522" height="522" alt="events-before-frametimeline" src="https://github.com/user-attachments/assets/47876a43-c577-48fc-a3c8-f5775175e210" />


> **Screenshot AFTER to add:** The equivalent profiling view after LazyColumn.
<img width="1522" height="522" alt="events-after-frametimeline" src="https://github.com/user-attachments/assets/8f76b271-793f-46be-acbf-ff1a8e941074" />

