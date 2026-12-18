<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/hero-dark.png">
    <img src="assets/brand/hero-light.png" alt="wisp, an Orin DX tool" width="360">
  </picture>
</p>

**Local-first project intelligence for coding agents and humans.**

*Makes a repository's durable project knowledge usable without relying on a conversation's context window.*

**Status:** documentation and repository setup are tracked; the local WISP-001 Rust slice is uncommitted and not published.

---

## What it does

Wisp joins four kinds of evidence into one bounded, cited answer:

| Evidence | Source |
| :--- | :--- |
| Canonical work artifacts | Git-tracked specifications, plans, architecture models, decisions |
| Repository state and history | Git worktree and commit evidence |
| Structural code evidence | [Monokl](../monokl/README.md) |
| Derived acceleration | an explicitly rebuildable local index and briefing cache |

Wisp is not an agent runtime, a replacement for Git, a code parser, or an opaque "AI memory" product. It is a library with a CLI first and an MCP server as a thin later surface. Its job is to answer evidence-backed project questions and prepare a small, relevant context package for a particular stage of work.

## Local implementation, not in this PR stack

The uncommitted WISP-001 slice covers portable `spec@1` JSON artifacts. These commands are not available from a fresh checkout of this PR stack. Its success and failure responses are one JSON object on standard output.

```text
wisp artifact validate <candidate.json|->
wisp artifact persist <candidate.json|-> --workspace <workspace>
wisp artifact get <SPEC-ID> --workspace <workspace>
wisp artifact status <SPEC-ID> --workspace <workspace>
```

- **`persist`** — validates before it writes, adds the canonical `spec_file_path`, and atomically writes only `docs/specs/<SPEC-ID>.json`. Reports a `sha256:` hash over the final file bytes and never commits Git changes.
- **`get`** — revalidates the stored JSON.
- **`status`** — reports `absent`, `uncommitted`, or `clean` without implying that a commit was made.
- **Errors** — JSON by default for harnesses and automation; `--format human` renders a structured `miette` diagnostic on standard error during interactive work.

Monokl integration, derived storage, vector search, Michi rendering, and MCP remain intentionally out of this first slice.

## The central rule

The cache is never the authority.

```text
Git-tracked artifacts + Git state + Monokl code evidence
                         │
                         ▼
               Wisp's rebuildable index/cache
                         │
                         ▼
             CLI / MCP evidence-backed response
```

- If `.wisp/` is deleted, Wisp must be able to reconstruct it from the workspace.
- If Wisp is absent, a harness must still be able to read the documented JSON artifacts directly and carry out the portable baseline workflow.

## Implemented pilot

[Implementation handoff MVP](docs/08-implementation-handoff-mvp.md) describes the read-only, artifact-only handoff: it checks one selected plan/spec chain and returns exact tasks, criteria, source digests, and gaps. It does not implement the broader context compiler, grant approval, or query Monokl. The controlled value evaluation is still pending, so no benefit is claimed.

## Available in the working tree

The CLI implements these commands; they are not a claim that the acceptance gates have passed:

```bash
cargo run -p wisp-cli -- artifact validate fixtures/spec-valid.json
cargo run -p wisp-cli -- artifact persist candidate.json --workspace .
cargo run -p wisp-cli -- artifact get WISP-001 --workspace .
cargo run -p wisp-cli -- artifact status WISP-001 --workspace .
cargo run -p wisp-cli -- brief implement --workspace . --plan docs/projects/WISP-004.json --batch B1
```

`persist` writes a canonical spec but does not commit it. The handoff command validates the selected plan/spec chain and returns a bounded JSON envelope. Each source is capped at 1 MiB. The Rust library exposes typed selection and error values; the CLI adapts failures to the stable JSON contract. It is read-only and cache-free: it does not run tests, choose batches, grant approval, or query Monokl. A calling agent may consume a successful packet as artifact context; normal code inspection and verification remain required.

The command is named `brief implement` in the CLI today, while the decision log reserves `brief implement` for the later code-aware briefing and names the pilot `wisp handoff implement`. Reconciling the two is open.

## Later briefing experience

```text
Claude / Codex / OpenCode / a human
              │
              ▼
      wisp brief implement --plan PLAN-014
              │
              ▼
  small, cited package: plan + spec + relevant invariants
  + affected symbols/tests + current Git delta + next actions
```

The full `wisp brief implement` flow above is a later M3 target with code evidence and budgeting; it is not the pilot command. It may eventually be exposed as an MCP tool such as `wisp_brief`. CLI JSON remains the portable contract; TOON/KV is presentation, not storage.

## Reading order

| # | Document | Covers |
| :--- | :--- | :--- |
| 1 | [Vision and boundaries](docs/01-vision-and-boundaries.md) | What Wisp is and is not |
| 2 | [Architecture and contracts](docs/02-architecture-and-contracts.md) | The full contract: crates, evidence model, persistence, MCP |
| 3 | [Delivery plan and acceptance gates](docs/03-delivery-plan.md) | Milestones 0–6 and what closes each |
| 4 | [Decision log and open questions](docs/04-decisions-and-open-questions.md) | Accepted D-001 through D-027; proposed D-028 through D-033 |
| 5 | [Ten-phase build sequence](docs/05-ten-phase-build-plan.md) | Codex's finer-grained ordering within the milestones above |
| 6 | [Research brief](docs/06-research-brief.md) | The prior art and papers behind D-009 through D-021 |
| 7 | [Build and release](docs/07-build-and-release.md) | How six separate repositories resolve, build, and publish in dependency order |
| 8 | [Implementation handoff MVP](docs/08-implementation-handoff-mvp.md) | Implemented artifact-only pilot, its failure cases, and the pending value gate |

| Also | Covers |
| :--- | :--- |
| [`docs/spec/wisp-contracts/01-contracts.md`](docs/spec/wisp-contracts/01-contracts.md) | `crates/wisp-contracts`, a workspace member published from this repository: every shared type, its wire form, and its stability policy (D-027) |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Crate status and current gaps |
| [`PRINCIPLES.md`](PRINCIPLES.md) | What belongs here |
| [`AGENTS.md`](AGENTS.md) | Commands and non-negotiables for agents |
| [`docs/spec/WISP-001/00-overview.md`](docs/spec/WISP-001/00-overview.md) | The active implementation unit |

## Related projects

| Project | Role | Boundary |
| :--- | :--- | :--- |
| **Monokl** | AST-aware code evidence: code search, symbols, definitions, references, precision metadata | Wisp must not duplicate its parser, AST cache, or code index |
| **Michi** | Token-efficient agent output: TOON, KV, hints, MCP result assembly, truncation | `git` + `rev` dependency during coordinated development (D-024). The pilot has no Michi dependency; D-029 proposes narrowing D-006's current publication gate, but does not change it yet. |
| **Callisto** | Precedents for capability-gated writes and outcome-based receipts | Its current Git access uses subprocesses; check API and license compatibility before code reuse |
| **Lumen** | Observes agent sessions, cache use, and retrieval loops | An evaluation/telemetry companion, never project truth |
| **Prism** | Evaluates whether Wisp context improves task success, correctness, latency, and cost across harnesses | The quality gate, not a source of project state |
| **Wisp Plugins** (`orin-dx/wisp-plugins`) | The agent ecosystem: source of the versioned artifact schemas Wisp validates and of its spec/plan review workflows | Schemas are vendored into Wisp at a pinned revision with a checksum, never read from a mutable sibling checkout (D-010) |

See [Architecture and contracts](docs/02-architecture-and-contracts.md) for the precise boundaries.

## License

`wisp-contracts` and `wisp-model` are `MIT`, so a third-party harness plugin can embed the interchange types with no further obligation. Every other crate is `FSL-1.1-MIT`, which converts to MIT two years after each release. Michi and Monokl are `FSL-1.1-MIT` as well, so the suite links without conflict. D-021 records why.
