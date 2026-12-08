# R-Crucible-01: core language plan

Status: plan only. This pull request does not change the crates, the falsifiers, the demos, or the MCP server. The checklist row stays open until Bino approves this text.

Base: GitHub head `6772fd15` on `claude/agent-native-buzz-arch-e8pte9`. There is no branch named `main`.

## What the row asks

Target core: Èṣù Rust, in the role of falsifier host and external judge.

The eco card (ECC main `453ee7b8`, built 2026-12-08) reads: Rust 91%, Python 5%, JavaScript 2%, WebAssembly 1%. Disposition: Keep. Judging rules stay external and untouchable.

Acceptance on the row: the plan follows the polyglot rules, and Bino approves it. Evidence: this document, plus that approval. Approval of the row as claimable is not approval of this text.

## The rules this plan follows

From the eco language map (same ECC snapshot, `docs/START-HERE.md` section 4):

- A repo's core is real code in the language of its niche. It is not a stub in front of a core written in another language.
- A move to the target language happens in stages. Each stage has a parity test.
- Èṣù is Rust. It owns the gate (dispatch, security, the decision of what may run). Another language must not bypass it.
- Ògún is Python. It may drive tools. It must not implement gates, signers, settlement, or Sui access.
- The human surface is TypeScript. It presents and receives. It does not decide.
- Àṣẹ is a Wasm sandbox target, not a source language and not an eighth power.
- Glue (shell, docs, config) may sit anywhere. Tests may use any language.

## Where the code sits today

Head `6772fd15`. Roles below are what the files do, not a wish.

| Path | Language | What it does today | Seat on the map | This plan |
| --- | --- | --- | --- | --- |
| `crates/crucible-core` | Rust | Nostr event types, ids, BIP-340 checks | Èṣù | stays; already the core |
| `crates/crucible-kernel` | Rust | Independence, calibration, `resolve`, `settle` | Èṣù, the external judge of attestations | stays |
| `crates/crucible-probe` | Rust | Runs a falsifier in `wasmi` with fuel and a fixed host ABI | Èṣù host for an Àṣẹ target | stays the only runner |
| `crates/crucible-cli` | Rust | `crucible`: one verb per call, JSON in, JSON out. `keygen`, `event.sign`, `probe.run`, `resolve` live here | Èṣù gate surface | stays the only implementation of those verbs |
| `examples/falsifiers/ci-green.wat` | Wasm text | Observational predicate: CI status is the literal `green` | external judging rule | untouched |
| `examples/falsifiers/budget-holds.wat` | Wasm text | Pure predicate over the claim's declared inputs | external judging rule | untouched |
| `examples/falsifiers/signal-outcome.wat` | Wasm text | Observational predicate: a trading signal hit or missed | external judging rule | untouched |
| `examples/demo.py` | Python | Six scenes. Every sign, probe, and verdict is a CLI call | Ògún client | stays a caller |
| `agents/crucible_agents.py` | Python | Prover, skeptic, auditor over a local log. Same CLI calls | Ògún client | stays a caller |
| `mcp/crucible-mcp.mjs` | JavaScript | MCP stdio adapter. Tool list is fetched from `crucible tools` | presenter. The map names TypeScript, not JavaScript | stays thin; a later stage may port the file |
| `deploy/install.sh` | shell | install glue | glue | stays |

Python and JavaScript do not reimplement the kernel. Both start the `crucible` binary and pass JSON through. That is the boundary this plan keeps.

## What "external judge" means here

`crucible-kernel` answers what a room may believe from signed events. It does not contain the sentences "CI is green", "the cost is inside the budget", or "the signal hit". Those sentences are the three Wasm modules. A claim names a module by digest. `crucible-probe` runs that module. Two machines running the same bytes get the same result because the runner is an interpreter, not a JIT.

So the judge is external in two directions, and both stay:

- The predicate is not inside the Rust kernel. Porting a `.wat` file into a Rust `match` would put the rule in the gate. This plan forbids that.
- The verdict is not inside Python or JavaScript. A second `resolve` in either language would bypass Èṣù. This plan forbids that.

Community knobs in `crates/crucible-kernel/src/policy.rs` (thresholds, roster, half-life cap) are settings, not a language. They stay where they are.

## Stages

Each stage is its own pull request. None of stages 1 to 3 is in this one.

**Stage 0, this pull request.** Add this plan and a pointer in the README layout list. Parity test: the diff touches only `docs/R-Crucible-01-plan.md` and `README.md`. No crate, falsifier, demo, or MCP file changes.

**Stage 1, lock the boundary.** Add a check that fails if a new `.py`, `.js`, or `.mjs` file appears under `crates/`, and fails if Python or JavaScript grows its own resolve, sign, or falsifier runner instead of calling `crucible`. Parity test: run the Rust tests and record the count in that pull request. The README says 181 today. This plan does not re-run them and does not treat 181 as freshly measured.

**Stage 2, lead with the gate.** The public "Try it" steps show the `crucible` CLI before `python3 examples/demo.py`. The Python demo stays the six-scene tour and still shells out. Parity test: run the demo and store the six scene statuses as a fixture. A status that moved stops the stage.

**Stage 3, only if the human surface must match the map's TypeScript cell.** Port `mcp/crucible-mcp.mjs` to TypeScript with no new behavior. Parity test: the new server's tool list equals `crucible tools`, and a refused call still returns the CLI's own error text. Until that port, the JavaScript file may stay, because it does not judge. It is not a second core. Do not delete it in the name of a percentage.

No stage rewrites the kernel in another language. No stage translates the `.wat` files into Rust. No stage adds a Python or JavaScript `resolve`, `probe.run`, or `event.sign`.

## Not in this plan

- Renaming the default branch to `main`. That is a GitHub setting. Work here branches from `6772fd15`.
- Ticking R-Crucible-01. The row needs Bino's approval of this plan.
- Adding a `LICENSE` file. `Cargo.toml` and the README say Apache-2.0. The repo root has no `LICENSE` file. That is a separate gap.
- Deploys, service changes, trading, or on-chain writes.

## Approval

Bino approved the starter row as claimable on 2026-12-08. He has not approved this plan. The row stays `[ ]` until he does.
