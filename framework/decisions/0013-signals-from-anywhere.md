# 0013. Signals come from anywhere and keep provenance

- Date: 2026-12-14
- Status: accepted

## Context

Useful signals arrive through many routes, and their origin affects how much to trust them.

## Decision

Signals can come from anywhere, directly or indirectly, and each keeps its provenance.

## Consequences

Every signal gets a record with its source, who brought it and why (`schemas/signal-record.md`).
