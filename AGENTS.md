# AGENTS.md — PulpCMS (`bordersquirrel_pulpcms`)

- **Toolchain:** Blood `0.0.28` (`blood check && blood test` must pass before returning; use `BLOOD_DB=/tmp/bt-<id>` when isolating parallel runs).
- **Package / Binary:** `Package { name: "bordersquirrel_pulpcms", version: "0.1.0", toolchain: "0.0.28", entry: "pulpcms.main", caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Stdio], deps: [] }`, compiled binary `pulpcms`.
- **Language & Style:** Australian spelling in prose, comments, and docs (preserve exact code/CLI/config identifiers). Keep every file `<=420` non-blank LOC.
- **Standalone open source:** PulpCMS is standalone MIT open source with optional, currently **Staged (unwired)** `telltale.sock` telemetry (`POST /v1/ingest`, silent no-op if absent or parent dir is not `0700`). Never reference private repos or internal orchestrators.
- **Blood `0.0.28` conventions:** Local `let` bindings are mutable by default (no `let mut`). `std.sys.Unix.connect` is blocking (no `O_NONBLOCK` connect flag); set non-blocking on send/recv/close (`src/telemetry/telltale.blood` comments still cite `0.0.26` for the same limitation).
- **Hermetic tests:** All unit tests run deterministically on `MemFs` / `Process.Test` / `Env.Test` with zero live network access, host-side shell mutations, or wall-clock sleeps/timing assertions.
- **Security floor:** Escape all HTML attributes and JSON-LD string values (prevent `</script>` breakout), refuse symlinks/`..` traversal in content and asset paths, enforce `RepoRootFs` for absolute manifest/output roots, and fail closed on invalid frontmatter, `_headers`, or missing assets.
- **Docs honesty:** Label security and autonomy controls explicitly as **Shipped (wired)** vs **Staged (unwired)** based on live `src/` call sites. Keep `package.blood` free of external deps (`deps: []`).
