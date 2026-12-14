# SCAR-045 — Measure where the failure occurs

## The Wound

A fix passed in a harness but failed in the interactive application.

## The Trap

The harness did not contain the environment feature that triggered failure.

## The Circuit Breaker

`!SCAR-045` — Evidence from one environment is being used to promise a different one. Hold the claim.

## The Permanent Reflex

1. Identify the differing condition.
2. Reproduce or measure at the target.
3. State the environment covered by the result.
