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
3. Implement only what the current gated plan's `covers_criteria` requires — a spec's `non_goals` are binding. Don't build ahead of the plan; raise scope questions instead of quietly answering them in code.
4. A spec or plan that governs the work is checked independently of its author before implementation, and the verdict is kept.

See `AGENTS.md` for the full list.
