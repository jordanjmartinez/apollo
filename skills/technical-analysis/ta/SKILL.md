---
name: ta
description: Use when the user invokes !ta [ticker] or /ta [ticker] to produce a technical context note for a ticker that has a registered promotion packet in the Pathos Library. Claims the promotion into returns/apollo and writes a snapshot-based context note. Context only, never trade signals.
version: 0.1.0
author: Apollo / Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [stocks, technical-analysis, pathos-library, consumer]
    related_skills: [queue]
---

# Apollo Command Skill: !ta

## Registry Metadata

Command: `!ta`
Aliases: `/ta`
Category: `Technical Context`
Status: `Draft`
Skill Path: `skills/technical-analysis/ta/SKILL.md`
Output Path: `skills/technical-analysis/ta/OUTPUT.md`
Eval File: `evals/ta.eval.md`
Primary Rules: `rules/GLOBAL.md, rules/OUTPUT.md, library/LIBRARY.md`

## Purpose

`!ta [ticker]` is Apollo's consumer command. It claims a registered promotion
from the Pathos Library and returns a technical context note grounded in
snapshot market data. It is the second half of the pipeline that `!promote`
starts in Midas.

## Trigger and Inputs

Exactly one ticker argument, normalized uppercase with any leading `$`
stripped. Extra tokens fail with a short reason. No output modes.

## Eligibility Gates

1. **Library present.** The `library` symlink resolves and
   `library/LIBRARY.md` exists.
2. **Ticker is promoted.** `library/registry/promotions/[ticker]/` exists
   with at least one dated version. Use the latest dated version. If absent,
   fail: this ticker has not been promoted; promotion happens in Midas via
   `!promote`. Apollo never works unpromoted tickers.
3. **Market data reachable.** `tools/market_data_snapshot.py` can return a
   snapshot for the ticker. If not, fail and name the provider error; write
   nothing.

## Workflow

1. Normalize the ticker and run the gates.
2. Read `packet.json` from the latest registered version. Extract company
   name, global research score, classification, and evidence confidence for
   the Fundamental Anchor line. Never modify anything under `registry/`.
3. Fetch the snapshot via `tools/market_data_snapshot.py` (price, change,
   moving-average references, relative volume, 52-week range, as-of).
4. Write or update `library/returns/apollo/[TICKER]/[registry-date]/claim.json`
   per `OUTPUT.md`. A first write is a claim; a re-run refreshes the note and
   updates `refreshed_at`. Never claim a version that does not exist in the
   registry.
5. Write `technical-context.md` beside the claim, per the template in
   `OUTPUT.md`. Every statement must trace to a snapshot field or the packet;
   the Data Limitations section is mandatory.
6. Append one event line to `library/log/events.jsonl`
   (actor `apollo`, action `claimed` or `refreshed`, ticker, path).
7. Run `python3 library/tools/register_packet.py --reindex` so the library
   index reflects the claim.
8. Display the note in chat per `OUTPUT.md`, ending with the Footer Standard
   line and the saved-path confirmation.

## Guardrails (deltas)

- Context, never signals, per `rules/GLOBAL.md`. If the user asks what to do
  with the ticker, state the boundary: Apollo describes structure; decisions
  and execution live elsewhere in Pathos.
- Writes only under `library/returns/apollo/[TICKER]/`. Registry, trust,
  portfolio, intake, and other agents' directories are untouchable.
- No invented levels, patterns, or history beyond what the snapshot shows.
- Never auto-run `!queue` or any Midas command.

## Failure Behavior

Failures use a short `Unable to complete: [reason]` shape with one concrete
next step, per the messages in `OUTPUT.md`. A failed `!ta` writes nothing.
