---
status: accepted
date: 2026-12-29
---

# Choose which comments to keep in code

## Context

Comments account for about 23% of the bytes in handwritten Go production code. Reviewers sent tasks back over stale comments even when every check passed. Removing all comments blindly broke the build in one trial. In a separate trial, it produced incorrect CI jobs even though every check passed.

## Options

- Thinning comments as files change lets reviewers compare them with the code.
- We rejected removing nearly all comments in one pass per repository because tools rely on some of them.
- We rejected applying the rule only to new code because it leaves stale comments in existing files.

## Decision

Remove comments that merely repeat the code. Remove lists, numbers and descriptions of behavior that duplicate code or tests and can go stale.

Keep reasons the code cannot show, hazards, invariants and links to dependency bugs that explain workarounds. Keep license lines and documentation comments for public libraries.

Keep everything tools read, including build tags, lint exceptions with their reasons, sqlc annotations, template markers, chart value documentation and versions beside pinned hashes.

## Consequences

Comments never give orders to agents. Enforce rules with checks where possible. Otherwise, put each rule in a skill according to [record 0001](0001-place-rules-for-agents-by-scope.md).

Thin existing comments only when another change touches the file. Never create a task solely to remove comments.
