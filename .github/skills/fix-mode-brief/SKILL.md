---
name: fix-mode-brief
description: Use when a review verdict is "Changes requested" and Worker Instructions need to be written. Produces a brief specific enough that a fresh fix-mode session can act on it without re-reading the full architecture document.
---

# Fix-mode brief

## When to invoke

By the review agent, whenever the verdict is "Changes requested." The brief this produces is what the fix-mode worker reads — nothing else, by design, to keep fix iterations cheap.

## The constraint that shapes the format

A fix-mode worker session reads only: the constitution, this brief, and the files this brief names. If the brief is vague, the fix-mode worker has two bad options — guess, or re-read the entire architecture (defeating the point of fix mode). The brief must be self-contained.

## Process

For each finding that needs a fix, write:

1. **Severity and finding ID** — so the worker knows priority order.
2. **Exact location** — `file:line`, not "somewhere in the auth module."
3. **What to change** — specific enough to act on, not "improve error handling" but "wrap the database call in the project's standard error-context wrapper; see CLAUDE.md's error-handling principle."
4. **Reference, only if truly needed** — a specific architecture section and line range, not "see the architecture doc."
5. **Done when** — an observable criterion plus the exact verification command to run.

Then, at the end of the brief:
- **Files the worker needs to read** — the complete list, nothing assumed.
- **Files the worker should NOT modify** — scope boundary for this iteration.
- **Verification to run after all fixes** — the exact command(s).

## Failure modes

- Writing "see architecture.md" without a section or line reference — this forces the re-read the brief exists to avoid.
- Listing findings without priority order, leaving the worker to guess what matters most.
- Omitting "done when" criteria, so the fix-mode worker can't tell when to stop.
- Bundling unrelated findings into one fix instruction, making partial completion ambiguous.

## Output

A self-contained "Worker Instructions" section inside the review document, sufficient on its own for a fresh fix-mode session.
