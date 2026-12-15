---
professor:        # name of the professor
area:             # the one area it owns
instance:         # instance repo
core_version:     # core version it follows, for example v0.2.0
channel:          # where it runs
hired: YYYY-MM-DD
status: proposed  # proposed | active | retired
---

# Professor: Name

Keep this record in the instance repo (for example `professors/name.md`). Proposed by the Learning at Scale professor or the coordinator; approved by the learner.

## Why hire
Which trigger was met (decision 0037):
- [ ] Three signals in this area within 30 days: list them
- [ ] A Learn now verdict the learner wants to go deep on: name the signal
- [ ] Founding professor (decision 0039): no signals yet; the Learning at Scale professor writes a seed dossier at the hire

Area dossier: path to `areas/name/dossier.md`.

## Area and scope
- **In scope**:
- **Out of scope**:

## Horizons covered
Which of H1, H2, H3 it teaches for this area, and what each means here.

## Horizontal links
Other areas it connects to, and what crosses between them.

## SOPs it follows
- `sops/intake.md`
- `sops/change-control.md`
- `sops/area-onboarding.md` (as the one handing off, only at the hire)

## Records it keeps
- Signal records for its area (`schemas/signal-record.md`)
- Call records it makes (`schemas/call-record.md`)
- Its area's living syllabus

## Syllabus
Starts from the area dossier. How it builds and updates its area's syllabus from there, and where the syllabus lives.

## Hand-offs
- **To the coordinator**: verdicts, calls, and anything that touches other areas.
- **From the coordinator**: placed and routed signals.
- **To the Learning at Scale professor**: process problems, SOP gaps, postmortems.

## Retrospective cadence
How often it reviews the method with the Learning at Scale professor.

## Handoff (decision 0038)
- [ ] Channel set up in the group of channels for the area's main horizon
- [ ] Area dossier taken as the starting syllabus; dossier set to `handed_off`
- [ ] Hire recorded as a decision in the instance
- [ ] Area's signal records moved from `unowned` to this professor, with a log row each
- [ ] Learning at Scale professor holds nothing on the area

## Done for this hire
- [ ] Channel set up and this record committed
- [ ] Has read the framework, glossary and SOPs
- [ ] Has taken one signal through `sops/intake.md`
