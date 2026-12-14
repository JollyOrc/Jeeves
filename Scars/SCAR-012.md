# SCAR-012 — Verify the manual test setup

## The Wound

A tester ran an older build and got a result the current build could not reproduce.

## The Trap

A green build was treated as proof the test environment was ready.

## The Circuit Breaker

`!SCAR-012` — The installed build or fixture has not been verified. Hold handover.

## The Permanent Reflex

1. Install the intended build in the named test environment.
2. Compare artefacts.
3. Confirm starting data.
4. Give the tester the shortest reproducible steps.
