# 0037. When to hire a professor

- Date: 2026-12-15
- Status: accepted

## Context

The framework hires a professor when signals keep landing in an area nobody owns, but "keep landing" had no test.

## Decision

A hire is due when either of these happens:

1. Three signals land in the same unowned area within 30 days.
2. The learner gives a signal in the area a Learn now verdict and wants to go deep on it.

The Learning at Scale professor or the coordinator proposes the hire with `templates/professor-hiring.md`. The learner approves or declines it. A declined hire is logged in the dossier, and the area stays unowned.

## Consequences

Area onboarding checks the trigger every time a signal lands in an unowned area. The trigger proposes a hire; it never hires by itself.
