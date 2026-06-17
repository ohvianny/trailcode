---
name: production-readiness-questions
description: Use before claiming a task or phase complete (as the builder, self-check), and during code review (as the reviewer, interrogation). A set of questions across user-facing, server-side, persistence, security, and reliability concerns that surface issues a happy-path read of the code would miss.
---

# Production readiness questions

## When to invoke

As the worker: near the end of a task, before running final verification, as a self-check that goes beyond "does it pass the test."

As the reviewer: during the Code Quality and Security passes, as a structured way to interrogate the code rather than just reading it top to bottom.

## The questions

Not every question applies to every change — skip what's genuinely not relevant, but check before skipping.

### User-facing layer (if this change touches UI or client behavior)
- Why might this be slow for the user? What's the slowest realistic path through it?
- Are there unnecessary re-renders, re-fetches, or repeated work this change introduces?
- What happens if the network request fails, is slow, or returns a partial result?

### Server-side layer (if this change touches request handling or business logic)
- Why might this endpoint be slow under load? What's the most expensive operation in the path?
- What happens under concurrent access — two requests touching the same resource at once?
- How does this fail, and does the failure mode leak information or leave inconsistent state?

### Persistence layer (if this change touches data storage or queries)
- Why might this query be slow? Is there an index that should exist but doesn't?
- How should this data be structured for the access patterns this feature actually needs?
- Does this introduce a read or write pattern that won't scale past current volume?

### Security (always check)
- What vulnerabilities does this change introduce or leave unaddressed?
- Is this endpoint or data access properly authorized, not just authenticated?
- Is any sensitive data now logged, exposed in an error message, or cached somewhere it shouldn't be?

### Reliability and production support (always check)
- How would this feature be monitored? What metric would tell you it's broken?
- What logs would someone need to investigate a failure here?
- What's the rollback story if this change causes a production incident?

## Failure modes

- Treating this as a checklist to rubber-stamp rather than questions to genuinely answer.
- Skipping a whole category because "probably fine" without checking whether it actually applies.
- Running this only as the reviewer and never as a self-check before claiming done — most of its value is catching issues before they reach review.

## Output

For the worker: answers folded into the phase note's Flags or Deviations sections if anything surfaces. For the reviewer: findings in the Security or Code Quality tables, with the specific question that surfaced them noted as context.
