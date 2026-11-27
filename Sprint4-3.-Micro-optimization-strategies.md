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

## Jose Fonseca — Event date filtering (Flutter)

**Problem:** date bounds were rebuilt for each event, even when Any date was selected. **Change:** compute bounds once per filtering call, and return an independent list copy for an empty search with Any date. Preserve cancellations, order, end-exclusive date limits and fresh bounds when the date changes. The existing normalized-text Expando cache and list/image optimizations belong to earlier teammate work, not this contribution.

**Measured November 27:** Android ARM emulator, API 30, two virtual cores, 1,536 MiB RAM, SwiftShader, America/Bogota; Flutter 3.47.4 profile/AOT. Three BEFORE and three AFTER sessions, three rounds and 5,000 calls per case, with fixed synthetic inputs of 50 and 160 events. All six sessions returned identical ordered IDs and checksums.

| Events | Case | Before µs/call | After µs/call | Median reduction |
|---:|---|---:|---:|---:|
| 160 | all | 36.42 | 0.40 | 98.90% |
| 160 | search | 105.17 | 66.29 | 36.97% |
| 160 | search_week | 66.70 | 20.95 | 68.59% |
| 160 | today | 48.43 | 5.32 | 89.01% |
| 160 | week | 104.78 | 62.33 | 40.51% |

These are median **elapsed filtering durations**, with nine batch observations per variant, not full-screen load times, frame times, CPU utilization, battery or carbon savings. Emulator/host scheduling and allocation/GC affect timings. A physical-phone repeat is still required by the course. The raw VM timeline buffer is bounded, so the longer BEFORE captures may omit earliest spans; all timing batches are separately preserved.

The source optimization and harness are currently local working-tree changes on `feature/Jose`, awaiting the student's code review/commit. Do not describe them as merged. Exact BEFORE/AFTER source snapshots, hashes and metrics are archived below to make the result independently reviewable.

**Evidence:** [full results/ranges](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/profiling/RESULTS.md), [manifest](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/profiling/manifest.json), [BEFORE source](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/profiling/before/event_filters.dart.txt), [AFTER source](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/profiling/after/event_filters.dart.txt). Raw VM traces: [BEFORE run 1](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/raw-profiling/before/run-1/timeline.json.gz), [AFTER run 1](https://raw.githubusercontent.com/wiki/ISIS3510-Group-27/Documentation/assets/sprint4/jose/flutter/raw-profiling/after/run-1/timeline.json.gz). All six captures, metrics and harness sources are in the same asset directory.
