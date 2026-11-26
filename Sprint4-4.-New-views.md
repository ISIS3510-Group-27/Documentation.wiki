# 4. New views

## Daniel Vergara — Compare Recommended Groups (Sprint 4, Kotlin)

From **Profile → Compare recommended groups**, students can select **two different recommended organizations** and compare their names, images, categories, member counts, descriptions and recommendation reasons. Returning from a group detail keeps the selections when possible.

**Why this view?** Students can make a more informed choice instead of opening recommendations one by one. It is different from the Profile and recommendation views of Sprint 2.

**Quality strategies:** coroutines for network/local loading; ObjectBox for a per-user offline snapshot; Coil image caching; offline comparison in read-only mode with a `Retry` option. Actions that need the backend remain disabled when offline.

**Code:** [`CompareRecommendedGroupsScreen.kt`](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/app/src/main/java/com/senecapp/ui/CompareRecommendedGroupsScreen.kt). **Evidence:** [PR #43](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/pull/43) and [test guide](https://github.com/ISIS3510-Group-27/SENECApp-Frontend-Kotlin/blob/main/docs/sprint4/compare-recommended-groups.md).

**Testing:** physical Xiaomi 25078RA3EL, online/offline navigation, two selections, return from detail and reconnection; debug build, 231 unit tests and seven instrumented tests passed at implementation time.

> **Screenshot to add:** Two compared groups on the Xiaomi screen. Upload to GitHub Wiki and paste the generated image link here.

<!-- IMAGE SLOT: Upload a real Xiaomi screenshot showing two groups side by side in Compare Recommended Groups. Use the GitHub Wiki editor and paste the generated image link. -->

**Mirror requirement:** The Flutter subgroup must implement the equivalent view and behavior. Do not mark the mirror as complete without checking it.

*Other team members: add one new view per member, including screenshots and responsible person.*
