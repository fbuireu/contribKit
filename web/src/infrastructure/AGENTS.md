# web/src/infrastructure

## `github/`

- The outbound request is cached at the edge, and that is the SVG endpoint's real throttle.
  [ADR 0010](../../../docs/adr/0010-rate-limit-only-the-json-api.md) leaves `/user/:username.svg` out of the inbound
  rate limiter, and the route ignores unknown query parameters, so `?cb=1`, `?cb=2` and so on are unlimited distinct
  CDN keys for one answer. Without the `cf: { cacheTtl, cacheEverything }` directive on the `fetch`, each would be a
  fresh request to github.com, and one caller could have GitHub rate-limit the Worker and take every README's embed
  down. The directive is invisible in the response, so a colocated test asserts it.
- GitHub returns the calendar fragment only to the headers the request sends: a desktop Chrome `User-Agent` (a
  compatibility shim for an unauthenticated read of a public page, not concealment), `Accept-Language`, a `Referer`
  at the user's profile, and `X-Requested-With: XMLHttpRequest`. Drop one and GitHub can answer with a full HTML page
  that the regexes then fail to parse.
- The fetch follows redirects, and GitHub answers a renamed account with one, so the calendar that comes back can
  belong to another Username than the one asked for; it is still labelled with the requested one.
- `data-level` is authoritative here, and a day without one is dropped for the grid to backfill, where the app
  derives a level from the Count ([ADR 0008](../../../docs/adr/0008-the-mobile-app-fetches-github-directly.md)). The
  app's scraper differs in more ways, listed in [its guide](../../../app/lib/infrastructure/AGENTS.md), and a fix made
  in one scraper alone is the drift [ADR 0011](../../../docs/adr/0011-keep-the-apps-own-scraper-for-now.md) exists to
  catch.
- A tool-tip pass that matches nothing is not a failure: the days still parse, so the calendar renders with true
  levels and no Counts. A `<td>` with no `id` never has a Count, because the tool-tip is joined on that `id`.
- `retryAfterFrom` answers `null`, not zero, for a `Retry-After` that is neither all digits nor an HTTP date with a
  letter in it, because the looser readings lie: `Number(" ")` is `0`, and `Date.parse("5.5")` reads a date in 2001.
  A date already past clamps to `0`, which goes out as `Retry-After: 0`.

## `email/`

- The sender is fixed to `contact@contribkit.app`, because Cloudflare sends only from a zone Email Routing serves, and
  the recipient is the `MAINTAINER_EMAIL` the composition root passes in, so no file names the address
  ([ADR 0030](../../../docs/adr/0030-contact-messages-leave-through-cloudflares-send-email-binding.md)). The visitor's
  address goes in `Reply-To`, because DMARC rejects it in `From`.
- `ContactMessageEmail.tsx` is React Email, through the one `react-email` package biancafiore pins, the way the sibling
  sites' emails are. Its neutral greys are literals, because an email client reads no CSS variable.
- The two `mailto:` links percent-encode the address on each side of its `@`: the address rule admits `?`, `&`, `%`
  and `,`, and a link built from the raw text lets an address add a `bcc` or a second recipient to the maintainer's
  reply.
- Under `wrangler dev`, `CONTACT_EMAIL` is a local stand-in that writes the message to `web/.wrangler/tmp/email/` as an
  `.eml` and reports success, which is the quickest way to read the exact bytes the Worker hands to Email Routing.

## `logging/`

- [`logger.ts`](./logging/logger.ts) is byte for byte the file biancafiore and forever-pto carry in their own
  `src/infrastructure/logging/`, and [`contract.ts`](./logging/contract.ts) differs from theirs only in
  `LOG_SERVICE`, so a change to either is made in all three repositories.
- The logger writes one JSON line to `console`, and Cloudflare's own observability exports it to Better Stack over
  OTLP, through the `destinations` entry in [`wrangler.toml`](../../wrangler.toml)
  ([ADR 0026](../../../docs/adr/0026-observability-is-cloudflares-exported-to-better-stack.md)). `wrangler dev`
  prints the lines and exports nothing, so an empty Better Stack while developing says nothing about whether
  something went wrong.
- `write` strips the query string from a `url` field on every line, a rule shared with forever-pto so the field means
  the same in both sinks. `redact_query_string = true` in `wrangler.toml` is a different guarantee: it redacts the
  request URL the platform records, not a field a caller passes.
