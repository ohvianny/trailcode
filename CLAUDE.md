# CLAUDE.md

This is a thin compatibility entrypoint for Anthropic tools.

**Canonical constitution:** `AGENTS.md` at the repo root.

Read and follow `AGENTS.md` first, then load routed agent/skill/prompt files from:

- `.github/agents/<name>.agent.md`
- `.github/skills/<name>/SKILL.md`
- `.github/prompts/<name>.prompt.md`

This file intentionally avoids duplicating the full constitution to reduce instruction-token overhead and drift risk.
