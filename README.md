# PulpCMS

PulpCMS (`bordersquirrel_pulpcms`) is a standalone, MIT-licensed, Git-native static CMS and site builder written in Blood `0.0.28`.

It compiles Markdown content and validated design tokens into semantic, zero-JavaScript HTML5 websites with external hashed stylesheets and built-in accessibility, SEO, Lighthouse-budget, SlopTotal, and cross-site workspace quality gates—no database, no runtime CMS daemon, and no hidden external coupling.

## Strict Two-Repo Model

PulpCMS separates the **engine** from **user content** at the repository boundary:

```text
pulpcms/                         # Engine repository (this repo)
├── package.blood                # bordersquirrel_pulpcms v0.1.0 (Blood 0.0.28, deps: [])
├── bandage.toml                 # Mechanical governance rules
├── src/                         # Compiler, gates, verify-live, MCP, Web UI, staged modules
├── docs/adr/                    # Architecture decision records
├── docs/sdr/                    # Security decision records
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

The `pulpcms` binary enforces this boundary mechanically (**Shipped (wired)**) on `init`, `build`, `serve`, `release`, and `run`: any directory whose ancestor chain contains a `package.blood` declaring `bordersquirrel_pulpcms` fails closed before mutating files. `pulpcms mcp` does not currently invoke `guard_not_engine_repo`, so always launch MCP clients against a content repository.

## Key Capabilities

- **Git-native multi-site workspaces (Shipped):** Configure single-site (`[site]`) or multi-site (`[sites.<id>]`) repositories in `pulp.toml`, with shared `[design]` defaults and per-site `[sites.<id>.design]` overrides.
- **First-party Blood UI components (Shipped):** 11 built-in semantic slots (`hero`, `nav`, `bento`, `cards`, `prose`, `code`, `pricing`, `faq`, `footer`, `media_stage`, `release_table`) with zero runtime JS by default and strict context-aware HTML/JSON-LD escaping.
- **External hashed CSS, fonts & favicons (Shipped):** Emits `assets/pulp.<sha8>.css` (allowing strict `style-src 'self'` CSP with no `'unsafe-inline'` on static sites), discovers self-hosted `.woff2` fonts under `fonts/`, sniffs PNG/JPEG dimensions for `<img>`, generates default `favicon.svg` and `favicon.ico`, and writes `asset-manifest.json`.
- **Complete web-hygiene and AI-discovery suite (Shipped):** Every build emits `robots.txt` (with configurable AI crawler policy), `sitemap.xml`, `llms.txt`, `llms-full.txt`, `.well-known/security.txt` (RFC 9116), `_headers` (with COOP/CORP `same-origin` and strict CSP, or site-level override), optional site-level `_redirects` override, `feed.xml` (RSS 2.0), `manifest.webmanifest`, `404.html`, `asset-manifest.json`, and `.nojekyll` for `github_pages`.
- **Fail-closed quality & workspace gates (Shipped):** Deterministic checks for WCAG 2.1 contrast and accessibility, SEO metadata, static Core Web Vitals and byte budgets (`lighthouse_min`), SlopTotal prose scores (`slop_max`), draft/insider leak phrases, and multi-site invariants (`--workspace`, `--hub`).
- **Live deployment header verification (Shipped):** `pulpcms verify-live` checks live HTTP responses for COOP/CORP/CSP parity against local `_headers`, strict CSP (no `'unsafe-inline'`/`'unsafe-eval'` or banned beacons), HSTS, `nosniff`, and `Referrer-Policy`.
- **Consolidated MCP server (Shipped):** `pulpcms mcp` serves line-delimited JSON-RPC 2.0 over stdio exposing 10 tools, 6 specialist rubric prompts, and 6 read-only specialist resources.
- **Local Operator & Approval Web UI (Shipped):** `pulpcms serve` provides a loopback-only, CSRF- and DNS-rebinding-protected browser console for editing frontmatter-validated Markdown, previewing pages, inspecting scorecards, and approving or rejecting releases.
- **Single-shot specialist checks & media planner (Shipped):** `pulpcms run` evaluates content or built pages deterministically against 6 bundled rubric packs (`content`, `art`, `web-design`, `marketing`, `visual-qa`, `seo`); `pulpcms media plan` emits deterministic image reuse/generation plans.
- **Release approval CLI (Shipped) vs autonomous deploy/video/telemetry (Staged):** `pulpcms release approve|reject` updates persisted `.pulpcms/releases/*.json` records (**Shipped**). Live Cloudflare/GitHub Pages payload deployers, automatic YOLO orchestration, Cutaway video rendering, image provider execution (`antigravity`, `codex`, `fal_ai`), and `telltale.sock` telemetry are implemented as library modules (**Staged (unwired)**)—see [ARCHITECTURE.md](ARCHITECTURE.md#control-wiring-status).

## CLI Overview

Global flag: `pulpcms [--repo <path>] <command> [args]` (also accepts `--repo=<path>`).

| Command | Purpose |
|---|---|
| `init <dir> [--multi-site] [--deploy cloudflare\|gh-pages]` | Scaffold a standalone content repository outside the engine repo |
| `build [--config\|-c <path>] [--site\|-s <id>]` | Compile configured site(s) into static HTML, hashed CSS, assets, and hygiene files |
| `serve [--config\|-c <path>] [--site\|-s <id>] [--host <ip>] [--port\|-p <n>] [--state-dir <dir>] [--release-id <id>] [--now <iso>] [--aaa] [--once]` | Start the loopback-only Operator & Approval Web UI |
| `mcp` | Serve consolidated JSON-RPC 2.0 MCP tools, prompts, and resources over stdio |
| `media plan [--content <dir>] [--assets <dir>] [--design <path>] [--manifest <path>] [--provider <name>] [--site <id>] [--json]` | Emit a deterministic media generation/reuse plan |
| `release approve\|reject --id <id> --by <actor> [--note <text>] [--dir <dir>] [--at <iso>]` | Record an approval or rejection decision on a staged release |
| `verify-live --url\|-u <https://...> [--dist\|-d <dir>] [--headers <path>] [--curl <bin>] [--timeout <secs>] [--no-body] [--json]` | Verify live deployed headers (COOP/CORP/CSP parity) against local `_headers` |
| `gate [--config\|-c <path>] [--site\|-s <id>] [--output\|-o <dir>] [--hub <id>] [--workspace] [--now <iso>] [--aaa] [--json]` | Evaluate a11y, SEO, hygiene, Lighthouse-budget, SlopTotal, and workspace gates |
| `run --specialist <role> [--repo <path>] [--config\|-c <path>] [--site\|-s <id>] [--target <path>] [--threshold <0-100>] [--now <iso>] [--out <path>] [--dry-run] [--json]` | Run a deterministic single-shot specialist rubric check |
| `version` \| `--version` \| `-V` | Print the package version (`0.1.0`) |
| `help` \| `--help` \| `-h` | Show CLI usage information |

## Building & Testing the Engine

Requires the Blood `0.0.28` toolchain:

```sh
blood check && blood test
```

All unit tests are hermetic, running against in-memory fakes (`MemFs`, `Process.Test`, `Env.Test`) with zero live network access or host mutations.

## Documentation

| Document | Contents |
|---|---|
| [QUICKSTART.md](QUICKSTART.md) | Scaffold a content repo, configure `pulp.toml`, author content & staged Cutaway video specs, build, gate, verify-live, and deploy |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Two-repo boundaries, build pipeline, full `src/` module layout, control wiring status, trade-offs, MCP surface, and telemetry design |
| [SECURITY.md](SECURITY.md) | Threat model, shipped vs staged controls, path/symlink/escaping defences, Web UI/MCP/verify-live hardening, and known limitations |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Concise STRIDE threat model summary |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Repo boundary rules, Blood `0.0.28` conventions, hermetic test contract, governance checks, and PR workflow |
| [SPEC.md](SPEC.md) | v0.1 design specification reconciled against live `src/` |
| [docs/adr/0001-external-content-repos-and-blood-0027.md](docs/adr/0001-external-content-repos-and-blood-0027.md) | Original ADR-0001 (predates the Blood `0.0.28` toolchain bump) |
| [docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md](docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md) | SDR-0001: loopback Operator UI, MCP frame bounds, and direct-argv subprocesses |

## Licence

Released under the [MIT License](LICENSE). Copyright (c) 2026 BorderSquirrel.
