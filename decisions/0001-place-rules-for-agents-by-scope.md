---
status: accepted
date: 2026-12-22
---

# Place rules for agents by who can use them

## Context

Agents work on every repository of the organization and need rules there. Some rules fit any project, some need the tools and files of the owner, and some explain one product. `skills` is also used outside the organization.

## Options

- One repository for all rules: one place to look, but the rules of the owner would come along outside the organization.
- Three places by scope: more places, but `skills` stays usable outside the organization.

## Decision

- A general rule lives in [`skills`](https://github.com/ostendorf-cloud/skills).
- A standing rule of the owner lives in [`skills-ostendorf-cloud`](https://github.com/ostendorf-cloud/skills-ostendorf-cloud).
- How to use a product is described in the repository of the product.

## Consequences

- A rule in `skills` names no person, host or organization.
- A repository of the organization needs both plugins to have all rules.
- A change to how a product is used changes its rule for agents in the same repository.
