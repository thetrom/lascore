# 0010. Each professor is its own channel

- Date: 2026-12-14
- Status: accepted

## Context

Professors need their own space and memory so detail stays out of the coordinator.

## Decision

Each professor is its own channel in the assistant that runs the instance.

## Consequences

Hiring a professor means creating a channel and a hiring record.
