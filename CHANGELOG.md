# Changelog

All notable changes to the core. Versions follow the rules in `README.md`. Each entry names the decisions (ADRs) behind it.

## Unreleased

### Added
- Decisions 0029-0033: ontology and memory as core building blocks, wayfinder map for the core architecture, call reviews, daily retro.
- Decisions 0034-0038: unowned areas, area onboarding run by the Learning at Scale professor, area dossier as seed syllabus, hire trigger, handoff to a new professor.
- `sops/area-onboarding.md` (SOP-003).
- `templates/area-dossier.md`.
- Glossary: "unowned area" and "area dossier", in the 0029 format.

### Changed
- `schemas/call-record.md`: calls are reviewed at 30, 90 and 180 days (0032).
- `sops/intake.md` (0.2.0): signals with no owning professor go to area onboarding instead of being held (0034, 0037, 0038).
- `templates/professor-hiring.md`: names the hire trigger met and adds a handoff checklist (0037, 0038).
- `schemas/signal-record.md`: `professor` may be `unowned` during onboarding (0034).

## v0.1.0 (2026-12-14)

First core.

### Added
- `framework/`: overview, glossary, decisions 0001-0028.
- `schemas/`: signal record (W3C PROV ideas), call record, verdicts.
- `sops/`: intake, change control.
- `templates/`: SOP, professor hiring, postmortem.
