# SCAR-006 — Gate the release on tests

## The Wound

Known failures shipped because a release command ignored the test result.

## The Trap

A manual check or filtered console output looked sufficient.

## The Circuit Breaker

`!SCAR-006` — The required checks are stale or failing. Stop the release.

## The Permanent Reflex

1. Define the required set for the phase.
2. Use its real exit status.
3. Demonstrate that a failure blocks the release.
4. Retain evidence.
