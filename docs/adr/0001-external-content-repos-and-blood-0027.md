# ADR-0001: External Content Repositories & Blood 0.0.27 Zero-Dep Engine

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
PulpCMS compiles project websites, SEO artefacts (`robots.txt`, `sitemap.xml`, `llms.txt`, `security.txt`, `_headers`), and design systems while keeping site data out of the engine repository.

## Decision
- Pin `package.blood` to Blood `0.0.27` with zero external dependencies (`deps: []`) and explicit capabilities `[.Clock, .Env, .Fs, .Net, .Process, .Random, .Stdio]`.
- Store all site content, media, and CI workflows in dedicated external content repositories; enforce `guard_not_engine_repo` before mutations.

## Consequences
- Clean separation between engine releases and site publishing; instant upgrades via `blood-upgrade`.
