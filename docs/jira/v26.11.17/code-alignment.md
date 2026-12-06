# code-alignment — cargo-cicd v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/cargo-cicd`
- Branch at generation: main
- HEAD: 1b2e99c2aa588acc7b88f0e2f7e991c411837ce3
- Tracked files: 883
- Tracked docs markdown: 159

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `justfile`
- `ggen.toml`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 49
- `.cargo`: 1
- `.cargo-cicd`: 35
- `.chatmangpt`: 1
- `.claude`: 47
- `.claude-plugin`: 1
- `.ggen`: 16
- `.ggen-v2`: 2
- `.github`: 11
- `.vscode`: 2
- `benches`: 1
- `crates`: 122
- `docs`: 176
- `examples`: 3
- `ggen`: 13
- `ontology`: 9
- `playground`: 62
- `plugins`: 8
- `process`: 1
- `queries`: 9
- `receipts`: 39
- `registry`: 1
- `schemas`: 4
- `scripts`: 11
- `shapes`: 5
- `src`: 101
- `templates`: 12
- `tests`: 141

## Prior doc waves
- `docs/jira/v26.9.17`
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/cargo-cicd
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
