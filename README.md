# lascore

The core of **Learning at Scale**: a generic method for learning a fast-moving subject continuously, with every topic placed in context.

The core holds the method only. It names no learner and no subject.

## Folders

| Folder | Holds |
|---|---|
| `framework/` | The method: overview, glossary, and decisions (one ADR per decision) |
| `schemas/` | Record formats: signal record, call record, verdicts |
| `sops/` | Standard operating procedures every professor follows |
| `templates/` | Blank forms: SOP, professor hiring, area dossier, postmortem |

Every file goes in its proper folder. A file that fits none is a reason to raise a change (see `sops/change-control.md`).

## Core and instance

- **Core** (this repo): framework, SOPs, glossary, schemas, templates. Works for any subject.
- **Instance**: the core applied to one learner or organization, with its own professors, signals and calls.

Each instance lives in its own repo and names the core version it follows, for example `core: v0.1.0`. An instance moves to a newer core version when it is ready, using `CHANGELOG.md` to see what changed.

## Versions

The core uses semantic versions, recorded in `CHANGELOG.md`:

- **Major**: a change instances must migrate for, such as a schema field removed or renamed.
- **Minor**: something added, such as a new SOP, term, template or optional field.
- **Patch**: wording and fixes that change no meaning.

## Start here

1. `framework/README.md` for how the method works.
2. `framework/glossary.md` for the terms.
3. `sops/intake.md` to take one signal end to end.
