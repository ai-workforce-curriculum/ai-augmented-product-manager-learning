# Why Agent Design Is a PM Artefact

> **Chapter 1 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

Mod-001 taught the per-task delegation call. This module is what happens when the delegation hardens into a shipped artefact — an *agent* with its own tools, its own runtime, its own escalation path — and the per-task reflex becomes a design surface that the rest of the team will build against.

## Motivation

The delegation rubric from mod-001 runs at the pace of a PM's week — score, decide, move on. An agent runs at the pace of production — thousands of decisions a day, most of them past the point where a human sees them. The same four variables are still underneath (verifiability, context availability, reversibility, judgment load), but they are no longer being read by you on a case-by-case basis. They are being pre-encoded into:

- An autonomy tier, which fixes who acts and who reviews.
- A spec, which fixes what the agent can and cannot do.
- Escalation rules, which fix when a human gets pulled in.
- An audit trail, which fixes what evidence survives the run.

Those four things are **the materialised form of the delegation decision**. Somebody is going to write them down. The question this module answers is: which of them does the PM own, and how do you write them well enough that engineering, legal, QA, and support can build the rest around them?

## The surface is the delegation decision, shipped

Think about a support-ticket triage agent. A PM's delegation decision — "tickets like this go to the model; tickets like that stay with a human" — lives in two places once the agent exists:

- In the **classifier's threshold**. A number in a config says: above 0.82 confidence, auto-resolve; below, hand off. That number is the delegation call, hard-coded.
- In the **review surface** the human reviewer sees. Items above the threshold either never appear, or appear only in a weekly audit. Items below appear as a queue item with context, an explanation, and affordances. That surface is the delegation call, made usable.

Change the threshold, change the delegation. Change the review surface, change which calls the human actually catches. These are product decisions, not platform-engineering decisions — they shape what customers experience, what reviewers can keep up with, and what the company is on the hook for.

## What the PM owns (and what the PM does not)

This module is built around a specific division of labour. The AI-Augmented PM **specifies and reviews** the following:

- **Autonomy tier per workflow step** — which of the four tiers (Chapter 2) applies.
- **The five-slot spec** — job description, tool access, decision boundaries, escalation path, success measures (Chapter 5).
- **The review surface** — the UX a human reviewer sees when the agent hands off (Chapter 7).
- **Escalation triggers** — the conditions the agent itself raises a hand under (Chapter 8).
- **Audit-trail requirements** — what every action logs, where it lives, who reads it (Chapter 8).

The PM does **not** build:

- Orchestration code and planner loops.
- Tool-router internals and sandbox boundaries.
- Model-gateway implementation, retry and routing logic, PII redaction.
- Eval harnesses, offline test infrastructure, model-serving.

Those live with the `applied-ai-engineer` and `agentic-ai-engineer` peer tracks. The PM's job is the specification and the review — enough runtime literacy (Chapter 6) to make trade-offs with engineering, not enough to pretend to be one.

Getting this boundary right is a load-bearing habit of the role. PMs who stray into prescribing the orchestration code stop being listened to by engineering. PMs who abdicate the surface-level decisions ("you decide the autonomy tier, I'll just write the spec") end up with agents that technically shipped and functionally don't serve anyone.

## Where this module sits in the track

Mod-001 is upstream — the per-task delegation reflex. If you have not run Exercise 01 of mod-001 recently, do that before Exercise 02 of this module; the spec work here assumes the triage is a reflex.

- **[Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)** gives you the eval pipeline that the review surface's correction signal feeds into. Review-surface design and eval design are two ends of the same loop.
- **[Mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md)** gives you the briefing and PRD craft that produces a usable five-slot spec. A spec is a PRD with four of its five sections pointed at an agent runtime instead of a sprint team.
- **[Mod-005](../mod-005-ai-product-strategy-and-roadmap/README.md)** is the strategic layer — where on the copilot-to-agent continuum your product bets live, and which agents are even worth building.
- **[Mod-009](../mod-009-responsible-ai-at-product-scope/README.md)** deepens the regulatory framing (NIST AI RMF, EU AI Act, disclosure norms) that this module's audit-trail chapter treats at the agent level.
- **[Mod-010](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** covers the hand-off from specification to implementation that this module's role-boundary language is pointing at.

## What you will walk out of this module able to do

By the end of the nine chapters and four exercises, you should be able to:

1. Pick an autonomy tier deliberately per workflow step — and notice when a single workflow needs different tiers for different steps.
2. Decide, with a cheap heuristic, whether a given workflow genuinely needs an agent or whether a deterministic pipeline would ship faster, run cheaper, and fail more legibly.
3. Write a five-slot agent spec compact enough that an engineer can start building from it and a QA reviewer can start writing eval cases from it.
4. Specify a human review surface as a product, not a bolt-on queue — with action context, affordances, reviewer workload calibration, and a learning loop.
5. Install agent-triggered escalation rules (confidence under threshold, tool-use budget exceeded, policy category match) that raise the right hands at the right time without flooding the queue.
6. Specify an audit trail that satisfies both internal review and whichever regulatory regime applies to the product.

Everything else is practice — which is what the four exercises at the end of the chapter sequence are for.

## Summary

- The delegation rubric from mod-001 hardens into shipped artefacts the moment the delegation is to an agent — an autonomy tier, a spec, an escalation path, an audit trail.
- The PM owns the specification and review of those artefacts. The engineer owns the runtime that implements them. That boundary is load-bearing.
- This module teaches how to write each of those artefacts well enough that the rest of the team can build and defend them.

Next: [Chapter 2 — The Four Autonomy Tiers](02-the-four-autonomy-tiers.md).
