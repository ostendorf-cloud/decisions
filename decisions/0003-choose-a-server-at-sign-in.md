---
status: accepted
date: 2026-12-28
---

# Choose a server at sign-in

## Context

People can host these products themselves. They need to connect their clients to their own servers.

## Options

- A fixed address limits everyone to one server.
- An editable address lets each person choose a server.

## Decision

Every installed client must let people enter or change the server address at sign-in. This includes phone apps, desktop apps and command-line clients. A client may suggest the owner's server but must accept other server addresses.

A web app uses its own server and needs no server address field.

## Consequences

Only a store requirement permits a client to hard-code an address, name or key that works only with the owner's server. The client documentation must explain each such exception.
