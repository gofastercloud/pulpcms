# Security Policy

PulpCMS treats all repository manifests, Markdown frontmatter, media metadata, HTTP requests, MCP payloads, live HTTP responses, and external tool outputs as untrusted input and fails closed on validation errors.

## Supported Versions

| Version | Supported |
|---|---|
| `0.1.x` | Yes |

## Control Status Summary

| Control | Status | Scope |
|---|---|---|
| Path traversal & `lstat` symlink-chain refusal | **Shipped (wired)** | Content, build, design, release, Web UI, MCP, `media plan`, `verify-live`, `run` |
| `RepoRootFs` path-confining layer | **Shipped (wired)** | Absolute paths in `build`, `gate`, and `verify-live` |
| `guard_not_engine_repo` mutation refusal | **Shipped (wired)** | `init`, `build`, `serve`, `release`, `run` (not yet invoked on `mcp`) |
| Context-aware escaping (HTML/JSON-LD/XML/TOML) & CRLF/NUL rejection | **Shipped (wired)** | All compiled outputs and hygiene files |
| Strict static site CSP (`style-src 'self'`) & COOP/CORP `same-origin` | **Shipped (wired)** | Default `_headers` paired with external hashed `assets/pulp.<sha8>.css` |
| Fail-closed `pulp.toml`, frontmatter & workspace gates | **Shipped (wired)** | `build`, `gate`, `serve`, `mcp`, `run` |
| `pulpcms verify-live` header parity & beacon hygiene | **Shipped (wired)** | Direct-argv `curl`; fails closed on missing/empty/symlinked `_headers` |
| Loopback Operator Web UI hardening (`pulpcms serve`) | **Shipped (wired)** | Loopback bind, `Host`/`Origin`, 128-bit `Random` CSRF, `script-src 'none'`, 256 KiB cap |
| Consolidated MCP server hardening (`pulpcms mcp`) | **Shipped (wired)** | 1 MiB line/arg cap, strict JSON object checks, symlink refusal on file tools |
| Release approval/rejection transition & identifier guards | **Shipped (wired)** | `pulpcms release approve\|reject` |
| Autonomous YOLO/quality-floor deploy orchestration | **Staged (unwired)** | `src/release/state.blood` helpers tested; not wired to a CLI deployer |
| Cloudflare & GitHub Pages live payload deployers | **Staged (unwired)** | `src/release/cloudflare.blood`, `github_pages.blood` payload/writer helpers |
| Cutaway video argv runner & container sniffing | **Staged (unwired)** | `src/media/cutaway_video.blood`; not called by `build` or `media` CLI |
| Image provider execution (`fal_ai`, MCP handoffs) | **Staged (unwired)** | `src/media/providers.blood`; `media plan` emits a plan only |
| Optional `telltale.sock` telemetry (`0700` + `S_IFSOCK`) | **Staged (unwired)** | `src/telemetry/telltale.blood`; not called by `build` or any CLI path yet |

## Threat Model & Defences

See also [THREAT_MODEL.md](THREAT_MODEL.md) and [docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md](docs/sdr/0001-loopback-operator-ui-and-mcp-boundary.md).

### 1. Path Traversal & Symlink Attacks — Shipped (wired)

- Content, asset, output, design-system, release-state, report, and manifest paths reject absolute paths (except where explicitly permitted and confined, such as `--repo`, `--config`, `--dist`/`--headers` via `RepoRootFs`, or staged `telemetry.socket_path`), backslashes, null bytes, and `..` traversal segments.
- Before reading or writing, PulpCMS walks path prefixes and leaf entries using `lstat` and refuses symlinks (`SymlinkRefused`).
- `guard_not_engine_repo` walks ancestor directories inspecting `package.blood` for `bordersquirrel_pulpcms` to prevent accidental mutation of the engine repository by `init`, `build`, `serve`, `release`, or `run`.

### 2. Markup, Attribute, JSON-LD, XML & Header Injection — Shipped (wired)

- **HTML:** Text and attribute rendering escapes `&`, `<`, `>`, `"`, and `'`. Custom component slot templates escape every `{{key}}` variable substitution. Sibling `custom.css` rejects `</style`.
- **JSON-LD:** `escape_json_ld` escapes `<`, `>`, `&`, quotes, and Unicode line separators so untrusted content cannot break out of `<script type="application/ld+json">`.
- **XML:** `sitemap.xml` and `feed.xml` escape XML metacharacters.
- **TOML:** `assets/manifest.toml` (staged Cutaway module) escapes quotes, backslashes, and control characters when serialising strings.
- **HTTP/directive lines:** `robots.txt`, `_headers`, and `.well-known/security.txt` reject CR, LF, and NUL bytes in every configured value (`require_single_line`).

### 3. Fail-Closed Configuration, Asset & Live Verification

- **Shipped (wired):** `pulp.toml` rejects syntax errors, unknown sections, unknown keys, duplicate keys, duplicate site IDs (including declaring both `[site]` and `[sites.main]`), and invalid URLs or percentages.
- **Shipped (wired):** Frontmatter requires valid `title`, `slug`, ISO 8601 `date`, and `status`, rejecting unknown or duplicate fields and unsafe `og_image` paths.
- **Shipped (wired):** `pulpcms verify-live` reads local `_headers` fail-closed (refuses missing, empty, non-regular, or symlinked files) and fails if `Content-Security-Policy`, `Cross-Origin-Opener-Policy`, or `Cross-Origin-Resource-Policy` are missing, unsafe, or mismatched, or if live CSP contains `'unsafe-inline'`, `'unsafe-eval'`, or banned analytics beacons.
- **Staged (unwired):** Cutaway video asset sniffing (MP4 `ftyp` excluding `avif`/`avis`, WebM EBML header, `WEBVTT` captions) and image provider byte ingestion enforce non-empty magic-byte checks before registration.

### 4. Local Operator Web UI Hardening (`pulpcms serve`) — Shipped (wired)

`pulpcms serve` is designed strictly for local loopback operator use:

- **Loopback-only binding:** Refuses any host other than `127.0.0.1`, `localhost`, `::1`, or `[::1]`.
- **DNS-rebinding & cross-origin defence:** Requires `Host` to match the bound loopback host and port; validates any present `Origin` header matches the local server origin.
- **CSRF protection:** Generates a 128-bit hexadecimal session token from `std.sys.Random` and verifies POST actions (`/action/edit`, `/action/approve`, `/action/reject`) using constant-time comparison (`constant_time_eq`).
- **Strict HTTP security headers:** Sends `Content-Security-Policy` with `script-src 'none'`, `style-src 'self' 'unsafe-inline'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, and `frame-ancestors 'none'` (`'self'` on `/preview/*`); `X-Frame-Options: DENY` (`SAMEORIGIN` on `/preview/*`); `X-Content-Type-Options: nosniff`; `Referrer-Policy: no-referrer`; `Cache-Control: no-store`; and restrictive `Permissions-Policy`.
- **Input & MIME bounds:** Caps request bodies at `262144` bytes (256 KiB), release comments at `2048` bytes (rejecting ASCII control bytes), and serves `/assets/*` strictly via an explicit extension-to-MIME allow-list.

### 5. MCP Server Hardening (`pulpcms mcp`) — Shipped (wired)

- Caps line-delimited JSON-RPC requests and tool argument payloads at `1048576` bytes (1 MiB).
- Rejects non-object tool arguments, malformed JSON, trailing bytes after the root value, invalid UTF-8, and unknown methods/tools.
- File-reading and build tools (`pulp_status`, `pulp_design_resolve`, `pulp_build`, `pulp_gate`, `pulp_media_plan`, `pulp_media_audit`, `pulp_specialist_evaluate`) enforce safe relative paths and symlink-chain refusal.
- **Gap:** `pulpcms mcp` does not currently call `guard_not_engine_repo`; launch MCP clients only with content repositories.

### 6. Subprocess & Credential Hygiene

- External tools are invoked exclusively via argv vectors—never shell strings:
  - `curl` in `pulpcms verify-live` (**Shipped (wired)**): rejects empty, `>128`, leading `-`, `..`, control bytes, spaces, `\`, `;`, `|`, `&`, `$`, `` ` ``, `'`, `"` (note: `/` is currently permitted).
  - `wrangler` in `src/release/cloudflare.blood` (**Staged (unwired)**): rejects the same token set except quotes (`'`/`"`) and permits `/`; passes only a fixed allow-list of env vars plus Cloudflare credentials.
  - `cutaway build` in `src/media/cutaway_video.blood` (**Staged (unwired)**): stricter `is_safe_bin_token` also rejects `/` and control/whitespace bytes.
- Provider and deploy credentials (`FAL_KEY`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) are read from environment variables only; PulpCMS never persists secrets in `pulp.toml`, release records, or emitted artefacts.
- Release state changes refuse invalid lifecycle transitions and enforce the same quality floor across `approval` and `yolo` helpers.

### 7. Optional Local Telemetry (`telltale.sock`) — Staged (unwired)

- Disabled by default (`[telemetry].enabled = false`) and not yet invoked by `pulpcms build`.
- Rejects paths longer than `104` bytes, traversal segments, backslashes, and control bytes.
- Requires the parent directory to be a real directory (not a symlink) with exact POSIX permissions `0700`, and the target entry to carry `S_IFSOCK` (not a symlink).
- Only emits four unsigned-integer build metrics (`pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, `pulpcms_gate_pass`) via `POST /v1/ingest` and silently no-ops on any failure.

### 8. Default Emitted Site Headers & Disclosure File — Shipped (wired)

Compiled sites emit external hashed CSS (`assets/pulp.<sha8>.css`) and conservative defaults in `_headers`:

- `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' https: data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'; upgrade-insecure-requests`
- `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, `X-Frame-Options: DENY`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, and immutable caching for `/assets/*`
- RFC 9116 `.well-known/security.txt`

## Known Limitations

- **Blocking Unix socket connect:** Under Blood `0.0.28`, `std.sys.Unix.connect` still does not accept an `O_NONBLOCK` connect flag (`src/telemetry/telltale.blood` comments still reference `0.0.26`). PulpCMS switches the socket to non-blocking mode immediately after connect for send, best-effort receive, and close.
- **Operator Web UI scope:** `pulpcms serve` provides no user accounts, TLS termination, or remote authentication and must never be exposed beyond the local loopback interface. It still permits `style-src 'self' 'unsafe-inline'` for its own operator shell while keeping `script-src 'none'`.
- **MCP engine-repo guard gap:** `pulpcms mcp` does not run `guard_not_engine_repo` before `pulp_build`.
- **Binary path allowance in `wrangler`/`curl` validators:** `is_safe_bin_name` (`cloudflare.blood`) and `is_safe_curl_bin` (`live_verify.blood`) allow `/` in custom executable paths so callers can pass absolute binary paths; `is_safe_bin_token` (`cutaway_video.blood`) forbids `/`.
- **Out-of-scope doc note:** `THREAT_MODEL.md` still mentions `style-src 'self' 'unsafe-inline'` for generated static pages; live `src/build/web_hygiene.blood` now emits strict `style-src 'self'`.

## Reporting a Vulnerability

Please **do not** open a public issue for suspected security vulnerabilities.

Instead, report the issue privately to the repository maintainers via the contact channel listed on the project repository security tab (or the security contact configured in your organisation's deployment). Include:

- Affected PulpCMS version or commit SHA
- Minimal reproduction steps or failing input
- Expected vs actual behaviour and potential impact
- Any suggested remediation (optional)

We aim to acknowledge reports promptly, validate and triage severity, and coordinate a fix before public disclosure.
