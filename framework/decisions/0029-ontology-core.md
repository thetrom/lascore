# 0029. Ontology is a core building block

- Date: 2026-12-15
- Status: accepted

## Context

Professors, skills, agents and chats must use terms the same way, or records and hand-offs drift apart. The ontology belongs to the core, not to any one professor.

## Decision

The core keeps one glossary as the ontology, in this format: one tight definition per term, bold links to other terms, and an _Avoid_ list of synonyms not to use. A glossary map links each area's or instance's own glossary back to the core glossary.

## Consequences

`framework/glossary.md` moves to this format. Areas add their own glossaries only for terms specific to them, registered in the glossary map. New or changed terms go through change control. Adapted from the glossary format in mattpocock/skills (domain-modeling).
