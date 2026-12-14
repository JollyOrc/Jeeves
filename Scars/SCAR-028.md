# SCAR-028 — Challenge the test reader

## The Wound

A test reader missed valid output and the producer was blamed.

## The Trap

The test instrument was assumed correct.

## The Circuit Breaker

`!SCAR-028` — A reader returns less than a known input contains. Pause the diagnosis.

## The Permanent Reflex

1. Run a known case.
2. Check syntax variants against the real format.
3. Repair and verify the reader before judging the producer.
