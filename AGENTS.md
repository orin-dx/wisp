# Wisp — Agent Instructions

Architecture, invariants, and task-runner workflows for agents (Claude, Codex, Cursor, Copilot) working in this repo.

## Commands

| Command | Does |
| :--- | :--- |
| `just ci` | Docs lint, fmt, locked tests, clippy, rustdoc, cargo-deny, Callisto changeset check. |
| `just docs-lint` | Check Markdown house style, fences, decision references, and stale names. |

`just --list` shows the individual recipes. Run `just ci` before claiming work is done and report any check you could not run.

## Architecture

| Crate | Responsibility |
| :--- | :--- |
| `wisp-model` | IDs, DTOs, provenance. Depends on nothing else here. |
| `wisp-schema` | Vendored, pinned JSON Schemas; validation. |
| `wisp-artifacts` | Canonical paths, atomic persist, hashing, local Git state. |
| `wisp-cli` | The `wisp` binary. JSON in, JSON out, no domain logic. |
| `wisp-fixtures` | Shared fixture data and test helpers. |

Full picture, crate status, and current gaps: [`ARCHITECTURE.md`](ARCHITECTURE.md). What belongs here and why: [`PRINCIPLES.md`](PRINCIPLES.md).

## Non-negotiables

1. **`unsafe_code = "forbid"`, `unwrap_used`/`expect_used` deny** — workspace lints, all crates. No exceptions in lib code.
2. **Atomic writes only.** Every canonical artifact write goes through a same-directory tempfile + rename. Never write a canonical target in place.
3. **The cache is never the authority.** Nothing in `.wisp/` may be the only copy of a fact — see `PRINCIPLES.md`.
4. **Implement only what the task and its acceptance criteria require.** A spec's `non_goals` are binding, not aspirational. If the work looks like it needs scope the spec excludes, stop and raise it — don't implement it and explain later. This bit us on WISP-001: `wisp-artifacts` shipped multi-artifact-type discovery and context assembly, explicitly excluded by that spec's non-goals. See `docs/spec/WISP-001/02-decisions.md`.
5. **Done is a command result.** Each criterion is proved by a test or check, and `just ci` exiting 0 is the gate. Say which checks ran and which did not. A spec or plan is a working note, not a gate.
6. **Claim only what you prove.** Don't list `covers_criteria` for work a later task actually does.
7. **Every crate ships a README, and every new crate lands with its own.** State what it does, what depends on it, and its current status (stub / in progress / shipping).
8. **No emoji in docs or code comments.** Keep it technical and scannable.
9. **Doc comments on every `pub` item.**

## How to work

One agent does the whole job and loads skills as it needs them. Plan briefly, then act, and end every task on a runnable check. Do not split by mindset (drafter, reviewer, verifier) or hand work between agents by default.

Use a separate agent only for these cases, and verify what it returns:

- **Independent review** where the author cannot check itself: schema, contract, or invariant changes, security-sensitive code, and tests the author also wrote. Use a fresh context, preferably a different model, and record the finding in the PR.
- **Parallel throwaway reads**, such as a broad search whose file dumps you do not need.
- **Permission isolation**, such as a read-only agent with a narrow tool list.

The reasoning is in `docs/04-decisions-and-open-questions.md` (D-035). This file is the one instruction file every harness reads: Claude Code through `CLAUDE.md`, Antigravity directly.

## Documentation map

| Document | Covers |
| :--- | :--- |
| [`README.md`](README.md) | Orientation |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) / [`PRINCIPLES.md`](PRINCIPLES.md) | Design and philosophy |
| [`docs/01-vision-and-boundaries.md`](docs/01-vision-and-boundaries.md) through [`docs/04-decisions-and-open-questions.md`](docs/04-decisions-and-open-questions.md) | The full product contract |
| [`docs/spec/WISP-001/`](docs/spec/WISP-001/00-overview.md) | Prose spec for the active implementation slice |
| Each `crates/*/README.md` | Per-crate detail |
