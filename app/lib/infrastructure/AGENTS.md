# app/lib/infrastructure

## `github/`: the second scraper

The two scrapers are duplicated on purpose
([ADR 0011](../../../docs/adr/0011-keep-the-apps-own-scraper-for-now.md)) and are not line-for-line equivalent. These
are the differences, so a fix made in one can be weighed for the other:

| | Web ([`web/src/infrastructure/github/`](../../../web/src/infrastructure/github)) | App (here) |
| --- | --- | --- |
| URL range | no query when no Year is asked for (the Embed's Rolling Window); otherwise `from`, plus `to` only for a past year | `from` and `to` always, so the current year is closed at 31 December |
| `User-Agent` | a desktop Chrome string | `ContribKit/1.0 (Flutter)` |
| `X-Requested-With` | `XMLHttpRequest` | not sent |
| A day outside the requested year | kept | dropped |
| Missing `data-level`, or one that is not a single digit | day dropped, the grid backfills it | derived by `ContributionLevelService` |
| A tool-tip's digits | `\s*` allowed before them | the text trimmed before matching |
| HTTP 429 | `retryAfterSeconds`, a duration | `resetAt`, an instant |
| Any other non-OK status | `upstream("GitHub returned <status>")` | `UpstreamFailure(message: 'HTTP <code>')` |

- The cache key is lower-cased because GitHub treats a Username case-insensitively, so `Torvalds` and `torvalds`
  share one entry; the `Username` itself keeps what the person typed.

## `telemetry/`

- Both SDKs are configured in Dart and never from the platform manifests: PostHog would otherwise initialise itself
  from `onAttachedToEngine`, ahead of the consent gate
  ([ADR 0028](../../../docs/adr/0028-telemetry-consent-is-asked-twice-and-answered-asymmetrically.md)).

## `persistence/`

- A setting read without `_tolerating` fails no test: the outer `try` degrades the whole object to
  `const AppSettings()` instead of throwing, and only `loses only the corrupt value` in
  `settings_repository_impl_test.dart` proves the tolerance is per field. Wrap the new field.
- The only way to make a Hive open fail from a test is to point `Hive.init` at a file, and Hive caches that failing
  future inside `HiveImpl`, where nothing awaits it, so the zone also reports it as unhandled; that is why
  `settings_repository_impl_test.dart` runs that case in `runZonedGuarded`.

## `export/`

- `XFile.fromData(name: …)` does not name the file: on the io implementation `XFile.name` reads `_file.path`, a
  data-backed `XFile` has none, and `share_plus` falls back to a UUID. `ShareParams.fileNameOverrides` is what carries
  the name.

## `tip/`

- `Purchases.purchase` throws a `PlatformException`, never a `PurchasesErrorCode`, which is a plain enum nothing in
  the package throws, so an `on PurchasesErrorCode` clause matches nothing and no analyzer or test says so.
- `PurchasesErrorHelper.getErrorCode` is `num.parse(e.code).round()`, so it throws a `FormatException` on a
  non-numeric code such as Flutter's `channel-error`, and thrown inside `on PlatformException catch`, that exception
  does not fall into the sibling `catch (e)`. That is why [`store_error.dart`](./tip/store_error.dart) parses the code
  itself first.
- RevenueCat has no seam: every entry point is a static `Purchases` call over concrete classes, so the tests answer
  on its method channel and break when the SDK changes its wire shape.
