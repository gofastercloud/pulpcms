# Security Policy

PulpCMS treats all repository manifests, Markdown frontmatter, media metadata, HTTP requests, MCP payloads, and external tool outputs as untrusted input and fails closed on validation errors.

## Supported Versions

| Version | Supported |
|---|---|
| `0.1.x` | Yes |

## Threat Model & Defences

### 1. Path Traversal & Symlink Attacks

- Content, asset, output, design-system, release-state, report, and manifest paths reject absolute paths (except where explicitly permitted, such as `--repo` or `telemetry.socket_path`), backslashes, null bytes, and `..` traversal segments.
- Before reading or writing, PulpCMS walks path prefixes and leaf entries using `lstat` and refuses symlinks (`SymlinkRefused`).
- `guard_not_engine_repo` walks ancestor directories inspecting `package.blood` for `bordersquirrel_pulpcms` to prevent accidental mutation of the engine repository by `init`, `build`, `serve`, `release`, or `run`.

### 2. Markup, Attribute, JSON-LD, XML & Header Injection

- **HTML:** Text and attribute rendering escapes `&`, `<`, `>`, `"`, and `'`. Custom component slot templates escape every `{{key}}` variable substitution.
- **JSON-LD:** `escape_json_ld` escapes `<`, `>`, `&`, quotes, and Unicode line separators so untrusted content cannot break out of `<script type="application/ld+json">`.
- **XML:** `sitemap.xml` and `feed.xml` escape XML metacharacters.
- **TOML:** `assets/manifest.toml` escapes quotes, backslashes, and control characters when serialising strings.
- **HTTP/directive lines:** `robots.txt`, `_headers`, and `.well-known/security.txt` reject CR, LF, and NUL bytes in every configured value (`require_single_line`).

### 3. Fail-Closed Configuration & Asset Validation

- `pulp.toml` rejects syntax errors, unknown sections, unknown keys, duplicate keys, duplicate site IDs (including declaring both `[site]` and `[sites.main]`), and invalid URLs or percentages.
- Frontmatter requires valid `title`, `slug`, ISO 8601 `date`, and `status`, rejecting unknown or duplicate fields and unsafe `og_image` paths.
- Image and Cutaway video assets must be non-empty and match expected container magic bytes (PNG/JPEG/WebP/AVIF/SVG for images; MP4 `ftyp` excluding `avif`/`avis`, WebM EBML header, or `WEBVTT` for video/captions) before content-addressed registration.
- Media URLs in Cutaway specs accept only safe relative paths or `https://` URLs with no control bytes.

### 4. Local Operator Web UI Hardening (`pulpcms serve`)

`pulpcms serve` is designed strictly for local loopback operator use:

- **Loopback-only binding:** Refuses any host other than `127.0.0.1`, `localhost`, `::1`, or `[::1]`.
- **DNS-rebinding & cross-origin defence:** Requires `Host` to match the bound loopback host and port; validates any present `Origin` header matches the local server origin.
- **CSRF protection:** Generates a 128-bit hexadecimal session token from `std.sys.Random` and verifies POST actions (`/action/edit`, `/action/approve`, `/action/reject`) using constant-time comparison (`constant_time_eq`).
- **Strict HTTP security headers:** Sends `Content-Security-Policy` with `script-src 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, and `frame-ancestors 'none'` (`'self'` on `/preview/*`); `X-Frame-Options: DENY` (`SAMEORIGIN` on `/preview/*`); `X-Content-Type-Options: nosniff`; `Referrer-Policy: no-referrer`; `Cache-Control: no-store`; and restrictive `Permissions-Policy`.
- **Input & MIME bounds:** Caps request bodies at `262144` bytes (256 KiB), release comments at `2048` bytes (rejecting ASCII control bytes), and serves `/assets/*` strictly via an explicit extension-to-MIME allow-list.

### 5. MCP Server Hardening (`pulpcms mcp`)

- Caps line-delimited JSON-RPC requests and tool argument payloads at `1048576` bytes (1 MiB).
- Rejects non-object tool arguments, malformed JSON, trailing bytes after the root value, invalid UTF-8, and unknown methods/tools.
- File-reading and build tools (`pulp_status`, `pulp_design_resolve`, `pulp_build`, `pulp_gate`, `pulp_media_plan`, `pulp_media_audit`, `pulp_specialist_evaluate`) enforce safe relative paths and symlink-chain refusal.

### 6. Subprocess & Credential Hygiene

- External tools (`cutaway build`, `wrangler`) are constructed exclusively with argv vectors—never interpolated into shell strings. Executable tokens reject spaces, slashes, backslashes, `..`, and shell metacharacters.
- Provider and deploy credentials (`FAL_KEY`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) are read from environment variables only; PulpCMS never persists secrets in `pulp.toml`, release records, or emitted artefacts.
- Release state changes refuse invalid lifecycle transitions and enforce the same quality gates in both `approval` and `yolo` modes.

### 7. Optional Local Telemetry (`telltale.sock`)

- Disabled by default (`[telemetry].enabled = false`).
- Rejects paths longer than `104` bytes, traversal segments, backslashes, and control bytes.
- Requires the parent directory to be a real directory (not a symlink) with exact POSIX permissions `0700`, and the target entry to carry `S_IFSOCK` (not a symlink).
- Only emits four unsigned-integer build metrics (`pulpcms_build_ms`, `pulpcms_pages_total`, `pulpcms_slop_peak`, `pulpcms_gate_pass`) via `POST /v1/ingest` and silently no-ops on any failure.

### 8. Default Emitted Site Headers & Disclosure File

Compiled sites emit conservative defaults in `_headers` (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `X-Frame-Options: DENY`, and immutable caching for `/assets/*`) alongside an RFC 9116 `.well-known/security.txt`.

## Known Limitations

- **Blocking Unix socket connect:** In Blood `0.0.26`, `std.sys.Unix.connect` does not accept an `O_NONBLOCK` connect flag. PulpCMS switches the socket to non-blocking mode immediately after connect for send, best-effort receive, and close.
- **Operator Web UI scope:** `pulpcms serve` provides no user accounts, TLS termination, or remote authentication and must never be exposed beyond the local loopback interface.
- **Inline `<style>` on generated static pages:** Emitted static HTML pages embed resolved CSS custom properties in `<style>`, so the default static `_headers` CSP allows `style-src 'self' 'unsafe-inline'` while keeping `script-src 'self'` and `object-src 'none'`.

## Reporting a Vulnerability

Please **do not** open a public issue for suspected security vulnerabilities.

Instead, report the issue privately to the repository maintainers via the contact channel listed on the project repository security tab (or the security contact configured in your organisation's deployment). Include:

- Affected PulpCMS version or commit SHA
- Minimal reproduction steps or failing input
- Expected vs actual behaviour and potential impact
- Any suggested remediation (optional)

We aim to acknowledge reports promptly, validate and triage severity, and coordinate a fix before public disclosure.
