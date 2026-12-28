---
status: accepted
date: 2026-12-28
---

# Redirect product status addresses

## Context

Product domains use the name `status.<domain>` for status information.

## Options

- Each product has its own status page.
- All products share one status page.

## Decision

For every current and future product domain, `status.<domain>` must redirect to `status.ostendorf.cloud`. The only exceptions are a few domains that the owner leaves alone. No product gets its own status page.

## Consequences

The `infrastructure` repository must define the redirect at the Cloudflare edge for all covered zones. A new domain needs no separate redirect setup.
