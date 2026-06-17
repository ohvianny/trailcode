---
name: codebase-research
description: Use before any substantive design or implementation work in a repo that already has code. Inspects structure, conventions, naming, test approach, and dependencies before acting, so new work fits what exists instead of fighting it.
---

# Codebase research

## When to invoke

Before discovery proposes requirements that touch existing systems, before architect designs against an existing codebase, and before worker writes the first line of code in existing-repo mode. Skip only for genuinely greenfield work with no repo yet.

## Process

1. **Map the structure.** Top-level directories, where the entry points are, where tests live, where config lives.
2. **Identify the stack.** Languages, frameworks, package manifests, build tooling — confirm what `CLAUDE.md`'s Technology section claims is actually what's in use.
3. **Find the conventions.** Naming patterns, file organization, how errors are handled, how tests are structured — read a few representative files, don't guess from the framework's defaults.
4. **Check test approach.** What test runner, what's the assertion style, where do test files live relative to source, is there a fixture/mocking pattern already established.
5. **Check dependency management.** What's already a dependency, what version constraints exist, whether there's a lockfile policy.
6. **Look for prior related work.** Search `features/*/` for past discovery/architecture docs that touched the same area, and `docs/architecture/<area>.md` if it exists.
7. **Summarize in 3-5 bullets.** Don't dump the full file tree — state what constrains or informs the work ahead.

## Failure modes

- Assuming framework defaults apply without checking what the repo actually does.
- Reading one file and generalizing a convention from it.
- Skipping this step because "the stack is already in CLAUDE.md" — the constitution states the default, not necessarily what every file in the repo currently follows.
- Producing a research summary so long it becomes its own document instead of a quick grounding for the next step.

## Output

A short, specific summary (3-5 bullets) of what was found, attached to whichever artifact the research was for (Discovery's Codebase Context, Architecture's Codebase Context, or just internal grounding before the worker starts writing).
