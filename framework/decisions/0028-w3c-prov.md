# 0028. Signal records use W3C PROV ideas as plain Markdown

- Date: 2026-12-14
- Status: accepted

## Context

Decision 0023 calls for an established provenance model. W3C PROV is the web standard for provenance and maps simply onto signals.

## Decision

Signal records use the W3C PROV model (entity: what came in or was produced; activity: what was done; agent: who did it) as plain Markdown with YAML front matter. This is a two-way door.

## Consequences

How to change the format later: raise it through `sops/change-control.md`, record a new ADR that supersedes this one, bump the core major version if existing fields are removed or renamed (minor if only added), and add a migration note to `CHANGELOG.md` so instances can convert their records.
