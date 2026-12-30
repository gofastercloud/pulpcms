# Contributing to PulpCMS

Thank you for contributing to PulpCMS (`bordersquirrel_pulpcms`). Please follow the guidelines below so changes stay small, safe, hermetic, and easy to review.

## Repository Boundary Rule

**Zero site content or example workspaces belong in this repository.**

PulpCMS strictly follows a two-repo model:

- This repository contains only the `pulpcms` engine, tests, governance configuration (`bandage.toml`), and public documentation.
- User sites, themes, generated media, `pulp.toml` files, and deploy workflows live in separate content repositories created with `pulpcms init` (for example `pulp-bordersquirrel`).

When testing end-to-end manually, always scaffold into a temporary directory outside this checkout (such as `/tmp/pulp-smoke`).

## Prerequisites

- **Blood `0.0.28`** toolchain
- **Git**
- Optional: `bandage` (for mechanical governance audits against `bandage.toml`)

## Local Verification

Before opening or updating a pull request, ensure both checks pass:

```sh
blood check && blood test
```

If you run parallel worktrees or want an isolated test database:

```sh
BLOOD_DB=/tmp/bt-pulpcms blood test
```

If `bandage` is installed in your environment:

```sh
bandage audit
```

`bandage.toml` enforces:

- `unused-variant = "error"`
- `duplicate-function = "error"`
- `new-access = "error"`
- `complexity.max = 25`

## Code & Documentation Conventions

- **Australian English:** Use Australian spelling in prose, comments, and docs (e.g. `colour`, `serialised`, `normalise`, `sanitise`, `analyse`, `recognised`, `behaviour`, `artefact`, `defence`, `catalogue`, `licence` as a noun). Preserve exact API, TOML, JSON, and CLI identifiers verbatim.
- **File size:** Keep every file `<= 420` non-blank LOC. Split cohesive modules cleanly rather than growing monoliths.
- **Blood `0.0.28` syntax:** Local `let` bindings are mutable by default (never write `let mut`).
- **Honest control labelling:** Clearly distinguish **Shipped (wired)** CLI/runtime controls from **Staged (unwired)** library helpers in documentation.
- **Zero external coupling:** PulpCMS is standalone MIT open source. Never introduce dependencies on private repositories or external orchestrators.
- **Zero package dependencies:** Keep `deps: []` in `package.blood`.

## Hermetic Testing Contract

- Unit test files sit alongside the module they test (`*_tests.blood`) and contain zero `pub` items.
- Run tests strictly on Blood's in-memory fakes (`MemFs`, `Process.Test`, `Env.Test`).
- Zero live network calls, zero host-side shell mutations, and zero wall-clock sleeps or elapsed-duration assertions in unit tests.
- Add focused regression tests for every bug fix, parser edge case, and security guard.

## Security Checklist for Pull Requests

Confirm every applicable item before requesting review:

- [ ] All HTML text, HTML attributes, JSON-LD values, XML values, and TOML strings are escaped for their exact output context.
- [ ] File paths validate `is_safe_rel_path` (or `is_safe_repo_path` / `RepoRootFs` for absolute CLI roots) and refuse symlinks via `lstat` prefix checks.
- [ ] Header and directive values reject CR, LF, and NUL bytes.
- [ ] External binaries are invoked via argv vectors only—never shell strings.
- [ ] Invalid config, frontmatter, missing assets, malformed payloads, and missing/empty `_headers` fail closed with structured errors.
- [ ] Zero secret-like literals or persisted credentials appear in code, tests, docs, or emitted artefacts.
- [ ] Optional `telltale.sock` telemetry remains disabled by default and silently no-ops if absent or if its parent directory is not mode `0700`.

## Pull Request Workflow

1. Create a focused branch covering a single cohesive change.
2. Keep diffs small and avoid unrelated formatting churn.
3. Update [README.md](README.md), [QUICKSTART.md](QUICKSTART.md), [ARCHITECTURE.md](ARCHITECTURE.md), [SECURITY.md](SECURITY.md), or [SPEC.md](SPEC.md) whenever CLI flags, config keys, MCP tools, or security invariants change.
4. Run `blood check && blood test` and paste the passing summary in your PR description.

## Licence

By contributing to PulpCMS, you agree that your contributions will be licensed under the [MIT License](LICENSE).
