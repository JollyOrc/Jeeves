# SCAR-038 — Keep lookups pure

## The Wound

A lookup emitted the same warning each time a caller checked a candidate.

## The Trap

Reporting inside the lookup helped its first caller.

## The Circuit Breaker

`!SCAR-038` — A read-only caller must undo reporting side effects. Pause the workaround.

## The Permanent Reflex

1. Return status and candidates.
2. Report once where the decision is made.
3. Verify duplicate lookups do not duplicate reports.
