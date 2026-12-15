---
id: SOP-001
title: Intake
version: 0.2.0
owner: Learning at Scale professor
status: active
last_reviewed: 2026-12-15
---

# SOP-001: Intake

## Purpose
Take one signal from capture to verdict, with its provenance kept at every step.

## Trigger
Anyone brings in something to understand: a person, the coordinator, a professor or a routine.

## Roles
- **Bringer**: any agent that spots the signal.
- **Coordinator**: records, places and routes it.
- **Professor**: owns the area; teaches the lesson and proposes the verdict.
- **Learner**: confirms understanding and agrees the verdict.

## Inputs
The signal's source and one line on why it came in.

## Steps
1. **Capture.** Create a signal record from `schemas/signal-record.md` with `id`, `title`, `captured`, `source`, `source_type`, `brought_by` and `why`. Set `status: captured`.
2. **Check for duplicates.** If an existing record covers it, link the new one with `derived_from` and add a log row to the existing record instead of starting over.
3. **Place (top-down).** The coordinator writes one or two lines for each horizon the signal reaches, starting at H3. Leave a horizon empty if it doesn't reach it. Set `status: placed`.
4. **Route.** The coordinator sets `area` and `professor` and hands the record to that professor. Set `status: routed`. If no professor owns the area, it is an unowned area: hand the record to the Learning at Scale professor, which runs `sops/area-onboarding.md` and checks the hire trigger (decision 0037).
5. **Teach (bottom-up).** The professor writes the lesson for each placed horizon, H1 first, and lists its evidence. It may refine the placement and logs any change. Set `status: learning`.
6. **Check understanding.** The learner reads the lesson and confirms "I understand this and how it fits," or asks questions until they can.
7. **Give a verdict.** The professor proposes a verdict from `schemas/verdicts.md`; the learner agrees or changes it. Fill `verdict` and `verdict_date`. Set `status: decided`.
8. **Record a call if needed.** When the signal is judged important or hype, create a call record from `schemas/call-record.md` with review dates, and list its id in `calls`.
9. **Close.** Add the final provenance log row and set `status: closed`. The professor updates its syllabus if the verdict is Learn now or Watch.

Add a provenance log row at every step: date, activity, agent, what was used, what was generated.

## Outputs
- One signal record, closed.
- Zero or more call records.
- Syllabus update in the owning area, where the verdict calls for one.

## Done when
The record has a source, placement, lesson, understanding check, verdict and a complete provenance log.

## Exceptions
- **No owning professor**: route to area onboarding (`sops/area-onboarding.md`). The professor is hired when the trigger in decision 0037 is met, and takes the area over as in decision 0038.
- **Spans several areas**: route to the area most affected; it hands parts to the others and logs each hand-off.
- **Stuck at a step**: log why. If it repeats, raise a change through `sops/change-control.md`.

## Related
- Decisions 0004, 0008, 0013, 0016, 0017, 0028, 0034, 0037, 0038
- `schemas/signal-record.md`, `schemas/call-record.md`, `schemas/verdicts.md`
- `sops/area-onboarding.md`
- Glossary: signal, placement, lesson, verdict, call, provenance, unowned area
