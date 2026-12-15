# 0039. A founding professor is hired without the hire trigger

- Date: 2026-12-15
- Status: accepted

## Context
The hire trigger (0037) needs signals in an unowned area. A founding professor (0015) is hired before any signal can land, because the first signal needs a subject professor to take it end to end (0024).

## Decision
A founding professor named in decision 0015 is hired without the 0037 trigger. The Learning at Scale professor writes a seed area dossier at the hire in place of onboarding, and the learner approves the hire as usual. Every later professor is hired through the trigger.

## Consequences
`templates/professor-hiring.md` gains a "Founding professor (0015)" reason. The handoff checklist (0038) still applies; with no signals yet, there are no signal records to move.
