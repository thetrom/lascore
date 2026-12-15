# 0036. The area dossier is the seed syllabus

- Date: 2026-12-15
- Status: accepted

## Context

When a professor is hired, it should start from what was already found, not from nothing.

## Decision

Area onboarding builds an **area dossier** for each unowned area, using `templates/area-dossier.md`. It holds key terms, best sources, horizon placement, open questions, the signals that landed and a first verdict. When a professor is hired, the dossier becomes its starting syllabus.

## Consequences

Decision 0007 still holds: the professor builds the syllabus from the dossier onward. The dossier lives in the instance repo next to the area's other records.
