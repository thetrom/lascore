# 0031. Chart the core architecture with the wayfinder method

- Date: 2026-12-15
- Status: accepted

## Context

The core architecture is too big to settle in one session and has open questions that depend on each other.

## Decision

The core architecture is charted as one wayfinder map in lascore: a destination, decisions so far, questions not yet clear enough to ask, and what is out of scope. Questions are settled one at a time, each as a research, grilling, prototype or task item.

## Consequences

Each settled question becomes an ADR. The map is an index and points to ADRs instead of repeating them. Adapted from the wayfinder skill in mattpocock/skills.
