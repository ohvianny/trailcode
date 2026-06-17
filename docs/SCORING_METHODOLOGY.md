# Harness Scoring Methodology

This document discloses the scoring rubric and aggregation formula used in optimization reports.

---

## Scoring Formula

**Final Score = 0.20 × Efficiency + 0.20 × Clarity + 0.20 × Structure + 0.20 × Maintainability + 0.20 × Agent Design**

Each dimension is scored 0–10. Final score range: 0–10.

---

## Dimension Definitions

### Efficiency (E)
- **Measurement:** Token reduction, cost-per-run improvement, fewer redundant instructions
- **Baseline:** Original instruction weight and tool overhead
- **Improvement:** Measured against prior optimization iteration
- **Scoring:**
  - 0–3: High token overhead (>50% waste), unclear cost impact
  - 4–6: Moderate overhead (30–50% waste), some cost savings
  - 7–8: Low overhead (15–30% waste), measurable cost improvement
  - 9–10: Minimal overhead (<15%), strong cost reduction or fast-path working correctly

### Clarity (C)
- **Measurement:** Wording conciseness, absence of repeated phrasing, decision philosophy specificity
- **Baseline:** Agent file prose readability and instruction obviousness
- **Improvement:** Tighter language without losing meaning
- **Scoring:**
  - 0–3: Ambiguous or contradictory; readers cannot infer intent
  - 4–6: Mostly clear, some verbose passages, occasional redundancy
  - 7–8: Clear, concise; minimal repetition, specific guidance
  - 9–10: Explicit rules, no wasted words, decision logic obvious to new reader

### Structure (S)
- **Measurement:** Logical organization, single-source-of-truth principle, modularity
- **Baseline:** Repo layout, agent file hierarchy, doc relationships
- **Improvement:** Centralization of policy, elimination of mirrors, explicit references
- **Scoring:**
  - 0–3: Scattered policies, duplicates across files, unclear hierarchy
  - 4–6: Mostly organized, some duplication, references are implicit
  - 7–8: Well-organized, minimal duplication, explicit references to canonical sources
  - 9–10: Single source of truth, no duplicates, clear pointer system, dependencies documented

### Maintainability (M)
- **Measurement:** Ease of updating rules, future-proofing, anti-duplication discipline
- **Baseline:** Effort required to propagate a change across all docs
- **Improvement:** Centralized policy, explicit maintenance rules, clear governance
- **Scoring:**
  - 0–3: High change cost (must update 5+ files), no governance rule
  - 4–6: Medium cost (update 2–3 files), some governance guidance
  - 7–8: Low cost (update 1–2 files), explicit maintenance rule codified
  - 9–10: Minimal cost (update 1 file + references), strong governance rule with enforcement mechanism

### Agent Design (A)
- **Measurement:** Clarity of agent behavior, explicit decision logic, consistency across agents
- **Baseline:** Agent file comprehensiveness and behavioral predictability
- **Improvement:** Trimmed philosophy, reduced ambiguity, clear failure modes
- **Scoring:**
  - 0–3: Ambiguous roles, implicit decision logic, inconsistent across agents
  - 4–6: Clear roles, mostly explicit logic, some inconsistency
  - 7–8: Clear roles, explicit decision logic, consistent patterns
  - 9–10: Crystal-clear behavior, no ambiguity, maximum consistency

---

## Aggregation Logic

1. Score each dimension independently (0–10)
2. Multiply each by weight (0.20)
3. Sum all weighted scores
4. Round to one decimal place

**Example:**
- E=8.7, C=8.7, S=9.2, M=9.3, A=8.6
- Final = (0.20 × 8.7) + (0.20 × 8.7) + (0.20 × 9.2) + (0.20 × 9.3) + (0.20 × 8.6)
- Final = 1.74 + 1.74 + 1.84 + 1.86 + 1.72 = **8.9**

---

## Validation Rules

- Each dimension score must be justified with evidence (cannot be asserted)
- Token count claims must include actual word counts before/after
- Cost savings must be tied to token reduction or reduced tool usage
- Score improvements >10% must cite specific changes
- Final score must not exceed average of five dimensions by >0.5 points

---

## When to Rescore

- After any structural change to `AGENTS.md` or agent files
- After adding or removing sections
- After modifying policy or governance rules
- After tool availability changes

Do not rescore based on subjective judgment alone.

