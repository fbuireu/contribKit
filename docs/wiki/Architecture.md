# Architecture

Both the web and mobile apps follow the same DDD-ish layered architecture. The `-ish` is deliberate and defined: the layers, the vocabulary, the ports and the typed failures are non-negotiable, while the tactical patterns are applied only where they pay, so the code does not carry abstractions nothing reads. [ADR 0025](https://github.com/fbuireu/contribKit/blob/main/docs/adr/0025-how-much-ddd-and-where-it-stops.md) states the test and the calls it produced. The dependency direction is strict: `domain` knows nothing about anything else; everything points inward toward it. The web's `ui` may import the domain alone, so a component that needs a use case's result gets it from the page; the app's `ui` also reaches `application`, and `infrastructure` only through the composition root in `ui/di/`. The web's `pages` is its composition root and may import every layer.

```mermaid
---
config:
  look: handDrawn
  layout: dagre
---
flowchart RL
    application --> domain
    infrastructure --> domain
    ui --> domain
    ui -->|"app only"| application
    ui -->|"app only, through ui/di"| infrastructure
    pages["pages, web only"] --> ui
    pages --> application
    pages --> infrastructure
    pages --> domain
```

The rules the code is reviewed against are in [`CODING_STANDARDS.md`](https://github.com/fbuireu/contribKit/blob/main/CODING_STANDARDS.md); a layer's colocated `AGENTS.md`, where it has one, holds what an implementer working there cannot learn from the code.

---

## Layers (web)

| Layer              | Role                                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| **domain**         | Pure business core: value objects, entities, failures, geometry. No Astro, no Cloudflare, no `fetch`. |
| **application**    | Curried use cases that orchestrate the domain, plus `Failure` → HTTP mapping.                         |
| **infrastructure** | GitHub HTML scraping, the SVG string renderer, logging. Implements domain interfaces.                 |
| **ui**             | Astro components, client interactivity, styles.                                                       |
| **pages**          | Routes, the only layer that wires everything together (the composition root).                         |

---

## Where the detail lives

This page is the shape, not the rules. The rules are in
[`CODING_STANDARDS.md`](https://github.com/fbuireu/contribKit/blob/main/CODING_STANDARDS.md), the rest is the code
itself, and a layer's guide, where it has one, sits next to its code and holds only what the code does not show; the
docs-consistency test holds the documents to the tree, and nothing would check a copy here.

| Question                                                         | Where                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| What is a value object here, and how does each one fail?         | [`web/src/domain/value-objects`](https://github.com/fbuireu/ContribKit/tree/main/web/src/domain/value-objects) · [`app/lib/domain/value_objects`](https://github.com/fbuireu/ContribKit/tree/main/app/lib/domain/value_objects)                                                                                                                              |
| What use cases are there, and what maps a `Failure` to a status? | [`web/src/application`](https://github.com/fbuireu/ContribKit/tree/main/web/src/application) · [`app/lib/application`](https://github.com/fbuireu/ContribKit/tree/main/app/lib/application) · [`web/src/application/http/failure-http.ts`](https://github.com/fbuireu/ContribKit/blob/main/web/src/application/http/failure-http.ts)                         |
| How is GitHub scraped, and how is the SVG drawn?                 | [`web/src/infrastructure/github`](https://github.com/fbuireu/ContribKit/tree/main/web/src/infrastructure/github) · [`app/lib/infrastructure/github`](https://github.com/fbuireu/ContribKit/tree/main/app/lib/infrastructure/github) · [`web/src/infrastructure/rendering`](https://github.com/fbuireu/ContribKit/tree/main/web/src/infrastructure/rendering) |
| What does each error mean to a caller?                           | **[API Reference](API-Reference)** · **[Troubleshooting](Troubleshooting)**                                                                                                                                                                                                                                                                                  |
| Why are the layers this shape at all?                            | [ADR 0003](https://github.com/fbuireu/ContribKit/blob/main/docs/adr/0003-layered-domain-architecture-in-both-clients.md)                                                                                                                                                                                                                                     |

Two of those rules shape every layer in both clients: repositories are interfaces in `domain/` that
`infrastructure/` implements, and failures are a sealed set matched without a wildcard, which the web returns as
values and the app throws
([ADR 0004](https://github.com/fbuireu/ContribKit/blob/main/docs/adr/0004-typed-failures-instead-of-thrown-exceptions.md)).

---

## Shared design tokens

Palettes, shapes, and suggested usernames are defined once in `shared/*.json` and consumed by both apps. The web imports them via the `@shared` alias at build time; the Flutter app bundles generated copies under [`app/assets/`](https://github.com/fbuireu/contribKit/tree/main/app/assets). See **[Project Structure](Project-Structure)**.

---

## See also

- **[Project Structure](Project-Structure)** shows where each layer lives on disk.
- **[Web Application](Web-Application)** · **[Mobile App](Mobile-App)** cover the per-platform specifics.
