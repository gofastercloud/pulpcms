# PulpCMS Performance, First-Party Replacement & LOC Reduction Plan

Read-only audit of all **42 non-test `src/**/*.blood` files** (Blood `0.0.28`, `#43475fb3`, `package.blood` with `deps: []`). Zero `.blood` files were modified. All prose uses Australian English; code, CLI, and config identifiers stay verbatim.

> **Constraint note:** `AGENTS.md` keeps `package.blood` at `deps: []`. Sections 3 and 5 explicitly separate **zero-dependency `std.*` + refactor** gains (`deps: []` preserved) from **optional first-party `pkg/*` replacements** (requiring an explicit policy decision to relax `deps: []`).

---

## 1. Baselines: Exact LOC, `blood bench`, `blood profile --alloc`, `--static` & `blood lint`

### 1.1 Exact `src/` LOC (non-test vs test)

| Module dir | Files | Total lines | Non-blank LOC | Code LOC (excl. `//`) | Share of non-blank |
|---|---:|---:|---:|---:|---:|
| `src/gate/` | 7 | 2,667 | 2,470 | 2,391 | 17.7% |
| `src/build/` | 7 | 2,268 | 2,114 | 2,018 | 15.2% |
| `src/release/` | 4 | 1,490 | 1,393 | 1,318 | 10.0% |
| `src/media/` | 4 | 1,431 | 1,307 | 1,220 | 9.4% |
| `src/content/` | 4 | 1,348 | 1,242 | 1,212 | 8.9% |
| `src/webui/` | 4 | 1,185 | 1,109 | 1,054 | 8.0% |
| `src/design/` | 3 | 1,161 | 1,063 | 985 | 7.6% |
| `src/mcp/` | 2 | 728 | 674 | 657 | 4.8% |
| `src/specialists/` | 2 | 676 | 630 | 612 | 4.5% |
| `src/main.blood` | 1 | 445 | 420 | 417 | 3.0% |
| `src/config/` | 1 | 451 | 412 | 396 | 3.0% |
| `src/scaffold/` | 1 | 450 | 408 | 392 | 2.9% |
| `src/runner/` | 1 | 403 | 370 | 355 | 2.7% |
| `src/telemetry/` | 1 | 365 | 335 | 289 | 2.4% |
| **Non-test `src/` total** | **42** | **15,068** | **13,947** | **13,321** | **100.0%** |
| Test files (`*_tests.blood`) | 16 | 5,017 | 4,413 | 4,371 | — |
| **All `src/`** | **58** | **20,085** | **18,360** | **17,692** | — |

Verification baseline: `BLOOD_DB=/tmp/bt-pulpcms-28 blood test` passed **106/106** (0 failed, 0 skipped, 0 refused).

### 1.2 `blood bench` baseline

`BLOOD_DB=/tmp/bt-pulpcms-28 blood bench` exited `1`:

```text
bench: no benchmark functions found (expected `bench_*` with signature `fn <name>(mut b: std.perf.Bencher) -> u64`)
```

Zero `bench_*` harnesses exist yet. Wave 3B adds a dedicated benchmark suite (Section 2.3) so regressions are gated via `blood bench --save base` / `--compare base`.

### 1.3 `blood profile` baselines (25-page synthetic site, `--opt 2`, Apple Silicon)

Fixture: `pulpcms init /tmp/pulpcms-prof-site` + 24 Markdown posts (frontmatter, headings, lists, links, blockquote, fenced code, table, repeated sentences, filler phrase). Built once with `blood build pulpcms.main -o /tmp/pulpcms-prof-bin --opt 2` (`1.4 MiB` text, `1.6 MiB` stripped), then profiled via `--bin /tmp/pulpcms-prof-bin` (median of 6 runs + 1 warmup; note host load was `29.0–30.8/10`, so prefer **insns / allocs / bytes** over wall ms).

| Command | Insns | Cycles | IPC | Regime | Wall (med) | RSS | Allocs | Bytes (B/alloc) | Buf copies | Live at exit | Peak heap |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|
| `pulpcms build` | 153.99M | 80.52M | 1.91 | `MIXED` | 428.95 ms | 3.2 MiB | 6.3K | 1.7 MiB (274.1 B) | 0 | 0 B | 244.7 KiB |
| `pulpcms gate` | 102.44M | 29.39M | 3.49 | `COMPUTE_BOUND` | 15.94 ms | 3.4 MiB | **36.2K** | **9.2 MiB (266.3 B)** | **29** | 0 B | 271.7 KiB |

**Key signal:** `pulpcms gate` churns **9.2 MiB across 36.2K allocations** — **34× its own peak live heap (`271.7 KiB`)** — on just 25 small pages.

Top `blood profile --alloc` runtime sites — **`pulpcms build`**:

| Bytes | Count | Elem | Site |
|---:|---:|---:|---|
| 327.5 KiB | 189× | 1 B | `std.Vec.push_str` (`std/bytes.blood:3145`) |
| 282.6 KiB | 405× | 1 B | `std.bytes.Bytes.with_capacity` (`std/bytes.blood:46`) |
| 274.1 KiB | 319× | 1 B | `std.buf.reserve` (`std/vec.blood:42`) |
| 138.6 KiB | 1,662× | 1 B | `std.Show_for_str` (`std/core.blood:47`) |
| 134.4 KiB | 1,057× | 1 B | `std.push_byte_slow` (`std/bytes.blood:878`) |
| 77.2 KiB | 399× | 1 B | `std.bytes.to_str` (`std/bytes.blood:2321`) |
| 69.7 KiB | 266× | 1 B | `std.bytes_reserve_slow` (`std/bytes.blood:910`) |
| 49.8 KiB | 49× | 1 B | `std.ascii_case_str` (`std/text/case.blood:495`) |
| 34.6 KiB | 97× | 24 B | `pulpcms.content.split_lines` (`src/content/markdown.blood:217`) |
| 27.5 KiB | 271× | 24 B | `std.split_single_byte` (`std/text/split.blood:71`) |
| 21.8 KiB | 4× | 368 B | `pulpcms.content.build_site_graph` (`src/content/site_graph.blood:219`) |

Top `blood profile --alloc` runtime sites — **`pulpcms gate`**:

| Bytes | Count | Elem | Site |
|---:|---:|---:|---|
| **3.2 MiB** | **2,852×** | 1 B | `std.ascii_case_str` (`std/text/case.blood:495`) — **34.8% of total bytes** |
| **1.3 MiB** | **7,212×** | 1 B | `std.bytes.to_str` (`std/bytes.blood:2321`) — **14.1%** |
| **1.05 MiB** | **10,413×** | 1–24 B | `std.split_single_byte` (604.4 + 277.0 + 86.2 + 82.6 KiB) |
| 597.5 KiB | 3,750× | 1 B | `<std.rt>` |
| 585.3 KiB | 93× | 1 B | `std.bytes.Bytes.with_capacity` (`std/bytes.blood:46`) |
| 561.0 KiB | 713× | 24 B | `std.buf.reserve` (`std/vec.blood:42`) |
| **534.4 KiB** | **1,976×** | 24 B | `pulpcms.gate.tokenise_words` (`src/gate/sloptotal.blood:142`) |
| 230.2 KiB | 1,033× | 1 B | `std.text.trim` (`std/text.blood:623`) |
| 196.9 KiB | 394× | 1 B | `std.Vec.push_byte` (`std/bytes.blood:2968`) |
| **122.7 KiB** | **628×** | 32 B | `pulpcms.gate.draft_leak_lexicon` (`src/gate/sloptotal_part2.blood:6-7`) |
| **81.8 KiB** | **531×** | 24 B | `pulpcms.gate.for_each_tag_open` (`src/gate/a11y_seo.blood:344`) |
| 73.2 KiB | 8× | 72 B | `pulpcms.gate.analyse_slop` (`src/gate/sloptotal.blood:289`) |
| **41.7 KiB** | **314×** | 32 B | `pulpcms.gate.insider_leak_lexicon` (`src/gate/sloptotal_part2.blood:14`) |
| 106.0 KiB | 425 maps | 4 B | `std.map_init_first_index` + `std.reindex_index` |

Note: `blood profile pulpcms.main --alloc` (rebuild-instrumented mode) timed out past 60s under load `~30/10`; `--bin` completed in `4.4s` and gave full site attribution.

### 1.4 `blood profile --static --release` census (71/71 objects)

- **Code size:** 2,711 functions, `1.6 MiB`, `421,245` instructions, `26,202` calls, `59,290` branches.
- **Traps / locks:** `1,363` trap calls (`5.2%` of calls), `16` `brk #1`, `2,743` acquire/lock, `609` heuristic empty/static-buf calls (`188` guarded), `723` TLS/TLV.
- **Oversized functions (est. vs 128 KiB L1I):**
  - `pulpcms.webui.render_operator_page`: `43.4 KiB` (33.9% of L1I, `11,120` insns)
  - `pulpcms.build.layout_stylesheet`: **`30.3 KiB`** (23.7% of L1I, `7,753` insns) — runtime assembly of static CSS
  - `pulpcms.build.render_full_page_html_with_assets`: **`23.3 KiB`** (`5,952` insns, `16` traps, `2,672 B` frame, **`1,257` spills**)
  - `pulpcms.release.Json_for_ReleaseRecordDto`: `22.7 KiB` (`5,808` insns)
  - `pulpcms.gate.audit_workspace_docs`: `20.7 KiB` (`5,296` insns, `11` traps)
  - `pulpcms.config.parse_manifest_bytes`: `20.0 KiB` (`5,120` insns, `6` traps)
  - `pulpcms.webui.operator_stylesheet`: **`18.7 KiB`** (`4,793` insns) — runtime assembly of static CSS
  - `pulpcms.content.parse_frontmatter`: `9,536 B` (`1,152 B` frame, `176` spills, `19` traps)

### 1.5 `blood lint --dead` baseline

- **292 total findings** (**223 non-test**): `silent_catch` 116 (96 non-test), `empty_catch_swallow` 98 (63 non-test), `unwired_export` 51 (51 non-test), `needless_clone` 16 (2 non-test: `src/release/state.blood:406`, `src/webui/server.blood:165`), `swappable_str_params` 3 (`components.blood:380`, `a11y_seo.blood:188`, `lighthouse_budget_part2.blood:321`), `manual_for_else` 3 (`sloptotal_part2.blood:443`, `workspace_gate.blood:205`, `packs_part2.blood:169`), `bool_param_flag` 2 (`lighthouse_budget_part2.blood:272`, `state.blood:150`), `unmarked_copy` 1 (`markdown_ids.blood:4` `CtaSpan`), `large_copy_struct` 1 (`lighthouse_budget.blood:5` `BudgetConfig`, 80 B > 64 B), `clone_in_loop` 1 (`scaffold/init.blood:197`).
- **5 dead definitions (56 lines):** `deploy_cloudflare_live` (`src/release/cloudflare.blood:346`), plus 4 **Staged (unwired)** items in `src/telemetry/telltale.blood` (`MAX_RECV_BYTES:20`, `check_socket_ready:271`, `send_uds_request:326`, `emit_build_telemetry_live:348`).
- **200 test-only definitions (2,091 lines):** concentrated in `components.blood` (47), `cutaway_video.blood` (38), `telltale.blood` (32), `cloudflare.blood` (21), `providers.blood` (13), `theme_loader.blood` (12), `manifest.blood` (11), `state.blood` (10), `github_pages.blood` (6).

---

## 2. 10× Hot-Path Gains

### 2.1 `pulpcms gate` (target: `36.2K -> <=3.5K` allocs, `9.2 MiB -> <=0.9 MiB`, `102M -> <=20M` insns)

| Priority | Hot path & evidence | Fix | Expected gain |
|---|---|---|---|
| **P0** | **`ascii_case_str` called 138 sites / 2,852× (`3.2 MiB`, 34.8%)** — `audit_html_page` (`src/gate/a11y_seo.blood:421`) calls `for_each_tag_open` 9× per page; `get_tag_attr` (`:310`), `find_substr_ci` (`sloptotal.blood:80`), `extract_inline_styles`, `extract_script_blocks`, and `strip_html_to_text` each lowercase full HTML or attributes repeatedly. | Lowercase each page **once** into a reused `Bytes` buffer (or compare ASCII case-insensitively on `[u8]` with `(b \| 0x20)`). Eliminates `find_substr_ci` double-lowercasing. | **~3.0 MiB / ~2,600 allocs saved** |
| **P0** | **Per-sentence lexicon rebuilds (`164.4 KiB`, 314× each)** — `score_leak_signals` (`src/gate/sloptotal.blood:204-212`) calls `draft_leak_lexicon()` and `insider_leak_lexicon()` inside every sentence loop. | Hoist to `const` arrays (`[(&str, u64); N]` / `[str; N]`) or pass once into `analyse_slop`. | **100% eliminated (942 -> 0 allocs)** |
| **P0** | **Single-pass HTML tokeniser replacing 25 `for_each_tag_open` calls (`81.8 KiB`, 531×)** — `scan_output_dir` (`src/gate/lighthouse_budget_part2.blood:295-305`) scans HTML separately for `html`, `h1`, `img`, `a`, `meta`, `link`, IDs, `<style>`, `<script>`, viewport, DOM count, blocking scripts, and slop prose, while cloning full `html`/`css` into `html_docs`/`css_docs`. | Parse each HTML page **once** into a lightweight borrowed `PageTokens` view struct (tag offsets `[u8]` spans, IDs, prose slice). Move `html` once only if needed. | **~5–8× fewer HTML passes & clones** |
| **P0** | **Zero-alloc `tokenise_words` & `split_single_byte` (`1.58 MiB`, 12,389×)** — `tokenise_words` (`src/gate/sloptotal.blood:133`) copies every word via `from_utf8_slice`; `split_title_segments` (`a11y_seo_part2.blood:48`) chains 7 `std.text.replace` calls; `score_sentence` (`:228`) builds a `Set<str>` + trigram `str` per sentence. | Return `(u64, u64)` byte spans over `low: [u8]` instead of owned `str`; use `std.text.split_views` where text splitting is needed; reuse one `Set<Vec<u8>>` / `Bytes` buffer via `.clear()` across sentences. | **~1.4 MiB / ~11K allocs saved** |
| **P1** | **O(N·M) `find_substr` (`src/gate/sloptotal.blood:62`, 36 sites)** — calls `hay.byte(i+j)` per byte (re-checks inline vs heap storage per `blood guide perf`). | Bind `let hb: [u8] = hay` once or delegate directly to `std.text.find_from`. | **3–10× faster substring scans** |
| **P1** | **Byte-by-byte `push_byte` (`196.9 KiB`, 394×)** — `strip_html_to_text` (`sloptotal.blood:339`) and `strip_css_comments` (`a11y_seo.blood:36`) push 1 byte at a time instead of copying runs with `push_bytes(src[run_start..i])`. | Track `run_start` and flush contiguous slices via `out.push_bytes`; pre-size `Bytes.with_capacity(input.len())`. | **~5× fewer reserve/push_byte_slow calls** |

### 2.2 `pulpcms build` (target: `6.3K -> <=1.5K` allocs, `1.7 MiB -> <=0.5 MiB`, smaller binary)

| Priority | Hot path & evidence | Fix | Expected gain |
|---|---|---|---|
| **P0** | **Runtime stylesheet builders (`layout_stylesheet` `30.3 KiB` / `7,753` insns + `operator_stylesheet` `18.7 KiB` / `4,793` insns)** — `src/build/page_styles.blood:4-88` and `src/webui/views.blood:29` call `pulp_var(...)` + `out.push_line(...)` repeatedly for constant CSS. | Replace static CSS body with a `const LAYOUT_CSS: str` literal (zero runtime interpolation; token values come from `tokens_to_css`). | **~45 KiB binary shrunk; 0 build allocs** |
| **P0** | **Repeated `lstat` + `make_dir_all` per emitted file (`src/build/compiler.blood:57-88`)** — `reject_symlink_chain` re-stats `dist` and parent dirs for every page/asset/hygiene file (and still has a TOCTOU gap). | Cache verified symlink-free directory prefixes in a `Set<str>` per build pass (and move toward `openat`/`O_NOFOLLOW` when exposed); skip `make_dir_all` for known created dirs. | **~3–5× fewer FS syscalls on large sites** |
| **P1** | **`render_full_page_html_with_assets` (`23.3 KiB`, `2,672 B` frame, `1,257` spills, `16` traps)** — `src/build/seo_files.blood:365-415` builds `seo_head`, `json_ld`, `enhanced`, `body`, and page HTML as 5 separate buffers (`Show_for_str` = `1,662×` / `138.6 KiB`, `push_byte_slow` = `1,057×` / `134.4 KiB`). | Stream directly into one pre-sized `std.bytes.Bytes` (`with_capacity(node.html.len() + 2048)`) reused across pages with `.clear()`; use `push_bytes` runs in `escape_html_into`. | **Eliminates ~4 intermediate allocs/page & frame spills** |
| **P1** | **Double SHA-256 (`src/build/asset_manifest.blood:68-69`)** — `build_combined_stylesheet` calls `sha256_hex(css)` then `sha8_hex(css)` which hashes `css` a second time. | Slice `sha256[0..8]` directly from the first digest. | **2× faster stylesheet hashing** |
| **P1** | **`split_lines` (`34.6 KiB`, 97×, `src/content/markdown.blood:217`) & `try_render_ref` (`3.2 KiB`)** — allocates `Vec<str>` lines per Markdown doc and per-page `Bytes.new()` buffers. | Iterate `(line_lo, line_hi)` byte spans over `raw: [u8]`; reuse a single `Bytes` output buffer across blocks. | **~30+ KiB saved per 25 pages** |
| **P2** | **Static `build_site_graph` (`src/content/site_graph.blood:219`)** — repeated `content_dir` reads + `lstat` chain checks. | Pair with dir cache above; consider `std.tasks.par_map_dynamic` only once >200 pages (single-threaded is already faster at 25 pages). | **Linear scaling >200 pages** |

### 2.3 Benchmark & regression gate targets

Add `src/gate/gate_bench.blood` (or dedicated bench module excluded from builds) with pure `bench_*` functions taking `mut b: std.perf.Bencher -> u64` (no `needs`/`fails`, per `blood guide perf`):
`bench_slop_analyse`, `bench_html_audit_page`, `bench_markdown_render`, `bench_frontmatter_parse`, `bench_escape_html`. Gate Wave 3B PRs with `blood bench --save base` / `--compare base` and `blood profile --bin ... --alloc --compare base`.

---

## 3. First-Party `std.*` & `pkg/*` Replacements (`blood guide packages`)

### 3.1 Zero-dependency `std.*` replacements (preserves `package.blood` `deps: []`)

| Hand-rolled code in `src/` | Replace with | Files |
|---|---|---|
| `hex_nibble` loops + `bytes_to_hex` (manual nibble encoding) | `std.enc.hex_str(bs)` | `src/build/asset_manifest.blood:23-38`, `src/media/manifest.blood:112-122`, `src/webui/security.blood:132-136` |
| `str_to_bytes` byte-push loop | `std.bytes.of_str(text)` | `src/webui/security.blood:51-55` |
| 4× `parent_dir`/`parent_dir_of` + 6× `join_*path` | `std.path.{join, parent, normalize, extension_view_in}` | `src/main.blood:87`, `src/content/site_graph.blood:24,31`, `src/media/manifest.blood:152`, `src/telemetry/telltale.blood:176`, `src/runner/single_shot.blood:90`, `src/scaffold/init.blood:62` |
| Hand-rolled `find_substr` / `find_substr_ci` / allocating `std.text.split` | `std.text.{find_from, split_views, ascii_lower_str, eq_ignore_ascii_case}` | `src/gate/sloptotal.blood:62,80`, `src/gate/a11y_seo.blood:81,148`, `src/webui/security.blood:192` |
| Hand-rolled MIME / extension checks & magic-byte helpers | `std.mime.{sniff, from_extension, from_path}` | `src/media/manifest.blood:102`, `src/webui/server.blood` static asset handler |
| Hand-rolled `normalise_base_url`, URL scheme checks, `percent_encode_form` | `std.url.{Url, Builder}` | `src/build/seo_files.blood:4`, `src/gate/workspace_gate.blood:47`, `src/telemetry/telltale.blood:72` |
| 219 `push_json_*` manual JSON emitter calls across 14 files | `@derive(std.Json)` + `std.json.{encode, decode}` | `src/mcp/{server,tools}.blood`, `src/specialists/packs_part2.blood`, `src/release/{cloudflare,github_pages,live_verify}.blood`, `src/media/{planner,providers,cutaway_video}.blood`, `src/runner/single_shot.blood`, `src/main.blood`, `src/webui/server.blood` |
| Hand-rolled CLI flag parsers (inconsistent `--flag=value` handling) | `@derive(cli.Command)` (or one shared parser helper) | `src/main.blood`, `src/runner/single_shot.blood`, `src/scaffold/init.blood`, `src/webui/server.blood` |
| Duplicated `sha256_hex` wrapper | Single shared helper wrapping `std.crypto.sha256` | `src/build/asset_manifest.blood:28` + `src/media/manifest.blood:115` |

> **Crypto honesty (`blood guide packages`):** Blood's `std.crypto`, BLAKE3 in `std.hash`, and `tls` are documented as **early pre-alpha and unaudited**. Using `std.crypto.sha256` for deterministic **non-adversarial** content-addressed filenames (`pulp.<sha8>.css`) is acceptable; do **not** use `std.crypto` primitives for production TLS, password hashing, or cryptographic release signing.

### 3.2 Optional first-party `pkg/*` replacements (require relaxing `deps: []`)

| `pkg/*` (caps / maturity) | Replaces | Est. LOC delta | Security / trade-off note |
|---|---|---:|---|
| `toml` (pure) or `config` (`[Env, Fs]`) | `src/config/manifest.blood`, `src/build/hygiene_extract.blood`, `tokens.blood` TOML, cutaway TOML | `-450..-650` | Keeps comments; strict duplicate-key & escape handling (`config` keeps secrets out of errors). |
| `md` (pure) | `src/content/markdown.blood`, `markdown_ids.blood` | `-350..-450` | Wrap to preserve `{#anchor-id}` and `ContentRef` graph extraction. |
| `html` (early, pure) | `escape_html` + `decode_basic_entities` (`sloptotal.blood:299`) | `-40..-70` | Early maturity; verify entity table parity with tests before switching. |
| `jsonrpc` (early, pure) + `mcp` / `mcp.stdio` (early, pure / `[Stdio]`) | `src/mcp/server.blood` framing + JSON-RPC 2.0 dispatch | `-200..-300` | Fixes `notifications/*`-with-`id` edge case; early maturity. |
| `http` (`[Clock, Fs, Net, Process, Random, Scheduler]`) | `src/webui/security.blood` HTTP parser + `src/webui/server.blood` single-`recv_upto` loop | `-250..-350` | Fixes partial TCP POST framing, duplicate headers, `Transfer-Encoding: chunked`, and `413` handling. Requires adding `.Scheduler` cap. |
| `text.font` (early, pure) + `image` (pure) | `src/build/fonts.blood` filename heuristics + `asset_manifest.blood` PNG/JPEG sniffers | `-180..-260` | True OpenType metadata and safe image decoding; `image` is mature pure Blood. |
| `ui.web` (pure) | Future host adapter noted at `src/webui/views.blood:4-5` | `~0` (enables GUI) | **Staged (unwired)**; zero change unless Operator UI migrates to `ui.web.Surface<Msg>`. |
| `crypto.awslc` (early, `[ffi]`) | Evaluated for replacing unaudited `std.crypto` | `~0` | **Do not adopt yet:** requires native FFI (`allow_ffi`), breaking zero-dep portability. Revisit **only** if cryptographic release signing or Argon2 auth is added. |
| `tls.awslc` (early, `[Fs, Random, ffi]`) | Evaluated for outbound HTTPS | `~0` | **Do not adopt yet:** PulpCMS performs zero direct production TLS today (deploys shell out to `wrangler` or emit MCP handoffs). Revisit **only** if direct Fal.ai/Cloudflare HTTPS clients replace handoffs. |

---

## 4. Idiomatic Blood & Advanced Feature Audit (`blood guide effects|perf|style`)

| Feature | Current `src/` count | Status & concrete target in PulpCMS |
|---|---:|---|
| `std.mem.Arena` | **0** | Scope per-page transient allocations inside `compile_site`, `scan_output_dir`, and `analyse_slop` (watch rule 10: slices cannot escape the `provide { std.mem.Arena }` block). |
| `linear struct` + `defer`/`errdefer` | **0** linear, **2** live `defer` (`server.blood:336`, `telltale.blood:333`), **0** `errdefer` | Add `errdefer std.sys.Fs.remove(tmp)` for atomic write-then-rename in `compiler.blood`, `state.blood`, and `init.blood`. Consider `linear struct StagingFile` / `linear struct CtaSpan` (resolves `unmarked_copy` advice if move-only). |
| `needs`/`fails`/`layer` (`MemFs` tests) | **148** `needs`, **243** `fails`, **1** prod `layer` (`RepoRootFs`), **60** `MemFs` test hits | Add explicit `lstat` override + unit test in `RepoRootFs` (`page_styles.blood:308`). Add thin `TelemetrySink` / `DeployRunner` services so release and **Staged (unwired)** `telltale.sock` flows test hermetically. Replace **96 `silent_catch` + 63 `empty_catch_swallow`** warnings with explicit error variant matching or `?`. |
| `std.SecureMap` | **0** | Replace `Map<str, str>` for untrusted HTTP headers, query params, and form bodies in `src/webui/security.blood` (`parse_http_request`, `parse_form_urlencoded`) to resist hash-DoS (`SecureMap.new` `needs { std.sys.Random } fails { std.sys.IoError }`). |
| `std.crypto.Secret<T>` | **0** prod (3 test hits) | Wrap CSRF tokens (`src/webui/server.blood`), `CLOUDFLARE_API_TOKEN` (`src/release/cloudflare.blood:250`), and `FAL_KEY` (`src/media/providers.blood`) as `linear struct std.crypto.Secret<Vec<u8>>` so secrets cannot be accidentally printed (`Show`), cloned, or left unwiped. |
| `ensures{}` / `requires` | **0** | Add contracts on security/correctness boundaries: `score_sentence`/`score_pack` (`ensures { r => r <= 100 }`), `sha256_hex` (`ensures { r => r.len() == 64 }`), `escape_json_ld` (`ensures { r => !r.contains("</script") }`), and `constant_time_eq` / path validators. |
| `@budget(max_heap_allocs: 0)` | **0** | Place on private test wrappers (per `blood guide perf`, budgets disable inlining) covering zero-alloc kernels: `is_ws_byte`, `is_ascii_alnum`, `constant_time_eq`, `has_control_byte`, `is_safe_rel_path`, `find_substr` slice kernel, and pre-sized `escape_html_into`. |
| `@derive(std.Json)` | **3** (`state.blood:52`, `media/manifest.blood:52,55`) | Expand to replace **219 `push_json_*` calls across 14 files** (MCP tools/prompts/resources, specialist verdicts, release payloads, media planner/providers, single-shot report, CLI JSON output). |
| `let .Some` / `is` / `??` | **44** `let .Some`, **17** `is .`, **15** `??` vs **332** `try/catch` | Replace verbose `match opt { .Some(v) => ..., .None => ... }` and `try { m.get(k)?.clone() } catch { _ => "" }` with `m.get_view(k)`, `let .Some(v) = ... else`, `if x is .Some(v)`, and `??`; apply `for ... else` to the 3 `manual_for_else` lint sites. |
| Views & `.clear()` | **0** `view str`/`[u8]` params, **0** `split_views`, **2** `get_view`, **3** `.clear()` (all `mcp/server.blood`) | Change internal parsers/scanners to take `[u8]` / `view str` instead of owned `str`; reuse `Bytes`/`Vec` buffers with `.clear()` inside `subject_element_tag`, `split_font_tokens`, `analyse_slop`, and `render_full_page_html_with_assets`. |
| `blood lint` hygiene | **223** non-test findings | Fix all 10 non-catch/non-unwired advice/warning items: drop `Copy` on `BudgetConfig` (80 B `large_copy_struct`), add `@derive(Copy)` or `linear` on `CtaSpan`, group `swappable_str_params` (×3) and `bool_param_flag` (×2) into option structs, remove 2 non-test `needless_clone` + 14 test `needless_clone`, hoist `clone_in_loop` (`scaffold/init.blood:197`). |

**Control status honesty:** **Shipped (wired):** `RepoRootFs` confinement, symlink chain checks (TOCTOU caveat noted), HTML/JSON-LD escaping, loopback CSRF/Host checks, `guard_not_engine_repo` (CLI only; missing in MCP). **Staged (unwired):** `telltale.sock` telemetry (`0700` parent check, blocking connect), `cloudflare.blood`, `github_pages.blood` deployers, `cutaway_video.blood`, `providers.blood`, `components.blood` renderers, and any `ui.web` / `crypto.awslc` / `tls.awslc` adoption.

---

## 5. `-25%..-40%` LOC Projection & Wave 3B Task Plan

### 5.1 Projected non-blank LOC reduction (base: `13,947` non-blank LOC)

| Lever | Scope | Est. LOC saved | Policy fit |
|---|---|---:|---|
| 1. Dead/unused removal & cutaway decision | Delete 5 dead defs (56 L), `enhance_img_tags`, `parse_tokens_toml`, `serialise_bytes_checked`, unused accessors; decide Wire vs Delete on `cutaway_video.blood` (377) + unused `components.blood` (415) | `-450..-750` | `deps: []` |
| 2. Consolidate duplicate helpers | Unify `sha256_hex`/`hex_nibble`, 6× symlink-chain checks, 4× `parent_dir`, 6× `join_*path`, 4× `strip_*comment`, 2× `trim_bytes`/`is_ws`, 2× `normalise_base_url`, 2× `days_in_month`, `safe_uri` | `-450..-620` | `deps: []` |
| 3. `@derive(std.Json)` across 14 files | Replace 219 `push_json_*` sites with typed DTOs + `std.json.{encode, decode}` | `-480..-680` | `deps: []` |
| 4. Single-pass gate HTML/CSS IR | Collapse 25 `for_each_tag_open` sites + duplicate lowercasing/scanning across `a11y_seo*`, `sloptotal*`, `lighthouse_budget*` | `-380..-520` | `deps: []` |
| 5. `const` stylesheets & shared CLI helper | `LAYOUT_CSS` + `OPERATOR_CSS` literals; shared flag parser; `std.enc.hex_str`/`std.bytes.of_str`/`std.path`/`std.url` | `-260..-360` | `deps: []` |
| 6. Idiomatic Blood clean-up | `?`/`??`/`let .Some`/`is`/`for ... else`/views + remove verbose `try/catch` boilerplate | `-340..-460` | `deps: []` |
| **Subtotal (`deps: []` preserved)** | **Levers 1–6** | **`-2,360..-3,390` (`-16.9%..-24.3%`)** | **`10,557..11,587` LOC** |
| 7. Optional 1P `pkg/*` adoption | `toml`/`config`, `md`, `html`, `jsonrpc`+`mcp`, `http`, `image`+`text.font` (if `deps: []` relaxed) | `-1,450..-2,100` | Requires policy decision |
| **Total (with optional `pkg/*`)** | **Levers 1–7** | **`-3,810..-5,490` (`-27.3%..-39.4%`)** | **`8,457..10,137` LOC** |

### 5.2 Wave 3B disjoint task breakdown (`<=4` files each, zero overlap)

Every task runs `BLOOD_DB=/tmp/bt-3b-<n> blood check && blood test && blood lint` before returning. Keep every file `<=420` non-blank LOC.

1. **W3B-1 — Single-pass gate HTML/CSS scanner & zero-alloc SlopTotal** (`src/gate/a11y_seo.blood`, `src/gate/a11y_seo_part2.blood`, `src/gate/sloptotal.blood`, `src/gate/sloptotal_part2.blood`):
   - Hoist `draft_leak_lexicon`/`insider_leak_lexicon` to `const`; replace `find_substr`/`find_substr_ci` with `[u8]` / `std.text.find_from`; introduce borrowed `PageTokens` single pass; reuse `Bytes` + `Set` with `.clear()`; fix `push_bytes` run-copying; fix `swappable_str_params` on `record_contrast_pair` and `manual_for_else` at `sloptotal_part2.blood:443`; add `ensures` on `score_sentence` (`<=100`).
2. **W3B-2 — Gate budget structs, `RepoRootFs` `lstat` & benchmarks** (`src/gate/lighthouse_budget.blood`, `src/gate/lighthouse_budget_part2.blood`, `src/gate/workspace_gate.blood`, `src/gate/gate_bench.blood`):
   - Drop `Copy` on `BudgetConfig` (80 B `large_copy_struct`); replace `scan_output_dir` 4 `bool` flags and `evaluate_workspace_site_gates` 4 `str` params with structs; fix `manual_for_else` at `workspace_gate.blood:205`; reuse `normalise_base_url`; add `bench_slop_analyse`, `bench_html_audit_page`, and `@budget(max_heap_allocs: 0)` test wrappers.
3. **W3B-3 — Const stylesheet, single SHA-256, `std.enc.hex_str` & dir cache** (`src/build/page_styles.blood`, `src/build/asset_manifest.blood`, `src/build/compiler.blood`, `src/build/seo_files.blood`):
   - Convert `layout_stylesheet` to `const`; eliminate double SHA-256; reuse `std.enc.hex_str`; add per-build verified-dir `Set<str>` + `errdefer remove(tmp)` atomic write; stream `render_full_page_html_with_assets` into one reused `Bytes` buffer; override + test `lstat` in `RepoRootFs`; delete dead `enhance_img_tags`.
4. **W3B-4 — Content zero-copy views & `CtaSpan` cleanup** (`src/content/markdown.blood`, `src/content/markdown_ids.blood`, `src/content/frontmatter.blood`, `src/content/site_graph.blood`):
   - Replace `split_lines` `Vec<str>` with `(lo, hi)` spans; mark `CtaSpan` `@derive(Copy)` (or `linear`); use `std.path.{join, parent}` and `view` params; share `trim_bytes`/`strip_comment`/`days_in_month`; remove dead `site_graph` accessors or document library API.
5. **W3B-5 — Shared `@derive(std.Json)` for MCP & specialists** (`src/mcp/server.blood`, `src/mcp/tools.blood`, `src/specialists/packs.blood`, `src/specialists/packs_part2.blood`):
   - Replace 74+ `push_json_*` calls with `@derive(std.Json)` DTOs; fix `manual_for_else` at `packs_part2.blood:169`; add `ensures` on `score_pack` (`<=100`); enforce `guard_not_engine_repo` in `tool_build`.
6. **W3B-6 — Web UI `SecureMap`, `Secret` CSRF, `const` CSS & `std.bytes.of_str`** (`src/webui/security.blood`, `src/webui/server.blood`, `src/webui/views.blood`, `src/webui/views_scorecards.blood`):
   - Replace `str_to_bytes` with `std.bytes.of_str`, `bytes_to_hex` with `std.enc.hex_str`; switch untrusted headers/query/form maps to `std.SecureMap`; wrap CSRF token in `std.crypto.Secret<Vec<u8>>`; convert `operator_stylesheet` to `const`; remove `needless_clone` at `server.blood:165`; fix `recv_upto` framing loop.
7. **W3B-7 — Release/media `Secret` credentials & `@derive(std.Json)`** (`src/release/state.blood`, `src/release/cloudflare.blood`, `src/media/providers.blood`, `src/media/manifest.blood`):
   - Wrap `CLOUDFLARE_API_TOKEN` and `FAL_KEY` in `std.crypto.Secret<Vec<u8>>`; replace `push_json_*` with `@derive(std.Json)`; reuse `std.enc.hex_str` and `std.mime.sniff`; delete `serialise_bytes_checked`, `deploy_cloudflare_live`, and `needless_clone` at `state.blood:406`; fix `bool_param_flag` on `push_json_bool`.
8. **W3B-8 — CLI/scaffold/telemetry hygiene & policy decision** (`src/main.blood`, `src/runner/single_shot.blood`, `src/scaffold/init.blood`, `src/telemetry/telltale.blood`):
   - Move `parent_dir` out of `pulpcms.telemetry` to `std.path.parent`; unify CLI `--flag=value` parsing (or evaluate `@derive(cli.Command)`); fix `clone_in_loop` at `scaffold/init.blood:197`; use `std.url.Builder` for `percent_encode_form`; decide Wire vs Delete for **Staged (unwired)** `telltale.sock` dead functions and record `deps: []` vs `pkg/*` policy decision (ADR) before adopting `toml`, `md`, `mcp`, `http`, or `image`.
