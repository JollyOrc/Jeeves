# SCAR-010 — Check generated joins

## The Wound

Two valid output fragments became invalid when concatenated.

## The Trap

Validity was established for each piece separately.

## The Circuit Breaker

`!SCAR-010` — Adjacent pieces can interact at an unchecked boundary. Pause acceptance.

## The Permanent Reflex

1. List boundary tokens per fragment type.
2. Probe joins through the consumer.
3. Cover discovered hazards with regression checks.
