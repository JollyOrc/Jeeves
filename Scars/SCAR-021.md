# SCAR-021 — Check convergence

## The Wound

A layout rule moved the place it measured and oscillated at a page edge.

## The Trap

Cases away from the boundary settled immediately.

## The Circuit Breaker

`!SCAR-021` — A decision can change the location it reads. Hold acceptance until stability is checked.

## The Permanent Reflex

1. Sweep inputs across the boundary.
2. Inspect diagnostics and output.
3. Replace self-referential rules if they fail to settle.
