# Architecture

PulpCMS (`bordersquirrel_pulpcms`) is a single-binary static CMS written in Blood `0.0.28` with zero external package dependencies (`deps: []`). It separates engine code from user content, fails closed on invalid input, and keeps quality and security checks deterministic and hermetic.

## Two-Repo System Boundary

```mermaid
flowchart LR
    Engine["pulpcms engine repo\n(Blood 0.0.28 source)"] --> Bin["pulpcms binary"]
    Content["User content repo\n(e.g. pulp-bordersquirrel)\npulp.toml, design/, sites/, assets/"] --> Bin
    Bin --> Dist["Static output (dist/)\nHTML5 + assets/pulp.<sha8>.css + hygiene suite"]
    Dist --> Gates["Quality & Workspace Gates\na11y / SEO / Lighthouse / SlopTotal"]
    Dist --> Verify["verify-live\nCOOP/CORP/CSP header parity"]
    Gates --> Release["Release State CLI\n(approve / reject .pulpcms/releases/)"]
    Bin -. "stdio JSON-RPC 2.0" .-> MCP["MCP Client"]
    Bin -. "loopback HTTP" .-> UI["Operator Web UI"]
    Bin -. "staged (unwired)" .-> Cutaway["cutaway CLI / image providers"]
    Bin -. "staged (unwired)" .-> Deploy["Cloudflare / GH Pages deployers"]
    Bin -. "staged (unwired) 0700 UDS" .-> Telltale["telltale.sock"]
```

- **Engine repository (`pulpcms`):** Contains only Blood engine code, hermetic tests, governance rules (`bandage.toml`), and public docs. Zero site content or example workspaces are stored here.
- **Content repository (e.g. `pulp-bordersquirrel`):** Created via `pulpcms init`. Contains `pulp.toml`, `design/`, `sites/<id>/content/`, `sites/<id>/assets/`, `.gitignore`, and deployment config (`deploy/cloudflare/wrangler.jsonc` or `.github/workflows/pulpcms-pages.yml`).
- **Hard guard:** `pulpcms.scaffold.guard_not_engine_repo` walks every ancestor directory checking `package.blood` for `bordersquirrel_pulpcms` and refuses to run `init`, `build`, `serve`, `release`, or `run` inside the engine repository. (`pulpcms mcp` does not currently invoke this guard.)

## Build Pipeline

For each site selected in `pulpcms build`:

1. **Path confinement:** Absolute `--config` paths are split by `split_manifest_repo` into `(repo_root, rel_manifest)` and executed inside `RepoRootFs(repo_root)`.
2. **Manifest & hygiene extraction:** `extract_hygiene_config` splits optional `[robots]`, `[security]`, `[headers]`, `[manifest]`, and `[feed]` sections from `pulp.toml`, then `parse_manifest` strictly validates core sections, rejecting unknown sections/keys, duplicate site IDs, duplicate keys, and unsafe paths.
3. **Design-system resolution:** `resolve_design` merges `[sites.<id>.design]` overrides over `[design]` defaults, loads `styles_path` tokens, and reads optional sibling `custom.css` (refusing `</style`).
4. **Content graph loading:** `build_site_graph` traverses `content_dir` and `assets_dir`, refusing symlinks and traversal paths, parses TOML (`+++`) or YAML (`---`) frontmatter, enforces unique slugs, converts Markdown to HTML with heading IDs and CTA button groups, and verifies relative asset/link targets exist.
5. **Assets, fonts & hashed CSS:** Copies static assets in sorted order, sniffs PNG/JPEG dimensions for `<img>` enhancement, discovers self-hosted `.woff2` fonts under `fonts/`, emits content-addressed `assets/pulp.<sha8>.css` (tokens + built-in layout CSS + `@font-face` + `custom.css`), and generates default `favicon.svg` and `favicon.ico` when absent.
6. **Rendering & escaping:** Pure 1P Blood UI components emit semantic HTML5 linked to `/assets/pulp.<sha8>.css` (enabling strict `style-src 'self'`). HTML text/attributes escape `&`, `<`, `>`, `"`, and `'`; JSON-LD blocks escape markup characters and Unicode line separators to prevent `</script>` breakout.
7. **Web-hygiene & AI-discovery suite:** Emits `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `.well-known/security.txt`, `_headers` (or site-level `_headers` override), optional site-level `_redirects` override, `feed.xml`, `manifest.webmanifest`, `404.html`, `asset-manifest.json`, and (for `github_pages`) `.nojekyll`.
8. **Quality & workspace gates (`pulpcms gate`):** Runs `evaluate_site_gates` (and `evaluate_workspace_site_gates` when `--workspace` is set or multi-site `--output` is omitted) to audit accessibility/contrast, SEO, hygiene, static CWV/byte budgets, SlopTotal prose scores, and cross-site invariants.

## Control Wiring Status

| Control / Capability | Module(s) | Status | Notes |
|---|---|---|---|
| Engine-repo mutation guard | `src/scaffold/init.blood`, `src/main.blood`, `src/runner/single_shot.blood` | **Shipped (wired)** | Enforced on `init`, `build`, `serve`, `release`, `run`; not wired on `mcp`. |
| `RepoRootFs` confinement & `lstat` symlink refusal | `src/build/page_styles.blood`, `src/content/`, `src/media/`, `src/release/`, `src/webui/`, `src/mcp/` | **Shipped (wired)** | Relative path checks and symlink-chain refusal across file I/O paths. |
| Strict `pulp.toml` & CRLF/NUL hygiene guards | `src/config/manifest.blood`, `src/build/hygiene_extract.blood`, `src/build/web_hygiene.blood` | **Shipped (wired)** | Rejects unknown/duplicate keys, unsafe paths, and CR/LF/NUL bytes. |
| External hashed CSS & strict static site CSP | `src/build/asset_manifest.blood`, `src/build/web_hygiene.blood` | **Shipped (wired)** | Emits `assets/pulp.<sha8>.css`; default `_headers` sets `style-src 'self'` and COOP/CORP `same-origin`. |
| Single-site & multi-site workspace quality gates | `src/gate/*.blood`, `src/main.blood` | **Shipped (wired)** | Invoked by `pulpcms gate` (and single-site scorecard in `pulpcms serve`). |
| Live deployment header parity (`verify-live`) | `src/release/live_verify.blood`, `src/main.blood` | **Shipped (wired)** | Direct-argv `curl`; fails closed on missing/empty/symlinked `_headers`. |
| Loopback Operator Web UI hardening | `src/webui/security.blood`, `src/webui/server.blood` | **Shipped (wired)** | Loopback bind, `Host`/`Origin`, 128-bit `Random` CSRF, `script-src 'none'`, 256 KiB cap. |
| Consolidated MCP server hardening | `src/mcp/server.blood`, `src/mcp/tools.blood` | **Shipped (wired)** | 1 MiB line/arg cap, strict JSON object checks, 10 tools, 6 prompts, 6 resources. |
| Release approval/rejection CLI | `src/release/state.blood`, `src/main.blood` | **Shipped (wired)** | `pulpcms release approve\|reject` mutates existing `.pulpcms/releases/*.json` records. |
| GitHub Pages workflow renderer | `src/release/github_pages.blood` | **Shipped (wired)** | Called by `pulpcms init --deploy gh-pages` to emit `.github/workflows/pulpcms-pages.yml`. |
| Media planner & single-shot specialist runner | `src/media/planner.blood`, `src/runner/single_shot.blood` | **Shipped (wired)** | Exposed as `pulpcms media plan` and `pulpcms run --specialist <role>`. |
| Autonomous release/YOLO orchestration | `src/release/state.blood` (`check_quality_floor`, `evaluate_release_state`, `mark_staged_preview`, `mark_published`, `assert_deployable`) | **Staged (unwired)** | Unit-tested state machine helpers; not yet chained into a CLI deploy command. |
| Cloudflare Workers Static Assets deployer | `src/release/cloudflare.blood` (`render_wrangler_config`, `build_cloudflare_mcp_payload`, `deploy_cloudflare_with`, `deploy_cloudflare_live`) | **Staged (unwired)** | No `pulpcms deploy` subcommand yet (`init` writes `wrangler.jsonc` separately). |
| GitHub Pages payload & standalone writer | `src/release/github_pages.blood` (`write_github_pages_workflow`, `build_github_pages_payload`) | **Staged (unwired)** | Unit-tested library helpers; not invoked by a deploy CLI subcommand. |
| Cutaway video pipeline & `assets/manifest.toml` | `src/media/cutaway_video.blood` (`parse_video_specs`, `build_cutaway_brief`, `run_cutaway_build`, `register_cutaway_asset`, `save_cutaway_manifest_toml`) | **Staged (unwired)** | Unit-tested parser, brief builder, and argv runner; not called by `build` or `media`. |
| Image generation execution & MCP handoff writer | `src/media/providers.blood` (`execute_plan_item`, `build_fal_request`, `resolve_fal_key`, `ingest_generated_bytes`, `write_handoff_bundle`) | **Staged (unwired)** | `pulpcms media plan` only emits a deterministic plan; no provider calls occur. |
| Optional `telltale.sock` telemetry client | `src/telemetry/telltale.blood` (`emit_build_telemetry_live`, `send_uds_request`) | **Staged (unwired)** | Not called by `pulpcms build` or any CLI path yet; `Unix.connect` remains blocking. |

## Architecture Summary & Key Trade-Offs

- **Zero-dependency Blood `0.0.28` engine:** Eliminates third-party supply-chain risk and keeps builds deterministic, at the cost of implementing TOML/YAML subsets, Markdown, HTTP, JSON-RPC, and image-dimension sniffers in-repo.
- **External content repos + hard engine guard:** Cleanly decouples engine releases from published sites, at the cost of requiring operators and agents to pass `--repo` or run outside the engine checkout.
- **Static hashed CSS + strict CSP:** Moving styles from inline `<style>` to `assets/pulp.<sha8>.css` enables strict `style-src 'self'` on static sites, while keeping `style-src 'self' 'unsafe-inline'` only inside the loopback `pulpcms serve` UI (`script-src 'none'`).
- **Staged library seams before live CLI wiring:** Deployers, YOLO orchestration, Cutaway video execution, image provider execution, and UDS telemetry are built and unit-tested behind Blood capability effects first so their security invariants are verified before exposing live CLI side effects.
- **Original ADR/SDR records:** See [docs/adr/0001-external-content-repos-and-blood-0027.md](docs/adr/0001-external-content-repos-and-blood-0027.md) (predates the Blood `0.0.28` bump) and [docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md](docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md).

## Module Layout (`src/`)

| Path | Responsibility |
|---|---|
| `src/main.blood` | CLI entry point (`pulpcms.main`), global `--repo` parsing, engine-repo guard dispatch, subcommand routing |
| `src/config/manifest.blood` | Strict `pulp.toml` parser, single/multi-site workspace model, `resolve_design` |
| `src/content/frontmatter.blood` | TOML/YAML frontmatter parser (incl. `eyebrow`), ISO 8601 date and slug validation, `is_safe_rel_path` |
| `src/content/markdown.blood` | CommonMark-compatible Markdown renderer and HTML escaping |
| `src/content/markdown_ids.blood` | Heading ID slugging (`{#custom-id}` override + dedupe) and CTA link-row rendering (`.pulp-cta-row`, `.pulp-btn*`) |
| `src/content/site_graph.blood` | Symlink-safe site graph loader, duplicate-slug checks, asset inventory |
| `src/design/tokens.blood` | `TokenSet`, contrast helpers, CSS custom property emitter (`--pulp-*`), `escape_json_ld` |
| `src/design/components.blood` | 11 built-in 1P Blood UI slots and escaped custom template registry |
| `src/design/theme_loader.blood` | Symlink-safe `DESIGN.md` and theme bundle loader |
| `src/build/compiler.blood` | Site compiler orchestrator, asset/font/CSS bundling, `pulpcms build` handler |
| `src/build/asset_manifest.blood` | SHA-256 content-addressed stylesheet (`assets/pulp.<sha8>.css`), PNG/JPEG dimension sniffing, `asset-manifest.json` |
| `src/build/fonts.blood` | Self-hosted `.woff2` discovery, `@font-face`/preload emitters, default `favicon.svg` and `favicon.ico` |
| `src/build/hygiene_extract.blood` | Hygiene section extraction from `pulp.toml`, `format_page_title` dedupe, `inject_eyebrow_above_h1` |
| `src/build/page_styles.blood` | Built-in responsive layout CSS (with light-theme tokens), `enhance_img_tags_with_dims`, `split_manifest_repo`, `RepoRootFs` |
| `src/build/web_hygiene.blood` | `HygieneConfig`, CRLF/NUL guards, `.well-known/security.txt`, `_headers`, `manifest.webmanifest`, `404.html` |
| `src/build/seo_files.blood` | `robots.txt` (AI crawler policy), `sitemap.xml`, `llms.txt`, `llms-full.txt`, `feed.xml`, SEO `<head>`, JSON-LD |
| `src/gate/a11y_seo.blood` | WCAG 2.1 contrast classifier, CSS colour parser, HTML page audit |
| `src/gate/a11y_seo_part2.blood` | CSS `@font-face` asset verification and `code` overflow-wrap check |
| `src/gate/lighthouse_budget.blood` | Byte/DOM/CWV static budgets, `robots.txt`/`sitemap.xml`/`llms.txt`/`security.txt`/`feed.xml`/`404.html` audits, `evaluate_site_gates` |
| `src/gate/lighthouse_budget_part2.blood` | `_headers`, `manifest.webmanifest`, and `robots.txt`/`llms.txt` conflict audits; `evaluate_workspace_site_gates` |
| `src/gate/sloptotal.blood` | `GateReport` types and deterministic SlopTotal prose/HTML analyser |
| `src/gate/sloptotal_part2.blood` | Draft/insider leak lexicons, US-spelling checks, and page hygiene helper checks |
| `src/gate/workspace_gate.blood` | Cross-site invariants (`MIN_LANDING_WORDS = 250`, hub links, cross-site `#fragment`, `hub_hero.jpg` reuse ban, `.pulp-btn` CTA) |
| `src/media/manifest.blood` | Content-addressed `MediaManifest` JSON storage, image format sniffing, media integrity audits |
| `src/media/planner.blood` | Frontmatter image spec parser, `DESIGN.md` art-direction injection, deterministic reuse/generate planner (`pulpcms media plan`) |
| `src/media/providers.blood` | **Staged:** image provider seams (`none`, `antigravity`, `codex`, `fal_ai`) |
| `src/media/cutaway_video.blood` | **Staged:** Cutaway `[[videos]]`/`videos:` parser, brief builder, argv-only runner, container sniffing, `assets/manifest.toml` |
| `src/release/state.blood` | Release state machine (**staged** orchestration helpers), `.pulpcms/releases/*.json` records, **shipped** `pulpcms release` CLI |
| `src/release/cloudflare.blood` | **Staged:** Cloudflare Workers Static Assets `wrangler.toml`/MCP payload builder and validation |
| `src/release/github_pages.blood` | GitHub Pages workflow generator (**shipped** via `init`) and **staged** payload/writer helpers |
| `src/release/live_verify.blood` | **Shipped:** `pulpcms verify-live` post-deploy COOP/CORP/CSP header parity and beacon checker |
| `src/scaffold/init.blood` | `pulpcms init` planner, `guard_not_engine_repo`, symlink-free scaffolding |
| `src/specialists/packs.blood` | Six bundled specialist rubric packs (`content`, `art`, `web-design`, `marketing`, `visual-qa`, `seo`) |
| `src/specialists/packs_part2.blood` | Specialist rubric JSON serialisation and deterministic scoring |
| `src/runner/single_shot.blood` | `pulpcms run --specialist <role>` runner, JSON/summary reports under `.pulpcms/runs/` |
| `src/mcp/server.blood` | Line-delimited JSON-RPC 2.0 stdio server (`MCP_PROTOCOL_VERSION = "2024-11-05"`) |
| `src/mcp/tools.blood` | 10 consolidated MCP tools with strict JSON object validation and path/symlink checks |
| `src/webui/security.blood` | Loopback checks, `Host`/`Origin` enforcement, CSPRNG CSRF, HTTP parser, CSP headers, MIME allow-list |
| `src/webui/views.blood` | Operator UI tabs, navigation, Markdown editor, asset gallery, release approval forms |
| `src/webui/views_scorecards.blood` | Gate, Lighthouse-budget, and SlopTotal scorecard view components |
| `src/webui/server.blood` | Pure `handle_request` router and loopback HTTP listener for `pulpcms serve` |
| `src/telemetry/telltale.blood` | **Staged:** optional `telltale.sock` `POST /v1/ingest` client with `0700` parent and `S_IFSOCK` verification |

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

Both `approval` and `yolo` modes share the exact same quality floor in `src/release/state.blood`. Currently only `release approve|reject` against persisted `.pulpcms/releases/*.json` records is **Shipped (wired)** via the CLI; automatic state creation and deployment transitions are **Staged (unwired)**.

## Consolidated MCP Surface (`pulpcms mcp`)

Protocol revision `2024-11-05` over line-delimited JSON-RPC 2.0 (`MAX_REQUEST_BYTES = 1048576`):

- **Tools (10):** `pulp_status`, `pulp_design_resolve`, `pulp_build`, `pulp_gate`, `pulp_slop_check`, `pulp_media_plan`, `pulp_media_audit`, `pulp_specialist_list`, `pulp_specialist_get`, `pulp_specialist_evaluate`
- **Prompts (6):** `specialist-content`, `specialist-art`, `specialist-web-design`, `specialist-marketing`, `specialist-visual-qa`, `specialist-seo`
- **Resources (6):** `pulpcms://specialists/<slug>` (`application/json`)

## Optional Telemetry (`telltale.sock`) — Staged (unwired)

`src/telemetry/telltale.blood` is implemented and unit-tested, **not yet called** from `pulpcms build` or any CLI command. When wired and `[telemetry].enabled = true`, socket resolution checks explicit `socket_path`, then `TELLTALE_UDS`, then `$XDG_RUNTIME_DIR/telltale.sock`, verifying:

- Safe path length (`<= 104` bytes), no traversal, backslashes, or control bytes
- Parent directory is a real directory (not a symlink) with exact POSIX permissions `0700`
- Leaf entry is a genuine Unix domain socket (`S_IFSOCK`, not a symlink)

It sends a form-encoded `POST /v1/ingest` frame carrying four unsigned-integer metrics: `pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, and `pulpcms_gate_pass`.

> **Blood `0.0.28` note:** `std.sys.Unix.connect` is blocking because `std.sys.Unix` does not expose an `O_NONBLOCK` connect flag (source comments in `src/telemetry/telltale.blood` still cite `0.0.26`). Immediately after connecting, `send_uds_request` enables non-blocking mode for `send_from`, best-effort `recv`, and `close_quiet`. Any policy or transport error returns a silent no-op outcome and never fails a build.

## Governance & Quality Bar

- **Toolchain:** Blood `0.0.28`, zero external package dependencies (`deps: []` in `package.blood`).
- **Mechanical rules (`bandage.toml`):** `unused-variant`, `duplicate-function`, and `new-access` are hard errors; cyclomatic complexity is capped at `25`.
- **Effects & hermeticity:** All I/O flows through Blood capability effects (`std.sys.Fs`, `std.sys.Net`, `std.sys.Unix`, `std.sys.Process`, `std.sys.Env`, `std.sys.Random`, `std.sys.Stdio`), allowing deterministic unit tests on `MemFs`, `Process.Test`, and `Env.Test`.
