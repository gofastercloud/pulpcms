# PulpCMS

PulpCMS (`bordersquirrel_pulpcms`) is a standalone, MIT-licensed, Git-native static CMS and site builder written in Blood `0.0.26`.

It compiles Markdown content and validated design tokens into semantic, zero-JavaScript HTML5 websites with built-in accessibility, SEO, Lighthouse-budget, and SlopTotal quality gates—no database, no runtime CMS daemon, and no hidden external coupling.

## Strict Two-Repo Model

PulpCMS separates the **engine** from **user content** at the repository boundary:

```text
pulpcms/                         # Engine repository (this repo)
├── package.blood                # bordersquirrel_pulpcms v0.1.0
├── src/                         # Blood 0.0.26 compiler, gates, MCP, Web UI
├── skills/pulpcms/SKILL.md      # Bundled agent skill
└── (zero site content, zero example workspaces)

pulp-bordersquirrel/             # Separate user content repository (via `pulpcms init`)
├── pulp.toml                    # Workspace, multi-site, design, gate, and hygiene config
├── design/
│   ├── tokens.toml              # Colours, typography, spacing, and motion tokens
│   └── DESIGN.md                # Editorial art-direction guidance
├── sites/
│   └── main/                    # Or multiple sites (e.g. main/, docs/)
│       ├── content/index.md     # Markdown pages with TOML/YAML frontmatter
│       └── assets/              # Static and content-addressed media assets
├── .gitignore                   # Ignores dist/ and local .pulpcms/ state
└── deploy/cloudflare/wrangler.jsonc   # Or .github/workflows/pulpcms-pages.yml
```

The `pulpcms` binary enforces this boundary mechanically. Running `init`, `build`, `serve`, `release`, or `run` against any directory whose ancestor chain contains a `package.blood` declaring `bordersquirrel_pulpcms` fails closed before mutating files.

## Key Capabilities

- **Git-native multi-site workspaces:** Configure single-site (`[site]`) or multi-site (`[sites.<id>]`) repositories in `pulp.toml`, with shared `[design]` defaults and per-site `[sites.<id>.design]` overrides.
- **First-party Blood UI components:** 11 built-in semantic slots (`hero`, `nav`, `bento`, `cards`, `prose`, `code`, `pricing`, `faq`, `footer`, `media_stage`, `release_table`) with zero runtime JS by default and strict context-aware HTML/JSON-LD escaping.
- **Complete web-hygiene and AI-discovery suite:** Every build emits `robots.txt` (with configurable AI crawler policy), `sitemap.xml`, `llms.txt`, `llms-full.txt`, `.well-known/security.txt` (RFC 9116), `_headers`, `feed.xml` (RSS 2.0), `manifest.webmanifest`, `404.html`, and `.nojekyll` for GitHub Pages.
- **Fail-closed quality gates:** Deterministic checks for WCAG 2.1 contrast and accessibility, SEO metadata, static Core Web Vitals and byte budgets (`lighthouse_min`), and synthetic-prose detection (`slop_max`).
- **Declarative media and optional Cutaway video:** Plan and audit content-addressed images (`none`, `antigravity`, `codex`, `fal_ai`) and optional Cutaway 3D product films from frontmatter specifications, verified by container magic bytes and SHA-256 digests.
- **Consolidated MCP server (`pulpcms mcp`):** Line-delimited JSON-RPC 2.0 over stdio exposing 10 tools, 6 specialist rubric prompts, and 6 read-only specialist resources.
- **Local Operator & Approval Web UI (`pulpcms serve`):** Loopback-only, CSRF- and DNS-rebinding-protected browser console for editing frontmatter-validated Markdown, previewing pages, inspecting scorecards, and approving or rejecting releases.
- **Single-shot specialist checks (`pulpcms run`):** Evaluate content or built pages deterministically against the 6 bundled rubric packs (`content`, `art`, `web-design`, `marketing`, `visual-qa`, `seo`).
- **Release modes:** Choose `approval` (default human sign-off gate) or `yolo` (auto-publish only after every quality gate passes) targeting `cloudflare_pages` or `github_pages`.
- **Optional local telemetry:** Emits four minimal build metrics over a private (`0700`) local Unix domain socket (`telltale.sock`, `POST /v1/ingest`) when enabled, and acts as a silent no-op if absent or misconfigured.

## CLI Overview

Global flag: `pulpcms [--repo <path>] <command> [args]`

| Command | Purpose |
|---|---|
| `init <dir> [--multi-site] [--deploy cloudflare\|gh-pages]` | Scaffold a standalone content repository outside the engine repo |
| `build [--config <path>] [--site <id>]` | Compile configured site(s) into static HTML, assets, and hygiene files |
| `serve [--config <path>] [--site <id>] [--host <ip>] [--port <n>] [--state-dir <dir>] [--release-id <id>] [--now <iso>] [--aaa] [--once]` | Start the loopback-only Operator & Approval Web UI |
| `mcp` | Serve consolidated JSON-RPC 2.0 MCP tools, prompts, and resources over stdio |
| `media plan [--content <dir>] [--assets <dir>] [--design <path>] [--manifest <path>] [--provider <name>] [--site <id>] [--json]` | Emit a deterministic media generation/reuse plan |
| `release approve\|reject --id <id> --by <actor> [--note <text>] [--dir <dir>] [--at <iso>]` | Record an approval or rejection decision on a staged release |
| `gate [--config <path>] [--site <id>] [--output <dir>] [--now <iso>] [--aaa] [--json]` | Evaluate a11y, SEO, hygiene, Lighthouse-budget, and SlopTotal gates |
| `run --specialist <role> [--repo <path>] [--config <path>] [--site <id>] [--target <path>] [--threshold <0-100>] [--now <iso>] [--out <path>] [--dry-run] [--json]` | Run a deterministic single-shot specialist rubric check |
| `version` | Print the package version (`0.1.0`) |
| `help` | Show CLI usage information |

## Building & Testing the Engine

Requires the Blood `0.0.26` toolchain:

```sh
blood check && blood test
```

All unit tests are hermetic, running against in-memory fakes (`MemFs`, `Process.Test`, `Env.Test`) with zero live network access or host mutations.

## Documentation

| Document | Contents |
|---|---|
| [QUICKSTART.md](QUICKSTART.md) | Scaffold a content repo (e.g. `pulp-bordersquirrel`), configure `pulp.toml`, author Cutaway video specs, build, gate, and deploy |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Two-repo boundaries, build pipeline, module layout, MCP surface, release state machine, and telemetry design |
| [SECURITY.md](SECURITY.md) | Threat model, path/symlink/escaping defences, Web UI and MCP hardening, known limitations, and vulnerability reporting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Repo boundary rules, Blood `0.0.26` conventions, hermetic test contract, governance checks, and PR workflow |
| [SPEC.md](SPEC.md) | Concise v0.1 design specification |
| [skills/pulpcms/SKILL.md](skills/pulpcms/SKILL.md) | Bundled agent skill with workflow playbooks and MCP tool reference |

## Licence

Released under the [MIT License](LICENSE). Copyright (c) 2026 BorderSquirrel.
