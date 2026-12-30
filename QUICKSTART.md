# Quickstart Guide

This guide walks through building the `pulpcms` engine binary, scaffolding a **separate user content repository** (for example `pulp-bordersquirrel`), authoring content, building, running quality and workspace gates, previewing locally, verifying live headers, and deploying.

> PulpCMS enforces a strict two-repo model. Never place site content, generated assets, or `pulp.toml` workspaces inside the `pulpcms` engine repository—the CLI refuses to mutate it.

## Prerequisites

- **Blood `0.0.28`** toolchain (`blood` on `PATH`)
- **Git**
- Optional: `curl` (required when running `pulpcms verify-live`)
- Optional: `wrangler` for Cloudflare Workers Static Assets deployment
- Optional: `cutaway` binary for the staged Cutaway 3D product-film pipeline

## 1. Verify and Build the Engine

Inside the `pulpcms` engine repository:

```sh
blood check && blood test
```

To isolate the Blood test database in CI or parallel checkouts:

```sh
BLOOD_DB=/tmp/bt-pulpcms blood test
```

Build and install the `pulpcms` binary using your Blood toolchain workflow, then confirm it runs:

```sh
pulpcms version
```

## 2. Scaffold a Separate Content Repository

Create a standalone content repository **outside** the `pulpcms` engine directory:

```sh
# Single-site targeting Cloudflare Workers Static Assets (default)
pulpcms init ../pulp-bordersquirrel --deploy cloudflare

# Multi-site (main + docs) targeting GitHub Pages
pulpcms init ../pulp-bordersquirrel --multi-site --deploy gh-pages
```

Generated layout for `pulp-bordersquirrel`:

```text
pulp-bordersquirrel/
├── pulp.toml                            # Workspace, site(s), design, and gate config
├── design/
│   ├── tokens.toml                      # Colour, typography, spacing, and motion tokens
│   └── DESIGN.md                        # Editorial and art-direction guidance
├── sites/
│   ├── main/
│   │   ├── content/index.md             # Starter published page
│   │   └── assets/.gitkeep
│   └── docs/                            # Included when --multi-site is passed
│       ├── content/index.md
│       └── assets/.gitkeep
├── .gitignore                           # Ignores dist/, .pulpcms/, *.tmp
└── deploy/cloudflare/wrangler.jsonc     # Or .github/workflows/pulpcms-pages.yml
```

Commit this new repository to its own Git remote to maintain a clean audit trail separate from the `pulpcms` engine.

## 3. Configure `pulp.toml`

`pulp.toml` supports strict single-site (`[site]`, canonical ID `main`) and multi-site (`[sites.<id>]`, matching `[a-z0-9_-]+`) declarations. Unknown sections, unknown keys, duplicate keys, duplicate site IDs, and unsafe paths fail closed.

```toml
[workspace]
name = "pulp-bordersquirrel"
content_dir = "sites/main/content"
output_dir = "dist"
assets_dir = "sites/main/assets"
release_mode = "approval"       # "approval" (default) or "yolo"

[design]
theme = "default"
styles_path = "design/tokens.toml"
palette = "slate"

[gates]
a11y = true
seo = true
lighthouse_min = 90
slop_max = 20

[imagegen]
enabled = false
provider = "none"               # "none" | "antigravity" | "codex" | "fal_ai"
output_dir = "sites/main/assets/generated"

[telemetry]
enabled = false
socket_path = ""                # Staged (unwired); reserved for 0700 telltale.sock

[sites.main]
title = "BorderSquirrel"
base_url = "https://bordersquirrel.example"
content_dir = "sites/main/content"
output_dir = "dist"
assets_dir = "sites/main/assets"
deploy_target = "cloudflare_pages"   # "cloudflare_pages" or "github_pages"

# Optional per-site design override
# [sites.docs.design]
# theme = "technical"
# palette = "indigo"
```

### Optional Web-Hygiene Sections

You may also add any of `[robots]`, `[security]`, `[headers]`, `[manifest]`, and `[feed]`:

```toml
[robots]
allow_all = true
ai_policy = "disallow"          # "allow" | "disallow" | "search_only"
include_sitemap = true

[security]
contact = "mailto:security@bordersquirrel.example"
expires = "2027-12-31T23:59:59Z"
preferred_languages = "en"

[feed]
title = "BorderSquirrel"
language = "en-AU"
max_items = 50
```

All header and directive values reject CR, LF, and NUL bytes to prevent injection. `[manifest]` accepts both `theme_colour`/`theme_color` and `background_colour`/`background_color`.

Optional site-level overrides (`_headers`, `_redirects`) placed beside `content_dir` are emitted in place of defaults when present. Self-hosted `.woff2` fonts placed under `<assets_dir>/fonts/` are automatically discovered and bundled into `@font-face` rules and `<link rel="preload">` tags.

## 4. Author Content with Frontmatter

Every Markdown file under `content_dir` must begin with TOML (`+++`) or YAML (`---`) frontmatter.

- **Required fields:** `title`, `slug`, `date` (ISO 8601 `YYYY-MM-DD` or RFC 3339 timestamp), `status` (`draft` | `review` | `published`)
- **Optional fields:** `description`, `eyebrow`, `author`, `tags`, `canonical_url`, `og_image`, `template`, `locale`

```markdown
---
title: Welcome to BorderSquirrel
slug: index
date: 2026-01-15
status: published
eyebrow: Release Note
description: Standalone static publishing powered by PulpCMS.
tags: [release, docs]
locale: en-AU
---
# Welcome

Plain, direct Markdown compiled to semantic HTML5 with zero runtime JavaScript.

[Read the docs](/docs/) [View status](/status/)
```

Only `published` pages are emitted to `dist/`, `sitemap.xml`, `feed.xml`, `llms.txt`, and `llms-full.txt`. Paragraphs containing only 1–4 Markdown links render as styled `.pulp-cta-row` / `.pulp-btn` buttons.

## 5. Declarative Media & Staged Cutaway Video Specs

### Image Planning — Shipped (wired)

Run the deterministic media planner to emit reuse/generate actions injected with `DESIGN.md` art direction (`pulpcms media plan` does not invoke external image providers yet—provider execution in `src/media/providers.blood` is **Staged (unwired)**):

```sh
pulpcms --repo ../pulp-bordersquirrel media plan \
  --content sites/main/content \
  --assets sites/main/assets \
  --design design/DESIGN.md \
  --manifest sites/main/assets/manifest.json \
  --provider none \
  --json
```

### Cutaway Video Frontmatter Specifications — Staged (unwired)

`src/media/cutaway_video.blood` implements parsing, brief hashing, an argv-only `cutaway build` runner, magic-byte container sniffing, and `assets/manifest.toml` serialisation. It is **not yet invoked** by `pulpcms build` or `pulpcms media`. The schema for future/library use is:

```yaml
videos:
  - slug: hero-demo
    prompt: "Slow orthographic orbit showing the modular frame locking together on a slate studio floor."
    duration: 12
    slot: media_stage
    alt: "Twelve-second product animation of the modular frame assembling."
    aspect: "16:9"
    width: 1280
    height: 720
    captions_lang: en-AU
    captions_label: English
    autoplay: false
    loop: false
```

```toml
[[videos]]
slug = "hero-demo"
url = "videos/hero-demo.mp4"
poster = "videos/hero-demo-poster.png"
captions = "videos/hero-demo.vtt"
duration = 12
slot = "media_stage"
alt = "Twelve-second product animation of the modular frame assembling."
aspect = "16:9"
width = 1280
height: 720
captions_lang = "en-AU"
captions_label = "English"
autoplay = false
loop = true
```

Key validation rules: unique `slug` per document; at least one of `prompt` or `url` (`url` must be safe relative or `https://`); `duration` `1`..`300`; `aspect` in `1:1`, `16:9`, `4:3`, `3:2`, `4:5`, `9:16`, `21:9`; `width`/`height > 0`; container sniffing for MP4 (`ftyp`, excluding `avif`/`avis`), WebM (EBML), WebVTT (`WEBVTT`), and poster images.

## 6. Build, Gate, Review, and Verify Live

Run commands from the content repo or pass `--repo`:

```sh
# Compile all sites, emit hashed CSS (assets/pulp.<sha8>.css), favicons, and full hygiene suite
pulpcms --repo ../pulp-bordersquirrel build

# Evaluate a11y, SEO, hygiene, Lighthouse-budget, and SlopTotal gates
pulpcms --repo ../pulp-bordersquirrel gate --site main --json

# Run multi-site workspace invariants explicitly (auto-enabled on multi-site without --output)
pulpcms --repo ../pulp-bordersquirrel gate --workspace --hub main --json

# Run a single-shot specialist check (content | art | web-design | marketing | visual-qa | seo)
pulpcms --repo ../pulp-bordersquirrel run --specialist seo --site main --dry-run

# Launch the loopback-only Operator & Approval Web UI (http://127.0.0.1:4173/)
pulpcms --repo ../pulp-bordersquirrel serve --site main

# Verify live deployed headers (COOP/CORP/CSP parity) against local dist/_headers
pulpcms --repo ../pulp-bordersquirrel verify-live --url https://bordersquirrel.example --json
```

To expose PulpCMS to an MCP-compatible agent over stdio (launch against a content repo, since `pulpcms mcp` does not run `guard_not_engine_repo`):

```sh
pulpcms mcp
```

## 7. Approve and Deploy

Under `release_mode = "approval"` (default), record a decision on an existing release record under `.pulpcms/releases/`:

```sh
pulpcms --repo ../pulp-bordersquirrel release approve \
  --id rel-2026-01 \
  --by "editor" \
  --note "Gates passed; copy reviewed"
```

Use `reject` with `--note` to block promotion. Automatic release-record creation, YOLO auto-promotion, and live deploy invocations in `src/release/state.blood`, `cloudflare.blood`, and `github_pages.blood` are currently **Staged (unwired)**; deploy the compiled `dist/` directory using your generated target config:

- **Cloudflare Workers Static Assets (`cloudflare_pages`):** Uses `deploy/cloudflare/wrangler.jsonc` pointing at `dist/` (keep `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` in CI secrets or your shell environment, never in Git).
- **GitHub Pages (`github_pages`):** Uses `.github/workflows/pulpcms-pages.yml` and automatically emits `.nojekyll`.

After deploying, run `pulpcms verify-live --url <https://...>` to confirm live COOP/CORP/CSP parity.

## 8. Optional Local Telemetry — Staged (unwired)

`src/telemetry/telltale.blood` is implemented and unit-tested, **not yet wired** into `pulpcms build`. Once wired, enabling `[telemetry].enabled = true` will resolve `socket_path`, `TELLTALE_UDS`, or `$XDG_RUNTIME_DIR/telltale.sock` (parent directory mode must be exactly `0700`, leaf must be `S_IFSOCK`), emit `pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, and `pulpcms_gate_pass`, and silently no-op on any failure.
