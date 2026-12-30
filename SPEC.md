# PulpCMS v0.1 Specification

PulpCMS (`bordersquirrel_pulpcms`) is a standalone, MIT-licensed, Git-native static CMS and site builder written in Blood `0.0.28` (`deps: []`).

## 1. Core Principles

- **Pure Git-native content:** Every page, post, and asset lives in an external content repository as Markdown with YAML/TOML frontmatter. Git history is the sole audit trail and revision store.
- **Zero database:** No SQLite, Postgres, Redis, or persistent CMS daemon is required for authoring, building, verifying, or deploying sites.
- **Fail closed:** Invalid frontmatter, malformed `pulp.toml` manifests, missing assets, duplicate site IDs, unknown configuration keys, unsafe paths, symlinks, and missing/invalid `_headers` abort with structured errors.
- **Standalone architecture:** PulpCMS has zero coupling to any external orchestrator or private repository. Optional local telemetry (`telltale.sock`, `POST /v1/ingest`) is currently **Staged (unwired)** and silently no-ops if absent or if its parent directory is not mode `0700`.

## 2. Multi-Site Workspace (`pulp.toml`)

A repository is configured by a root `pulp.toml` manifest supporting both single-site and multi-site workspaces.

### 2.1 Sections

| Section | Required | Purpose |
|---|---|---|
| `[workspace]` | No | Shared `name`, `content_dir`, `output_dir`, `assets_dir`, and default `release_mode`. |
| `[design]` | No | Shared workspace design-system defaults (`theme`, `styles_path`, `components_dir`, `palette`, `font_heading`, `font_body`). |
| `[gates]` | No | Quality gate defaults (`a11y`, `seo`, `lighthouse_min`, `slop_max`). |
| `[imagegen]` | No | Image generation provider configuration (`enabled`, `provider`, `output_dir`). |
| `[telemetry]` | No | Optional local telemetry (`enabled`, `socket_path`). |
| `[robots]`, `[security]`, `[headers]`, `[manifest]`, `[feed]` | No | Optional web-hygiene sections extracted by `src/build/hygiene_extract.blood`. |
| `[site]` | Conditional | Shorthand single-site declaration with canonical ID `main`. |
| `[sites.<id>]` | Conditional | Named site declaration (`id` matches `[a-z0-9_-]+`). |
| `[sites.<id>.design]` | No | Per-site design-system overrides merged over `[design]`. |

At least one site must be declared. Canonical site IDs are globally unique across `[site]` and `[sites.<id>]`; declaring both `[site]` and `[sites.main]` fails closed with `DuplicateSite`.

### 2.2 Example Multi-Site Manifest

```toml
[workspace]
name = "bordersquirrel-web"
content_dir = "content"
output_dir = "dist"
assets_dir = "assets"
release_mode = "approval"

[design]
theme = "default"
styles_path = "design/tokens.toml"
palette = "slate"
font_heading = "Instrument Serif"
font_body = "Inter"

[gates]
a11y = true
seo = true
lighthouse_min = 90
slop_max = 20

[imagegen]
enabled = false
provider = "none"
output_dir = "assets/generated"

[telemetry]
enabled = false
socket_path = ""

[sites.main]
title = "BorderSquirrel"
base_url = "https://bordersquirrel.example"
deploy_target = "cloudflare_pages"
release_mode = "approval"

[sites.docs]
title = "BorderSquirrel Docs"
base_url = "https://docs.bordersquirrel.example"
content_dir = "sites/docs/content"
output_dir = "dist/docs"
deploy_target = "github_pages"
release_mode = "yolo"

[sites.docs.design]
theme = "technical"
palette = "indigo"
```

### 2.3 Design-System Resolution

`resolve_design(manifest, site_id)` computes the effective design system by starting from workspace `[design]` defaults and overriding any field explicitly set in `[sites.<id>.design]`. Requesting an unknown `site_id` fails with `UnknownSite`.

## 3. Content Model (Markdown + Frontmatter)

- Each content file contains TOML (`+++`) or YAML (`---`) frontmatter followed by CommonMark-compatible Markdown body text.
- Required frontmatter fields: `title`, `slug`, `date` (ISO 8601), `status` (`draft` | `review` | `published`).
- Optional frontmatter fields: `description`, `eyebrow`, `author`, `tags`, `canonical_url`, `og_image`, `template`, `locale`.
- Headings `h2`–`h6` receive deterministic slug IDs (with optional `{#custom-id}` override and deduplication). Paragraphs containing only 1–4 Markdown links render as styled `.pulp-cta-row` / `.pulp-btn` groups.
- Relative links and image references are resolved against `content_dir` and `assets_dir`; missing targets fail the build.
- Content and asset paths refuse symlinks, absolute paths, backslashes, null bytes, and `..` traversal segments.

## 4. First-Party Blood UI Components & External Stylesheets

- Templates and layouts are authored as pure 1P Blood UI components emitting semantic HTML5 across 11 slots: `hero`, `nav`, `bento`, `cards`, `prose`, `code`, `pricing`, `faq`, `footer`, `media_stage`, `release_table`.
- Zero runtime JavaScript frameworks are injected by default.
- Compiled styles (tokens, built-in layout CSS with light-theme overrides, discovered `.woff2` `@font-face` rules, and optional sibling `custom.css`) are bundled into content-addressed `assets/pulp.<sha8>.css`, enabling strict `style-src 'self'` CSP on static sites.
- Component rendering enforces context-aware escaping: HTML text/attributes escape `&`, `<`, `>`, `"`, and `'`; JSON-LD blocks escape markup characters and Unicode line separators.

## 5. Release Modes: YOLO vs Approval

| Mode | Behaviour | Wiring Status |
|---|---|---|
| `approval` (default) | Builds artefacts, runs gates, waits for explicit human approval (`release approve`) before publishing. | `release approve\|reject` **Shipped (wired)**; automatic staging/deploy **Staged (unwired)**. |
| `yolo` | Runs identical fail-closed quality gates and auto-approves only when every gate passes. | State machine helpers **Staged (unwired)** in `src/release/state.blood`. |

`yolo` skips only the human approval pause—it never bypasses security or quality checks.

## 6. Deployment Targets & Live Verification

- **Cloudflare Workers Static Assets (`cloudflare_pages`):** `pulpcms init --deploy cloudflare` writes `deploy/cloudflare/wrangler.jsonc` (**Shipped (wired)**). `src/release/cloudflare.blood` (`render_wrangler_config`, `build_cloudflare_mcp_payload`, `deploy_cloudflare_live`) is **Staged (unwired)**.
- **GitHub Pages (`github_pages`):** `pulpcms init --deploy gh-pages` renders `.github/workflows/pulpcms-pages.yml` (**Shipped (wired)**), and builds emit `.nojekyll`. `build_github_pages_payload` and `write_github_pages_workflow` are **Staged (unwired)**.
- **Live verification (`pulpcms verify-live`):** **Shipped (wired)** in `src/release/live_verify.blood`—checks HTTP status, COOP/CORP/CSP parity with local `_headers`, strict CSP (no `'unsafe-inline'`/`'unsafe-eval'` or banned beacons), HSTS, `nosniff`, `Referrer-Policy`, and body hygiene.

## 7. Media & Video Providers

- **Image planner (`pulpcms media plan`):** **Shipped (wired)**—parses `[[images]]`/`images:` specs, injects `DESIGN.md` art direction, and emits deterministic reuse/generate plans.
- **Image providers (`none`, `antigravity`, `codex`, `fal_ai`):** **Staged (unwired)** in `src/media/providers.blood`.
- **Cutaway video pipeline (`[[videos]]`/`videos:`):** **Staged (unwired)** in `src/media/cutaway_video.blood`—includes brief hashing, argv-only `cutaway build` runner, container magic-byte sniffing, and `assets/manifest.toml`.

## 8. Quality & Workspace Gates

Evaluated deterministically via `pulpcms gate` (**Shipped (wired)**):

- **Accessibility (`a11y`):** Landmarks, heading hierarchy, `alt` text, skip link, `lang`, viewport, and WCAG 2.1 contrast tokens.
- **SEO (`seo`):** Title deduplication, meta description, canonical URL, OpenGraph, JSON-LD, `sitemap.xml`, `robots.txt` (including `robots.txt`/`llms.txt` conflict checks).
- **Hygiene & assets:** `_headers`, `manifest.webmanifest`, RFC 9116 `.well-known/security.txt`, `feed.xml`, `404.html`, `@font-face` asset references, and `code` overflow-wrap.
- **Lighthouse budget (`lighthouse_min`, 0–100):** Static byte, DOM, and Core Web Vitals budgets.
- **SlopTotal (`slop_max`, 0–100):** Synthetic-prose scoring, draft/insider leak lexicons, and US-spelling checks.
- **Workspace invariants (`--workspace`, `--hub`):** Minimum `250` landing words, `.pulp-btn` CTA, hub links to every site, cross-site `#fragment` resolution, and duplicate `hub_hero.jpg` ban.

## 9. Security Floor

- Escape HTML text, HTML attributes, JSON-LD strings, XML, and TOML scalars for their exact output context.
- Refuse symlinks, absolute paths (except confined `RepoRootFs` CLI roots and staged `telemetry.socket_path`), backslashes, null bytes, and `..` traversal.
- Fail closed on invalid frontmatter, invalid `pulp.toml`, duplicate site IDs, duplicate keys, unknown sections/keys, missing assets, and missing/empty/symlinked `_headers`.
- Zero secrets persisted in config or emitted artefacts.
- Hermetic unit tests run exclusively on `MemFs`, `Process.Test`, and `Env.Test` with zero live network calls, host mutations, or wall-clock sleeps.

## 10. Optional Telemetry (`telltale.sock`) — Staged (unwired)

`src/telemetry/telltale.blood` implements `POST /v1/ingest` over a local Unix domain socket when `[telemetry].enabled = true`, verifying `0700` parent directory permissions and `S_IFSOCK` leaf type. It is **not yet called** from `pulpcms build`. Under Blood `0.0.28`, `std.sys.Unix.connect` remains blocking; non-blocking mode is enabled immediately afterwards for send, receive, and close.

## 11. Live Module Summary (v0.1)

All modules below exist and pass hermetic unit tests under `src/` (see the full table in [ARCHITECTURE.md](ARCHITECTURE.md#module-layout-src)):

- `src/main.blood`: CLI entry point (`init`, `build`, `serve`, `mcp`, `media`, `release`, `verify-live`, `gate`, `run`, `version`, `help`).
- `src/config/`: `manifest.blood` (strict `pulp.toml` parser & design resolver).
- `src/content/`: `frontmatter.blood`, `markdown.blood`, `markdown_ids.blood`, `site_graph.blood`.
- `src/design/`: `tokens.blood`, `components.blood`, `theme_loader.blood`.
- `src/build/`: `compiler.blood`, `asset_manifest.blood`, `fonts.blood`, `hygiene_extract.blood`, `page_styles.blood`, `web_hygiene.blood`, `seo_files.blood`.
- `src/gate/`: `a11y_seo.blood`, `a11y_seo_part2.blood`, `lighthouse_budget.blood`, `lighthouse_budget_part2.blood`, `sloptotal.blood`, `sloptotal_part2.blood`, `workspace_gate.blood`.
- `src/media/`: `manifest.blood`, `planner.blood`, plus staged `providers.blood`, `cutaway_video.blood`.
- `src/release/`: `state.blood`, `live_verify.blood`, plus staged `cloudflare.blood`, `github_pages.blood` (workflow renderer wired via `init`).
- `src/scaffold/`: `init.blood` (`guard_not_engine_repo` & repo scaffolding).
- `src/specialists/` & `src/runner/`: `packs.blood`, `packs_part2.blood`, `single_shot.blood`.
- `src/mcp/`: `server.blood`, `tools.blood` (10 tools, 6 prompts, 6 resources).
- `src/webui/`: `security.blood`, `views.blood`, `views_scorecards.blood`, `server.blood`.
- `src/telemetry/`: staged `telltale.blood`.
