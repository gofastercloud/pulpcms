# PulpCMS Threat Model

## Assets
- External content repositories (frontmatter, Markdown, design systems, static assets, release state)
- Provider and deploy credentials in environment (`FAL_KEY`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`)
- Local operator workstation and loopback Web UI (`pulpcms serve`)

## Trust Boundaries
1. **External content repos** → `pulp.toml` / frontmatter / asset loaders (untrusted; fail-closed parsing, magic-byte checks, `lstat` symlink refusal).
2. **Operator browser** → `pulpcms serve` (loopback only, `Host`/`Origin`, 128-bit `Random` CSRF token, strict CSP `script-src 'none'`).
3. **MCP clients** → `pulpcms mcp` (1 MiB frame limit, strict JSON object validation, symlink refusal).
4. **Engine** → **Subprocess tools** (`cutaway`, `wrangler` direct-argv only; zero shell interpolation).
5. **Engine** → **Telltale UDS** (disabled by default; `0700` parent dir + `S_IFSOCK` verified via `lstat`).

## STRIDE Summary

| Threat | Surface | Mitigation |
| --- | --- | --- |
| Spoofing / CSRF | `pulpcms serve` | Loopback-only bind, `Host` + `Origin` checks, 128-bit `Random` CSRF token with constant-time compare. |
| Tampering / Injection | HTML, JSON-LD, XML, TOML, `_headers`, `robots.txt` | Context-specific escaping; CRLF/NUL rejection (`require_single_line`); magic-byte asset validation. |
| Repudiation | Releases & approvals | Structured release state transitions with identical quality gates in `approval` and `yolo` modes. |
| Information disclosure | Path traversal, secrets | Safe relative path validation, `lstat` symlink-chain refusal, env-only credentials never persisted to artefacts. |
| Denial of service | HTTP UI / MCP | 256 KiB HTTP body cap, 2 KiB comment cap, 1 MiB MCP frame cap. |
| Elevation of privilege | Subprocess tools, engine mutation | Direct-argv subprocesses with shell-metacharacter rejection; `guard_not_engine_repo` prevents mutating `bordersquirrel_pulpcms`. |

## Residual Risks
- `pulpcms serve` has no multi-user auth or TLS termination and must remain strictly loopback-only.
- Generated static pages keep `style-src 'self' 'unsafe-inline'` for embedded CSS custom properties while maintaining `script-src 'self'` and `object-src 'none'`.
