# AGENTS.md

ContribKit is a GitHub contribution calendar with two clients over one domain: `web/`, which also serves the public
SVG and JSON endpoints, and `app/`, with its Android Home Screen Widgets. `shared/` holds the design tokens both
read. The app is released for Android only: the same code builds for iOS, but no workflow builds or ships it, and an
iOS build has no Home Screen Widget and no background refresh. Neither client needs a GitHub token, because both
read the public contributions page ([ADR 0005](./docs/adr/0005-scrape-githubs-public-contributions-html.md)).

The words are [GLOSSARY.md](./GLOSSARY.md)'s, the rules code is written and reviewed to are
[CODING_STANDARDS.md](./CODING_STANDARDS.md)'s, the decisions are [docs/adr/](./docs/adr/), indexed in
[ARCHITECTURE.md](./ARCHITECTURE.md), and the human setup and commit rules are
[CONTRIBUTING.md](./.github/CONTRIBUTING.md).

## Versions

Each runtime is pinned exactly once and re-pinned in no workflow, and `pnpm test:docs` asserts it. Read a pin from
its file, never from a document.

- pnpm: the root `packageManager`, which `pnpm/action-setup` resolves in every job through the `prepare-env`
  composite action. Always pnpm, never npm or yarn.
- Node: the root `engines`, `web`'s `engines` and [`.nvmrc`](./.nvmrc), which is the one CI installs; the three say
  the same thing.
- Flutter: `environment.flutter` in [`app/pubspec.yaml`](./app/pubspec.yaml), which CI installs through
  `flutter-version-file`. A different local Flutter blocks `pub get` and codegen, so install the pinned one rather
  than editing the pin.
- Dart: a range bounded to the minor, not a pin, because the Dart you run is the one the pinned Flutter ships.
  Renovate leaves it alone, and a person widens the bound when a Flutter bump crosses a Dart minor.
- Ruby: [`app/android/.ruby-version`](./app/android/.ruby-version), which `release-app.yml` reads before
  `bundle install` brings in fastlane.
- Java: [`app/android/.java-version`](./app/android/.java-version), an exact Temurin build that both jobs running
  Gradle read through `java-version-file`. The language level Gradle compiles to is a target in
  `app/android/app/build.gradle.kts`, not this pin.

## Commands

```bash
pnpm sync:assets                 # copy shared/*.json into app/assets (also runs on commit)

# web/: run from web/
pnpm dev                         # astro dev (dev:open appends --open)
pnpm build                       # astro build
pnpm wrangler:dev                # build + wrangler dev (real Workers runtime)
pnpm typecheck                   # wrangler types + astro sync + tsc --noEmit
pnpm check                       # astro check: the only thing that typechecks .astro files
pnpm verify:static               # format:check + typecheck + check
pnpm verify                      # verify:static + coverage: what CI runs
pnpm verify:changed              # verify:static + test:ut:changed + test:docs: what pre-push runs

pnpm lint:all                    # biome lint over web, docs, .github and scripts
pnpm format:all                  # biome check --write over the same four
pnpm format:check                # biome check, read-only
pnpm test:ut                     # vitest
pnpm test:docs                   # the maintenance contract alone (also runs inside pnpm test:ut)
pnpm test:e2e                    # playwright, in Chromium and WebKit

# app/: run from app/
dart analyze                     # must be clean; CI runs --fatal-infos
flutter test
flutter test --coverage && dart run tool/check_coverage.dart   # the floor CI and pre-push enforce
dart run build_runner build      # after touching a @freezed / @riverpod / DTO class
```

The web coverage floor, `MIN_THRESHOLD` in [`web/vitest.config.ts`](./web/vitest.config.ts), is the same number as
the sibling repositories'. The app's is `minThreshold` in [`app/tool/check_coverage.dart`](./app/tool/check_coverage.dart),
because `flutter test` has no minimum of its own.

A `package.json` script runs under `cmd` on Windows, which passes `$(...)` through as literal text, so a `:changed`
variant names a literal base and the docs test rejects a substitution. Biome's `--changed` diffs against `main`, so
on `main` `pnpm format:changed` selects nothing: use `pnpm format:all` there.

The app has no build flavors, so `--flavor` fails: the stage is the `dart-defines` file you pass, and the two files
differ by `REVENUECAT_KEY` (sandbox or production) and `TELEMETRY_ENVIRONMENT`
([ADR 0022](./docs/adr/0022-the-app-has-no-build-flavors-and-the-stage-is-a-dart-defines-file.md)).

## Conventions

- One argument is positional; two or more are one object, typed `<FunctionName>Params`, which the docs test enforces
  in TypeScript. A Dart function with two or more parameters takes them named.
- The layers import only inwards, which the docs test enforces in both clients. On the web, an import that crosses a
  layer uses its alias from [`web/tsconfig.json`](./web/tsconfig.json) and one that stays inside its layer is
  relative; Dart imports are package imports.
- No comments in hand-written source, doc comments and tests included, bar the tool directives
  `// @vitest-environment` and `/// <reference>`; the docs test enforces it. The reason for a line goes in the commit
  message, the pull request, an ADR or CODING_STANDARDS.md
  ([ADR 0021](./docs/adr/0021-the-source-carries-no-comments-and-the-documents-carry-the-reasons.md)).
- Conventional commits, scoped to a workspace package (`contribkit-web`, `contribkit-app`, `global`) or unscoped.
  semantic-release owns versioning, so no version is bumped by hand. Commits and pull requests carry the author's
  name alone: no `Co-Authored-By` or `Claude-Session` trailer, and no "Generated with Claude Code" line in a pull
  request body, which the squash merge copies into `main`. commitlint's `no-ai-attribution` rule refuses such a
  commit message in `commit-msg`; nothing checks a pull request body.

## Maintenance contract

The documents are written by hand: when you change code, update them in the same commit, because a follow-up commit
is a promise, not a fix.

[`docs/docs-consistency.test.ts`](./docs/docs-consistency.test.ts) holds every document to the claims it can check
against the repository, and the code to the rules CODING_STANDARDS.md lists as enforced. It runs inside
`pnpm test:ut`, alone as `pnpm test:docs`, and ungated in CI on every push to `main` and every pull request into it
([ADR 0015](./docs/adr/0015-the-maintenance-contract-is-enforced-by-a-test.md)). A failure means the docs and the code
disagree: fix whichever is wrong, and never delete an assertion to make it pass. It cannot check prose, so a claim
you did not verify against the file is a wrong claim.

| If you change | Update |
| --- | --- |
| What a domain word means, or introduce a new one | [`GLOSSARY.md`](./GLOSSARY.md): the glossary, vocabulary only |
| A rule about how code is written | [`CODING_STANDARDS.md`](./CODING_STANDARDS.md) |
| An identifier that a glossary `_Avoid_` list forbids | the code, not the glossary |
| A coupling, an invariant or a gotcha a guide states | that bullet, or delete it if it stopped being true |
| A palette, shape, or suggested username | `shared/*.json`, never `app/assets/`, whose copies are generated; then `pnpm sync:assets`, then the README's feature list |
| How contributions are fetched or parsed | both clients: the parser is duplicated on purpose ([ADR 0011](./docs/adr/0011-keep-the-apps-own-scraper-for-now.md)) |
| A constant of the Cell geometry | the Dart, the TypeScript and `ContribKitWidgetProvider.kt` in one change ([ADR 0020](./docs/adr/0020-the-cell-geometry-is-the-apps-in-three-languages.md)) |
| A public endpoint's behaviour or caching | [`web/README.md`](./web/README.md) and [`docs/wiki/API-Reference.md`](./docs/wiki/API-Reference.md) |
| A `Failure` kind | the exhaustive matches that render it, on the web `failure-http.ts` and both tables in `contribution-errors.ts`, and [ADR 0004](./docs/adr/0004-typed-failures-instead-of-thrown-exceptions.md) if the contract itself moved |
| What a cached calendar means, a DTO field's nullability or the order of `ContributionLevel` | bump `_cacheBoxName` and list the old name in `legacyContributionCacheBoxNames` ([ADR 0014](./docs/adr/0014-cached-calendars-are-versioned.md)) |
| A stored Hive key | a new key goes through `_tolerating`; a renamed one keeps a legacy fallback and a migration test, or a person silently loses the setting |
| A repository the background isolate builds, or behaviour the Home Screen Widget depends on | `callbackDispatcher` in [`app/lib/main.dart`](./app/lib/main.dart), which builds its repositories by hand, and `HomeScreenWidgetRefresh`, never the notifier |
| An `AppColors` field | both colour schemes in `app/lib/main.dart`, which every `shadcn_ui` primitive paints from; nothing catches a field left out. Our `accent` feeds the scheme's `primary`, because shadcn's `accent` is a hover grey |
| A widget that shows Contribution Data and is not a `Text` or an `Image` | `contributionDataWidgets` ([ADR 0029](./docs/adr/0029-diagnostic-reports-carry-a-masked-session-replay.md)) |
| What the app sends off the device | [`web/src/pages/privacy.astro`](./web/src/pages/privacy.astro), the Privacy sheet's description and the Play *Data safety* form, whose contents are recorded in [ADR 0028](./docs/adr/0028-telemetry-consent-is-asked-twice-and-answered-asymmetrically.md). The policy names the processors and the region, so a changed host is a policy change. A Contact Message carries a name, an address and text a person typed, which is why that table has *Personal info* and *Messages* rows no consent switch governs ([ADR 0030](./docs/adr/0030-contact-messages-leave-through-cloudflares-send-email-binding.md)) |
| A decision an ADR records | that ADR: amend it, or supersede it with a new one and say so in both `## Status` blocks. A new ADR starts as a copy of [ADR 0000](./docs/adr/0000-adr-template.md) |
| The layer map, a run end to end, or the release pipeline | [`ARCHITECTURE.md`](./ARCHITECTURE.md) |
| A claim `docs/docs-consistency.test.ts` asserts, on purpose | the doc first; the test only when the claim itself is what changed |

## Gotchas

- A rename is not done until the storage key, the background isolate and the generated code agree. The WorkManager
  isolate in `app/lib/main.dart` reads settings through `HiveSettingsRepository` like everything else, so a renamed
  key is a compile error there, and the `@freezed` and `@riverpod` outputs are committed, so they need
  `dart run build_runner build` in the same change.
- In `app/lib/main.dart`, a throw before `runApp` leaves the native splash up for good, because `remove()` runs on
  the Viewer's first frame; that is why every optional start-up step goes through `_bestEffort`. The Home Screen
  Widget task registers under `ExistingPeriodicWorkPolicy.update`, so a changed constraint reaches installs that
  registered it before, which `keep` would not.
- `lib` in [`web/tsconfig.json`](./web/tsconfig.json) holds the built-ins to what both the Workers runtime and every
  current stable browser, Safari included, implement: the `ES2025` edition, plus an `ESNext` piece only once both
  ship it, as `ESNext.TypedArrays` is. The whole `ESNext` lib would type `Temporal`, which neither has, so a call to
  it would pass `pnpm verify` and throw on the deployed Worker or in Safari.
- The release config teaches both commit-parsing plugins the `!` grammar through `parserOpts`, and `pnpm test:docs`
  holds the rest of each file equal to the configuration the sibling repositories share
  ([ARCHITECTURE.md](./ARCHITECTURE.md) says what differs). Without it `feat(x)!: …` is analysed with no type, the job
  ends green and nothing is released, while commitlint accepts the `!`. The `preset` route dies in the notes step on
  *Missing helper*. `!` means major on any type, as a `BREAKING CHANGE:` footer does.
- Both components push a release commit, and the shared `release` concurrency group keeps them apart: `ci.yml`
  releases web on a push to `main`, `release-app.yml` releases app on a dispatch. A GitHub concurrency group holds
  one running job and one pending, and a newer job cancels the pending one, so an app release dispatched behind a
  running web release is dropped, not delayed, if another web release queues after it, and has to be dispatched
  again ([CI/CD](./docs/wiki/CI-CD.md)). The release commit is `chore(<package>): release <version> [skip ci]`; the
  `[skip ci]` is what stops it starting the run that cuts the next release, and the docs test asserts its shape.
- `minimumReleaseAge` is declared twice, in two units, and Renovate's stays the longer.
  [`pnpm-workspace.yaml`](./pnpm-workspace.yaml) counts minutes, so `4320` is three days, and
  [`renovate.json`](./.github/renovate.json) says four days. Renovate resolves the lockfile through pnpm, which
  refuses a version younger than its own wait, so the extra day is the margin; the docs test fails when Renovate's
  wait is the shorter.
- The `# Renovate security update:` lines in `pnpm-workspace.yaml` are bot output, like the lockfile: renovate[bot]
  writes one above each entry it adds to `minimumReleaseAgeExclude` for a security fix. Nothing reads them, and the
  docs test allows any line with that prefix, in that file alone.
- `typescript` stays below its next major, though nothing holds Renovate back from it: `@astrojs/language-server`
  reaches for the programmatic API the next major's Go compiler does not ship, so `astro check` cannot run. Leave
  that pull request open, and merge it the day the language server reads the native compiler.

## Deploy

Web deploys to Cloudflare Workers through `ci.yml`: production on a push to `main`, a per-PR preview otherwise. It is
server-rendered because the SVG endpoint cannot be prerendered
([ADR 0007](./docs/adr/0007-server-rendered-web-app-on-the-edge.md)). The app ships to Google Play through
`release-app.yml`, dispatched by hand with a track. The two components release independently, which is why GitHub
Environments are namespaced `<component>-<stage>`
([ADR 0001](./docs/adr/0001-monorepo-with-independently-released-components.md)); the workflows, the smoke run and
the rollback are on the [CI/CD wiki page](./docs/wiki/CI-CD.md).

- The deploy names its wrangler environment twice. `_deploy.yml` passes the stage to the build as `CLOUDFLARE_ENV`,
  which is Astro's switch, and to `wrangler deploy` as `--env`, which is wrangler's. The custom domains and the rate
  limiters live under `[env.production]` and `[env.development]` in `web/wrangler.toml`, and wrangler never inherits
  a binding into a named environment.
- The top level of `web/wrangler.toml` mirrors production's observability and declares `[placement]` once, because
  its `name` is the production Worker's: a hand-run `wrangler deploy` with no `--env` lands on production, and
  wrangler turns observability off on a deploy whose selected config omits it. `pnpm test:docs` asserts the shape.
- `SITE_URL` and `MAINTAINER_EMAIL` are repository variables, not variables on `web-production`, because neither a job
  that declares no `environment:` nor one that calls a reusable workflow can read an environment's `vars`.
  `astro.config.ts` reads `SITE_URL` as `process.env.SITE_URL`, since `import.meta.env` exposes only `PUBLIC_` names,
  and `smoke` fails at its first step when it is empty. The build inlines `MAINTAINER_EMAIL` and the public analytics
  tokens, so a changed mailbox or a rotated token reaches nothing until something redeploys.
- A failed smoke run rolls production back, and `release` needs `deploy-production` and `smoke`, so a tag means the
  version is live. The cases are the `@smoke` ones in [`web/e2e/smoke.spec.ts`](./web/e2e/smoke.spec.ts), held by
  `CODING_STANDARDS.md` `T16`. `/api/health` is out of the set: production answers it with HTML to a datacenter
  address, through a bot rule on `/api/*` in the zone that Cloudflare's Security Events log names.
- [`web/public/.well-known/security.txt`](./web/public/.well-known/security.txt) lapses unless it is renewed: the
  docs test reads the real clock and fails 30 days before its `Expires`, so `main` turns red a month ahead. Move
  `Expires` forward, at most two years. Workers Assets answers it before the Worker runs, so the middleware never
  sees it, and a `security.txt` the Cloudflare zone serves itself would answer before both and fail the smoke run.
- Every spec takes `test` and `expect` from [`web/e2e/fixtures.ts`](./web/e2e/fixtures.ts), never from
  `@playwright/test`: it adds the preview's Cloudflare Access service token to requests for the `baseURL`'s origin
  alone. No config sets `extraHTTPHeaders`, because Playwright sends those on every request a page makes, third
  parties included.
- `Check` is the one context the repository ruleset requires: an aggregate over every gated job under `always()`, so
  a job that must gate a merge goes in its `needs`, and the docs test asserts the list. The preview cleanup queues
  behind the pull request's own CI run, in the group `CI-refs/pull/<n>/merge` that `ci.yml` computes for it.
- The contact form needs two bindings, one repository variable and no secret
  ([ADR 0030](./docs/adr/0030-contact-messages-leave-through-cloudflares-send-email-binding.md)). `CONTACT_EMAIL`
  (`send_email`) is declared at the top level and in each named environment, `CONTACT_RATE_LIMITER` in each named
  environment like `API_RATE_LIMITER`. No file can assert that `MAINTAINER_EMAIL` is a verified destination in Email
  Routing: if it is not, every send answers 502, with the platform's reason in Better Stack.
- A manual dispatch on `main` redeploys production and the smoke run behind it, and cuts no release. The `changes`
  job counts `docs/**`, `shared/**` and `*.md` as web changes, so a docs-only push to `main` redeploys production, and
  counts `ci.yml`, `_ci-app.yml` and `release-app.yml` as app changes too, so an edit to a workflow that builds or
  ships the app runs App CI.
- A commit that touches both `app/` and `web/` is filed in both changelogs, because `semantic-release-monorepo`
  attributes by path and `main` takes squash merges; the `cross-package-notice` job comments on such a pull request
  and does not block it.
