# AGENTS.md; double-entry

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Immutable double-entry accounting core: append-only journals, balanced posting, period close, reversal by counter-entry. Published 2026-10-05 with an estate-integration suite in the same loop. Models a posting as an integer count of minor units with an explicit rounding mode, which ledger-kit does not; see ROADMAP.md round 14.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `double-entry` |
| site | https://double-entry.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest | `Cargo.toml` |
| Money arithmetic | `src/money.rs` |
| Ledger tests | `tests/ledger.rs` |
| Pattern adoption notes | `PATTERN_ADOPTION.md` |
| Supply-chain policy | `deny.toml` |
| Imports registry | `supply-chain/imports.lock` |
| History | `CHANGELOG.md` |
