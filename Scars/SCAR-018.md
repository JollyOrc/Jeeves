# SCAR-018 — Prove restoration

## The Wound

Test tooling restored a wrong file and later results became unreliable.

## The Trap

A successful restore command was taken as proof of restoration.

## The Circuit Breaker

`!SCAR-018` — A mutating run lacks identified originals or restoration evidence. Stop the run.

## The Permanent Reflex

1. Back up full relative paths.
2. Record original checksums.
3. Restore on exit.
4. Compare and invalidate results if restoration fails.
