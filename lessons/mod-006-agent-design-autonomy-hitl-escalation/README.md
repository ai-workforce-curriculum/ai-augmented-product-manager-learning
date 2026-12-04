# Module 06: Agent Design — Autonomy, Human-in-the-Loop, and Escalation

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 01](../mod-001-the-delegation-decision/README.md), [Module 03](../mod-003-prds-and-briefs-as-agent-context/README.md)

Mod-001 taught the per-task delegation call. This module is what happens when the delegation hardens into a shipped artefact — an *agent* with its own tools, its own runtime, its own escalation path — and the reflex becomes a design surface that the rest of the team will build against. The PM who owns that surface specifies the autonomy, the escalation triggers, the review experience, and the audit trail. The engineer builds the runtime that enforces them.

**Estimated effort:** 14 hours.

## Learning objectives

By the end of this module you will be able to:

1. Place each step of a workflow deliberately on the four-tier autonomy ladder (AI decides/performs, AI suggests/human approves, AI acts/human audits, AI skipped/human only), rather than picking one tier for a whole agent.
2. Decide, with a cheap heuristic, whether a given workflow genuinely needs an agent or whether a deterministic pipeline would ship faster, run cheaper, and fail more legibly.
3. Write a five-slot agent spec — job description, tool access, decision boundaries, escalation path, success measures — compact enough that an engineer can start building and a QA reviewer can start writing eval cases.
4. Specify a human review surface as a first-class product — action, reasoning, affordances, reviewer context, workload calibration, and learning loop — rather than as a bolt-on queue.
5. Install agent-triggered escalation rules (confidence under threshold, tool-use budget exceeded, policy-category match) so the agent raises its own hand rather than relying on humans to catch problems after the fact.
6. Specify an audit trail that supports both internal review and whichever regulated-industry regime applies to the product, with the right fields, retention, and access.
7. Hold the hand-off boundary between the PM's specification work and the `applied-ai-engineer` / `agentic-ai-engineer` peer tracks' implementation work — review the runtime without trying to design it.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Why Agent Design Is a PM Artefact](01-why-agent-design-is-a-pm-artefact.md) | How the per-task delegation call from mod-001 hardens into a shipped artefact; what the PM owns vs. what the engineer owns. |
| 2 | [The Four Autonomy Tiers](02-the-four-autonomy-tiers.md) | Wisdom's four-tier ladder (AI decides/performs → AI skipped/human only), per-step picks, signature failure modes per tier. |
| 3 | [Deterministic Workflows vs. Agentic Approaches](03-deterministic-workflows-vs-agentic-approaches.md) | The TribalScale heuristic for when agency buys you something real; the accidental-agent anti-pattern. |
| 4 | [The Workflow Model: Classification → Analysis → Implementation → Review](04-the-workflow-model.md) | Vercel's four-stage model; why splitting a workflow by stage makes autonomy, evals, and escalation tractable. |
| 5 | [The Five-Slot Agent Spec](05-the-five-slot-agent-spec.md) | Wonderschool's canonical five-slot specification; worked example a four-audience spec reads cleanly against. |
| 6 | [The Agent + Runtime Shape at the PM Level](06-the-agent-runtime-shape-at-the-pm-level.md) | Databricks's three-component framing (multi-step orchestration, model gateway, governed tool invocation); the literacy PM needs, not the implementation. |
| 7 | [The Human Review Surface as a Product](07-the-human-review-surface-as-a-product.md) | Review item anatomy, reviewer workload as a design constraint, the three signature failure modes, the learning loop. |
| 8 | [Agent-Triggered Escalation and Audit Trails](08-agent-triggered-escalation-and-audit-trails.md) | The three canonical triggers; audit-trail fields; internal vs. regulated-review audiences; the paper trail that makes tier-1 and tier-3 autonomy defensible. |
| 9 | [Common Mistakes and What Mod-006 Does Not Cover](09-common-mistakes-and-what-mod-006-does-not-cover.md) | Eight anti-patterns and explicit hand-offs to `applied-ai-engineer`, `agentic-ai-engineer`, mod-002, mod-003, mod-009, mod-010. |

## Exercises

- **[Exercise 01: Place Ten Workflow Steps on the Autonomy Tier Ladder](exercises/exercise-01-place-ten-workflow-steps-on-the-autonomy-tier-ladder.md)** — decompose a real workflow, place each step on the tier ladder, surface tier mismatches between adjacent steps. *60–90 minutes.*
- **[Exercise 02: Five-Slot Agent Spec for One Workflow](exercises/exercise-02-five-slot-agent-spec-for-one-workflow.md)** — write a complete five-slot spec for one step inside the Exercise 01 workflow, pressure-tested against the determinism heuristic. *90–120 minutes.*
- **[Exercise 03: Design the Human Review Surface for One Escalation](exercises/exercise-03-design-the-human-review-surface-for-one-escalation.md)** — sketch one review-surface item, pressure-test the three failure modes, size the reviewer workload. *90–120 minutes.*
- **[Exercise 04: Write Agent-Triggered Escalation Rules](exercises/exercise-04-write-agent-triggered-escalation-rules.md)** — install the three canonical triggers plus one agent-anticipated rule, draft the audit schema, pressure-test for over-escalation. *60–90 minutes.*

The four exercises stack on one workflow. By the end you have a complete design artefact — decomposition, spec, review surface, escalation + audit — for one agent, ready to hand to an engineer.

## Resources

See **[resources.md](resources.md)** for citable references used across the chapters and recommended further reading.

## Before you move on

The chapters install the vocabulary and the artefacts; the exercises are where the vocabulary becomes a design reflex. Do them in order — Exercise 02 depends on Exercise 01's workflow, Exercise 03 depends on Exercise 02's escalation path, and Exercise 04 pulls the whole stack together. Everything in mod-007 onwards assumes the specification reflex is live and that you have one real five-slot spec you could show an engineer.
