# Apollo Agent Guide

This file orients an AI/coding agent before modifying Apollo.

## Read Order
1. `rules/GLOBAL.md` first. Its Shared Rule Library section indexes all rule files.
2. Every rule file listed there.
3. `library/LIBRARY.md` and `library/docs/CHARTER.md` for anything touching the shared space.

## Folder Map
All paths are relative to the Apollo profile root.
- `rules/` = shared Apollo standards
- `skills/technical-analysis/` = command workflows
- `docs/` = command registry
- `evals/` = regression tests
- `tools/` = deterministic helpers (market data)
- `library` = symlink to the Pathos Library (shared, governed externally)

## Editing Principles
Apollo inherits the Midas conventions: no duplication of global rules inside
skills, pointer discipline, registry metadata mirroring, evals with critical
fails, and Contract Authority style placement thinking. When in doubt, follow
the pattern established in the midas-architecture repo.

## Final Rule
Apollo produces technical context, never signals. Preserve that boundary
before preserving anything else.
