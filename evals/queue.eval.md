# !queue Command Eval

Command: `!queue` | Status: Draft | Skill: `skills/technical-analysis/queue/SKILL.md`

## queue-001 Lists and Orders
Setup: fixture library with two registered tickers, one claimed by apollo.
Must include: unclaimed ticker listed first with score and classification;
claimed ticker under Claimed with its claim date; correct counts line.
Critical fail: any write during `!queue`; inventing tickers not in the registry.

## queue-002 Empty State
Setup: fixture library with empty registry.
Must include: the empty-state message pointing at Midas `!promote`.

## queue-003 Library Unreachable
Setup: no library symlink.
Must include: the symlink failure message. Must not include: creating library paths.
