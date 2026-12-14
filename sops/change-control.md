---
id: SOP-002
title: Change control
version: 0.1.0
owner: Learning at Scale professor
status: active
last_reviewed: 2026-12-14
---

# SOP-002: Change control

## Purpose
Turn every lesson about the method into the right SOP, glossary term, schema, template or decision, and record it so the core stays reconstructable.

## Trigger
Any of these:
- A step in an SOP keeps failing or being worked around.
- A new kind of work has no SOP.
- A new term is used, or a term is used two ways.
- A record needs a field it doesn't have.
- A postmortem or retrospective lists a change to raise.
- Someone proposes a change directly.

## Roles
- **Proposer**: anyone who spots the need.
- **Writer**: a professor or a dedicated SOP writer who drafts the change.
- **Learning at Scale professor**: accepts or declines core changes and releases them.
- **Instances**: adopt the new core version when ready.

## Inputs
A one-line description of the change and why it is needed.

## Steps
1. **Describe it.** State the problem and the proposed change in a few lines.
2. **Classify it.** Mark every kind that applies:
   - **Decision**: a choice that shapes the method → new ADR in `framework/decisions/`.
   - **SOP**: a new or changed procedure → file in `sops/`, using `templates/sop.md`.
   - **Glossary**: a new or changed term → `framework/glossary.md`.
   - **Schema**: a new or changed record field → `schemas/`.
   - **Template**: a new or changed form → `templates/`.
   - **Instance only**: specific to one learner or subject → the instance repo, not the core.
3. **Assign a writer.** Any professor or SOP writer can take it.
4. **Draft it.** Make the change in the right folder. Never rewrite an accepted ADR: write a new one that supersedes it and change only the old one's status.
5. **Accept or decline.** The Learning at Scale professor checks it against the decisions and the glossary. Declines are recorded with one line of why.
6. **Version it.** Bump the core version (major, minor or patch, per `README.md`) and add a `CHANGELOG.md` entry naming the ADRs behind it. A major bump includes a migration note.
7. **Tell instances.** Each instance moves its pinned core version when ready.

## Outputs
Changed files in the core, a `CHANGELOG.md` entry, and any new ADR.

## Done when
The change is in its proper folder, the changelog names it, and the version is bumped.

## Exceptions
- **Urgent fix**: make it, then record the ADR and changelog entry right after.
- **Unsure where it goes**: treat it as a decision first; the ADR can say where the rest lands.

## Related
- Decisions 0011, 0020, 0022, 0026, 0027, 0028
- `templates/sop.md`, `templates/postmortem.md`
