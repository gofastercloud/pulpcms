# Architecture

PulpCMS (`bordersquirrel_pulpcms`) is a single-binary static CMS written in Blood `0.0.26`. It enforces a strict separation between engine code and user content, fails closed on invalid input, and keeps every quality and security gate deterministic and hermetic.

## Two-Repo System Boundary

```mermaid
flowchart LR
    Engine["pulpcms engine repo\n(Blood 0.0.26 source)"] --> Bin["pulpcms binary"]
    Content["User content repo\n(e.g. pulp-bordersquirrel)\npulp.toml, design/, sites/, assets/"] --> Bin
    Bin --> Dist["Static output (dist/)\nHTML5 + assets + hygiene suite"]
    Dist --> Gates["Quality Gates\na11y / SEO / Lighthouse / SlopTotal"]
    Gates --> Release["Release State\n(.pulpcms/releases/)"]
    Release --> CF["Cloudflare Workers Static Assets"]
    Release --> GH["GitHub Pages"]
    Bin -. "optional stdio" .-> MCP["MCP Client"]
    Bin -. "loopback HTTP" .-> UI["Operator Web UI"]
    Bin -. "optional argv" .-> Cutaway["cutaway CLI"]
    Bin -. "optional 0700 UDS" .-> Telltale["telltale.sock"]
```

- **Engine repository (`pulpcms`):** Contains only the Blood engine, tests, governance rules (`bandage.toml`), public docs, and the bundled skill (`skills/pulpcms/SKILL.md`). Zero site content or example workspaces are stored here.
- **Content repository (e.g. `pulp-bordersquirrel`):** Created via `pulpcms init`. Contains `pulp.toml`, `design/`, `sites/<id>/content/`, `sites/<id>/assets/`, `.gitignore`, and deployment config (`deploy/cloudflare/wrangler.jsonc` or `.github/workflows/pulpcms-pages.yml`).
- **Hard guard:** `pulpcms.scaffold.guard_not_engine_repo` walks every ancestor directory checking `package.blood` for `bordersquirrel_pulpcms` and refuses to run `init`, `build`, `serve`, `release`, or `run` inside the engine repository.

## Build Pipeline

For each site selected in `pulpcms build`:

1. **Manifest & hygiene extraction:** `extract_hygiene_config` splits optional `[robots]`, `[security]`, `[headers]`, `[manifest]`, and `[feed]` sections from `pulp.toml`, then `parse_manifest` strictly validates all core sections, rejecting unknown sections/keys, duplicate site IDs, duplicate keys, and unsafe paths.
2. **Design-system resolution:** `resolve_design` merges `[sites.<id>.design]` overrides over workspace `[design]` defaults and applies them to `TokenSet` (and optional `DESIGN.md` / custom component overrides).
3. **Content graph loading:** `build_site_graph` traverses `content_dir` and `assets_dir`, refusing symlinks and traversal paths, parses TOML (`+++`) or YAML (`---`) frontmatter, enforces unique slugs, converts Markdown to HTML, and verifies relative asset/link targets exist.
4. **Rendering & escaping:** Pure first-party Blood UI components emit semantic HTML5 styled with CSS custom properties derived from `TokenSet`. HTML text/attributes escape `&`, `<`, `>`, `"`, and `'`; JSON-LD blocks escape characters and line separators to prevent `</script>` breakout.
5. **Web-hygiene & AI-discovery suite:** Emits `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `.well-known/security.txt`, `_headers`, `feed.xml`, `manifest.webmanifest`, `404.html`, and (for `github_pages`) `.nojekyll`.
6. **Quality gates:** `evaluate_site_gates` audits HTML accessibility and WCAG 2.1 contrast, SEO tags and sitemaps, RFC 9116 freshness, static Core Web Vitals and byte budgets (`lighthouse_min`), and SlopTotal prose scores (`slop_max`).

## Module Layout (`src/`)

| Path | Responsibility |
|---|---|
| `src/main.blood` | CLI entry point (`pulpcms.main`), global `--repo` parsing, engine-repo guard dispatch, subcommand routing |
| `src/config/manifest.blood` | Strict `pulp.toml` parser, single/multi-site workspace model, `resolve_design` |
| `src/content/frontmatter.blood` | TOML/YAML frontmatter parser, ISO 8601 date and slug validation, `is_safe_rel_path` |
| `src/content/markdown.blood` | CommonMark-compatible Markdown renderer and HTML escaping |
| `src/content/site_graph.blood` | Symlink-safe site graph loader, duplicate-slug checks, asset inventory |
| `src/design/tokens.blood` | `TokenSet`, contrast helpers, CSS custom property emitter (`--pulp-*`), `escape_json_ld` |
| `src/design/components.blood` | 11 built-in 1P Blood UI slots and escaped custom template registry |
| `src/design/theme_loader.blood` | Symlink-safe `DESIGN.md` and theme bundle loader |
| `src/build/compiler.blood` | Site compiler orchestrator, hygiene extraction, `pulpcms build` handler |
| `src/build/web_hygiene.blood` | `HygieneConfig`, CRLF/NUL guards, `.well-known/security.txt`, `_headers`, `manifest.webmanifest`, `404.html` |
| `src/build/seo_files.blood` | `robots.txt` (AI crawler policy), `sitemap.xml`, `llms.txt`, `llms-full.txt`, `feed.xml`, SEO `<head>`, JSON-LD |
| `src/gate/a11y_seo.blood` | WCAG 2.1 contrast classifier and CSS colour parser |
| `src/gate/lighthouse_budget.blood` | Byte/DOM/CWV static budgets, `robots.txt`/`sitemap.xml`/`llms.txt` audits, unified `evaluate_site_gates` |
| `src/gate/sloptotal.blood` | `GateReport` types and deterministic SlopTotal prose/HTML analyser |
| `src/media/manifest.blood` | Content-addressed `MediaManifest` JSON storage, image format sniffing, media integrity audits |
| `src/media/planner.blood` | Frontmatter image spec parser, `DESIGN.md` art-direction injection, deterministic reuse/generate planner |
| `src/media/providers.blood` | Image provider seams (`none`, `antigravity`, `codex`, `fal_ai`) |
| `src/media/cutaway_video.blood` | Cutaway `[[videos]]`/`videos:` parser, brief builder, argv-only runner, container sniffing, `assets/manifest.toml` |
| `src/release/state.blood` | Release state machine, persistent `.pulpcms/releases/*.json` records, `pulpcms release` CLI |
| `src/release/cloudflare.blood` | Cloudflare Workers Static Assets `wrangler.toml`/MCP payload builder and validation |
| `src/release/github_pages.blood` | GitHub Pages workflow generator and strict ref/domain/path validation |
| `src/scaffold/init.blood` | `pulpcms init` planner, `guard_not_engine_repo`, symlink-free scaffolding |
| `src/specialists/packs.blood` | Six bundled specialist rubric packs (`content`, `art`, `web-design`, `marketing`, `visual-qa`, `seo`) |
| `src/runner/single_shot.blood` | `pulpcms run --specialist <role>` runner, JSON/summary reports under `.pulpcms/runs/` |
| `src/mcp/server.blood` | Line-delimited JSON-RPC 2.0 stdio server (`MCP_PROTOCOL_VERSION = "2024-11-05"`) |
| `src/mcp/tools.blood` | 10 consolidated MCP tools with strict JSON object validation and path/symlink checks |
| `src/webui/security.blood` | Loopback checks, `Host`/`Origin` enforcement, CSPRNG CSRF, HTTP parser, CSP headers, MIME allow-list |
| `src/webui/views.blood` | Operator UI tabs, navigation, Markdown editor, asset gallery, release approval forms |
| `src/webui/views_scorecards.blood` | Gate, Lighthouse-budget, and SlopTotal scorecard view components |
| `src/webui/server.blood` | Pure `handle_request` router and loopback HTTP listener for `pulpcms serve` |
| `src/telemetry/telltale.blood` | Optional `telltale.sock` `POST /v1/ingest` client with `0700` parent and `S_IFSOCK` verification |

## First-Party Design System Slots

Built-in component slots in `src/design/components.blood`:

`hero`, `nav`, `bento`, `cards`, `prose`, `code`, `pricing`, `faq`, `footer`, `media_stage`, `release_table`.

Custom overrides registered in `ComponentRegistry` only allow known slot names and HTML-escape every `{{key}}` placeholder value.

## Release State Machine

```mermaid
stateDiagram-v2
    [*] --> blocked_by_gate: Gate fails
    [*] --> pending_approval: approval mode + gates pass
    [*] --> staged_preview: Preview staged
    pending_approval --> approved: release approve
    pending_approval --> rejected: release reject
    staged_preview --> approved: release approve
    staged_preview --> rejected: release reject
    approved --> published: Deploy target succeeds
    [*] --> published: yolo mode + gates pass + deploy succeeds
```

Both `approval` and `yolo` modes enforce the exact same quality floor. `yolo` omits only the manual approval pause.

## Consolidated MCP Surface (`pulpcms mcp`)

Protocol revision `2024-11-05` over line-delimited JSON-RPC 2.0 (`MAX_REQUEST_BYTES = 1048576`):

- **Tools (10):** `pulp_status`, `pulp_design_resolve`, `pulp_build`, `pulp_gate`, `pulp_slop_check`, `pulp_media_plan`, `pulp_media_audit`, `pulp_specialist_list`, `pulp_specialist_get`, `pulp_specialist_evaluate`
- **Prompts (6):** `specialist-content`, `specialist-art`, `specialist-web-design`, `specialist-marketing`, `specialist-visual-qa`, `specialist-seo`
- **Resources (6):** `pulpcms://specialists/<slug>` (`application/json`)

## Optional Telemetry (`telltale.sock`)

When `[telemetry].enabled = true`, socket resolution checks explicit `socket_path`, then `TELLTALE_UDS`, then `$XDG_RUNTIME_DIR/telltale.sock`. Before opening the socket, the client verifies:

- Safe path length (`<= 104` bytes), no traversal, backslashes, or control bytes
- Parent directory is a real directory (not a symlink) with exact POSIX permissions `0700`
- Leaf entry is a genuine Unix domain socket (`S_IFSOCK`, not a symlink)

It sends a form-encoded `POST /v1/ingest` frame carrying four unsigned-integer metrics: `pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, and `pulpcms_gate_pass`.

> **Blood `0.0.26` note:** `std.sys.Unix.connect` is blocking because `std.sys.Unix` does not expose an `O_NONBLOCK` connect flag. Immediately after connecting, `send_uds_request` enables non-blocking mode for `send_from`, best-effort `recv`, and `close_quiet`. Any policy or transport error returns a silent no-op outcome and never fails a build.

## Governance & Quality Bar

- **Toolchain:** Blood `0.0.26`, zero external package dependencies (`deps: []` in `package.blood`).
- **Mechanical rules (`bandage.toml`):** `unused-variant`, `duplicate-function`, and `new-access` are hard errors; cyclomatic complexity is capped at `25`.
- **Effects & hermeticity:** All I/O flows through Blood capability effects (`std.sys.Fs`, `std.sys.Net`, `std.sys.Unix`, `std.sys.Process`, `std.sys.Env`, `std.sys.Random`, `std.sys.Stdio`), allowing deterministic unit tests on `MemFs`, `Process.Test`, and `Env.Test`.
