# SCAR-J-008 — Check the write target

## The Wound

A rebuild overwrote changes made after a file had been handed over.

## The Trap

A generated file still feels like the generator’s property.

## The Circuit Breaker

`!SCAR-J-008` — A target already exists, changed since the last write, or belongs to a workspace whose rules are unread. Pause the write.

## The Permanent Reflex

1. Read the local rules.
2. Check current contents and history.
3. Preserve or reconcile changes under the employer’s permissions.
4. Verify the resulting file.
