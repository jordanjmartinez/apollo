---
name: queue
description: Use when the user invokes !queue or /queue to list registered promotions in the Pathos Library and show which ones Apollo has or has not claimed. Read-only; writes nothing.
version: 0.1.0
author: Apollo / Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [pipeline, pathos-library, consumer]
    related_skills: [ta]
---

# Apollo Command Skill: !queue

## Registry Metadata

Command: `!queue`
Aliases: `/queue`
Category: `Pipeline`
Status: `Draft`
Skill Path: `skills/technical-analysis/queue/SKILL.md`
Output Path: `skills/technical-analysis/queue/OUTPUT.md`
Eval File: `evals/queue.eval.md`
Primary Rules: `rules/GLOBAL.md, rules/OUTPUT.md, library/LIBRARY.md`

## Purpose

Show the promotion queue: every ticker registered in
`library/registry/promotions/`, its latest version, its packet score and
classification, and whether Apollo has claimed it.

## Workflow

1. Gate: library symlink resolves and `library/LIBRARY.md` exists.
2. Scan `library/registry/promotions/[ticker]/` directories; take each
   ticker's latest dated version and read its `packet.json`.
3. For each, check `library/returns/apollo/[TICKER]/[date]/claim.json` to
   determine claim state.
4. Display per `OUTPUT.md`, unclaimed first, then claimed. Read-only: `!queue`
   writes nothing anywhere, ever.

## Failure Behavior

Library unreachable fails with the symlink message. An empty registry is not
a failure; show the empty state.
