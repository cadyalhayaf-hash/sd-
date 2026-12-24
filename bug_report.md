# Bug Report

**Title:** Order below 100 SAR shows "ready" instead of "on_hold"

**Description:** order_status compared the total with MIN_PEOPLE instead of MIN_ORDER_SAR.

**Steps to reproduce:**

1. Use the old version of rules.py.
2. Call order_status(99).

**Expected result:** "on_hold"

**Actual result:** "ready"

**Severity:** High

**Related issue:** #1

## Test results

| Test | Input | Expected | Before fix | After fix |
|---|---|---|---|---|
| TC1 | can_create(2, 100) | True | Pass | Pass |
| TC2 | can_create(2, 99) | False | Pass | Pass |
| TC3 | order_status(99) | "on_hold" | Fail | Pass |
| TC4 | order_status(100) | "ready" | Pass | Pass |
