---
name: stack-conventions
description: Use when implementing or reviewing code in the project's default stack (React + Next.js, Spring Boot, MongoDB) and a decision point comes up that's easy to get wrong in a way that isn't caught by tests. Not a reference for how the frameworks work — only the specific judgment calls worth flagging.
---

# Stack conventions

## When to invoke

When a task involves one of the specific decision points below — not as a general "how does Next.js work" reference. The model already knows the frameworks; this skill exists only for the handful of choices that are easy to get wrong silently.

## Next.js — Server vs. Client Components

Default to Server Components. Reach for a Client Component only when the code genuinely needs one of: browser-only APIs, interactivity (`onClick`, `useState`), or a third-party library that requires the client runtime.

The easy mistake: marking a component `"use client"` because something deep inside it needs interactivity, when only a small leaf component actually does. This drags the client bundle wider than it needs to be. Push the client boundary as far down the tree as possible — wrap just the interactive leaf, not its whole parent tree.

After any mutation that affects cached data, make sure the relevant cache tags or paths are revalidated. A mutation that succeeds but leaves stale cached data is a silent bug — it won't fail a test that only checks the mutation itself.

## Spring Boot — transaction boundaries

The easy mistake: a `@Transactional` method calling another method on the same class, where the proxy-based transaction wrapping doesn't apply to the internal call the way it looks like it should. Verify transaction boundaries align with where rollback actually needs to happen, not just where the annotation is convenient to add.

When a transactional method calls out to an external system (HTTP call, message publish), decide explicitly whether that call should happen inside or outside the transaction boundary — and document the choice if it's not obvious. Calling an external system inside an open transaction risks holding a lock or connection open longer than necessary.

## MongoDB — indexing discipline

Before shipping any new query pattern, check whether it's covered by an existing index. The easy mistake: a query that works fine in development with a small collection and becomes a full collection scan in production. Don't add a query without confirming the index story for it — even if "the index can be added later," say so explicitly rather than leaving it implicit.

When modeling a new collection, decide embedding vs. referencing deliberately based on the access pattern (read-together data embeds; independently-updated or unbounded-growth data references) — don't default to relational habits of always referencing.

## Failure modes

- Treating this skill as a place to look up "how do Server Components work" — that's not what it's for; the model already knows this.
- Applying these conventions even when a task doesn't touch the relevant decision point.
- Skipping the explicit "decide and document" step when the answer isn't a slam-dunk default — silence here is exactly the failure mode this skill exists to prevent.

## Output

A decision made explicitly (in code comments, the phase note, or an ADR if material enough) rather than left implicit, for whichever of these decision points the task actually touched.
