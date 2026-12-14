# SCAR-042 — Compare release artefacts

## The Wound

Adding a development tool also changed bundled runtime code.

## The Trap

Development and runtime resolution were assumed independent.

## The Circuit Breaker

`!SCAR-042` — A dependency change is about to ship without an artefact comparison. Pause acceptance.

## The Permanent Reflex

1. Build before and after.
2. Compare hashes and contents.
3. Trace differences to resolved dependencies.
4. Confirm the intended change.
