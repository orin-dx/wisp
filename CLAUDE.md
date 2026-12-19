# Wisp Codebase Guide for Claude

@AGENTS.md

Claude imports the shared agent guidelines above. The quick reference below is Claude-specific context.

## Quick reference

| Command | Does |
| :--- | :--- |
| `just ci` | Docs lint, fmt, locked tests, clippy, rustdoc, cargo-deny, Callisto changeset check. |
| `just docs-lint` | Markdown house-style check. |

For one crate use `cargo test -p <crate>`. Report any check you could not run.

## Top invariants

1. `unsafe_code = "forbid"`, `unwrap_used`/`expect_used` deny — no exceptions in lib code.
2. Canonical artifact writes are atomic (tempfile + rename), always.
3. Implement only what the task and its acceptance criteria require — a spec's `non_goals` are binding. Raise scope questions instead of quietly answering them in code.
4. Done is a command result: `just ci` exits 0 and each criterion has a test. One agent does the job; get an independent check only for contract, schema, invariant, or security changes.

See `AGENTS.md` for the full list.
