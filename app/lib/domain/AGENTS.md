# app/lib/domain

This layer has a TypeScript twin in [`web/src/domain/`](../../../web/src/domain/AGENTS.md): a type, a field and a
port method are spelled the same in both, so the two stay diffable concept by concept
([ADR 0003](../../../docs/adr/0003-layered-domain-architecture-in-both-clients.md)).

## Twins the docs test diffs

The test reads both languages with a regex, so the shape of these declarations is load-bearing.

- `ContactMessage.maxNameLength`, `maxEmailLength`, `minBodyLength` and `maxBodyLength` are the numbers
  [`contact-message.ts`](../../../web/src/domain/value-objects/contact-message.ts) exports, because the app posts to
  that server's `/api/contact`, and a form that accepts what the server refuses costs a round trip.
- `Embed.origin`, `Embed.segment` and `Embed.extension` are the web's `EMBED_ORIGIN`, `EMBED_SEGMENT` and
  `EMBED_EXTENSION`, because the Markdown Export writes a URL the web has to serve. `defaultPaletteKey` must be
  `github`, and `defaultShape` the first key in [`shared/shapes.json`](../../../shared/shapes.json), which is where the
  web derives its own default from: reordering that file moves the web's default and not this one, and the test is
  the only thing that says so.
- `CellGeometryService` is the source of the Cell geometry
  ([ADR 0020](../../../docs/adr/0020-the-cell-geometry-is-the-apps-in-three-languages.md)). The test reads
  `cornerRadiusRatio`, `dotBaseRadius`, `dotReferenceCellSize` and `hexVertexCount` here and asserts that the
  TypeScript constants and the Kotlin literals in `ContribKitWidgetProvider.kt` match. A new Cell Shape needs an arm
  in `figureFor` and in the enum's `label`, which the compiler asks for, and a `when` arm in Kotlin, which it does
  not: `dart_kotlin_seam_test.dart` catches that one.

## Divergences from the web, on purpose

- `RateLimitedFailure` carries `resetAt`, an instant, where the web's `RateLimited` carries `retryAfterSeconds`, a
  duration. The Viewer prints the time the limit ends, and a duration read at render time would move with every
  rebuild; the Worker forwards the wait as `Retry-After` in the request that learnt it. `null` is no wait named.
- `ContributionLevel` is an enum here and a `0–4` union on the web, the same five bands in the same order; anything
  that serialises a level picks a side explicitly.
- `ContributionCalendar` holds `List<ContributionWeek>` and a required `Year`, where the web's holds a flat list of
  days and `Year | null`, `null` being the Rolling Window the app does not have.
- `ExportFormat` has no web value object, because on the web the choice never leaves the browser.

## Gotchas

- `Username`'s `trimmed.length > 39` check is separate from its pattern, because `[a-zA-Z0-9-]*` is unbounded:
  deleting it as already covered by the regex accepts a 200-character handle.
- `Year.minYear` is 2005, a product floor, not GitHub's launch year, which is 2008. Do not correct it.
- `UsageEvent`'s names and property keys continue PostHog's history, so renaming one splits that history in two;
  that is why the Tip events carry their `tipProduct` under the key `product`.
- `ContributionLevelService.levelFor` is a guess: GitHub does not publish how it assigns levels, and this matches
  observed behaviour. It runs only for a day the scrape found no `data-level` on.
- `PaletteService.resolve` accepts a key or a name, the in-code half of the `paletteKey` / `paletteName` settings
  migration, and falls back to the first Palette, so a Palette removed from `shared/palettes.json` degrades to the
  default instead of bricking the Viewer.
- `ContactMessage.toString()` prints the domain of the address and nothing else, so a log line, a test failure or a
  report that prints one carries no name, address or message
  ([ADR 0030](../../../docs/adr/0030-contact-messages-leave-through-cloudflares-send-email-binding.md)).
- The grid covers the Year in whole Sunday-aligned weeks, 53 or 54
  ([ADR 0023](../../../docs/adr/0023-the-app-grid-covers-the-year-in-53-or-54-weeks.md));
  [ADR 0013](../../../docs/adr/0013-the-app-grid-is-always-53-by-7.md), which it supersedes, says why the lattice
  exists at all.
- CI's UTC cannot tell `CalendarDate.of(instant)` from `instant.toUtc()`
  ([ADR 0032](../../../docs/adr/0032-a-calendar-day-is-a-utc-date-in-the-app.md)): the two differ only for a local
  instant late in the evening west of UTC or early in the morning east of it. Before touching `CalendarDate`,
  `StreakService` or anything that reads `today`, run `flutter test` from `app/` under `TZ=Europe/Madrid`,
  `TZ=America/Los_Angeles` and `TZ=Pacific/Kiritimati`: the result must not move.
