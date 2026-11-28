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



## Camilo Castilla — Event date parsing (Kotlin)

**Problem.** Event filtering and itinerary generation repeatedly parsed ISO timestamps during sorting. An empty search also built a lowercase search string for every candidate.

**Change.** Parse each candidate’s timestamps once, sort using the computed dates, and reuse them for the itinerary. Build search text only for queries with terms. Event ID still breaks sort ties.

**Profiling.** Both versions used Daniel Vergara’s fixture of 160 fixed events on the same physical Android 16 device (model 25078RA3EL). Each of three paired rounds ran each version in a fresh Android Runtime process, with 50 warm-up calls and 40 timed calls per operation. That yielded 120 samples per operation and version, or 720 total. The harness measured elapsed time and CPU time on the benchmark thread.

| Operation | Median elapsed before → after | Elapsed p95 before → after | Median thread CPU before → after | Median elapsed reduction |
| --- | ---: | ---: | ---: | ---: |
| Filter all events | 30.78 → 2.06 ms | 32.74 → 3.97 ms | 27.75 → 2.04 ms | **93.3%** |
| Search Robotics | 8.42 → 1.19 ms | 8.93 → 3.22 ms | 7.54 → 1.17 ms | **85.9%** |
| Build itinerary | 37.03 → 4.23 ms | 39.67 → 6.44 ms | 33.87 → 4.07 ms | **88.6%** |

```mermaid
xychart-beta
    title "Median elapsed time"
    x-axis ["All events", "Search Robotics", "Itinerary"]
    y-axis "Milliseconds" 0 --> 40
    bar [30.78, 8.42, 37.03]
    bar [2.06, 1.19, 4.23]
```

Elapsed time per call. For each operation, the first bar is before the change and the second is after.

```mermaid
xychart-beta
    title "Median benchmark-thread CPU time"
    x-axis ["All events", "Search Robotics", "Itinerary"]
    y-axis "Milliseconds" 0 --> 40
    bar [27.75, 7.54, 33.87]
    bar [2.04, 1.17, 4.07]
```

CPU time per call. For each operation, the first bar is before the change and the second is after.

**Verification.** Both versions returned the same ordered results: 160 events, 40 Robotics results, and 80 itinerary entries. All nine Event Planning unit tests passed, including the regression test for equivalent timestamps and invalid dates.

**Scope.** These timings cover standalone filtering and itinerary calculations. Daniel Vergara’s separate section above reports frame timing and memory for list rendering.

**Code.** [Baseline feff712](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/feff712/app/src/main/java/com/senecapp/data/EventPlanning.kt) · [Optimization 926ce88](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/commit/926ce8890334d2542c646d804d9df97068948433).

Change:

One constant DateTimeFormatter (immutable and thread-safe) in data/DateLabels.kt.
Rso.nextEventLabel is formatted once, when the group is parsed (on IO) or read from SQLite; the card only reads it.
The Regex is no longer needed, because OffsetDateTime.parse accepts fractional seconds.

How it was measured: Android Studio emulator [AVD, API, RAM, Mac], debug build, same account and same 8 groups, 3 runs before and 3 after (median), using scripts/performance/sprint4/profile_my_rsos.py. Allocations were measured with MyRsosDateBenchmarkTest, which runs the old and new code side by side.

<div dir="ltr"><div>
Metric (median) | Before | After
-- | -- | --
Bytes allocated per recomposition (8 cards) | [tu número] | [tu número]
µs per recomposition | [tu número] | [tu número]
Reopen My RSOs: average frame | 73.1 ms | 71.9 ms
Reopen My RSOs: p95 frame | 110.2 ms | 111.9 ms
Reopen My RSOs: CPU per cycle | 1650 ms | 1636 ms

</div></div><p dir="ltr"><strong>Interpretation (honest):</strong> allocations from date formatting almost disappear, and that work leaves the main thread. On the emulator, frame times did not change measurably, because the removed cost (well under 1 ms) is tiny compared with roughly 72 ms per emulated frame, and run-to-run noise is larger than the effect. Absolute emulator values don't represent a real phone; only the before/after comparison in the same environment is meaningful.</p>

<div dir="ltr"><div>
Metric (median) | Before | After
-- | -- | --
Bytes allocated per recomposition (8 cards) | [tu número] | [tu número]
µs per recomposition | [tu número] | [tu número]
Reopen My RSOs: average frame | 73.1 ms | 71.9 ms
Reopen My RSOs: p95 frame | 110.2 ms | 111.9 ms
Reopen My RSOs: CPU per cycle | 1650 ms | 1636 ms

</div></div><p dir="ltr"><strong>Interpretation (honest):</strong> allocations from date formatting almost disappear, and that work leaves the main thread. On the emulator, frame times did not change measurably, because the removed cost (well under 1 ms) is tiny compared with roughly 72 ms per emulated frame, and run-to-run noise is larger than the effect. Absolute emulator values don't represent a real phone; only the before/after comparison in the same environment is meaningful.</p>

# 3. Micro-optimizations (Flutter)

## Nicolas Salazar

## How it was measured

| | |
|---|---|
| **Tool** | Flutter's timeline (the same data DevTools' Performance view shows), recorded with `integration_test` + `flutter_driver` (`binding.traceAction`), plus the image cache's own counters and `debugProfileBuildsEnabled` (DevTools *Track widget builds*) |
| **Build** | `flutter drive --profile --no-dds` (profile mode: AOT-compiled like release, with the timeline on). Flutter 3.41.9 |
| **Device** | Pixel 8 emulator (Android, x86_64) |
| **Data** | Local backend with the seeded simulation (24 groups, 48 upcoming events), dev sign-in as the demo student |
| **Before / after** | *Before* = `main` (`45e9834`); *after* = `feature/Nicolas`. **The same script** (`integration_test/perf_test.dart`) runs on both |
| **Session** | 1) scroll the Discover list down and back up (12 flings each way); 2) save/unsave an event 10 times on Events; 2b) 4 more taps with build tracing on; 3) scroll the Events list (8 flings) |
| **Runs** | 3 per side, alternating |

Raw results: `profiling/before-{1,2,3}/` and `profiling/after-{1,2,3}/` (`*.timeline_summary.json`, `memory.json`), `profiling/widget-builds.txt`, `profiling/frame-timings.txt`.

**A note on the emulator.** Image memory and widget-build counts are deterministic: the same in every run. Frame *times* are not: the emulator shares the laptop's CPU and GPU with everything else running, and the same build's 90th-percentile build time varied by more than 10× between runs (one "before" run was the fastest of all six). So we use the deterministic numbers as the evidence and give frame times as medians of three runs, with every run shown.

---

## MO1. Decode cover photos at the size they are drawn

**Problem.** `OrgImage` showed group photos with `CachedNetworkImage` / `Image.asset` and no target size, so Flutter decoded every cover at its file size. The bundled covers are 900×600: about **2.1 MB of decoded pixels each** (900 × 600 × 4 bytes), even on the 56-px tile of a list row. The image cache (100 MB by default) filled up with full-size bitmaps, evicted them while scrolling and decoded them again.

**Change.** `lib/core/widgets/org_image.dart`: read the slot size with a `LayoutBuilder`, convert to physical pixels, and pass it as `memCacheWidth` (network covers) / `cacheWidth` (bundled covers). The decoder then produces a bitmap of that width, keeping the aspect ratio.

```dart
static int? _decodeWidth(BuildContext context, BoxConstraints constraints) {
  // Covers are 3:2 and drawn with BoxFit.cover, so a slot taller than 3:2
  // (a square tile) crops the sides and needs 1.5x its height in width.
  final fromWidth = constraints.hasBoundedWidth ? constraints.maxWidth : 0.0;
  final fromHeight = constraints.hasBoundedHeight
      ? constraints.maxHeight * 1.5
      : 0.0;
  final width = fromWidth > fromHeight ? fromWidth : fromHeight;
  if (width == 0) return null;
  final pixels = width * MediaQuery.devicePixelRatioOf(context);
  // Rounded up to 64 px so slightly different layouts share one decoded copy.
  return ((pixels / 64).ceil() * 64).clamp(64, 2048);
}
```
```dart
CachedNetworkImage(imageUrl: url, cacheManager: CoverCache.shared,
    fit: BoxFit.cover, memCacheWidth: decodeWidth, /* … */);
Image.asset(path, fit: BoxFit.cover, cacheWidth: decodeWidth, /* … */);
```

**Why the `BoxFit.cover` correction.** Decoding at the tile's *width* alone would make square tiles blurry: a 3:2 photo covering a square is scaled by its height. Tested in `test/org_image_test.dart` (56×56 at 3× → 256 px; 360×200 at 3× → 1088 px).

**Result.** Image cache after scrolling the whole Discover list:

| | Before | After |
|---|---|---|
| Image cache size | **32.2 MB** | **10.1 MB (−69%)** |
| Images in the cache | 18 | 19 |
| Live images | 13 | 15 |

<img width="960" height="630" alt="chart-image-cache" src="https://github.com/user-attachments/assets/6d6861e5-6d2d-4923-a5f0-def733f66c00" />


The cache keeps more images (19 vs 18) in less than a third of the memory, the same in all six runs. Less memory to fill also means fewer evictions and re-decodes when the student scrolls back, and less pressure on low-RAM phones.

---

## MO2. Saving an event rebuilds one card, not the whole Events screen

**Problem.** `EventsScreen` called `context.watch<AppState>()` at the top of its build. `AppState` notifies for many things (unread count, memberships, a save starting, a save finishing), and each notification rebuilt the whole screen: header, week banner, filters and **every event card**. Saving one event notified twice (saving → saved), so each tap rebuilt every visible card twice.

**Change.** `lib/features/events/events_screen.dart`: the screen no longer watches `AppState`. It only selects the saved events while the *Saved* view is open (where the list itself depends on them), and each card listens to **its own** saved state through a small `_EventSaveState` widget with `context.select`:

```dart
// The screen: depends on saved events only in the Saved view.
context.select<AppState, String?>(
  (state) => vm.savedOnly ? state.savedEventIds.join(',') : null,
);
```
```dart
/// One event's saved state, rebuilt alone when that event is saved or
/// unsaved, instead of rebuilding every card on the screen.
class _EventSaveState extends StatelessWidget {
  const _EventSaveState({required this.eventId, required this.builder});
  final int eventId;
  final Widget Function(bool saved, bool saving) builder;

  @override
  Widget build(BuildContext context) {
    final (saved, saving) = context.select<AppState, (bool, bool)>(
      (state) => (state.isEventSaved(eventId), state.savingEvent(eventId)),
    );
    return builder(saved, saving);
  }
}
```

`select` compares the selected value (a record, compared by value) and rebuilds only when it changes, so the other cards' `(false, false)` never triggers a rebuild.

**Result.** Widgets built during 4 save taps (timeline with build tracing, DevTools *Track widget builds*):

| Widget | Before | After |
|---|---|---|
| `_EventCard` | **25** | **4** (one per tap) |
| Save `IconButton` | 25 | 4 |
| `_WeekBanner` | 5 | 0 |
| `AppCard` (all cards on screen) | 92 | 64 |

<img width="1080" height="630" alt="chart-widget-builds" src="https://github.com/user-attachments/assets/b594851e-51c6-4b22-b8df-7bc1d171443e" />


---

## MO3. Filter the events list only when an input changes

**Problem.** `EventsViewModel.visibleEvents` ran the search + date filter + sort on **every build**, and every search lower-cased and joined each event's title, group and place again. With MO2 the screen rebuilds less, but it still rebuilds (pull-to-refresh, list changes, the Saved view).

**Change.**
1. `lib/features/events/events_view_model.dart`: keep the last result with the inputs it came from (`_VisibleKey`: the list *by identity*, query, date filter, saved ids in the Saved view, and the day) and return it while they're unchanged:

```dart
final key = _VisibleKey(
  source: source, query: _query, dateFilter: _dateFilter,
  savedIds: _savedOnly ? _appState.savedEventIds.join(',') : null,
  day: DateTime(now.year, now.month, now.day),
);
if (_visible case (final cachedKey, final cached) when cachedKey == key) {
  return cached;
}
```

2. `lib/features/events/event_filters.dart`: build each event's search text once and attach it to the event with an `Expando` (no model change; it goes away with the event when a new list arrives), and compile the whitespace `RegExp` once instead of per search:

```dart
final _spaces = RegExp(r'\s+');
final _searchTexts = Expando<String>('event search text');

String _searchText(CampusEvent event) => _searchTexts[event] ??= [
  event.title, event.rsoName, event.location,
].join(' ').toLowerCase();
```

Tested in `test/view_models_test.dart` (*the visible list is reused until an input changes*: same instance on rebuilds, new one after a search or a save in the Saved view).

**Result.** MO3 removes CPU work from the same rebuilds MO2 targets; its effect is part of the frame times below rather than a separate number. (`_WeekBanner` going from 5 to 0 builds above also means its week computation no longer runs on each save.)

---

## Frame times (supporting evidence)

90th-percentile frame **build** time, median of 3 runs per side (every run shown as a dot):

| Scenario | Before (median) | After (median) | Frames over 16.7 ms, before → after (median) |
|---|---|---|---|
| Scroll Discover | 79.9 ms | 25.4 ms | 117 → 27 |
| Save/unsave events | 146.0 ms | 20.2 ms | 61 → 35 |
| Scroll Events | 79.0 ms | 21.7 ms | 57 → 34 |

<img width="1080" height="660" alt="chart-frame-build-p90" src="https://github.com/user-attachments/assets/f6e5b733-0a40-49cb-9030-5aff3b52d24d" />


Medians improve in every scenario, but the spread between runs on the same build is large (see the note at the top). That's why MO1 and MO2 are justified with the deterministic numbers, not these.

## How to reproduce

```powershell
# Backend with seeded data and dev sign-in (local only)
docker compose up -d db api      # with AUTH_PROVIDER=dev
# Flutter
flutter drive --profile --no-dds -d <device> --driver=test_driver/perf_driver.dart --target=integration_test/perf_test.dart
# Results in build/perf/
```

Open any `*.timeline.json` in DevTools (Performance → Load) or in Perfetto to see the frames, and screenshot the relevant section for this page.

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

## Daniel Vargas

### How it was measured

| | |
|---|---|
| **Tool** | Flutter DevTools, Performance view with *Enhance Tracing → Track widget builds*, and a timeline event around the cover compression (`Timeline.timeSync('CoverCompressor.shrink')`) |
| **Build** | `flutter run --profile` on a physical Samsung Galaxy A51 |
| **Data** | Local backend, group *Tennis Uniandes* (I am an admin) |
| **Status** | Only the BEFORE was measured. The optimizations are written and tested locally, but they did not make it into the delivered repository, so there is no AFTER in this sprint |

### MO1. Leader tools rebuild every time the cover queue changes

**Problem.** `_LeaderTools` in `rso_detail_screen.dart` called `context.watch<CoverOutbox>()` in its build to show the notice "A new cover photo is waiting for a connection." The cover queue notifies when a photo is queued and again when it is uploaded, so every notification rebuilt the whole leader tools block (all buttons), even though only that notice can change.

**Before.** Opening *Tennis Uniandes* and changing the cover 3 times: **14 builds of `_LeaderTools`**. The first four builds took 16.28 ms, 2.03 ms, TODO ms and 3.17 ms on the UI thread. The first one is the slowest because it builds the whole block from scratch, and the rest repeat work for a notice that did not change.

<img width="900" height="469" alt="LeaderTools builds before" src="https://github.com/user-attachments/assets/2f1dde9d-a63b-4f6a-be08-b3374356df2b" />


**Planned change (not delivered).** Move the notice into its own small widget that uses `context.select<CoverOutbox, bool>((outbox) => outbox.hasPending(groupId))`, so only the notice rebuilds, and only when this group's pending state changes.

### MO2. Cover compression re-encodes photos that are already small

**Problem.** `CoverCompressor.shrink` always decodes the full image and encodes it again as JPEG, even when it is already a JPEG under the 1280 px limit.

**Before.** Three cover changes with the same phone screenshot: `CoverCompressor.shrink` took **325.86 ms, 328.11 ms and 323.01 ms** (median **325.86 ms**) on a background isolate (DartWorker), so the UI thread stayed free.

<img width="900" height="451" alt="CoverCompressor.shrink before" src="https://github.com/user-attachments/assets/02be05f5-8219-4c53-b6be-9f964dd1a0a9" />

**Planned change (not delivered).** Read only the image header first. If the file is a JPEG of 1280 px or less, return it as it is, with no decode and no encode. PNG files and larger photos keep the current path. This would not change the screenshot case above (PNG, 1080×2400), so the AFTER has to be measured with a small JPEG.

### Conclusion

Measuring first showed me where the real cost was. The compression takes about 326 ms every time, but it already runs on a background isolate, so the user never sees it as a frozen screen. The rebuilds are cheaper one by one, but they happen on the UI thread and add up every time the cover queue changes. I wrote both changes and tested them, but they were ready after the team froze the repository for the delivery, so they are not part of this sprint. With more time, I would measure the AFTER on the same device and with the same steps, and I would start with MO1, because it affects the UI thread directly.
