# Quickstart Guide

This guide walks through building the `pulpcms` engine binary, scaffolding a **separate user content repository** (for example `pulp-bordersquirrel`), authoring content and Cutaway video specifications, running quality gates, previewing locally, and deploying.

> PulpCMS enforces a strict two-repo model. Never place site content, generated assets, or `pulp.toml` workspaces inside the `pulpcms` engine repository—the CLI refuses to mutate it.

## Prerequisites

- **Blood `0.0.26`** toolchain (`blood` on `PATH`)
- **Git**
- Optional: `wrangler` for Cloudflare Workers Static Assets deployment
- Optional: `cutaway` binary for rendering declarative 3D product films from frontmatter specs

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
socket_path = ""                # Optional path to 0700-protected telltale.sock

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

## 4. Author Content with Frontmatter

Every Markdown file under `content_dir` must begin with TOML (`+++`) or YAML (`---`) frontmatter.

- **Required fields:** `title`, `slug`, `date` (ISO 8601 `YYYY-MM-DD` or RFC 3339 timestamp), `status` (`draft` | `review` | `published`)
- **Optional fields:** `description`, `author`, `tags`, `canonical_url`, `og_image`, `template`, `locale`

```markdown
---
title: Welcome to BorderSquirrel
slug: index
date: 2026-01-15
status: published
description: Standalone static publishing powered by PulpCMS.
tags: [release, docs]
locale: en-AU
---
# Welcome

Plain, direct Markdown compiled to semantic HTML5 with zero runtime JavaScript.
```

Only `published` pages are emitted to `dist/`, `sitemap.xml`, `feed.xml`, `llms.txt`, and `llms-full.txt`.

## 5. Declarative Media & Cutaway Frontmatter Video Specs

PulpCMS supports declarative image specifications (`[[images]]` in TOML or `images:` in YAML) and optional **Cutaway 3D product-film video specifications** (`[[videos]]` in TOML or `videos:` in YAML) directly in Markdown frontmatter.

### Image Planning

Run the deterministic media planner to emit reuse/generate actions injected with `DESIGN.md` art direction:

```sh
pulpcms --repo ../pulp-bordersquirrel media plan \
  --content sites/main/content \
  --assets sites/main/assets \
  --design design/DESIGN.md \
  --manifest sites/main/assets/manifest.json \
  --provider none \
  --json
```

### Cutaway Video Frontmatter Specifications

Declare one or more video specs per page using `[[videos]]` (TOML frontmatter) or `videos:` (YAML frontmatter). Duplicate `slug` values within the same document fail closed.

#### YAML Example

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

#### TOML Example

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
height = 720
captions_lang = "en-AU"
captions_label = "English"
autoplay = false
loop = true
```

#### Cutaway Video Field Reference

| Field | Default | Validation / Notes |
|---|---|---|
| `slug` | *(required)* | Unique per document; valid media slug identifier |
| `prompt` | `""` | At least one of `prompt` or `url` is required; combined with `DESIGN.md` art direction to produce a SHA-256 `brief_hash` |
| `url` | `""` | Optional source or direct `.mp4`/`.webm` reference; safe relative path or `https://` URL only (no control bytes, `..`, or arbitrary schemes) |
| `duration` | `12` | Seconds; must be `1`..`300` |
| `poster` | `""` | Optional poster image path or `https://` URL; defaults to `<assets_dir>/<slug>.<sha12>.png` in generated briefs |
| `captions` | `""` | Optional WebVTT captions path or `https://` URL; defaults to `<assets_dir>/<slug>.<sha12>.vtt` in generated briefs |
| `slot` | `"media_stage"` | Target 1P UI component slot (renders with `MediaStageProps`, muted controls enabled by default) |
| `alt` | `""` | Accessible description; falls back to `prompt` or a slug-based label when omitted |
| `aspect` | `"16:9"` | One of `1:1`, `16:9`, `4:3`, `3:2`, `4:5`, `9:16`, `21:9` |
| `width` | `1280` | Must be `> 0` |
| `height` | `720` | Must be `> 0` |
| `captions_lang` | `"en-AU"` | BCP 47 language tag for `<track>` |
| `captions_label` | `"English"` | Human-readable caption track label |
| `autoplay` | `false` | Boolean (`true` / `false`) |
| `loop` | `false` | Boolean (`true` / `false`) |

#### Cutaway Assets & `assets/manifest.toml`

When the optional `cutaway` pipeline runs, PulpCMS writes a deterministic brief JSON file (`<slug>.<sha12>.brief.json`) and invokes `cutaway build` strictly with an argv vector (never a shell string):

- Binary names must be safe tokens (no spaces, slashes, backslashes, or shell metacharacters).
- Output bytes are verified by container magic bytes before acceptance:
  - **MP4:** `ftyp` box (excluding `avif`/`avis` brands)
  - **WebM:** EBML header (`1A 45 DF A3`)
  - **VTT:** `WEBVTT` header (optional UTF-8 BOM)
  - **Poster:** Sniffed image container header (`png`, `jpeg`, `webp`, `avif`, `svg`)
- Registered assets are stored content-addressed as `<assets_dir>/<slug>.<sha12>.<ext>` and tracked deterministically (sorted by path) in `assets/manifest.toml` (`version = 1`, `[[assets]]` entries carrying `slug`, `kind`, `path`, `sha256`, `sha12`, `bytes`, `mime`, `width`, `height`, `duration_s`, `alt`, `provider`, and `brief_hash`).

Cutaway is entirely optional: builds without `cutaway` installed continue to work using checked-in assets or plain images.

## 6. Build, Gate, and Review

Run commands from the content repo or pass `--repo`:

```sh
# Compile all sites and emit full web-hygiene/AI-discovery suite
pulpcms --repo ../pulp-bordersquirrel build

# Evaluate a11y, SEO, hygiene, Lighthouse-budget, and SlopTotal gates
pulpcms --repo ../pulp-bordersquirrel gate --site main --json

# Run a single-shot specialist check (content | art | web-design | marketing | visual-qa | seo)
pulpcms --repo ../pulp-bordersquirrel run --specialist seo --site main --dry-run

# Launch the loopback-only Operator & Approval Web UI (http://127.0.0.1:4173/)
pulpcms --repo ../pulp-bordersquirrel serve --site main
```

To expose PulpCMS to an MCP-compatible agent over stdio:

```sh
pulpcms mcp
```

## 7. Approve and Deploy

Under `release_mode = "approval"` (default), review the staged output and scorecard, then record a decision:

```sh
pulpcms --repo ../pulp-bordersquirrel release approve \
  --id rel-2026-01 \
  --by "editor" \
  --note "Gates passed; copy reviewed"
```

Use `reject` with `--note` to block promotion. Under `release_mode = "yolo"`, publishing still requires every quality gate to pass—it skips only the human sign-off pause.

- **Cloudflare Workers Static Assets (`cloudflare_pages`):** Uses `deploy/cloudflare/wrangler.jsonc` pointing at `dist/` (keep `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` in CI secrets or your shell environment, never in Git).
- **GitHub Pages (`github_pages`):** Uses `.github/workflows/pulpcms-pages.yml` and automatically emits `.nojekyll`.

## 8. Optional Local Telemetry

To emit minimal build metrics (`pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, `pulpcms_gate_pass`) to a local collector:

1. Set `[telemetry].enabled = true` in `pulp.toml`.
2. Supply `socket_path`, export `TELLTALE_UDS`, or place `telltale.sock` inside `$XDG_RUNTIME_DIR` (directory mode must be exactly `0700`).

If the socket is absent, not a socket, or fails the `0700` parent directory check, PulpCMS performs a silent no-op and the build proceeds normally.
