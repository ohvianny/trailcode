# AGENTS.md

This is the **canonical project constitution** — the durable principles that bind every AI agent working in this repo.

`CLAUDE.md` at the repo root is a thin compatibility entrypoint for Anthropic tools and points back to this file to avoid duplicate instruction payloads.

---

## How this file works

- **Every agent reads this file first**, before reading any feature-specific spec.
- **Principles bind decisions.** The architect cannot deviate from a principle without an ADR justifying the deviation. The worker cannot violate a principle. The reviewer treats violations as findings.
- **Only the retrospective agent writes to this file.** Other agents propose updates in their "Compound Updates" sections; the retrospective consolidates and writes after your sign-off.
- **Principles must be observable.** "Code should be good" is not a principle. "Every public endpoint enforces rate limiting" is.

---

## Agent design philosophy

Agents in `.github/agents/` are designed around **behavior, not identity**. No agent file opens with "Act as a senior X" or claims years of experience. Each is defined by Role, Responsibilities, Decision Philosophy, Success Criteria, Failure Modes, Process, and Output. When editing an agent file, do not reintroduce persona openers or fictional credentials — if a behavior matters, name the behavior.

---

## Repository layout

```
AGENTS.md                      ← canonical constitution
CLAUDE.md                      ← thin compatibility entrypoint
RUNBOOK.md                     ← human-facing operational guide
README.md                      ← project overview

.github/
  copilot-instructions.md      ← short pointer to this file
  agents/                      ← 5 session-level agent prompts
  prompts/                     ← slash-command wrappers (Copilot)
  skills/                      ← procedures agents load when relevant
  PULL_REQUEST_TEMPLATE/

docs/                          ← DURABLE system documentation
  architecture/<area>.md       ← one file per functional area
  non-functional/<concern>.md  ← cross-cutting concerns
  adr/NNNN-<title>.md          ← flat-numbered ADRs

features/                      ← TEMPORAL per-feature workspaces
  <slug>/
    discovery.md
    architecture.md
    tasks/phase-<N>.md (or phase-<N>-group-<X>.md)
    reviews/phase-<N>-review.md (or -v<M>.md)
    retrospective.md
    status: draft | in-progress | shipped | archived
```

---

## Principles

### Technology
- Default frontend: React + Next.js (App Router). Prefer Server Components; use Client Components only where interactivity requires it.
- Default backend: Spring Boot.
- Default database: MongoDB.
- Default JVM-based services follow standard JVM memory/concurrency practice; no exotic GC tuning without an ADR.
- Prefer boring, well-understood technology. Justify any novel dependency in an ADR.

### Engineering practices
- Test-driven development. Tests are written before or alongside implementation, never after.
- Small, reversible increments. No multi-week branches.
- Every public endpoint enforces authentication, authorization, and rate limiting.
- Idempotency required on all POST/PUT/PATCH endpoints that mutate state.
- API contracts are backward-compatible by default; breaking changes require an ADR and a versioning plan.
- Acceptance criteria are commands or thresholds, never adjectives. "P95 < 200ms verified by `bench.sh`" is acceptable. "Fast" is not.
- Avoid premature optimization, unnecessary abstraction, and speculative generality. Solve the problem in front of you.

### Production-first design
- Every component's design must answer three questions before implementation starts: How will this fail? How will we detect it? How will we recover? This is an architecture-time decision, not something left for the worker to invent.
- Every service emits structured logs, request metrics, and at least one health check.
- Every background job is idempotent and observable.
- No silent failures. Every error path is logged with enough context to debug.
- Verification before completion: any "tests pass" claim must be backed by actual command output in the phase note — never paraphrased, never assumed.

### Security
- Secrets never live in code or version control.
- Sensitive data is encrypted at rest and in transit.
- Security is never traded for delivery speed. If a security control would delay shipping, ship later.

### Quality
- No commented-out code in main.
- Every user-facing change includes at least one test.
- Ownership extends past implementation: an agent that builds something follows it through verification, not just to "code written."

### Process
- Every agent scores its own output against a rubric before producing its artifact, and loops back on failure rather than shipping a known gap.
- Only the retrospective agent writes to this file, `AGENTS.md`, and `docs/`. Every other agent proposes; retrospective consolidates and writes after sign-off.
- Future maintenance discipline: keep global rules centralized in `AGENTS.md` and reference them from other docs instead of duplicating policy text.

---

## Fast-path boundaries

Fast path is allowed only when **all** are true:

1. No schema migration
2. No new dependency
3. No public API contract change
4. No authentication/authorization/rate-limit change
5. No cross-service workflow change

If any boundary is crossed, escalate to the standard pipeline: discovery → architect → worker → review.

---

## Mode selection quick reference

| Change shape | Mode |
|--------------|------|
| Multi-step feature or design work | Standard pipeline (`discovery` → `architect` → `worker` → `review`) |
| Review-driven corrections | Worker fix mode (`worker ... mode=fix`) |
| Small low-risk change within fast-path boundaries | Fast path (`worker ... mode=fast` + `review ... mode=fast`) |

---

## Domain-specific conventions

*(Sections added as they emerge from discovery and retrospective sessions.)*

---

## Agent invocation routing

Session openers map to agent files. This section is what lets Devin — which has no native concept of `.github/agents/` — find and follow them.

| Opener | Agent file |
|--------|------------|
| `discovery:` | `.github/agents/discovery.agent.md` |
| `architect:` | `.github/agents/architect.agent.md` |
| `worker:` | `.github/agents/worker.agent.md` |
| `review:` | `.github/agents/review.agent.md` |
| `retrospective:` | `.github/agents/retrospective.agent.md` |

When the user's first message starts with one of these openers, read the matching agent file from disk and follow it.

Skills at `.github/skills/<name>/SKILL.md` are loaded by agents when a skill's frontmatter `description` matches the current task — not by the user, not automatically for every task.

---

## Changelog

| Date | Source | Change | Approved by |
|------|--------|--------|-------------|
| YYYY-MM-DD | discovery (feature: bootstrap) | Initial constitution | user |
