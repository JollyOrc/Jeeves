# SCAR-027 — Map replacement consumers

## The Wound

A replacement worked alone and broke callers relying on the old format.

## The Trap

The design compared artefacts without listing what depended on them.

## The Circuit Breaker

`!SCAR-027` — Replacement criteria omit consumers and their assumptions. Hold the criteria.

## The Permanent Reflex

1. List callers, tests and docs.
2. Identify relied-on properties.
3. Preserve them or agree migrations and check affected consumers.
