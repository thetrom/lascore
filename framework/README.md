# The method

Learning at Scale keeps many topics in view at once and places each one in context, instead of following a stream of disconnected headlines. The hard part is knowing where to put focus while the subject moves.

## Horizons

Everything is read through three horizons:

- **H1, Know now**: what matters right now and is picking up steam. Why it matters now comes before how to use any one tool.
- **H2, Clear path**: what will happen; the direction is known and working its way through. The skill is seeing the whole picture across opinions and hype.
- **H3, Think differently**: where it is all going. No right answers, only possibilities.

There is no fixed effort split across horizons. Signals decide.

## The flow of a signal

1. **Signal**: anything brought in to understand, from anywhere. It gets a record and keeps its provenance.
2. **Placement (top-down)**: a short read of what the signal means for H3, H2 and H1. Not every signal reaches every horizon.
3. **Routing**: the signal goes to the professor that owns its area.
4. **Lesson (bottom-up)**: the professor teaches it. H1: what it is and how it works. H2: where it fits and what it could change soon, or whether it is hype. H3: how it could change things.
5. **Verdict**: Learn now, Watch, Park or Fad.
6. **Call**: where the signal is judged important or hype, a dated call is recorded and reviewed later.

Proof of learning is the learner saying with confidence "I understand this and how it fits", then giving a verdict.

The steps are in `sops/intake.md`. The records are in `schemas/`.

## Living syllabus

The syllabus is a curriculum that keeps updating, loosely modeled on a university. It is split into **areas**, each owned by a **professor**, with both views:

- **Vertical**: deep in one area.
- **Horizontal**: how areas connect.

Professors build their own areas' syllabus.

A topic that signals land in before any professor owns it is an **unowned area**. The Learning at Scale professor onboards it with `sops/area-onboarding.md` and keeps an **area dossier**. A professor is hired when three signals land in the area within 30 days, or the learner gives a Learn now verdict and wants to go deep; the hire takes the dossier as its starting syllabus. A founding professor is hired without this trigger, from a seed dossier (decision 0039).

## Roles

- **Coordinator**: the main conversation. Routes signals, keeps the big picture across professors, delegates, keeps its own context light.
- **Professor**: an ongoing subject matter expert for one area, in its own channel. Hired as needed with `templates/professor-hiring.md`.
- **Learning at Scale professor**: owns the core (framework, SOPs, glossary, schemas, templates) and runs retrospectives with the other professors. It administers how learning works; it is not a learner.

Every professor follows the same SOPs, so a new professor learns the system, not other professors.

## Calls

A call is a dated judgment that a signal is important or hype. Calls are reviewed over time to learn whether they were right.

## Core and instance

The core is generic and works for any subject. An instance applies it to one person or organization, in its own repo pinned to a core version. Everything must be reconstructable from the repos.

## Change

Every change is weighed as a possible new or updated SOP, glossary term, schema or decision, and recorded through `sops/change-control.md`.
