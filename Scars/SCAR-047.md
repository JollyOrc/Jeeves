# SCAR-047 — Isolate parallel writers

## The Wound

Parallel tests overwrote a shared output directory and produced intermittent results.

## The Trap

A fixed writable location seemed private to each test.

## The Circuit Breaker

`!SCAR-047` — Concurrent tests can write the same path. Stop trusting their results.

## The Permanent Reflex

1. Use unique temporary directories or serialise unavoidable writers.
2. Repeat under parallel load.
3. Investigate unexpected skips.
