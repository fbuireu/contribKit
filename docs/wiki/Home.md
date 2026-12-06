# :green_square: ContribKit

**Visualize, customize, and export your GitHub contribution calendar with custom palettes, shapes, and backgrounds. No token required.**

ContribKit turns any public GitHub profile into a fully customizable contribution calendar you can pin, embed, or carry on your home screen. It runs as a web app and public API on Cloudflare Workers, and as an Android app with home-screen widgets, both sharing a single set of design tokens; the app's code builds for iOS too, but only Android is released.

---

## What It Does

- Reads GitHub's **public** contributions page for any username, with no API token, OAuth, or private data
- Parses it into a `date` / `level` / `count` model and builds a Sunday-aligned calendar grid
- Renders a customizable calendar as **SVG** (web/API), **PNG**, or **Markdown** (app)
- Offers **every shipped color palette**, **every cell shape**, and configurable backgrounds
- Exposes a **live SVG endpoint** you can drop straight into a README
- Ships a **mobile app** with daily-refreshed home-screen widgets on Android

---

## Quick Navigation

| Page                                                 | Description                                                                           |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **[Getting Started](Getting-Started)**               | Render your first calendar, embed it, install the app                                 |
| **[How It Works](How-It-Works)**                     | Every web flow: the landing page, a search, the SVG and JSON routes, contact, caching |
| **[API Reference](API-Reference)**                   | Endpoints, query params, response formats                                             |
| **[Architecture](Architecture)**                     | DDD-ish layers, value objects, typed failures                                         |
| **[Project Structure](Project-Structure)**           | Monorepo layout: web, app, shared tokens                                              |
| **[Web Application](Web-Application)**               | Astro on Cloudflare Workers: dev, deploy, env                                         |
| **[Mobile App](Mobile-App)**                         | The app's start, fetch, cache, refresh and home-screen widgets; the Tip Jar; releases |
| **[Fetching Contributions](Fetching-Contributions)** | The GitHub HTML scraping repository                                                   |
| **[HTML Parsing](HTML-Parsing)**                     | Regex extraction of Contribution Days and tooltips                                    |
| **[Calendar Grid](Calendar-Grid)**                   | Building the deterministic Sunday-aligned grid                                        |
| **[SVG Rendering](SVG-Rendering)**                   | Geometry, shapes, and the string renderer                                             |
| **[Deterministic Randomness](Mulberry32)**           | The Mulberry32 PRNG used for placeholder grids                                        |
| **[Git Hooks](Git-Hooks)**                           | lefthook, commitlint, asset sync                                                      |
| **[CI/CD](CI-CD)**                                   | Every workflow and job, secrets, releases and their recovery                          |
| **[Troubleshooting](Troubleshooting)**               | Common issues and fixes                                                               |

---

## Key Features

### Customization

- **Palettes:** GitHub, Catppuccin, Nord, Dracula, Gruvbox, Sunset, Tokyo Night, One Dark, Rosé Pine, Solarized, Monokai
- **Cell shapes:** rounded, square, circle, dot, hex
- **Backgrounds:** transparent, any hex color, or a CSS color name
- **Year selector:** any year back to 2005

### Platforms

- **Web app + API:** Astro + TypeScript on Cloudflare Workers
- **Android:** one Flutter codebase, released on Google Play; it builds for iOS, which is not released, and the home-screen widgets are Android-only
- **README embed:** a one-line Markdown snippet that always shows your latest calendar

### Engineering highlights

- **Token-free by design:** reads GitHub's public contributions page; no API key, OAuth, or PAT anywhere in the stack
- **One architecture, two platforms:** the same DDD-ish layering (`domain` → `application` → `infrastructure`/`ui`) in TypeScript and Dart, with pure domains, validated value objects at every boundary, and sealed sets of typed `Failure`s matched without a wildcard (returned as values on the web, thrown and caught in the app)
- **Edge rendering:** SVG generated as a pure string inside a Cloudflare Worker (no DOM, no canvas), so output is deterministic and cacheable
- **Single source of truth:** palettes/shapes/usernames defined once in `shared/`, consumed by both apps and auto-synced into the Flutter bundle
- **Fully automated delivery:** one unfiltered CI workflow that gates per-component jobs on what changed, per-PR preview Workers, semantic-release versioning, and **automatic Google Play shipping** (signed AAB + Play release notes generated from the changelog)
- **Hardened pipelines:** SHA-pinned actions, least-privilege permissions, zizmor workflow scanning, dependency auto-merge

See **[Architecture](Architecture)**, **[CI/CD](CI-CD)**, and **[Git Hooks](Git-Hooks)** for the details.

---

## Minimal Embed

```markdown
![contributions](https://contribkit.app/user/YOUR_USERNAME.svg)
```

With options:

```markdown
![contributions](https://contribkit.app/user/YOUR_USERNAME.svg?palette=catppuccin&shape=hex&background=transparent)
```

See **[Getting Started](Getting-Started)** for the full walkthrough.

---

## Links

- **Website:** [contribkit.app](https://contribkit.app)
- **Google Play:** [com.fbuireu.contribkit](https://play.google.com/store/apps/details?id=com.fbuireu.contribkit) (App Store soon)
- **Source:** [github.com/fbuireu/ContribKit](https://github.com/fbuireu/ContribKit)

---

## License

[MIT](https://github.com/fbuireu/ContribKit/blob/main/LICENSE). Made by [Ferran Buireu](https://github.com/fbuireu). ContribKit is not affiliated with GitHub, Inc.
