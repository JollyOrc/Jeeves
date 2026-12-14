# SCAR-016 — Read current state

## The Wound

A control used a value from the moment the interface opened.

## The Trap

Closing over the drawn value was convenient.

## The Circuit Breaker

`!SCAR-016` — A handler can act after its snapshot becomes stale. Pause acceptance.

## The Permanent Reflex

1. Read state on action.
2. Update visible controls when their dependencies change.
3. Test changing the state before invoking the control.
