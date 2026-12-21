# web/src/domain

This layer has a Dart twin in [`app/lib/domain/`](../../../app/lib/domain/AGENTS.md): a type, a field and a port
method are spelled the same in both, so the two stay diffable concept by concept
([ADR 0003](../../../docs/adr/0003-layered-domain-architecture-in-both-clients.md)).

## Twins the docs test diffs

The test reads both languages with a regex, so the shape of these declarations is load-bearing: split one across two
lines or move it onto an object, and the contract fails against code that is correct.

- The Contact Message limits (`MAX_CONTACT_NAME_LENGTH`, `MAX_CONTACT_EMAIL_LENGTH`, `MIN_CONTACT_BODY_LENGTH`,
  `MAX_CONTACT_BODY_LENGTH`) are the `static const` ints of
  [`contact_message.dart`](../../../app/lib/domain/value_objects/contact_message.dart), because the app posts to this
  project's endpoint, and a form that accepts what the server refuses costs a round trip.
- `EMBED_ORIGIN`, `EMBED_SEGMENT` and `EMBED_EXTENSION` in [`value-objects/embed.ts`](./value-objects/embed.ts) are
  the Dart `Embed`'s, because the app's Markdown Export writes an Embed URL this site has to serve. Both clients omit
  the same defaults: the Palette `github`, and the Cell Shape first in
  [`shared/shapes.json`](../../../shared/shapes.json), which the web derives and the Dart spells as a literal, so
  reordering that file fails the contract until the two agree.
- `REQUEST_TIMEOUT_MS` in [`value-objects/request-timeout.ts`](./value-objects/request-timeout.ts) is the app's
  `RequestTimeout.duration`, and every `fetch` in `web/src` passes it. It lives here because `ui/` may import nothing
  but this layer.
- The Cell maths is the app's, in TypeScript
  ([ADR 0020](../../../docs/adr/0020-the-cell-geometry-is-the-apps-in-three-languages.md)): `CORNER_RADIUS_RATIO`,
  `DOT_BASE_RADIUS` and `DOT_REFERENCE_CELL_SIZE` in [`services/svg-geometry.ts`](./services/svg-geometry.ts) are the
  constants `cell_geometry_service.dart` holds and `ContribKitWidgetProvider.kt` mirrors as literals. The Dart is the
  source.

## Divergences from the app, on purpose

- The rate limit's wait: the web's `RateLimited` carries `retryAfterSeconds`, a duration, because the Worker forwards
  it as `Retry-After` in the request that learnt it, and an instant converted back would drift by the seconds in
  between. The app's `RateLimitedFailure` carries `resetAt`, an instant, because the Viewer prints when the limit
  ends. Each is `null` when GitHub named no wait, and `0` is an answer.
- `ContributionCalendar.year` is `null` for the Rolling Window, the span the Embed asks for, not for a missing Year.
  The app has no Rolling Window, so its `fetchCalendar` takes a required `Year`.
- Calendar Labels have no Dart counterpart: an embed is a wide image in a README, while the app's grid scrolls, its
  Home Screen Widget is four centimetres wide and its Exports are sized as exactly the lattice
  ([ADR 0024](../../../docs/adr/0024-calendar-labels-are-a-web-only-surface.md)).

## Gotchas

- `MIN_YEAR` is 2005, a product floor, not GitHub's launch year, which is 2008. Do not correct it.
- `parseYear` coerces with `Number`, not `Number.parseInt`, because `parseInt` truncates: `"2020abc"` would read as
  2020 and pick a Year from a query string nobody meant.
- A Cell Shape needs two edits. `CELL_SHAPES` is `shared/shapes.json` filtered through the hand-written `CellShape`
  union, so a token added to the JSON alone is silently dropped everywhere; add the union member in the same change,
  and the compiler asks for its arm in every exhaustive map and `switch` over it. The order of the JSON decides
  `DEFAULT_CELL_SHAPE`, the default shape of every Embed.
- `dotRadius` overflows its cell on purpose: level 4 is 5.4 against a default half-width of 5, which still fits the
  12 px pitch of `SVG_DEFAULT_CELL_SIZE` plus `SVG_DEFAULT_CELL_GAP`. Shrink the gap and the dots collide.
- `EmbedBackground`'s pattern is the only guard on what the SVG renderer writes verbatim into a `fill` attribute and
  a CSS colour, so a looser pattern lets a query parameter out of the markup.
- Dates stay local on both halves: `addDays` and `getWeekday` parse an ISO date at local noon, and `toIsoDate` formats
  from the local calendar fields. A UTC half breaks only in a browser: the noon anchor absorbs offsets inside ±12 h,
  so at UTC+13 and UTC+14 a `toISOString()` date falls a day behind and at UTC−12 a day ahead, every grid lookup
  misses and the calendar renders blank, which a Worker, on UTC, never shows. Before touching this, run the suite
  from `web/` in three zones: `TZ=Pacific/Auckland pnpm vitest run src/domain`, then the same with
  `Pacific/Kiritimati` and with `Etc/GMT+12`.
- A `Failure`'s `kind` is published in the error body of `/api/contributions`, so renaming one breaks a client that
  reads the API ([ADR 0004](../../../docs/adr/0004-typed-failures-instead-of-thrown-exceptions.md)).
- The aggregate's field is `totalContributions`, and the endpoint's JSON key is still `total`, a published contract.
  The glossary guard does not police `total`, because it would fire on that key and on the code that carries it.
