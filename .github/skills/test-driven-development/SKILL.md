---
name: test-driven-development
description: Use before implementing any task that has an acceptance criterion. Forces a failing test before any implementation code, so the test actually proves the behavior rather than describing code that already exists.
---

# Test-driven development

## When to invoke

At the start of every task that has a testable acceptance criterion. Not optional, not skipped for "small" tasks — small tasks are exactly where this discipline is skipped and where untested code accumulates.

## Process

1. **Write the test first**, based on the acceptance criterion, before any implementation exists.
2. **Run it. Confirm it fails for the right reason** — a missing function, not a typo in the test itself. A test that fails for the wrong reason is not yet a real test.
3. **Implement the minimum code to pass.** Resist adding anything the acceptance criterion didn't ask for.
4. **Run it again. Confirm it passes.**
5. **Refactor with the test still green.** Clean up naming, structure, duplication — the test is your safety net for this step.

## Failure modes

- Writing the implementation first and a test "to confirm it" afterward. This is not TDD; the test just restates what the code already does and won't catch a real regression.
- Skipping step 2 (confirming the test fails first). A test that was never seen failing might be passing by accident — checking the wrong thing, or not running at all.
- Writing implementation beyond what the acceptance criterion requires "while you're in there." That belongs in a different task.

## Output

A test that existed before the code it tests, observed failing, then observed passing. This sequence — not just "a test exists" — is what makes the result trustworthy.
