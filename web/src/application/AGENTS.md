# web/src/application

- `logServerError` returns early when `error` is `undefined`, and that guard is what keeps a hand-typed `/500` quiet:
  Astro fills `Astro.props.error` only when it invokes [`500.astro`](../pages/500.astro) as an error handler, and the
  page is also a public URL that logs from its frontmatter, so without the guard every visit writes a fabricated
  incident, unthrottled.
- A 502 is a claim about upstream, GitHub or Email Routing, not about this Worker, yet every route logs a mapped
  failure at or above `SERVER_ERROR_STATUS`, so a GitHub outage shows up in Better Stack as a ContribKit incident
  unless you read the `kind` in the log context.
- `loadInitialContributions` hands the landing page the failure's `kind` beside the mapped status and reason, and that
  `kind` is what lets the page log what the two data routes log: without it a GitHub outage on `/` goes unrecorded
  while the same outage on `/api/contributions` is logged.
- `InitialContributions.days` is the grid, already padded to whole weeks by `buildGridFromApi`, while the `days` of
  `/api/contributions` is the scrape, which the client pads itself: one word, two shapes.
