# Apollo Command Registry

If a command exists in skills/ but is missing here, the registry is stale.
Statuses: Active (stable, evaled), Draft (exists, not stable), Planned.

| Command | Aliases | Category | Status | Purpose | Skill Path | Output Path | Eval File |
|---|---|---|---|---|---|---|---|
| `!queue` | `/queue` | Pipeline | Draft | List registered promotions in the Pathos Library and their Apollo claim state; surface unclaimed tickers. Read-only. | `skills/technical-analysis/queue/SKILL.md` | `skills/technical-analysis/queue/OUTPUT.md` | `evals/queue.eval.md` |
| `!ta` | `/ta` | Technical Context | Draft | Claim a promoted ticker and produce a snapshot-based technical context note into `library/returns/apollo/`. Context only, never signals. | `skills/technical-analysis/ta/SKILL.md` | `skills/technical-analysis/ta/OUTPUT.md` | `evals/ta.eval.md` |
