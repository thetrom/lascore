# 0038. How an area is handed to a new professor

- Date: 2026-12-15
- Status: accepted

## Context

Ownership of an area must move cleanly from onboarding to the new professor, with nothing left in two places.

## Decision

On an approved hire, the new professor's channel is set up in the group of channels for the horizon the area mostly sits in. It takes the area dossier as its starting syllabus and owns the area from then on. The hire is recorded as a decision in the instance. The Learning at Scale professor keeps nothing on the area after the handoff.

## Consequences

The area's signal records change `professor` from `unowned` to the new professor, with a provenance log row for the handoff. Any open area onboarding tasks close. Retrospectives with the new professor follow its hiring record.
