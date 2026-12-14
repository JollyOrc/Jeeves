# SCAR-031 — Move decisions out of wiring

## The Wound

A selection rule in startup glue went untested.

## The Trap

The host entry point already had access to the data.

## The Circuit Breaker

`!SCAR-031` — An entry point starts deciding outcomes. Pause adding the rule there.

## The Permanent Reflex

1. Pass host dependencies into a testable decision function.
2. Exercise the decision directly.
3. Keep an integration check for wiring.
