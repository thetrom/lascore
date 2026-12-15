# 0032. How calls are reviewed

- Date: 2026-12-15
- Status: accepted

## Context

Decision 0009 says calls are evaluated over time but did not say how or when.

## Decision

Every call states what would prove it wrong. Each call is reviewed 30, 90 and 180 days after it is made. A review is a background evidence check, run without the learner, that records right, wrong or mixed with its evidence in the call record.

## Consequences

`schemas/call-record.md` sets these review dates by default. Review results feed the daily retro (0033), so a pattern of wrong calls becomes a change to raise. The schedule can change through change control.
