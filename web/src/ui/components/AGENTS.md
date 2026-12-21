# web/src/ui/components

- The client renderer, [`grid/render-svg.ts`](./grid/render-svg.ts), and the server's `svgStringRenderer` take their
  whole geometry from one `calendarLayout` call and their Cells from `@domain/services/cell-shapes`, and differ on
  purpose. The server's SVG is an `<img>` in someone else's document, so it is sized in pixels, carries no per-Cell
  attributes and paints its own labels and Background; the client's is live DOM that scales in its card, follows the
  page theme through CSS variables and carries `data-date`, and `data-count` when the Count is known, for the Cell
  Tooltip. Nothing detects a new divergence.
- The miniatures are not Cells, so they stay out of the Cell geometry
  ([ADR 0020](../../../../docs/adr/0020-the-cell-geometry-is-the-apps-in-three-languages.md)):
  [`ContributionCode.astro`](./error/ContributionCode.astro) (`CELL_SIZE = 18`), [`mini-grid.ts`](./grid/mini-grid.ts)
  (`CELL_SIZE = 4`) and `shapePreviewSVG` draw fixed decorative shapes. `mini-grid.ts` emits raw `<rect>` markup, so a
  new Cell Shape does not appear there, and its `LEVEL_THRESHOLDS` are not `calendar.ts`'s, though both spell the
  field `minScore`: `calendar.ts` compares a weekday-damped score with `>=`, and `mini-grid.ts` a ramped raw
  `mulberry32` draw with `>`, so the numbers mean nothing swapped over.
- A mock-up that names the visitor prints the visitor's figures: `HomeScreenWidget.astro` renders the page's stats,
  and `updateHomeScreenWidgetStats` rewrites the same nodes after every fetch, a failed one included, so a Username
  never sits beside a number that is not theirs.
- The contact form keeps `required`, `type="email"`, `minlength` and `maxlength` in its markup and no `novalidate`, so
  a client with scripting off still refuses a bad submission; the controller sets `noValidate` itself. The error
  nodes restate `::selection`, because the default highlight is unreadable under red text.
- `core/telemetry/` is the only place the browser talks to a vendor.
- The header's "get app" is an `<a class="nav-cta">` with an `href`, because below 720px
  [`header.css`](./core/header/header.css) hides every other nav link. It means the Android app: a web-install
  affordance installs the web app this page's manifest describes, a second artefact, so it gets a label of its own.
- Astro already wraps a `define:vars` script in an IIFE, so write its body flat, with no block or IIFE of your own.
- `vanilla-cookieconsent` hides its banner whenever `navigator.webdriver` is set, so a Playwright run sees no banner
  unless it redefines that property first, as the consent case in [`e2e/index.spec.ts`](../../../e2e/index.spec.ts)
  does with `addInitScript`.
