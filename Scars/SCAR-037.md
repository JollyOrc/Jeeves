# SCAR-037 — Verify precedence

## The Wound

A tool accepted a setting but defaults overwrote it.

## The Trap

Valid input syntax was mistaken for effective configuration.

## The Circuit Breaker

`!SCAR-037` — A setting is promised without observing it affect the result. Hold the promise.

## The Permanent Reflex

1. Check merge order.
2. Pass a conspicuous non-default value through the real tool.
3. Verify that its output changes.
