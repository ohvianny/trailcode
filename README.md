# Compound Engineering Harness

A 5-agent methodology for building software with AI coding agents (Devin, GitHub Copilot, and other agent-aware tools). Each agent has one responsibility, reads and writes artifacts to disk, and feeds durable lessons back into a shared constitution.

Four working agents (discovery, architect, worker, review) handle one feature's lifecycle. The fifth (retrospective) turns that ephemeral work into durable system documentation that survives every feature after it.

---

## Why this exists

AI coding agents fail in predictable ways: they implement before the problem is understood, make architectural decisions silently while writing code, have no feedback loop across features, and burn budget on long exploratory sessions when the work is actually bounded.

This harness separates concerns. Each agent reads a known input from disk, writes a known output to disk, and stops. You stay in control of every handoff. The **compound** part: every feature's retrospective updates the constitution and the system docs, so the next feature starts smarter than the last.

---

## Design philosophy

Agents here are designed around **behavior, not identity** — no "Act as a senior X," no fictional years of experience. Each agent is: Role, Responsibilities, Decision Philosophy, Success Criteria, Failure Modes, Process, Output. This produces more predictable behavior and less "expert theater."

The same split applies to *content*:

- **Instructions** (`AGENTS.md` canonical, `CLAUDE.md` compatibility entrypoint) — always-on rules, no trigger needed.
- **Prompts** (`.github/prompts/`) — a person invokes these deliberately, as a shortcut.
- **Agents** (`.github/agents/`) — a bounded session with a job and an artifact.
- **Skills** (`.github/skills/`) — procedures an agent loads on its own, when the task matches the skill's stated trigger.

Mindsets (judgment that should shape decisions continuously — trade-off thinking, production-readiness instincts) live inside an agent's **Decision Philosophy**, not as a skill — they don't have a discrete start/end the way a procedure does.

---

## The pipeline

```
                  ┌────────── AGENTS.md (read by every agent) ──────────┐
                  └───────────────────────┬───────────────────────┘
You ──→ [discovery] ──→ features/<slug>/discovery.md
        [architect] ──→ features/<slug>/architecture.md
        [worker]    ──→ code + features/<slug>/tasks/phase-N.md
        [review]    ──→ features/<slug>/reviews/phase-N-review.md
       (loop: worker fix-mode + re-review until approved)
        [retrospective] ──→ features/<slug>/retrospective.md
                          + diffs to AGENTS.md (and CLAUDE.md if needed),
                            docs/architecture/, docs/adr/
                          + status: shipped
```

---

## The five agents

**discovery** — arrives at a clear, testable problem definition. Doesn't propose solutions.

**architect** — designs the system and the plan. Produces ADRs (genuine trade-offs, not strawmen), a System Design where every component's failure/detection/recovery story is explicit, a task DAG with parallel groups, a Session Plan mapping tasks to actual Devin/Copilot sessions, and a Retrospective Brief. Presents three execution modes (serial / parallel / custom) for you to choose at end of session.

**worker** — implements. Normal mode reads the full architecture and builds a phase with TDD; fix mode reads only a review's self-contained brief and applies targeted changes — the ACU optimization. Uses a production-first, proportionate-complexity mindset.

**review** — evaluates in fresh context across spec conformance, security/production-readiness, and code quality. Verifies the worker's verification output is real, not assumed. Escalates design gaps to the architect; sends implementation fixes back to the worker with a self-contained brief.

**fast path (bounded exception)** — for small, low-risk changes, worker + review can run without a full discovery/architect cycle. Boundaries are defined in `AGENTS.md` → **Fast-path boundaries**. Crossing a boundary escalates to the standard pipeline.

**retrospective** — fires once the last phase is approved. The only agent that writes to durable files, and only after you sign off on every diff.

---

## The seven skills

| Skill | Loaded by | Trigger |
|---|---|---|
| `test-driven-development` | worker | Implementing any task with an acceptance criterion |
| `verification-before-completion` | worker, review | Claiming — or validating a claim — that something is done |
| `writing-adrs` | architect, retrospective | Documenting or extracting a design decision |
| `codebase-research` | discovery, architect, worker | Starting work in a repo that already has code |
| `fix-mode-brief` | review | Verdict is "Changes requested" |
| `production-readiness-questions` | worker, review | Before claiming done; during review |
| `stack-conventions` | worker, review | A decision point in the project's default stack that's easy to get wrong silently |

Each is a focused procedure, not a knowledge dump — the model already knows how React or Spring Boot work; these exist for the specific judgment calls that don't get caught by a passing test.

---

## Two layers of documentation

| Layer | What | Changes when |
|---|---|---|
| **Feature workspace** (`features/<slug>/`) | Temporal work products for one change | During that feature's lifecycle |
| **Durable system docs** (`docs/`, `AGENTS.md`, `CLAUDE.md`) | Current state of the system, by concern | At end-of-feature, via retrospective |

At feature #50, `docs/architecture/auth.md` is the truth about how auth works today. The dozen features that touched auth along the way still exist in `features/`, but you rarely need to read them.

---

## Repository layout

```
AGENTS.md
CLAUDE.md
RUNBOOK.md
README.md

.github/
  copilot-instructions.md
  agents/<name>.agent.md        (5)
  prompts/<name>.prompt.md      (5)
  skills/<name>/SKILL.md        (7)
  PULL_REQUEST_TEMPLATE/devin_pr_template.md

docs/
  architecture/<area>.md
  non-functional/<concern>.md
  adr/NNNN-<title>.md

features/<slug>/
  discovery.md, architecture.md
  tasks/, reviews/, retrospective.md
  status: draft | in-progress | shipped | archived
```

---

## Quickstart

1. Drop this folder structure at your repo root. `AGENTS.md` is the canonical constitution (React + Next.js, Spring Boot, MongoDB defaults) — adjust if your project differs.
2. Read `RUNBOOK.md`.
3. Start a feature: `discovery: <your idea>`.
4. Drive the rest from the architect's Session Plan.

---

## Rules of the harness

1. Don't skip stages by default — use fast path only for bounded low-risk work with mandatory review.
2. One phase at a time; review before the next starts.
3. Flags stop the line. No silent decisions.
4. The architect owns design — worker gaps go back to architect, not forward to review.
5. Artifacts on disk are the source of truth.
6. Only retrospective writes to durable files, only after sign-off.
7. Verification means captured output, not a claim.
