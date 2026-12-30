# SDR-0001: Loopback Operator UI, MCP Frame Bounds & Direct-Argv Subprocesses

- **Status:** Accepted
- **Date:** 2026-12-30

## Security Decision
- Restrict `pulpcms serve` to loopback with 128-bit `std.sys.Random` CSRF tokens, `script-src 'none'`, and explicit extension-to-MIME allow-lists.
- Bound `pulpcms mcp` frames to 1 MiB and enforce symlink-chain refusal on every file-reading or build tool.
- Invoke external tools (`cutaway`, `wrangler`) strictly via argv vectors without shell interpolation; keep credentials environment-only.

## Residual Risk
- Local operator UI provides no remote authentication or TLS; never bind or proxy it to untrusted networks.
