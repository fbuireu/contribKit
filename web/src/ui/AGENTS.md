# web/src/ui

## Styles

- The order of the `@import` lines in `styles/index.css` is the cascade-layer order (`reset`, `vendor`, `theme`,
  `animations`, `base`), because no `@layer` statement declares it. Component stylesheets are unlayered (`@scope`),
  so they beat every layer.
- [`styles/vendor/index.css`](./styles/vendor/index.css) imports the consent banner's stylesheet inside
  `@layer vendor`, ahead of [`cookie-consent.css`](./styles/vendor/cookie-consent.css), so our rules beat the
  library's at equal specificity. Imported anywhere else, a component's frontmatter included, the library's CSS is
  unlayered and beats every layered rule whatever its specificity; that is also why nothing outside
  `cookie-consent.css` selects `#cc-main`.
- [`styles/global/variables.css`](./styles/global/variables.css) writes the dark theme twice,
  `:root:not(.theme-light)` for `prefers-color-scheme` and `:root.theme-dark` for the toggle, and the docs test holds
  the two identical. `--background` is written once more, as hex, in the two `theme-color` metas of
  `BaseLayout.astro`, which nothing checks: change both.
- The page draws under the notch (`viewport-fit=cover`), so an element pinned to an edge takes its safe-area inset.
  One that keeps a distance from the edge takes `max(<distance>, env(safe-area-inset-<edge>))`; one flush with the
  edge keeps its position and takes the inset as inner padding, so its background still reaches the edge. Script
  cannot read `env()`, so `cell-tooltip.css` declares the insets as the Cell Tooltip's `scroll-margin` and
  `cell-tooltip.ts` reads them back. The docs test pins the meta and each file's inset.

## The browser side

- Zod comes from `astro/zod`, which does not tree-shake and costs 23.4 KB gzip on `/` and on `/contact`
  ([ADR 0031](../../../docs/adr/0031-the-web-keeps-its-hand-written-failure-union-instead-of-effect.md)). The
  layout's own scripts stay Zod-free, because an import there puts the chunk under `Header` and `Telemetry`, on every
  page.
- [`utils/dom-contract.ts`](./utils/dom-contract.ts) spells every id and class that crosses `.astro` and `.ts`, but a
  stylesheet cannot import, so the CSS spells the same strings: renaming an entry means editing the stylesheets that
  select it too.
- [`web/e2e/index.spec.ts`](../../e2e/index.spec.ts) walks the whole `Selector` enum against `/` and fails on an entry
  that matches nothing, so an id that lives on another page, as the contact form's do, goes in `ElementId` and not in
  `Selector`. An entry that exists only behind a tab or a modal needs a list and a step of its own in that spec, as
  `CODE_TAB_ONLY` and `PNG_TAB_ONLY` have, or the suite fails with nothing saying why.
- The state in [`utils/state.ts`](./utils/state.ts) has no subscribers, so a `setDays` without a matching `render*`
  call is simply invisible.
- `flash` always restores the label `copy`, so it belongs to the export copy button alone; a second caller needs the
  label parameterised first.
- The server render and the client refresh must build the same grid for the same Year, so both read a requested Year
  through `resolveYear` and build through `buildGridFromApi` and `statsWithScrapedTotalContributions`; the server does
  it from `application/`.
- The current year is the UTC year, because the Worker's clock is UTC: a visitor east of UTC in the first hours of
  1 January must not ask for a year the Worker has not reached.
- "Today" can still differ by a day between the server render and the client for a visitor whose offset has crossed
  midnight, because `toIsoDate` reads local fields and the Worker's are UTC. The client's answer is the correct one;
  do not force UTC, because the date helpers round-trip only while both halves stay local.
- `mulberry32` is seeded so the placeholder grid comes out identical on the server and the client; unseeded, the page
  visibly reshuffles once the script runs.
- `updateYearRange` reads `days[7]` because the grid starts on the Sunday on or before 1 January, at most six days
  early, so the eighth cell is always inside the requested Year.
- The username cookie is written once the calendar loads, not on submit: the server render reads it on every visit
  and checks only its format, so a well-formed typo written on submit would greet the visitor with "username not
  found" for the cookie's full week.
- The 429 sentence stays neutral, because a 429 with no `kind` is this site's own per-IP limit and one with
  `RateLimited` is GitHub limiting the Worker. Only a `Network` failure says GitHub could not be reached: after an
  `Upstream` or a `Parse` failure, GitHub did answer.
- [`utils/unshuffle.ts`](./utils/unshuffle.ts) is anti-scraping decoration for the contact details on the legal
  notice, not a security control: treat anything it protects as public.
