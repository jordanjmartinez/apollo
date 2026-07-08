# Apollo Output Contract: !ta

## Note Template (technical-context.md and chat display)

```md
# 🏹 [Display Name] ($[TICKER]) | Technical Context

Fundamental anchor: promoted [date] | Score [n]/100 | [Classification] | Evidence [A-D]

## Price Structure
[Current price, day change, and where price sits relative to the 50-day and
200-day references the snapshot provides. Observations only.]

## Volume Context
[Relative volume versus average; what elevated or muted participation looks
like today. No inference about intent.]

## Range Context
[Position within the 52-week range, distance from high and low.]

## Data Limitations
[Snapshot-only basis: no price history, so no trend lines, support/resistance
levels, or pattern claims. Name the provider(s) used and the as-of time.]

As of [date-time] | Data: [providers] | Scope: technical context only
```

Chat display is the note itself, followed by:
`Saved to: library/returns/apollo/[TICKER]/[registry-date]/technical-context.md`

## claim.json

```json
{
  "agent": "apollo",
  "ticker": "[TICKER]",
  "packet_ref": "registry/promotions/[ticker]/[registry-date]/",
  "claimed_at": "[ISO-8601]",
  "refreshed_at": null
}
```

## Failure Messages

Not promoted:
```md
Unable to complete: [TICKER] has no registered promotion in the Pathos Library.
Apollo works only on promoted tickers. Promote it in Midas with `!promote [TICKER]` first.
```

Library unreachable: state the symlink is missing and where it should point.
Market data unavailable: name the provider error verbatim; nothing written.

## Prohibited

Signals in any phrasing (buy/sell/hold, entries, exits, targets, stops,
sizing, predictions framed as advice); invented technical structure; writes
outside `library/returns/apollo/`; modifying the registry or the event log's
existing lines.
