# Signal record

One file per signal, kept in the instance repo (for example `signals/SIG-2026-12-14-001.md`). Copy the template below.

## How it maps to W3C PROV

| PROV term | In a signal record |
|---|---|
| **Entity** | The signal itself, and what it produces: placement, lesson, verdict, calls |
| **Activity** | Intake, placement, routing, lesson, verdict, call |
| **Agent** | Who brought it in or acted: a person, the coordinator, a professor, a routine |
| `wasAttributedTo` | `brought_by` |
| `wasDerivedFrom` | `derived_from` |
| `wasGeneratedBy` / `used` / `wasAssociatedWith` | Rows of the provenance log |

The format can change through `sops/change-control.md` (see ADR 0028).

## Fields

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | `SIG-YYYY-MM-DD-NNN`, unique in the instance |
| `title` | yes | A few plain words |
| `captured` | yes | Date it came in |
| `source` | yes | Where it was seen: link, citation or description |
| `source_type` | yes | `repo`, `product`, `technology`, `paper`, `statement` or `other` |
| `brought_by` | yes | The agent that brought it in |
| `why` | yes | One line: why it came in |
| `placement.H1/H2/H3` | at placement | One or two lines each; leave empty when the signal doesn't reach a horizon |
| `area` | at routing | Owning area |
| `professor` | at routing | Owning professor, or `unowned` while the area is in onboarding (`sops/area-onboarding.md`) |
| `verdict` | at verdict | One of `schemas/verdicts.md` |
| `verdict_date` | at verdict | Date of the verdict |
| `calls` | no | Call record ids |
| `derived_from` | no | Earlier signal ids this came from |
| `status` | yes | `captured`, `placed`, `routed`, `learning`, `decided`, `closed` |

## Template

```markdown
---
id: SIG-YYYY-MM-DD-NNN
title:
captured: YYYY-MM-DD
source:
source_type:
brought_by:
why:
placement:
  H3:
  H2:
  H1:
area:
professor:
verdict:
verdict_date:
calls: []
derived_from: []
status: captured
---

## Summary
What it is, in two or three sentences.

## Placement (top-down)
- H3:
- H2:
- H1:

## Lesson (bottom-up)
Only for the horizons placed above.
- H1: what it is and how it works.
- H2: where it fits, what it could change soon, or whether it is hype.
- H3: how it could change things.

## Understanding check
- [ ] The learner can say "I understand this and how it fits."

## Verdict
Verdict and one line of why.

## Evidence
- Sources read, with links.

## Provenance log
| Date | Activity | Agent | Used | Generated |
|---|---|---|---|---|
| YYYY-MM-DD | intake | | source | this record |
```
