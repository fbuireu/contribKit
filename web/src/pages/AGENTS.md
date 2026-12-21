# web/src/pages

- Everything here that is not underscore-prefixed is a public URL, `.md` included. This file is a route: Astro
  compiles it, and `AGENT_GUIDE_ROUTE` in [`middleware.ts`](../middleware.ts) answers 404 for `/AGENTS` before
  anything else runs. A test file here would be an endpoint with the vitest runtime bundled into the Worker, which is
  why the route tests live in `_tests/`. Decide what URL a file becomes before adding it
  ([ADR 0018](../../../docs/adr/0018-src-pages-is-a-public-namespace-not-a-folder.md)).
- A `.ts` route wraps its handler in its own failure boundary, which the docs test requires, because Astro answers an
  uncaught throw by rendering `500.astro`: an HTML page, to a caller that reads JSON or an `<img>`.
- A saved username that no longer parses is discarded, but a requested one (`?user=`) reaches
  `loadInitialContributions` raw, so it answers "invalid username" over an empty grid, as `/api/contributions` and
  the client do. Falling back to the cookie or `FIRST_SUGGESTED_USERNAME` instead would render someone else's real
  calendar with no error, so the asymmetry is the rule.
- The SVG route ignores `?year=` and always draws the Rolling Window, because an embed URL is pasted into a README
  once and a pinned Year would quietly go stale for good.
- A non-empty honeypot `website` on `/api/contact` answers 202 and delivers nothing: a bot is told it succeeded, where
  a 400 would tell it which field to stop filling.
- `/api/health` answers 503 whenever a binding, the analytics ID, the Better Stack token or `MAINTAINER_EMAIL` is
  missing, so a local run is expected to fail it.
- A new legal page needs three edits: a `robots` override in its own metadata, because
  [`SEO.astro`](../ui/components/core/seo/SEO.astro) defaults to `index, follow`; its slug in `NOINDEX_SLUGS` in
  [`web/astro.config.ts`](../../astro.config.ts), for the sitemap; and an entry in `LEGAL_PAGES` in
  [`web/e2e/legal-pages.spec.ts`](../../e2e/legal-pages.spec.ts), the only thing that asserts its `noindex`.

## Caching

- An SVG answer reaches a README through GitHub's Camo proxy, so a stored failure is a broken image a reader cannot
  refresh away, on the one route with no rate limit to fall back on
  ([ADR 0010](../../../docs/adr/0010-rate-limit-only-the-json-api.md)): that is why every failure answer is
  `no-store`.
- The landing page is `private` either way, because it reads the visitor's cookie, and a shared cache must never
  serve one visitor's calendar to another.
- The contact and legal pages keep a minute in the browser, so a click on a footer link can use the page
  `prefetchAll` fetched on hover: a browser reuses a prefetch only when the response has a lifetime. Cloudflare's
  Speed Brain, a zone setting on by default, answers a prefetch for a page outside Cloudflare's cache with a `503`,
  so the prefetch reaches the Worker only while Speed Brain is off for `contribkit.app`.

## `middleware.ts`

- The rate limiters are skipped when their binding is absent, as in local development, so "it did not rate-limit
  locally" proves nothing; the contact path does not fall back to `API_RATE_LIMITER` when `CONTACT_RATE_LIMITER` is
  missing. The `Retry-After: 60` it answers is the `period` both limits declare in `wrangler.toml`.
- The security headers go on a copy, `new Response(response.body, response)`, because the headers of the `Response`
  that `next()` returns are immutable.
- Static assets never reach the middleware: `wrangler.toml` declares `[assets]` without `run_worker_first`, so
  Workers Assets answers `/og.png`, `/robots.txt`, `/.well-known/security.txt` and `/_astro/*` first.
  `public/_headers` is the only mechanism that reaches them, and `@astrojs/cloudflare` merges its own `/_astro/*`
  caching rule into it at build time. It sets only the three headers that mean something on a non-document response:
  a CSP does nothing for a PNG, and `Cross-Origin-Resource-Policy: same-origin` on [`og.png`](../../public/og.png)
  would break the social-card preview the file exists for.
- The CSP names every third-party origin, with no catch-all, and applies under `astro dev` too. A tag's script host
  is never its ingest host, and the browser reports a refused one in the console and nowhere else: Better Stack's
  `b.js` loads from `betterstack.net` and sends to `s<id>.<region>.betterstackdata.com`, gtag loads from
  `googletagmanager.com` and posts to a regional `region<n>.google-analytics.com`, and Cloudflare's beacon loads from
  `static.cloudflareinsights.com` and sends to `cloudflareinsights.com`. `worker-src` is stated because Better Stack
  builds its sampling worker from a `blob:` URL, and an unset `worker-src` falls back to `script-src`, which admits no
  blobs. Whether the Cloudflare beacon is injected at all is a dashboard setting.
- `EMBED_ROUTE` overrides `Cross-Origin-Resource-Policy` to `cross-origin` for `/user/<name>.svg` alone, so the
  calendar embeds outside GitHub
  ([ADR 0017](../../../docs/adr/0017-the-svg-endpoint-opts-out-of-the-same-origin-resource-policy.md)).
