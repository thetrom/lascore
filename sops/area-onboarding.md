---
id: SOP-003
title: Area onboarding
version: 0.1.0
owner: Learning at Scale professor
status: active
last_reviewed: 2026-12-15
---

# SOP-003: Area onboarding

## Purpose
Look after an unowned area from its first signal until a professor is hired for it, or until it is closed, and hand the hire a ready area dossier.

## Trigger
Intake routes a signal whose area has no professor (`sops/intake.md`, step 4).

## Roles
- **Learning at Scale professor**: runs this SOP as tasks in its own channel and keeps the dossier. Administers; does not teach the area.
- **Coordinator**: routes signals here and may propose the hire.
- **Learner**: gives verdicts and approves or declines a hire.
- **New professor**: takes over the area at handoff.

## Inputs
A placed signal record with no owning professor.

## Steps
1. **Match or open the area.** If an area dossier already covers the signal, use it. Otherwise copy `templates/area-dossier.md` into the instance repo, name the area and set `status: onboarding`.
2. **Mark the signal.** In the signal record, set `area` to the area name and `professor: unowned`, set `status: routed`, and log the routing.
3. **Add the signal to the dossier.** List it under Signals with its date.
4. **Update the dossier.** Add new key terms, the best sources found, the area's horizon placement and open questions. Keep it short; depth is the professor's job.
5. **Record a first verdict.** Bring the signal to the learner for a verdict as in `sops/intake.md` step 7 and note it in the dossier. The full lesson can wait for the professor.
6. **Check the hire trigger.** A hire is due when the dossier shows three signals within 30 days, or the learner gives a Learn now verdict and wants to go deep (decision 0037). If neither, stop here until the next signal.
7. **Propose the hire.** Fill `templates/professor-hiring.md` with `status: proposed`, pointing to the dossier, and put it to the learner. If declined, log the decline and date in the dossier and stop.
8. **Hand off.** On approval, set up the professor's channel in the group of channels for the area's main horizon. Give it the dossier as its starting syllabus. Record the hire as a decision in the instance. Change `professor` in the area's signal records to the new professor, with a provenance log row for each. Set the dossier's `status: handed_off` and `owner` to the new professor, and close the area's onboarding tasks.
9. **Let go.** Keep nothing on the area. From here the professor owns it.

## Outputs
- An area dossier (`templates/area-dossier.md`), handed off or still onboarding.
- Signal records updated for the area.
- On a hire: an approved professor hiring record and an instance decision.

## Done when
The area is handed to an active professor and the Learning at Scale professor holds nothing on it, or the area is closed with a logged reason.

## Exceptions
- **Signals stop**: propose closing the area to the learner. If they agree, set the dossier's `status: closed` with one line why. Its signals keep their verdicts.
- **Fits an existing professor after all**: hand the signals and dossier to that professor and close the dossier.
- **Spans several areas**: onboard it under the area most affected and list the others as horizontal links.
- **Keeps happening**: raise a change through `sops/change-control.md`.

## Related
- Decisions 0007, 0021, 0034, 0035, 0036, 0037, 0038
- `sops/intake.md`, `templates/area-dossier.md`, `templates/professor-hiring.md`
- Glossary: unowned area, area dossier, professor, verdict
