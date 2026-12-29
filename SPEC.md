# PulpCMS v0.1 Specification

PulpCMS (`bordersquirrel_pulpcms`) is a standalone, MIT-licensed, Git-native static CMS and site builder written in Blood `0.0.26`.

## 1. Core Principles

- **Pure Git-native content:** Every page, post, and asset lives in the repository as Markdown with YAML/TOML frontmatter. Git history is the sole audit trail and revision store.
- **Zero database:** No SQLite, Postgres, Redis, or persistent CMS daemon is required for authoring, building, verifying, or deploying sites.
- **Fail closed:** Invalid frontmatter, malformed `pulp.toml` manifests, missing assets, duplicate site IDs, unknown configuration keys, and unsafe paths abort the build with a structured error.
- **Standalone architecture:** PulpCMS has zero coupling to any external orchestrator or private repository. Optional local telemetry uses a Unix domain socket (`telltale.sock`, `POST /v1/ingest`) and acts as a silent no-op if the socket is absent or its parent directory is not mode `0700`.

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
theme = "editorial"
styles_path = "design/styles.json"
components_dir = "design/components"
palette = "slate"
font_heading = "Instrument Serif"
font_body = "Inter"

[gates]
a11y = true
seo = true
lighthouse_min = 90
slop_max = 20

[imagegen]
enabled = true
provider = "fal_ai"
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

`resolve_design(manifest, site_id)` computes the effective design system for a site by starting from workspace `[design]` defaults and overriding any field explicitly set in `[sites.<id>.design]`. Sites without overrides inherit the shared design system verbatim. Requesting an unknown `site_id` fails with `UnknownSite`.

## 3. Content Model (Markdown + Frontmatter)

- Each content file contains a delimited frontmatter header followed by CommonMark-compatible Markdown body text.
- Required frontmatter fields: `title`, `slug`, `date` (ISO 8601), `status` (`draft` | `review` | `published`).
- Optional frontmatter fields: `description`, `author`, `tags`, `canonical_url`, `og_image`, `template`, `locale`.
- Relative links and image references are resolved against the site's `content_dir` and `assets_dir`; missing targets fail the build.
- Content and asset paths are checked strictly before read or copy: symlinks, absolute paths, backslashes, null bytes, and `..` traversal segments are rejected.

## 4. Blood First-Party UI Components

- Templates and layouts are authored as pure first-party (1P) Blood UI components emitting deterministic, semantic HTML5 and CSS custom properties sourced from resolved design tokens.
- Zero runtime JavaScript frameworks are injected by default.
- Component rendering enforces context-aware escaping:
  - HTML text and attributes escape `&`, `<`, `>`, `"`, and `'`.
  - JSON-LD blocks escape `<`, `>`, `&`, and line separators so user data can never break out of `<script type="application/ld+json">`.

## 5. Release Modes: YOLO vs Approval

| Mode | Behaviour | Typical Use |
|---|---|---|
| `approval` (default) | Builds staged artefacts, runs all quality gates, writes a review bundle/summary, and waits for explicit human approval before publishing. | Marketing sites, regulated content, primary domains. |
| `yolo` | Runs all quality gates and, if every gate passes, publishes automatically to the configured deploy target without manual sign-off. | Internal docs, sandboxes, preview branches. |

Both modes run the exact same fail-closed build and quality gate pipeline. `yolo` skips only the human approval pause—it never bypasses security or quality checks.

## 6. Deployment Targets

PulpCMS produces self-contained static output directories per site with two first-class deployment adapters in v0.1:

- **Cloudflare Pages (`cloudflare_pages`):** Emits `_headers`, `_redirects`, and static asset bundles ready for Cloudflare Pages deployment.
- **GitHub Pages (`github_pages`):** Emits `.nojekyll`, canonical URL paths, and static bundles ready for GitHub Pages artefact upload.

Deployment adapters validate target configuration before touching external tooling and never commit credentials to the repository.

## 7. Image Generation Providers

Optional hero and inline editorial image generation is abstracted behind a provider interface configured under `[imagegen]`:

- **`none`:** Disabled (default). Zero external image calls.
- **`antigravity`:** Delegates generation to the Antigravity image generation provider.
- **`codex`:** Delegates generation to the Codex image generation provider.
- **`fal_ai`:** Calls the Fal.ai image generation backend using caller-supplied environment credentials.

Generated assets are written under `imagegen.output_dir` (validated as a safe relative path), checked for non-empty bytes and expected format headers, and referenced explicitly from frontmatter so builds remain reproducible from Git.

## 8. Quality Gates

Every build evaluates configurable, deterministic quality gates before release:

- **Accessibility (`a11y`):** Checks landmark structure, heading hierarchy, image `alt` text, form labels, link text quality, language attribute (`lang`), and colour contrast tokens.
- **SEO (`seo`):** Checks `<title>`, meta description, canonical URL, OpenGraph tags, valid JSON-LD structured data, `sitemap.xml`, and `robots.txt`.
- **Lighthouse (`lighthouse_min`, 0–100):** Enforces minimum composite score thresholds across performance, accessibility, best practices, and SEO budgets (including payload and image dimension checks).
- **SlopTotal (`slop_max`, 0–100):** Flags repetitive filler phrasing, excessive buzzwords, bloated sentence templates, and unedited synthetic prose above the configured ceiling.

Any gate failure exits non-zero and blocks both `approval` promotion and `yolo` publishing.

## 9. Security Floor

- Escape all HTML text, HTML attributes, and JSON-LD string values (preventing `</script>` breakout).
- Refuse symlinks, absolute paths, backslashes, null bytes, and `..` traversal in content, asset, output, and design-system paths.
- Fail closed on invalid frontmatter, invalid `pulp.toml`, duplicate site IDs, duplicate keys, unknown sections/keys, and missing assets.
- Zero secrets persisted in config or emitted artefacts.
- Hermetic unit tests run exclusively on in-memory fakes (`MemFs`, `Process.Test`, `Env.Test`) with zero live network calls or host mutations.

## 10. Optional Telemetry (`telltale.sock`)

When `[telemetry].enabled = true` and `socket_path` points to a local Unix socket whose parent directory has permissions `0700`, PulpCMS emits minimal build-lifecycle events via `POST /v1/ingest` using non-blocking send/receive/close semantics. If the socket is absent or fails the permission check, telemetry is a silent no-op and never fails a build.

## 11. CLI & Module Layout (v0.1)

- `src/main.blood`: CLI entry point (`pulpcms.main`).
- `src/config/manifest.blood`: `pulp.toml` parser, single/multi-site workspace model, validation, and shared/per-site design-system resolver.
- `src/config/manifest_tests.blood`: Hermetic unit tests for manifest parsing, duplicate-site rejection, validation, and design-system resolution.
- Planned v0.1 modules: frontmatter/Markdown loader, 1P Blood UI component renderer, quality gates (`a11y`, `seo`, `lighthouse`, `slop`), imagegen adapters, deploy adapters (`cloudflare_pages`, `github_pages`), and optional `telltale.sock` telemetry client.
