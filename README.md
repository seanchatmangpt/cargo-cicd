<!-- BEGIN custom:introduction -->
# cargo-cicd

`cargo-cicd` is a local-first CI/CD executor for Rust workspaces. Building,
testing, and publishing happen on the operator's machine, with the operator's
token. CI stays credential-free: it consumes evidence files, not secrets.

The design premise: an unverifiable claim is not evidence. Every command emits
a receipt; every verdict is backed by a file on disk whose integrity can be
checked independently. A claim that cannot be replayed from recorded evidence
does not count — an LLM's assertion cannot satisfy a gate.

The crate manifest (`Cargo.toml`, version 26.10.10) describes it as a
"Local-first CI/CD helper for Rust workspaces: clean target dirs, run changed
tests, check git state, and publish cicd.toml." The library root (`src/lib.rs`)
adds that the noun-verb CLI grammar is manufactured from an ontology, process
evidence is emitted as OCEL 2.0, and verdict adjudication is delegated to the
external wasm4pm oracle.
<!-- END custom:introduction -->

## Install

Build from source at the repository root with `cargo install --path .` (or run
the binary from a checkout with the commands below).

`Cargo.toml` declares `rust-version = "1.86"`, but the repository pins
`nightly-2026-06-22` in `rust-toolchain.toml` (the last known-good nightly for a
dependency's type-law kernel), and `.github/workflows/ci.yml` builds with that
same nightly. The crate is named `cargo-cicd` on crates.io; publication runs
through `.github/workflows/publish-candidate.yml` and is held while the
`RELEASE_HOLD` repository variable is set, so check crates.io before relying on
the registry install.

Optional external tools — `act`, `gh`, `cyclonedx`, `wpm` — are discovered on
`PATH` at runtime by `crates/cargo-cicd-core/src/tools.rs` (`ToolUnavailable`);
`cargo semver-checks` is probed directly by `src/nouns/verify.rs`, and `just` is
spawned without a discovery step. A missing discovered tool produces a typed
Unavailable failure, never a silent pass.

## Quickstart

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `cargo build` | Build the workspace |
| 2 | `cargo cicd status show` | Workspace snapshot (read-only) |
| 3 | `cargo cicd ci run --dry-run` | Preview CI workflows locally |
| 4 | `cargo cicd ocel export` | Export the event log (OCEL 2.0) |
| 5 | `cargo cicd receipt verify` | Verify blake3 receipt integrity |

Each verb above is defined under `src/nouns/<noun>.rs` (`status` show/audit,
`ci` run, `ocel` replay/export, `receipt` verify/audit).

## Workspace layout

Cargo workspace members (`Cargo.toml` `[workspace]`):

| Member | Role |
|--------|------|
| `.` (root, `cargo-cicd` 26.10.10) | The CLI binary (`src/main.rs`), the `EngineState` library (`src/lib.rs`), noun modules under `src/nouns/` |
| `crates/cargo-cicd-core` | Shared workspace/process-state domain: evidence, diagnostics, git, standing, target, tests-changed |
| `crates/cargo-cicd-lsp` | Author-time LSP witness for local software manufacturing state (`run_server()` over stdin/stdout) |

Two more binaries build from the root crate: `cicd-evidence-gen`
(`src/bin/cicd-evidence-gen.rs`) and `schema_export` (`src/bin/schema_export.rs`).
Runnable examples live in `examples/` (`01_first_clean`, `02_ocel_evidence`,
`03_max_pipeline`; the last requires `--features advanced`).

## justfile recipes

The `justfile` maps DX commands onto cargo and cargo-cicd targets. Recipes at
HEAD: `list`, `build`, `check`, `test`, `clippy`, `fmt`, `verify-all` (check,
test, clippy, then the `invariants` test), `dx`, `doctor`, `gate`, `ocel-replay`,
`evidence`, `receipt-verify`, `hooks-install`. Note that `dx` invokes
`cargo cicd ui dashboard`, and no `ui` noun exists under `src/nouns/` at HEAD.

## Feature flags

`Cargo.toml` `[features]`: `default = []`, `process-data`, `autonomic`,
`autoarch`, `contrib`, `wasm4pm`, `lsp`, `anti-llm-cheat`, `affidavit` (the
`affi` CLI is shelled out, never linked), and `advanced` (optional rayon, moka,
petgraph, hdrhistogram, and others). CI in `.github/workflows/ci.yml` runs the
default test suite plus `--features process-data`, `autonomic`, `lsp`,
`affidavit`, and the `feature_projection`, `autonomic_policies`, `invariants`,
and `ggen_customization_guard` test targets.

## Command surface

`cargo cicd` uses a noun-verb grammar: 24 nouns (the `pub mod` lines in
`src/nouns/mod.rs`; `lsp` is behind the `anti-llm-cheat` feature) and 56 verbs
(asserted by `tests/status.rs`, which expects `commands: 56 verbs / 24 nouns`):

| Noun | Purpose |
|------|---------|
| `certification` | Show IEC 61508 / ISO 26262 compliance summary |
| `ci` | Run GitHub Actions workflows locally (`act`) or remotely (`gh`) |
| `claude-context` | Show compact agent-facing rendering of the standing document |
| `deploy` | Schema and MCP projections of the CLI surface |
| `doctor` | Workspace, evidence, and diff diagnostics |
| `evidence` | Audit, list, reset the evidence corpus |
| `gate` | Repository release gate evaluation |
| `git` | Status, branch close, diff, stage, commit, fetch |
| `hooks` | Install/uninstall antigravity CI-provider git hooks; pre-tool-use checks |
| `lsp` | Anti-LLM admissibility scan of changed Rust sources (behind `anti-llm-cheat`) |
| `ocel` | Replay and export the OCEL 2.0 event log |
| `pipeline` | Run, inspect, validate command pipelines |
| `publish` | Run, check, validate crates.io publication |
| `receipt` | Verify and audit blake3-digested execution receipts |
| `release-gate` | Evaluate measured release gates |
| `sbom` | Generate and show SBOM artifacts |
| `standing` | Refresh, verify, report standing receipts |
| `status` | Workspace status show and audit |
| `target` | Target-directory size profile and prune |
| `test` | Changed-test, full run, and bench execution |
| `trace` | Profile recorded traces |
| `trybuild` | Compile-fail fixture verification |
| `verify` | Repository verification court |
| `workspace` | Doctor, validate, sync, list workspace health |

Generated per-command reference (from the capability ontology):

<!-- BEGIN ggen:commands -->
<!-- Rendered from ontology/public/cargo-cicd-capabilities.ttl. Do not edit by hand. -->

| Command | Description |
|---------|-------------|
| `cargo cicd git close` | Performs the lawful branch-close sequence: ensures tests pass, commits any staged evidence, merges to the trunk branch, and emits a GitCloseEvent as a receipt. |
| `cargo cicd git status` | Surfaces a structured summary of the git working-tree state: branch, ahead/behind counts, staged/unstaged/untracked file counts, and last-commit metadata. |
| `cargo cicd publish run` | Publishes eligible workspace crates to crates.io after verifying all release readiness conditions are met. Emits a PublishRunEvent that the wasm4pm oracle may audit post-release. |
| `cargo cicd status show` | Displays the current workspace status: dirty files, pending tests, last-known trybuild result, and publish readiness. Read-only; emits a StatusShowEvent. |
| `cargo cicd target prune` | Removes stale build artefacts from the Cargo target directory according to configurable age/size policy. Emits a TargetPruneEvent recording bytes freed. |
| `cargo cicd target show` | Reports the size and age profile of the local Cargo target directory without modifying it. |
| `cargo cicd test changed` | Runs cargo test restricted to crates whose source files have changed since the last green commit. Emits a TestChangedEvent with pass/fail counts and affected crate list. |
| `cargo cicd trybuild changed` | Runs trybuild type-law fixtures for changed crates, verifying that compile-fail fixtures fail for the correct named law and compile-pass fixtures succeed. Emits a TrybuildChangedEvent. |
| `cargo cicd workspace doctor` | Diagnoses the Cargo workspace for structural health: duplicate dependencies, missing feature declarations, version skew, and toolchain mismatch. Emits a WorkspaceDoctorEvent. |

<!-- END ggen:commands -->

## Evidence model

Command execution writes to `target/cargo-cicd/evidence/` (`evidence_dir()` in
`src/evidence.rs`; receipts land in `target/cargo-cicd/evidence/receipts/`).
`standing refresh` and the OCEL journal also write under `.cargo-cicd/`:

| Path | Contents |
|------|----------|
| `.cargo-cicd/receipts/` | blake3-digested JSON receipts read by `receipt verify`/`audit` (`standing refresh` writes one `standing-refresh-<ts>.json` per run); `latest.json` is an OCEL process-evidence receipt, not a pointer |
| `.cargo-cicd/ocel/events.jsonl` | Hash-chained OCEL event journal written by `src/ocel.rs`; `ocel export` reads `.cargo-cicd/evidence/events.jsonl` and writes an OCEL 2.0 log (schema `cargo-cicd.ocel.export.v1`) to its `--out` path |

Receipts record command, exit code, stdout/stderr digests, git state
before/after, artifact hashes, and a timestamp. `receipt verify` recomputes
blake3 digests from disk and reports any mismatch as counterexamples;
`receipt audit` exits non-zero when an invalid receipt is found.

Fail-closed semantics: a `FAIL` verdict exits the process non-zero. A missing
external tool is a typed failure, not a warning (enforced by
`tests/fail_closed_exit_semantics.rs` — real subprocesses, real exit codes).
`tests/ggen_customization_guard.rs` scans this README so that the `ggen:` and
`custom:` marker blocks stay balanced and free of a list of retired project names.

## Documentation

`docs/INDEX.md` organizes the documentation set by Diátaxis quadrant
(`docs/tutorials/`, `docs/how-to/`, `docs/explanation/`, `docs/reference/`),
with `docs/vision/` reserved for material that does not describe shipped
behavior. Further entry points: `ARCHITECTURE.md` (EngineState, adapters, the
noun-verb grammar, the ggen ontology pipeline, feature flags, `cicd.toml`
semantics), `CONTRIBUTING.md`, `TESTING_GUIDE.md`, `TROUBLESHOOTING.md`,
`SECURITY.md`, `CHANGELOG.md`, and `AGENTS.md` / `CLAUDE.md` for agent
conventions. The capability ontology that renders the command table lives in
`ontology/public/` (`cargo-cicd-capabilities.ttl` and siblings).

<!-- BEGIN custom:cicd-toml -->
## Release discipline

Version parity between `Cargo.toml` and the release surface is enforced by a
generated court (`tests/version_parity_proof.rs`). Release gates are measured
from real artifacts, not asserted. The publish-candidate workflow
(`.github/workflows/publish-candidate.yml`) stages artifacts; actual `publish`
and `git close` actions that touch remotes remain user-gated on the operator's
machine.

## cicd.toml

`cargo-cicd` publishes workspace state, policy verdicts, and the append-only
event log to `cicd.toml` in the workspace root.
<!-- END custom:cicd-toml -->

## Limitations

- Full audit verdicts require the optional `wpm`/`wasm4pm` oracle on `PATH`;
  without it, conformance verdicts degrade to a typed Blocked/Partial result
  rather than a pass.
- External tools (`cyclonedx`, `wpm`, `act`, `gh`) are discovered on `PATH` via
  `crates/cargo-cicd-core/src/tools.rs`; `cargo semver-checks` is probed by
  `verify repo` and `just` is spawned directly by `trace profile`. Absence
  yields a typed Unavailable failure for the verbs that discover them.
- Anti-cheat scanning (LLM-contamination checks, fixture tamper detection)
  is heuristic. It raises the cost of gaming the gates; it does not make
  gaming impossible.
- The pinned toolchain is a nightly; the `Cargo.toml` MSRV (1.86) is not what
  the repository's own CI exercises.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Repository status

| Item | Value | How it was derived |
|------|-------|--------------------|
| As-of commit | `b6baa69` | `git -C /Users/sac/cargo-cicd rev-parse HEAD` (b6baa698b7207fe479965a3ca3f733edfbf83f66) |
| Branch | `main` | `git -C /Users/sac/cargo-cicd branch --show-current` |
| Primary language | Rust | 34,829 lines of `.rs` vs 2,801 `.sh`, 1,418 `.toml`, 1,245 `.yml`: `git ls-files '*.rs' \| xargs wc -l \| tail -1` |
| Active source lines | 34,829 Rust (25,734 under `src/` and `crates/*/src/`, 8,072 under `tests/`) | same `wc -l` command; split re-derived from HEAD blobs via `git show HEAD:<f> \| wc -l` |
| Last commit date | 2026-12-05 (`chore: preserve in-flight work (sweep 2026-12-05)`) | `git -C /Users/sac/cargo-cicd log -1 --format='%h %cI %s'` |
| Status | active | HEAD is 3 days before this sweep (2026-12-08); 2 commits since 2026-11-08 by `git log --since='2026-11-08' --oneline \| wc -l` |

History: 361 commits since the first on 2026-06-02 (`git rev-list --count HEAD`).
This README was last changed at HEAD-adjacent commit `ba500e9` (2026-10-10), the
same day as the `26.10.10` CHANGELOG entry.
