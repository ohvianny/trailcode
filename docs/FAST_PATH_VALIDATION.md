# Fast-Path Risk Management & Validation Strategy

---

## Fast-Path Classification Rubric

**GATE: Can this task use fast-path mode?**

Answer each question. If **any** question is "❌ No", escalate to standard pipeline.

| # | Question | Yes ✅ | No ❌ | Evidence Required |
|----|----------|--------|-------|-------------------|
| 1 | No schema migration? | Proceed | Escalate | `git diff` shows no migration files |
| 2 | No new dependency? | Proceed | Escalate | `package.json` / `pom.xml` unchanged |
| 3 | No public API contract change? | Proceed | Escalate | Endpoint signatures identical |
| 4 | No auth/rate-limit/permission change? | Proceed | Escalate | Security layer untouched |
| 5 | No cross-service workflow change? | Proceed | Escalate | Inter-service calls unchanged |
| 6 | Single file or tight module? | Proceed | Escalate | Changes localized to ≤3 files |
| 7 | Acceptance criteria are simple? | Proceed | Escalate | Criteria are boolean (not subjective) |
| 8 | No new failure modes introduced? | Proceed | Escalate | Error paths unchanged or simpler |

---

## Fast-Path Process (Reduced Checkpoints)

### ✅ KEEP:
- TDD: write tests before code
- Verification: run tests and show output
- Commit per task with clear message

### ⏭️ REDUCE (but don't skip):
- Intent reporting: every 5 tasks instead of every task
- Architecture consultation: read only the touched sections
- Production-readiness questions: security & reliability only, skip operational/user-facing

### ❌ NEVER SKIP:
- Acceptance criterion verification
- Test coverage for the change
- Error handling in failure paths

---

## Fast-Path Risk Assessment

**Risk Level: LOW-MEDIUM**

| Risk | Mitigation |
|------|-----------|
| Silent failures (tasks misclassified) | Decision tree gate (above); mandatory evidence collection |
| Loop detection weakness (fewer checkpoints) | Commit-per-task discipline; verifiable output always |
| Incomplete verification | Required: all acceptance criteria tested and output shown |
| Scope creep (looks small, isn't) | File count cap (≤3 files); if breached, escalate |

---

## Consistency Validation for AGENTS.md

**Run before committing any constitution change:**

```bash
# 1. Check fast-path boundaries are identical across all references
grep -n "no schema migration" AGENTS.md .github/agents/*.md RUNBOOK.md README.md
# Expected: All matches identical

# 2. Check fast-path decision logic exists in worker.agent.md
grep -A 20 "Fast mode (bounded exception path)" .github/agents/worker.agent.md
# Expected: Explicit reference to AGENTS.md boundaries

# 3. Check CLAUDE.md points to AGENTS.md
grep -A 3 "Canonical constitution" CLAUDE.md
# Expected: Line says "AGENTS.md at the repo root"

# 4. Check maintenance rule is in AGENTS.md Process section
grep "Future maintenance discipline" AGENTS.md
# Expected: Found in Process section
```

**Automated Validation Checklist:**
- [ ] All "fast-path boundaries" references point to `AGENTS.md` section
- [ ] CLAUDE.md compatibility text exactly mirrors current pointer
- [ ] No new policy exists in agent files that's not in AGENTS.md
- [ ] All references to AGENTS.md use consistent format

---

## What This Solves

| Meta-Review Finding | Mitigation |
|---------------------|-----------|
| Fast-path criteria are vague | ✅ Decision tree gate with 8 explicit questions |
| No risk guardrails | ✅ Explicit risk/mitigation table |
| Single point of failure (AGENTS.md) | ✅ Automated validation suite |
| Loop detection weakness | ✅ Commit-per-task + verification requirement |
| Unclear trade-offs | ✅ Explicit "KEEP / REDUCE / NEVER SKIP" table |

