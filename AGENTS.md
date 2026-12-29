# AGENTS.md — PulpCMS (`bordersquirrel_pulpcms`)

- **Toolchain:** Blood `0.0.26` (`blood check && blood test` must pass before returning).
- **Package / Binary:** `Package { name: "bordersquirrel_pulpcms", version: "0.1.0", toolchain: "0.0.26", entry: "pulpcms.main" }`, compiled binary `pulpcms`.
- **Language & Style:** Australian spelling in prose, comments, and docs. Keep every file `<=420` non-blank LOC.
- **Zero Jugular coupling:** PulpCMS is standalone MIT open source with optional `telltale.sock` telemetry (`POST /v1/ingest`, silent no-op if absent/not `0700`). Never reference private repos or internal orchestrators.
- **Blood 0.0.26 conventions:** Local `let` bindings are mutable by default (no `let mut`). `std.sys.Unix.connect` is blocking (no `O_NONBLOCK` connect flag); set non-blocking on send/recv/close.
- **Hermetic tests:** All unit tests run deterministically on `MemFs` / `Process.Test` / `Env.Test` with zero live network or host-side shell mutations.
- **Security floor:** Escape all HTML attributes and JSON-LD string values (prevent `</script>` breakout), refuse symlinks/`..` traversal in content and asset paths, and fail closed on invalid frontmatter or missing assets.
