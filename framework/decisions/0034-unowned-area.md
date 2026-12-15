# 0034. A topic with no professor is an unowned area

- Date: 2026-12-15
- Status: accepted

## Context

Signals can land in a topic before any professor owns it. Intake held such signals until a hire, so the topic had no name, no owner and no place in the records while it waited.

## Decision

A topic that signals land in but no professor owns is an **unowned area**. It is a stage, not a permanent state: an unowned area is either onboarded until a professor is hired for it, or closed when its signals stop.

## Consequences

The glossary gains "unowned area". Signal records for it set `area` to the proposed area name and `professor` to `unowned`. Intake routes these signals to area onboarding (`sops/area-onboarding.md`) instead of holding them.
