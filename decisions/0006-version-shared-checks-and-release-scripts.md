---
status: accepted
date: 2026-12-29
---

# Version shared checks and release scripts as one tool

## Context

About 25 scripts and their tests span up to 28 repositories and total about 146,000 lines. The 28 copies of `check_commit_signatures.py` have 11 versions. One fault in that script took 137 agent runs across 22 repositories to fix.

## Options

- Adopting the tool in stages lets three repositories test it before the rest switch.
- Switching all repositories at once could expose them all to the same fault. (Rejected)
- Keeping the copies requires maintainers to apply each shared fix in multiple repositories. (Rejected)

## Decision

Release the shared checks and release scripts as one versioned tool in the `scripts` repository. Each repository pins a version and keeps only its own settings. Renovate proposes upgrades through pull requests.

## Consequences

Start with three repositories. Once the tool works in all three, move the rest. Delete each repository's copies as it adopts the tool.

Use `scaffold` only for the first clone. Do not sync later template changes.
