# app/lib/ui

`shadcn_ui` stays inside `widgets/`, `theme/app_colors.dart` and `main.dart`, which the docs test enforces: when a
primitive has no `AppXxx` wrapper yet, add one rather than reaching past it.

- `FailureMessage` gives every kind but `NotFoundFailure` a fixed sentence, because the `message` a
  `NetworkFailure`, an `ExportFailure` or a `TipFailure` carries is the raw text of whatever was thrown, a request URL
  with the Username in it among them; it stays in the `Failure` for its `toString()` and never reaches the screen.
  `ofContact` exists because a `RateLimitedFailure` from `POST /api/contact` is ContribKit's own limit, not GitHub's.
- `NumberFormat.format` takes a `dynamic`, so a `null` Total Contributions compiles and throws at runtime, and
  interpolation prints the word `null`; `formatTotalContributions` is what prints `unknown`
  ([ADR 0019](../../../docs/adr/0019-an-unknown-count-is-null-in-both-clients.md)).

## `ViewerNotifier`

- `build()` returns synchronously and starts `_loadSettings` in a `Future.microtask`, so the first frame is always the
  empty state; anything that assumes settings are loaded in `build` is racing.
- `viewerProvider` auto-disposes, but the running app never disposes it, because `ViewerScreen` never unmounts; a
  test that drives the notifier through a `ProviderContainer` with no listener disposes it at once.
- `_loadPalettesOnce` reads `paletteRepositoryProvider`, not `palettesProvider.future`. `palettesProvider`
  auto-disposes too, and on a cold start its only watcher is a picker inside a sheet nobody has opened, so awaiting
  its future races a dispose and rejects with `Bad state`, which would block the screen over a good asset.
- `setPalette` and `setCellShape` refresh the Home Screen Widget, and `setBackgroundPreset` and `setCellSize` do not,
  on purpose: the Background is a screen-only concern, and the payload carries no size, because Kotlin draws at a
  fixed 20 px cell.
- A setting is persisted without an `await`, and a failed write is swallowed on purpose, so a settings-box problem
  never replaces a loaded grid with an error; the price is a setting that can look saved and be gone on the next
  launch.

## Accessibility and text scale

- `ShadButton` does not promote its child's text into its semantics node, and `MergeSemantics` does not reach through
  it, which is why `AppButton` derives its label from a `Text` child or takes a `semanticLabel`.
- `ShadSheet` draws its own close button with no label, so `AppSheet` passes a labelled one through `closeIcon:`.
- `labeledTapTargetGuideline` runs on the Viewer only: on a sheet it flags `ShadSheet`'s modal scrim, a vendor node
  that carries `dismiss`, and `barrierLabel` does not reach it.
- The tap-target guidelines measure only nodes that carry a tap action, so a tappable box passes `onTap:` to its
  `Semantics`. The docs test fails on a sheet under `features/` that `accessibility_test.dart` or
  `text_scaling_test.dart` does not open.
- Android's largest non-accessibility text scale is 1.3, its accessibility sizes reach 2.0, and iOS's AX5 is a little
  over 3, so a layout has to hold at all of them. A `Row` of icon and text lays its `Text` out at full width whatever
  the style says, so the label in one needs a `Flexible` of its own.
- A `ProviderScope` pumped again in place keeps its notifier, and new overrides start no load, so the text-scaling
  test mounts a fresh tree at every step.

## `AppSheet`

- It sets `draggable: true` and not `expandable: true`, which in `ShadSheet` switches on resize-by-drag with snap
  points, an interaction this app does not ship and the handle would promise.
- The height cap is load-bearing: without it a long sheet grows to full height with square corners and no handle.
  `ShadSheet` already scrolls its content, so a `SingleChildScrollView` inside it gets unbounded height, shrink-wraps
  and never scrolls.
- `ShadSheet` cannot be pumped on its own: it reads an animation controller the route supplies and throws a
  null-check error otherwise, so a sheet test drives the real route.

## `features/tip/`

- `getTipProducts` returns `[]` whenever `offerings.current` is null, which is the normal path for any build without
  a `REVENUECAT_KEY`, so an empty list is `TipJarUnavailable`, never an empty `TipJarReady`.
- A Tip Product's emoji and label come from whether its store id contains `coffee`, `croissant` or `lunch`, a
  contract with the Play and App Store SKUs: renaming a SKU degrades silently to the generic tile. `TipProduct.title`,
  which the store supplies, is rendered nowhere.

## `features/home_screen_widget/`

The payload is a contract with Kotlin that Dart cannot typecheck, and Kotlin reads it positionally:

| Key | Value |
| --- | --- |
| `widget_levels` | one digit per day, week-major over the whole grid, each a `ContributionLevel.index` |
| `widget_colors` | the Palette's five colours as ARGB ints, comma-joined, in `ContributionLevel.values` order |
| `widget_weeks` | `calendar.weeks.length`, which Kotlin lays the grid out with |
| `widget_shape` | the `CellShape` name, matched as a string in Kotlin |
| `widget_username` · `widget_streak` | as written |
| `widget_total_contributions` | the finished sentence, not a number |

- Reordering `ContributionLevel` therefore recolours every Home Screen Widget as well as every cached calendar; a test
  pins the order.
- The seven keys are written by separate calls before one broadcast, so a refresh can pair a fresh key with a stale
  one. `widget_weeks` against `widget_levels` is the pairing that matters, and a Year of 53 or 54 weeks
  ([ADR 0023](../../../docs/adr/0023-the-app-grid-covers-the-year-in-53-or-54-weeks.md)) makes a torn pair possible;
  it stays harmless because `renderGrid` bounds every lookup with `idx < levels.length` and the next broadcast repairs
  it. Ask how an eighth key behaves against a stale neighbour before adding it.
- No key carries a date, so Kotlin does no calendar or zone arithmetic.
- Never send a `null` across: `home_widget` deletes the key, and Kotlin cannot tell a deleted key from one never
  written, so an unknown total would arrive as no value at all
  ([ADR 0019](../../../docs/adr/0019-an-unknown-count-is-null-in-both-clients.md)). That is why the total crosses as
  a finished sentence, which also keeps its wording beside the on-screen one.
- The Kotlin carries no comments, so its reasons are here
  ([ADR 0021](../../../docs/adr/0021-the-source-carries-no-comments-and-the-documents-carry-the-reasons.md)).
  `ContribKitWidgetProvider` reads the total with `as? String` because an older install stored an `Int` under that
  key. It recycles the bitmap only after `updateAppWidget` returns, because `RemoteViews` parcels it during that call.
  `renderGrid` merges the weeks into as many columns as fit the widget's width at a fixed 20 px cell, each the
  maximum level of its group, which is why the column count comes from `widget_weeks`. It sets the image's
  `contentDescription` from the Username and the total sentence, because a bitmap says nothing to TalkBack.
- Four things cross the seam as bare strings, and
  [`dart_kotlin_seam_test.dart`](../../test/ui/features/home_screen_widget/dart_kotlin_seam_test.dart) reads the
  Kotlin and the manifest to check them, because a mismatch is a compile error on neither side and the widget just
  shows its layout defaults for good: the seven `HomeScreenWidgetKey` constants against both `*WidgetProvider.kt`
  files; `_qualifiedMedium` and `_qualifiedSmall` against the manifest's receivers and the Gradle `applicationId`;
  every `CellShape` name against `drawCell`'s `when (shape)`, whose `else -> rounded` draws a new shape as rounded;
  and `unknownTotalContributionsText` against `widget_unknown_figure` in `res/values/strings.xml`. Renaming a Kotlin
  class in the IDE updates the manifest and never the Dart string.
- Both providers open the store through `HomeWidgetPlugin.getData(context)`, never
  `getSharedPreferences("HomeWidgetPreferences", ...)`, a file name `internal` to `home_widget` that the plugin could
  rename without either side noticing.
- The `catch (_) {}` around the `home_widget` calls stays: on iOS there is no widget extension, so every call raises
  a `MissingPluginException`, and failing to update an Android-only surface must not reach the Viewer as an error.
