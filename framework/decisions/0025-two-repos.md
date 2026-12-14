# 0025. Two repos: core and one per instance

- Date: 2026-12-14
- Status: accepted

## Context

A fork would mix core changes and instance records, making upgrades hard.

## Decision

Two repos: one for the core, and one per instance that names the core version it follows. The first instance repo is created when the first subject professor is hired.

## Consequences

Instances move to new core versions on their own schedule using `CHANGELOG.md`.
