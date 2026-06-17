---
name: verification-before-completion
description: Use before claiming any task, phase, or fix is complete — and when validating someone else's "tests pass" claim. Forces actual command execution and captured output; never accept or produce a completion claim based on reasoning alone.
---

# Verification before completion

## When to invoke

Two moments:
1. **As the builder** — right before writing "task complete" or "done" anywhere.
2. **As the reviewer** — right before trusting a phase note's claim that tests pass.

## The core rule

"Tests should pass" is not verification. "I ran `pytest tests/auth/` and the output shows `12 passed, 0 failed`" is verification. The difference is whether you have actual captured output, not whether you believe the code is correct.

## Process (as builder)

1. Identify the exact verification command(s) the task's acceptance criterion implies.
2. Run them.
3. Capture the real stdout/stderr — not a summary, not a paraphrase.
4. Read the output. Does it actually show success, or does it show a skip, a partial pass, or a warning you're about to ignore?
5. Paste the captured output verbatim into the completion artifact.
6. Only now write "done."

## Process (as reviewer)

1. Open the phase note's claimed verification output.
2. Check: does the output shown actually match the claim? A claim of "all tests pass" next to output showing one skipped test is a finding, not a pass.
3. If the phase note has no captured output at all — only a prose claim — that itself is a finding. Trust nothing that isn't backed by output.

## Failure modes

- Accepting "should work" or "looks correct" as equivalent to verified.
- Running the command but pasting a paraphrase instead of the real output.
- As reviewer, reading the worker's summary instead of the worker's actual captured output.
- Declaring a multi-task phase done because most tasks verified — every task's criterion needs its own verification.

## Output

Real, pasted command output, attached to the specific claim it verifies.
