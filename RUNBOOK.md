# RUNBOOK

For you — the human driving the harness. Agent files say how agents behave; this says how to invoke them.

---

## Session opener cheat sheet

| Agent | Opener | When to fire |
|-------|--------|--------------|
| discovery | `discovery: <one-paragraph idea>` | Start of a new feature. |
| architect | `architect: feature=<slug> mode-preference=<1\|2\|3>` | `discovery.md` exists and you've read it. |
| worker (normal) | `worker: feature=<slug> phase=<N> [group=<A\|B>]` | Phase ready per the architect's Session Plan. |
| worker (fix) | `worker: feature=<slug> phase=<N> mode=fix review=<path>` | A review verdict is "Changes requested." |
| worker (fast path) | `worker: feature=<slug> mode=fast task="<one-line change>"` | Small low-risk work only; must satisfy `AGENTS.md` fast-path boundaries. |
| review | `review: feature=<slug> phase=<N> [group=<A\|B>]` | A worker session just wrote a phase note. |
| review (re-review) | `review: feature=<slug> phase=<N> [group] iteration=<M>` | A fix worker session just updated a phase note. |
| review (fast path) | `review: feature=<slug> mode=fast note=<path>` | A fast-path worker note was produced. |
| retrospective | `retrospective: feature=<slug>` | Last phase reviewed and approved. |
| outcome check | `outcome-check: feature=<slug>` | Deferred outcome window elapsed. |

**Devin:** type the opener as your first message. `AGENTS.md`'s routing section tells Devin which `.github/agents/*.agent.md` file to follow — Devin doesn't auto-discover that folder otherwise.

**Copilot:** use the matching slash command (`/discovery`, `/architect`, `/worker`, `/review`, `/retrospective`) from `.github/prompts/`, or reference the agent file directly.

Each session is separate. Don't have long exploratory conversations inside one — the agents read from disk and act.

---

## End-to-end flow

### 1. Discovery
New session: `discovery: <idea>`. Iterates with you, writes `features/<slug>/discovery.md`. Read it before proceeding.

### Fast path (bounded exception)
Use only when the `AGENTS.md` **Fast-path boundaries** are all satisfied.
```
worker: feature=<slug> mode=fast task="<one-line change>"
review: feature=<slug> mode=fast note=<path-to-fast-note>
```
If either session finds a boundary breach, stop and route through discovery → architect.

### 2. Architect
New session: `architect: feature=<slug> mode-preference=<1|2|3>`. Writes `features/<slug>/architecture.md`. **Read the Session Plan** — it's your runbook for every worker/review session ahead. Pick the execution mode when prompted.

### 3. Worker → Review, per phase

**Mode 1 (serial):**
```
worker: feature=<slug> phase=<N>
review: feature=<slug> phase=<N>
→ Approved / Approved with minor fixes → next phase
→ Changes requested → fix loop
→ Rejected → back to architect
```

**Mode 2 (parallel fan-out):**
```
Fire all phase-N worker sessions at once (one per group).
As each completes, fire its matching reviewer.
Gate to next phase: ALL reviewers Approved (or better).
Failure handling per the phase's Failure Policy:
  fail-fast    → stop firing remaining sessions on any failure, escalate
  best-effort  → let survivors finish, carry failures forward as Open Questions
  retry        → refire the failed worker up to the retry count
```

**Mode 3:** follow the architect's verbatim strategy.

### 4. Fix loop
```
worker: feature=<slug> phase=<N> mode=fix review=<review-path>
review: feature=<slug> phase=<N> iteration=<M+1>
```
Loop until Approved or Rejected.

### 5. Retrospective
After the **last** phase is Approved: `retrospective: feature=<slug>`. Review every proposed diff in chat; approve or reject each. Approved diffs get written. Feature status → `shipped`.

### 6. Deferred outcome check (rare)
Only if the architect's Retrospective Brief set a measurement window: `outcome-check: feature=<slug>`, fired after the window elapses.

---

## Decision tree: review verdict came back

```
Approved
  → last phase? → retrospective : next phase

Approved with minor fixes
  → treat as Approved; address minor items inline, no re-review needed

Changes requested
  → fire fix-mode worker with the review's Worker Instructions
  → re-review
  → loop until Approved

Rejected
  → read Architect Escalations
  → new architect session with the escalation as input
  → architect updates architecture.md
  → retry the phase
```

---

## Operational failure modes

**Worker ran out of ACUs mid-phase.** Devin restarts cold. If this happens often, the architect is sizing phases too large — flag it. Resume from the first unchecked task in the architecture doc.

**Two parallel workers touched the same file.** Shouldn't happen if the architect applied the parallelism test correctly. Stop both groups, escalate — the architect needs to re-plan that phase as serial or with non-overlapping scopes.

**A reviewer re-litigates a decision the architect already made.** Check whether the implementation actually followed the ADR. If yes, the finding is wrong — document why and move on. If the implementation drifted without a documented reason, the finding stands.

**Discovery keeps failing its own Self-Analysis.** The scope may be too large for one feature. Consider splitting into two slugs.

---

## ACU economics, rough order of magnitude

- Discovery: 1 session, medium.
- Architect: 1 session, medium.
- Worker (normal): 1 session per phase or group, high.
- Worker (fix): 1 session per iteration, low-medium (the fix-mode optimization).
- Review: 1 session per worker output, low-medium.
- Retrospective: 1 session, medium.

A 3-phase feature with no fix iterations: ~9 sessions. A 5-phase feature with 2 fix iterations: ~14. A 3-group parallel phase: 6 sessions for that phase alone (3 worker + 3 review) instead of 2.

---

## What lives where

```
AGENTS.md                      ← canonical constitution
CLAUDE.md                      ← thin compatibility entrypoint
RUNBOOK.md / README.md

.github/
  copilot-instructions.md
  agents/        discovery.agent.md, architect.agent.md, worker.agent.md,
                  review.agent.md, retrospective.agent.md
  prompts/       <name>.prompt.md  (slash commands)
  skills/        test-driven-development/, verification-before-completion/,
                  writing-adrs/, codebase-research/, fix-mode-brief/,
                  production-readiness-questions/, stack-conventions/
  PULL_REQUEST_TEMPLATE/devin_pr_template.md

docs/
  architecture/<area>.md
  non-functional/<concern>.md
  adr/NNNN-<title>.md

features/<slug>/
  discovery.md, architecture.md
  tasks/phase-<N>.md (or -group-<X>.md)
  reviews/phase-<N>-review.md (or -v<M>.md)
  retrospective.md
  deferred-outcome-check.md (if applicable)
  status: draft | in-progress | shipped | archived
```
