# PulpCMS Unwired Code, Bugs & Optional Telemetry Audit

Read-only call-graph audit of all **42 non-test `src/**/*.blood` files** (15,091 total lines; **382 `pub fn` items**).
All findings are derived directly from live `src/` call sites and transitive reachability from `pulpcms.main` (`src/main.blood:404`), without relying on documentation.
Verification baseline: `BLOOD_DB=/tmp/bt-pulpcms-27 blood test` passed **106/106** tests (0 failed, 0 skipped, 0 refused). Zero `.blood` files were modified.

---

## 1. Unwired Modules, CLI Commands, Routes & Flags (Wire vs Delete)

### 1.1 Per-module reachability from `pulpcms.main`

| File | Reachable / Total `fn` | Unreachable `pub fn` | Status | Verdict |
|---|---:|---:|---|---|
| `src/media/cutaway_video.blood` | 0 / 31 | 17 | Completely unwired (`parse_video_specs`, `build_cutaway_brief`, `run_cutaway_build`, `register_cutaway_asset`, `load_cutaway_manifest_toml`, `save_cutaway_manifest_toml`, `media_stage_props_from_cutaway`) | **Wire** into `pulpcms media` or **Delete** if Cutaway is deferred |
| `src/release/cloudflare.blood` | 0 / 16 | 8 | Completely unwired (`render_wrangler_config`, `build_wrangler_deploy_args`, `build_cloudflare_mcp_payload`, `deploy_cloudflare_with`, `deploy_cloudflare_live`) | **Wire** under `pulpcms release deploy` (Cloudflare target) |
| `src/telemetry/telltale.blood` | 1 / 23 | 16 | Only `parent_dir` (`src/telemetry/telltale.blood:176`) is called, by `src/runner/single_shot.blood:246`; all telemetry emission functions are unwired | **Wire** opt-in call site in build path (after §4 hardening); move `parent_dir` to shared path helper |
| `src/design/components.blood` | 1 / 27 | 21 | Only `MediaStageProps` type referenced; all 11 component renderers (`render_hero`..`render_release_table`), `ComponentRegistry`, `resolve_component`, `append_media_src_csp`, and `render_page_shell` are unwired | **Wire** into `compile_site` (`src/build/compiler.blood:277`) or **Delete** unused template layer |
| `src/design/theme_loader.blood` | 3 / 14 | 3 | `load_theme` (`:173`), `load_custom_component` (`:191`), `resolve_site_theme` (`:211`) unreachable; only `parse_design_md` is reached via `pulpcms.media` | **Wire** `resolve_site_theme` into `compile_site` (replacing ad-hoc `load_design_tokens` at `src/build/compiler.blood:246`) |
| `src/media/providers.blood` | 2 / 11 | 6 | Only `format_provider_name` / `parse_provider_name` reached; `build_mcp_handoff`, `build_fal_request`, `resolve_fal_key`, `ingest_generated_bytes`, `execute_plan_item`, `write_handoff_bundle` unwired | **Wire** under `pulpcms media run` / `handoff` or keep explicitly staged |
| `src/media/manifest.blood` | 22 / 33 | 7 | `save_media_manifest` (`:353`), `write_asset_and_register` (`:252`), `assert_media_audit_clean` (`:434`), `sha12_hex` (`:126`), `content_addressed_path` (`:161`), `encode_manifest_json` (`:285`), `sniff_media_format` (`:102`) unwired | **Wire** `assert_media_audit_clean` in `pulp_media_audit` / `compile_site`; **Wire** writers when provider execution lands |
| `src/release/github_pages.blood` | 8 / 11 | 3 | `render_github_pages_workflow` reached via `pulpcms init`; `compute_github_pages_url` (`:125`), `write_github_pages_workflow` (`:248`), `build_github_pages_payload` (`:270`) unwired | **Wire** under `pulpcms release deploy` (GitHub Pages target) |
| `src/release/state.blood` | 20 / 29 | 8 | Only `approve`/`reject` CLI wired; `check_quality_floor` (`:198`), `evaluate_release_state` (`:222`), `mark_staged_preview` (`:247`), `mark_published` (`:280`), `assert_deployable` (`:297`), `serialise_bytes_checked` (`:136`) unwired | **Wire** `release stage` / `release create` CLI subcommands; **Delete** `serialise_bytes_checked` if `serialise_json_checked` suffices |
| `src/content/site_graph.blood` | 16 / 19 | 3 | `node_count` (`:233`), `find_by_path` (`:242`), `published_slugs` (`:248`) uncalled outside tests | **Delete** unused accessors (or keep as tiny library API only if documented) |
| `src/design/tokens.blood` | 26 / 28 | 2 | `meets_wcag_aa` (`:157`), `parse_tokens_toml` (`:349`) uncalled outside tests | **Delete** `parse_tokens_toml` (thin wrapper) or **Wire** `meets_wcag_aa` in token validation |
| `src/gate/lighthouse_budget.blood` | 21 / 23 | 2 | `audit_output_dir` (`:165`), `score_output_dir` (`:271`) uncalled outside tests | **Delete** or keep as internal test wrappers (prefer `evaluate_site_gates`) |
| `src/build/page_styles.blood` | 14 / 16 | 1 | `enhance_img_tags` (`:250`) uncalled outside tests | **Delete** (superseded by `enhance_img_tags_with_dims` at `:222`) |
| `src/config/manifest.blood` | 22 / 23 | 1 | `load_manifest` (`:434`) uncalled outside tests (callers read + `extract_hygiene_config` + `parse_manifest`) | **Delete** or fold `extract_hygiene_config` awareness in |
| `src/mcp/server.blood` | 18 / 19 | 1 | `serve_stdio_lines` (`:232`) uncalled outside tests | **Delete** or keep test-only behind clear comment (CLI uses `process_stdio_chunk`) |

### 1.2 Unwired config fields & frontmatter fields

| Symbol | Location | Issue | Verdict |
|---|---|---|---|
| `Manifest.telemetry` (`TelemetryConfig`) | `src/config/manifest.blood:39,70,383` | Parsed and validated from `[telemetry]`, **zero** reads anywhere in non-test `src/` | **Wire** to opt-in telemetry call site (§4) |
| `Manifest.imagegen` (`ImageGenConfig`) | `src/config/manifest.blood:35,69` | Parsed and validated from `[imagegen]`, **zero** reads anywhere in non-test `src/` | **Wire** into `dispatch_media` defaults (`src/main.blood:146`) |
| `DesignSystem.components_dir` | `src/config/manifest.blood:271,282` | Only read by unreachable `load_slot_overrides` (`src/design/theme_loader.blood:198`) | **Wire** via `resolve_site_theme` in `compile_site` |
| `Frontmatter.template` | `src/content/frontmatter.blood:341` | Parsed, never read during rendering (`src/build/seo_files.blood`) | **Wire** or **Delete** from allowed frontmatter keys |
| `RobotsConfig.extra_rules` | `src/build/web_hygiene.blood:33` | Rendered at `src/build/seo_files.blood:68`, never populated from TOML | **Wire** TOML parsing or **Delete** field |
| `HeadersConfig.extra_headers` | `src/build/web_hygiene.blood:63` | Rendered at `src/build/web_hygiene.blood:203`, never populated from TOML | **Wire** TOML parsing or **Delete** field |
| `InitOptions.site_slugs` | `src/scaffold/init.blood:175` | Used in `resolve_site_slugs`, never exposed as a CLI flag in `parse_init_args` | **Wire** `--sites` flag or **Delete** struct field |

### 1.3 Unwired CLI commands, routes & flags

- **No `pulpcms release create|stage|deploy` commands:** `src/release/state.blood:385` only accepts `approve` or `reject`. Creation, staging previews, and deployment (`cloudflare.blood`, `github_pages.blood`) have zero CLI or MCP entry points. Verdict: **Wire**.
- **No `pulpcms media audit|run|handoff` commands:** `src/main.blood:146` only exposes `pulpcms media plan`; `audit_site_media` is only reachable via MCP tool `pulp_media_audit` (`src/mcp/tools.blood:337`). Verdict: **Wire** `media audit`.
- **Missing `--flag=value` support:** `parse_gate_args` (`src/main.blood:224`), `dispatch_verify_live` (`src/main.blood:365`), `dispatch_media` (`src/main.blood:146`), `run_build_command` (`src/build/compiler.blood:402`), `run_release_command` (`src/release/state.blood:385`), and `parse_serve_args` (`src/webui/server.blood`) reject or mishandle `--flag=value`, whereas `parse_global_args`, `parse_init_args`, and `parse_run_args` accept it. In `dispatch_verify_live`, `find_flag_value` recognises `--dist=<val>` / `--headers=<val>` while the forwarding loop only strips space-separated pairs, leaving `--dist=<val>` in `fwd`. Verdict: **Wire** shared flag helper.
- **Unwired MCP tool options:** `tool_build` (`src/mcp/tools.blood:228`) only handles relative paths and never invokes `guard_not_engine_repo`. `tool_media_audit` (`src/mcp/tools.blood:337`) defaults `assets_dir` to `"assets"`, while `tool_media_plan` (`src/mcp/tools.blood:298`) defaults to `"assets/generated"`. Verdict: **Wire** consistent defaults and engine-repo guard.
- **Web UI route gaps:** `src/webui/server.blood:214` exposes `/healthz`, `/api/scorecard`, `/`, `/ui`, `/preview/<slug>`, `/assets/<path>`, `POST /action/edit`, `POST /action/approve`, `POST /action/reject`. There is no rebuild endpoint after `/action/edit` saves Markdown, so Preview remains stale. `src/webui/views.blood:4-5` notes a future `ui.web` host adapter that is currently unbundled (`package.blood` has `deps: []`). Verdict: **Wire** rebuild trigger or display explicit stale-preview banner.

---

## 2. Bugs, Fail-Open Checks, `let _ =` Discards, Races & Leaks

### 2.1 Critical & High severity

| Sev | Location | Finding |
|---|---|---|
| **Critical** | `src/design/tokens.blood:34` + `src/gate/a11y_seo.blood:147` | Default `ColourTokens.accent_text` is `"#FF8FA3"` on `bg: "#ffffff"` (**2.16:1** contrast; **2.07:1** on `#f8fafc` — fails WCAG AA 4.5:1). It is used for `a`, `.pulp-eyebrow`, and `:focus-visible` outside `@media (prefers-color-scheme: light)` (`src/build/page_styles.blood:81` overrides to `#881337`, 8.95:1 on `#FAF7F2`). The gate misses this because `parse_css_custom_properties_into` overwrites `:root` entries with the **last** declaration in the stylesheet (the light-theme override), masking the failing default. |
| **Critical** | `src/build/page_styles.blood:307-357` | `layer RepoRootFs` claims in its doc comment to confine `lstat` via `stat`, yet does **not** explicitly override `lstat` (relying on `..` delegation to the outer `std.sys.Fs`). Call sites inside `provide { RepoRootFs(...) }` — `src/build/compiler.blood:44`, `src/content/site_graph.blood:62`, `src/gate/lighthouse_budget_part2.blood:184,191`, and `src/release/live_verify.blood:140` — must be tested explicitly to confirm relative `lstat` calls do not resolve against process cwd instead of `root`. |
| **Critical** | `src/webui/server.blood:259-261` | `load_server_state` calls `require_safe_ui_path(cfg.manifest_path)?`, which rejects all absolute paths. Because `src/main.blood:431` passes `with_default_config(cli.repo, cli.rest)`, `pulpcms --repo /abs/path serve` **always fails** with `UnsafePath` (unlike `build`, `gate`, and `verify-live`, which use `RepoRootFs`). |
| **Critical** | `src/webui/server.blood:341` | `run_serve_command` executes a single `std.sys.Net.recv_upto(fd, mut buf, MAX_BODY_BYTES + 16384)` call without looping until headers + `Content-Length` body are received. When HTTP headers and POST body arrive in separate TCP segments, `handle_edit_post` / `handle_decision_post` parse an empty body and fail CSRF. Oversized payloads are silently truncated instead of returning `413`. |
| **Critical** | `src/mcp/tools.blood:228` + `src/main.blood:433` | `pulpcms mcp` never calls `guard_not_engine_repo` (unlike `build`, `serve`, `release`, and `run`). Invoking MCP tool `pulp_build` inside the engine repository bypasses the engine-repo mutation guard. |
| **High** | `src/gate/lighthouse_budget.blood:262,288` | `evaluate_site_gates` writes `(!gates.a11y && !gates.seo || audit.passed) && lighthouse.passed && slop.passed`, but `finish_lighthouse` (`:262`) unconditionally requires `audit.passed`. Setting `gates.a11y = false` and `gates.seo = false` in `pulp.toml` therefore cannot disable those gates. |
| **High** | `src/build/compiler.blood:165` (call at `:219`) | `read_site_override(site_dir, "_headers")` only rejects NUL bytes (`text.byte(i) == 0`). A malformed site-supplied `_headers` file (e.g. missing CSP/COOP/CORP or containing CRLF-injected headers) is copied verbatim into `dist/_headers` during `compile_site` without running header validation. |
| **High** | `src/runner/single_shot.blood:343` | `execute_single_shot` passes absolute `full_out` directly to `pulpcms.gate.evaluate_site_gates` without `provide { pulpcms.build.RepoRootFs(full_out) }`. For `--repo /abs/path`, `scan_output_dir` fails `is_safe_rel_path(output_dir)` with `unsafe-path`. |
| **High** | `src/runner/single_shot.blood:367` | `execute_single_shot` serialises and writes `report_to_json(report)` **before** assigning `report.report_path = saved`. The JSON persisted on disk always records `"report_path": ""`. |
| **High** | `src/gate/a11y_seo_part2.blood:170` | **Fail-open** catch in `check_one_cross_fragment`: `try { page_ids.get(target_rel)?.contains(frag) } catch { _ => true }`. Any lookup error silently treats a fragment link as valid. |
| **High** | `src/webui/security.blood:306` | `parse_http_request` overwrites duplicate headers (`headers.insert(k, v)`), allowing last-`Host`-wins or duplicate `Content-Length` ambiguities, and does not reject `Transfer-Encoding: chunked` or verify `Content-Length == body.len()`. |
| **High** | `src/mcp/tools.blood:44-53` | All 10 MCP tool schemas declare `"additionalProperties": false`, yet zero handlers reject unexpected keys. `tool_specialist_evaluate` (`:369`) also omits `<= 100` validation on `pass_threshold`. |

### 2.2 Medium & Low severity

| Sev | Location | Finding |
|---|---|---|
| **Medium** | `src/build/compiler.blood:115`, `src/runner/single_shot.blood:242`, `src/scaffold/init.blood:406-426` | **TOCTOU symlink race:** `lstat` chain checks run separately before `make_dir_all` / `write_text` / `Fs.write`. Without `O_NOFOLLOW` open flags, an attacker with write access to a parent directory could swap a component between check and write. |
| **Medium** | `src/gate/lighthouse_budget_part2.blood:181,189` | `read_safe_text` catches all errors and returns `""`, masking symlink-swap or read failures as empty files instead of reporting `symlink-refused` / I/O errors. |
| **Medium** | `src/build/page_styles.blood:121` | `has_attr_ci` / `extract_attr_ci` perform substring searches inside the raw tag string, so `alt="foo width=1"` falsely suppresses injecting `width="..."`. |
| **Medium** | `src/build/hygiene_extract.blood:37,91` | `extract_hygiene_config` does not reject duplicate hygiene sections or duplicate keys (silently overwriting). `unquote_hygiene_val` accepts unescaped inner `"` in double-quoted strings and copies trailing `\` verbatim. |
| **Medium** | `src/build/hygiene_extract.blood:139` | `find_first_h1_open` does not skip HTML comments or `<pre><code>`, so literal `<h1>` inside code examples can have `<p class="pulp-eyebrow">` injected inside the code block. |
| **Medium** | `src/gate/a11y_seo.blood:330,342` | `for_each_tag_open` scans raw HTML without skipping comments, `<script>`, `<style>`, or `<pre><code>`, and splits on the first `>` even inside quoted attribute values (e.g. `alt="a > b"`). |
| **Medium** | `src/build/seo_files.blood:184` | `summary_for_node` slices `t[0..160]` at a raw byte boundary; splitting a multi-byte UTF-8 character triggers `catch { _ => t }` and returns the full untruncated string. |
| **Medium** | `src/build/seo_files.blood:264` | `render_feed_xml` emits ISO 8601 `fm.date` inside RSS 2.0 `<pubDate>` (RSS 2.0 expects RFC 822). |
| **Medium** | `src/build/fonts.blood:146` | `render_font_faces_css` interpolates `f.href` unescaped inside CSS `url("${f.href}")`; quotes or parentheses in a `.woff2` filename can break out of `url(...)`. |
| **Medium** | `src/design/tokens.blood:164,317,354` | `is_safe_css_value` does not block `url(`, `/*`, `*/`, or `\`. `apply_tokens_override` does not reject duplicate `[section]` headers. `apply_design_system_defaults` silently ignores unknown palette names and never updates `accent_text` for `indigo`/`slate`/`forest`/`warm`. |
| **Medium** | `src/webui/server.blood:121,168,330` | `handle_edit_post` does not restrict `rel_path` to `.md` files. `state.comments` (`:168`) is in-memory only (lost on restart). `run_serve_command` (`:330`) binds IPv4 `127.0.0.1` for `--host localhost`, which can miss IPv6-only loopback clients. |
| **Medium** | `src/webui/security.blood:159` | `require_same_origin` compares `"http://${h}:${port}"`; if `state.host` is unbracketed `::1`, it constructs the invalid origin `http://::1:<port>`. |
| **Medium** | `src/webui/views_scorecards.blood:161,167,191` | `render_slop_hotspot_panel` displays site-wide `report.avg_score` / `report.peak_score` alongside page-level `page_report.hotspots.len()`. Line `:191` unconditionally prepends `/assets/` to `a.path`, producing `/assets/assets/...` if a manifest stores `assets/...` paths. |
| **Medium** | `src/specialists/packs_part2.blood:351,315` | `score_visual_qa` checks `!low.contains("javascript:")` over raw text, causing false positives in docs that mention `"javascript:"`. `score_marketing` (`:315`) forces `cta_ok = false` whenever `!is_html`, so Markdown drafts can never pass `cta`. |
| **Medium** | `src/design/components.blood:74,382` | `interpolate_escaped` HTML-escapes `{{var}}` values but does not validate URI schemes when substituted into `href="{{url}}"`. Line `:382` emits `data-autoplay="reduced-motion-safe"` instead of `autoplay` when `p.autoplay` is set (intentional safety or quirk — clarify in docs). |
| **Medium** | `src/content/site_graph.blood:115,210` | `validate_safe_target` strips `./` only once (`././foo` fails lookup). Content scan checks `ends_with(".md")` case-sensitively (skips `.MD`). |
| **Medium** | `src/content/markdown.blood:115` | `try_render_ref` pushes `ContentRef` before checking `is_safe_href(dest)` (safe in HTML output since `safe_dest` is blanked, but `javascript:` fails downstream as `MissingTarget` instead of `UnsafePath`). |
| **Low** | `src/gate/a11y_seo_part2.blood:357` | `has_button_class` uses substring `cls.contains("pulp-btn")`, matching e.g. `not-pulp-btn`. |
| **Low** | `src/gate/lighthouse_budget.blood:259` | `.Performance` findings inside `audit` hit `_ => ()` and are not deducted from score. |
| **Low** | `src/gate/lighthouse_budget_part2.blood:303` | `missing_vp` uses literal `contains("name=\"viewport\"")`, missing single quotes or extra whitespace. |
| **Low** | `src/gate/sloptotal.blood:165` | `is_common_abbrev` checks `w == "e.g" || w == "i.e"`, unreachable because `is_word_byte` excludes `.`. |
| **Low** | `src/gate/sloptotal_part2.blood:6,14,36,79,288` | Hardcoded internal/project-specific leak tokens (`"pure-blood"`, `"0 overrides"`, `"maps p0"`, `"cloudflare dashboard"`) sit inside the standalone open-source gate. `has_allowed_img_ext` (`:288`) omits `.gif`/`.ico` accepted by `is_image_ext` (`src/gate/lighthouse_budget.blood:227`). |
| **Low** | `src/gate/workspace_gate.blood:163,302` | `hub-missing-site-link` always blames `${hub_id}/index.html` even though all hub pages are scanned. `audit_workspace_docs` repeats `hub_hero.jpg` reuse checks alongside single-site checks. |
| **Low** | `src/mcp/server.blood:146,157,218` | `method.starts_with("notifications/")` silently drops messages even when an `id` is present; non-object `params` on `prompts/get` and `resources/read` fail indirectly inside `opt_str`. |
| **Low** | `src/build/asset_manifest.blood:68-69` | `build_combined_stylesheet` computes SHA-256 of the stylesheet twice (`sha256_hex` then `sha8_hex` which calls `sha256_hex` again). |
| **Low** | `src/build/web_hygiene.blood:244-256,362,375` | `has_icon` is assigned `true` on every branch (dead flag). `apply_manifest_kv` / `apply_feed_kv` omit `require_single_line` (mitigated by JSON/XML escaping). |
| **Low** | `src/design/tokens.blood:405` | `tokens_to_css` emits `--bds-*` aliases alongside `--pulp-*` (legacy internal prefix; confirm whether intentional). |
| **Low** | `src/telemetry/telltale.blood:11,328` | Comments still reference Blood `0.0.26` instead of `0.0.28`. |

### 2.3 Notable `let _ =` discards

Out of **58** `let _ =` occurrences in non-test `src/`, most are benign (`Set.insert`, `Map.insert`, `ensure_no_symlink` returning `bool`, best-effort `Stdio.write_out`). The **4 substantive discards** to address are:

| Location | Expression | Risk / Action |
|---|---|---|
| `src/gate/lighthouse_budget_part2.blood:333` | `let _ = selected` | Parameter `selected` in `evaluate_workspace_site_gates` is accepted and ignored. |
| `src/telemetry/telltale.blood:344` | `let _ = try { std.sys.Net.recv(fd, mut rx)? } catch { ... => 0u64 }` | Ignores server HTTP response status (e.g. `4xx`/`5xx` still returns `true` / `.Sent`). |
| `src/webui/server.blood:341,345` | `let _ = try { std.sys.Net.recv_upto(...) }` / `send(...)` | Drops read/write errors silently; partial reads break POST parsing (see §2.1). |
| `src/main.blood:306` | `let _ = push_json_findings(mut out, ws.findings, second)` | Safe (last array), though checking/returning `bool` consistently avoids future bugs when adding another section. |

Other benign discards include `src/scaffold/init.blood:76` (`parts.pop()`), `src/build/compiler.blood:58,66,395`, `src/content/site_graph.blood:71,80`, `src/media/cutaway_video.blood:298`, `src/media/manifest.blood:234,269`, `src/runner/single_shot.blood:245`, and `src/release/live_verify.blood:326`.

---

## 3. Dead & Duplicate Helpers

### 3.1 Redundant / dead code

- `src/build/page_styles.blood:250` — `enhance_img_tags` (superseded by `enhance_img_tags_with_dims` at `:222`).
- `src/specialists/packs_part2.blood:122` — `score_content` recomputes `find_draft_leaks(...)` already collected in `leaks`.
- `src/specialists/packs_part2.blood:400` — `if total > 100 { total = 100 }` (unreachable; criterion weights sum to 100).
- `src/build/web_hygiene.blood:244-256` — `has_icon` always `true`.
- `src/gate/sloptotal.blood:165` — `"e.g"` / `"i.e"` branches unreachable.
- `src/design/tokens.blood:349` — `parse_tokens_toml` (1-line wrapper around `apply_tokens_override`).
- `src/release/state.blood:136` — `serialise_bytes_checked` (uncalled outside tests).

### 3.2 Duplicate helpers across modules

| Helper group | Duplicate locations | Consolidation target |
|---|---|---|
| `sha256_hex` / `hex_nibble` | `src/build/asset_manifest.blood:23,28` and `src/media/manifest.blood:112,115` | Single shared helper (e.g. `pulpcms.media.sha256_hex` or shared utility) |
| `ensure_no_symlink` / `check_no_symlink` / `reject_symlink_chain` | `src/build/compiler.blood:42,57`, `src/content/site_graph.blood:70`, `src/design/theme_loader.blood:40`, `src/media/manifest.blood:169,185`, `src/runner/single_shot.blood:200`, `src/webui/security.blood:79` | Reuse `pulpcms.media.ensure_no_symlink_chain` with thin typed error mappers |
| `parent_dir` / `parent_dir_of` | `src/main.blood:87`, `src/content/site_graph.blood:31`, `src/media/manifest.blood:152`, `src/telemetry/telltale.blood:176` | Use `std.path.parent` or one shared helper (stop importing `pulpcms.telemetry.parent_dir` in `src/runner/single_shot.blood:246`) |
| `join_path` | `src/content/site_graph.blood:24`, `src/runner/single_shot.blood:90`, `src/scaffold/init.blood:62` (plus `join_media_path`, `join_rel_path`, `join_gate_path`) | Reuse `std.path.join` / one shared POSIX join helper |
| `strip_comment` / `strip_toml_comment` | `src/config/manifest.blood:145`, `src/content/frontmatter.blood:97`, `src/build/hygiene_extract.blood:3`, `src/design/tokens.blood:186` | One byte-slice TOML comment stripper |
| `trim_bytes` / `is_ws` | `src/config/manifest.blood:104,166` and `src/content/frontmatter.blood:53,57` | Shared ASCII whitespace helper |
| `normalise_base_url` | `src/build/seo_files.blood:4` (`pub`) and `src/gate/workspace_gate.blood:47` (`priv`) | Export/reuse one implementation |
| `days_in_month` | `src/content/frontmatter.blood:210` and `src/gate/lighthouse_budget.blood:70` | Shared calendar helper |
| `is_ascii_alnum` | `src/build/fonts.blood:17` and `src/content/markdown_ids.blood:17` | Shared ASCII char helper |
| `map_media_err` | `src/release/state.blood:169` and `src/webui/security.blood:70` | Expected local error-type adaptation (keep minimal) |
| `safe_uri` vs `is_safe_href` | `src/design/components.blood:111` vs `src/content/markdown.blood` | Delegate `safe_uri` to `pulpcms.content.is_safe_href` |
| `parse_inline_list` | `src/content/frontmatter.blood:175` and `src/design/theme_loader.blood:85` | Note: `theme_loader` version does not strip quotes; unify carefully |

---

## 4. Optional `[telltale, sightline]` Integration Audit

### 4.1 Sightline

- **Zero references** to `sightline` (or `SIGHTLINE_*`) exist anywhere in non-test `src/**/*.blood`.
- No flag, config section, env var, socket path, or dependency exists in `package.blood` (`deps: []`).
- **Status:** Absent (zero hard dependency, zero runtime cost). If Sightline integration is added later, follow the same opt-in, `0700`-parent UDS, silent-no-op pattern below.

### 4.2 Telltale (`src/telemetry/telltale.blood`, `src/config/manifest.blood:39,383`)

| Control | Current state in `src/` | Finding |
|---|---|---|
| Zero hard dep when unset | `package.blood` has `deps: []`. `compile_site` does **not** call `emit_build_telemetry_live`. | **Pass (Staged / unwired)** |
| Opt-in env/flag gating | `resolve_socket_path` (`src/telemetry/telltale.blood:199`) requires `cfg.enabled == true` (from `[telemetry].enabled`). When enabled with empty `socket_path`, it checks `TELLTALE_UDS` (`:17`) and then falls back to `$XDG_RUNTIME_DIR/telltale.sock` (`:210`). | **Pass** for config opt-in; **Note:** no CLI flag (`--telemetry`) or env-only opt-in exists yet, and `$XDG_RUNTIME_DIR` fallback fires silently if `[telemetry].enabled = true` without explicit `socket_path`. |
| Path safety & `0700` UDS fail-closed | `is_safe_socket_path` (`:162`) enforces non-empty, `<= 104` bytes, no trailing `/`, no NUL/CR/LF/`\`, no `..`. `validate_parent_dir_stat` (`:221`) rejects symlinks, non-dirs, `mode == 0u16`, and any mode != `0700`. `validate_socket_stat` (`:232`) rejects symlinks and requires `S_IFSOCK` (fails closed on `mode == 0u16`). | **Partial gap:** `check_socket_ready_with` (`:250`) validates **only the immediate parent directory**, not intermediate ancestor components (e.g. a symlinked directory above a `0700` dir). Also `stat_via_fs` (`:240`) maps `Denied`/`NotPermitted` to `.ParentNotPrivate` even when statting the leaf socket. |
| Transport & non-blocking I/O | `send_uds_request` (`:331`) uses blocking `std.sys.Unix.connect`, then switches to non-blocking via `std.sys.Net.set_nonblocking(fd, true)` and closes via `defer std.sys.Net.close_quiet(move fd)`. | **Bugs:** (1) Partial `send_from` encountering `EAGAIN`/`WouldBlock` returns `false` immediately with no bounded retry. (2) `recv` result is discarded (`:344`), so HTTP `4xx`/`5xx` responses still report `.Sent`. (3) Comments cite Blood `0.0.26` (`:11,:328`); update to `0.0.28`. |
| Unintended namespace coupling | `src/runner/single_shot.blood:246` imports `pulpcms.telemetry.parent_dir(full)` solely for path splitting. | **Clean up:** move `parent_dir` out of `pulpcms.telemetry` so non-telemetry modules do not depend on it. |

---

## 5. Wave 2B Task Breakdown (`<=4` Files, Zero Overlap)

Every task below owns a strictly disjoint file set (`<=4` files each; 31 files total, zero overlap):

1. **W2B-1 — Design tokens, contrast default & theme loader** (3 files):
   `src/design/tokens.blood`, `src/design/theme_loader.blood`, `src/design/components.blood`
   - Fix default `accent_text` (`#FF8FA3` -> WCAG AA `>= 4.5:1`), update `accent_text` across palette presets, reject duplicate `[section]` headers, tighten `is_safe_css_value`, validate URIs in `interpolate_escaped`, clarify `data-autoplay`, decide Wire vs Delete for unused component renderers.
2. **W2B-2 — Build compiler, `RepoRootFs` & hygiene parser** (4 files):
   `src/build/compiler.blood`, `src/build/page_styles.blood`, `src/build/hygiene_extract.blood`, `src/build/web_hygiene.blood`
   - Validate site `_headers` override fail-closed, audit/override `RepoRootFs` `lstat` dispatch, fix `has_attr_ci` quoted-value false matches, reject duplicate hygiene sections/keys & tighten `unquote_hygiene_val`, skip comments/`<pre>` in `find_first_h1_open`, delete dead `enhance_img_tags` and `has_icon`.
3. **W2B-3 — SEO files, fonts & asset manifest** (3 files):
   `src/build/seo_files.blood`, `src/build/fonts.blood`, `src/build/asset_manifest.blood`
   - Fix UTF-8-safe truncation in `summary_for_node`, escape CSS `url(...)` in `render_font_faces_css`, avoid double SHA-256 in `build_combined_stylesheet`, align RSS `<pubDate>` format.
4. **W2B-4 — Gate contrast masking & fail-open fixes** (4 files):
   `src/gate/a11y_seo.blood`, `src/gate/a11y_seo_part2.blood`, `src/gate/lighthouse_budget.blood`, `src/gate/lighthouse_budget_part2.blood`
   - Scope CSS custom property resolution so `@media (prefers-color-scheme: light)` does not mask `:root` contrast failures, fix fail-open `catch { _ => true }` in `check_one_cross_fragment`, fix `gates.a11y`/`gates.seo` bypass in `finish_lighthouse`, tighten `missing_vp` / `has_button_class` / `read_safe_text`, skip comments/`<pre>`/`<script>` in `for_each_tag_open`, consume or remove `selected`.
5. **W2B-5 — SlopTotal & specialist rubric fixes** (3 files):
   `src/gate/sloptotal.blood`, `src/gate/sloptotal_part2.blood`, `src/specialists/packs_part2.blood`
   - Fix unreachable `"e.g"`/`"i.e"` in `is_common_abbrev`, align `has_allowed_img_ext` with `is_image_ext`, replace raw `"javascript:"` substring check in `score_visual_qa` with URI-attribute check, fix Markdown `cta` check in `score_marketing`, drop duplicate `find_draft_leaks` and unreachable `> 100` clamp, evaluate configurability of repo-specific leak tokens.
6. **W2B-6 — Web UI HTTP framing, host handling & preview parity** (3 files):
   `src/webui/security.blood`, `src/webui/server.blood`, `src/webui/views_scorecards.blood`
   - Support absolute `--config` via `RepoRootFs`, loop `recv_upto` to read full `Content-Length` body and reject duplicate `Host`/`Content-Length`/`Transfer-Encoding`, fix IPv6 `require_same_origin` brackets and `localhost` bind, restrict `handle_edit_post` to `.md`, fix `render_slop_hotspot_panel` site-vs-page metrics and `/assets/assets/` double-prefix guard.
7. **W2B-7 — CLI dispatch & single-shot runner** (2 files):
   `src/main.blood`, `src/runner/single_shot.blood`
   - Standardise `--flag=value` parsing across `dispatch_verify_live` and `parse_gate_args`, fix `execute_single_shot` writing `"report_path": ""` to disk, wrap absolute `full_out` in `provide { RepoRootFs(full_out) }`, remove `pulpcms.telemetry.parent_dir` dependency.
8. **W2B-8 — MCP engine-repo guard & schema validation** (2 files):
   `src/mcp/server.blood`, `src/mcp/tools.blood`
   - Enforce `guard_not_engine_repo` in `tool_build`, enforce `"additionalProperties": false`, range-check `pass_threshold`, align `tool_media_plan`/`tool_media_audit` `assets_dir` defaults, handle `notifications/*` with `id` per JSON-RPC 2.0.
9. **W2B-9 — Optional telemetry & staged release/media hardening** (4 files):
   `src/telemetry/telltale.blood`, `src/release/cloudflare.blood`, `src/release/state.blood`, `src/media/providers.blood`
   - Update `0.0.26` comments to `0.0.28`, check ancestor dirs for symlinks in `check_socket_ready_with`, fix `stat_via_fs` socket error mapping, handle partial send & inspect HTTP status in `send_uds_request`, drop unused `serialise_bytes_checked` (follow-on task after W2B-2 can wire `emit_build_telemetry_live` into `compiler.blood`).
10. **W2B-10 — Cutaway decision & content graph clean-up** (3 files):
    `src/media/cutaway_video.blood`, `src/media/manifest.blood`, `src/content/site_graph.blood`
    - Fix repeated `././` stripping in `validate_safe_target`, decide case-sensitivity of `.md`, execute Wire-vs-Delete decision for `cutaway_video.blood`, remove or document unused `site_graph` accessors.
