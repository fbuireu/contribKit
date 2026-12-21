# 3. Both clients use the same layered architecture

Date: 2026-07-26

## Status

Accepted. Amended 2026-12-21: a folder carries an `AGENTS.md` only when it has couplings or gotchas the code does not show, so a guide no longer describes its folder's layout, two layers that had nothing else to say lost theirs, and the contract no longer fails on a layer without one.

## Context

The same domain is implemented twice, in two languages, by one maintainer. The risk is not that either implementation is bad; it is that they drift into different shapes and stop being reviewable against each other. Once that happens, "does the app do what the web does?" has no cheap answer.

A layered architecture is heavier than a project of this size would normally justify. The reason to take that weight is the second implementation, not the first.

## Decision

`domain` → `application` → `infrastructure` / `ui`, with a strict inward dependency direction, in both clients. The domain layer imports nothing from its host framework: on the web it is pure TypeScript with no Astro, Cloudflare or `fetch`; in the app it is pure Dart with no Flutter, Riverpod or `dart:ui`; hence the project's own `Color` value object rather than the framework's.

A layer with couplings or gotchas the code does not show carries a colocated `AGENTS.md` that states them. The rules a reviewer holds a diff to, layer by layer, are in [`CODING_STANDARDS.md`](../../CODING_STANDARDS.md).

## Consequences

- The parallel structure is what makes the two implementations comparable. Diffing them concept by concept is how the level-derivation divergence recorded in [8](0008-the-mobile-app-fetches-github-directly.md) was found.
- Those per-layer files were originally named [`GLOSSARY.md`](../../GLOSSARY.md), which collided with the root `GLOSSARY.md` once that became the domain glossary: one filename meaning two things. They are now `AGENTS.md`, which both removes the collision and makes them load: an agent editing a file in [`web/src/domain/`](../../web/src/domain) gets that folder's guide automatically, which `ARCHITECTURE.md` never did. Four filenames, four jobs: `GLOSSARY.md` defines what the words mean, an `AGENTS.md` says what an implementer in its directory needs and the code does not show, `CODING_STANDARDS.md` holds the rules a review applies, and the root [`ARCHITECTURE.md`](../../ARCHITECTURE.md) is the picture the layers add up to. A stray `GLOSSARY.md` outside the root fails [0015](0015-the-maintenance-contract-is-enforced-by-a-test.md).
- Ceremony has a cost. A one-line change can touch a value object, a repository interface and its implementation, and there is no plan to relax that.
