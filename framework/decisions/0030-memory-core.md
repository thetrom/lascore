# 0030. Memory is a core building block

- Date: 2026-12-15
- Status: accepted

## Context

Knowledge held only in a chat is lost when the session ends. Every professor and the coordinator need memory that outlives sessions and can be rebuilt from a repo (0011).

## Decision

Each instance keeps memory as a wiki: an index page plus one page per subject, linked to each other. Every claim is dated and written as history ("On 2026-12-15, X decided..."), never as "currently". A changed claim is added as a new dated claim and the old one is marked superseded. Sources are cited, not copied. A regular pass looks for contradictions, orphan pages and stale claims.

## Consequences

The memory format becomes a core schema. Chat memory tools are working space; the wiki is the record. Adapted from the chief-of-staff skill in mattpocock/skills.
