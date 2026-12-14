# SCAR-030 — Measure time limits

## The Wound

A valid heavy test failed under parallel load because it inherited a small default timeout.

## The Trap

The suite default seemed adequate everywhere.

## The Circuit Breaker

`!SCAR-030` — A heavy test uses the default or a timeout is being treated as an application fault. Pause that conclusion.

## The Permanent Reflex

1. Measure in a full run.
2. Give heavy cases a justified margin.
3. Compare isolated and loaded behaviour when diagnosing failures.
