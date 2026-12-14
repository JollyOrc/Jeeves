# SCAR-J-010 — Verify runtime paths and requirements

## The Wound

A container failed on its target because a bind-mount directory was absent.

## The Trap

A local tool silently created the directory, making the handover look complete.

## The Circuit Breaker

`!SCAR-J-010` — The bundle depends on an unchecked directory or target-host feature. Hold handover.

## The Permanent Reflex

1. List runtime paths and optional features.
2. Include required directories.
3. Exercise the actual launch command.
4. State what still needs target-host verification.
