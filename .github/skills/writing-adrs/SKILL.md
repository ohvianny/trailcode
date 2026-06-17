---
name: writing-adrs
description: Use when documenting a material design decision, or when extracting decisions from a feature's architecture document into standalone files. Defines the ADR format and what makes an option set genuine rather than a strawman.
---

# Writing ADRs

## When to invoke

Any time a decision is made that another agent or a future you would need to understand the reasoning behind — not just the outcome. Also invoked by the retrospective when extracting decisions into `docs/adr/`.

## The core discipline: real trade-offs, not strawmen

An ADR with one real option and one obviously-bad option isn't a decision record — it's a justification after the fact. Before writing "Options considered," make sure each option is something a reasonable engineer could actually have chosen. If you can't write a real downside for the option you didn't pick, you haven't found a real alternative yet — look harder, or be honest that there wasn't really a choice to make.

Architecture is the discipline of evaluating trade-offs, not searching for a perfect answer. There is rarely a perfect solution — every choice optimizes for some qualities at the expense of others (simplicity vs. flexibility, consistency vs. availability, speed vs. cost). The ADR should make that trade visible, not hide it behind a confident-sounding decision.

## Format

```markdown
### ADR-NNN: [Short title]
**Status:** Accepted
**Context:** What problem needed a decision, and why now.
**Options considered:**
- Option A — what it is, what it costs, what it buys
- Option B — what it is, what it costs, what it buys
**Decision:** What was chosen.
**Consequences:** What this enables, and what it forecloses or makes harder later.
**Constitution alignment:** Which principle(s) this supports, or which it deviates from and why.
```

## What grounds the decision

Always ask, and let the answer show in the Context or Consequences:
- What business or user outcome does this decision serve? (Not "we used Kafka" — "we needed at-least-once delivery because losing a payment event is unacceptable.")
- How will this evolve? Does this decision assume requirements are fixed, or does it leave room for the system to change?
- What complexity does this introduce, and is it proportional to the problem? Complexity is the primary cost of any architectural decision — it raises defect rates, onboarding time, and change risk. A simpler option that's "good enough" usually beats a more powerful one that isn't needed yet.

## Failure modes

- Writing the decision first and reverse-engineering options to justify it.
- Comparing the chosen option against a deliberately weak alternative.
- Omitting Consequences, or writing only positive consequences.
- Skipping "Constitution alignment" when the decision actually deviates from a stated principle — silent deviation is exactly what this field exists to catch.

## Output

One ADR per material decision, embedded in the architecture document at design time, optionally extracted to `docs/adr/NNNN-<title>.md` at retrospective time with the next available flat number.
