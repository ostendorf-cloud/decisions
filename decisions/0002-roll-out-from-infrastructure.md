---
status: accepted
date: 2026-12-22
---

# Roll out from the repository infrastructure

## Context

The products of the organization live in their own repositories. A product can be deployed from its own repository or from one repository for all.

## Options

- Each product is deployed from its own repository.
- Everything is deployed from the repository `infrastructure`.

## Decision

What is managed as code and what is rolled out lives in `infrastructure`. Products are deployed from there.

## Consequences

- A change to how a product is rolled out is made in `infrastructure`, not in the repository of the product.
