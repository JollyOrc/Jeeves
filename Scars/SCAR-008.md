# SCAR-008 — Verify third-party calls

## The Wound

An incorrect argument produced a blank render and the dependency was blamed.

## The Trap

A familiar API shape was inferred from a similar example.

## The Circuit Breaker

`!SCAR-008` — A call uses guessed arguments or returns blank output. Pause the dependency claim.

## The Permanent Reflex

1. Check documented types or source.
2. Reproduce with a minimal valid call.
3. Inspect output via an independent check.
