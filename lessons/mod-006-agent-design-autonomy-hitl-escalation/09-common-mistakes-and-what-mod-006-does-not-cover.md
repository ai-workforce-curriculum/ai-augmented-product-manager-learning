# Common Mistakes and What Mod-006 Does Not Cover

> **Chapter 9 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

Two sections: the mistakes that the five-slot spec and the autonomy tiers do not catch by themselves, and the adjacent crafts this module deliberately leaves to other roles.

## Common mistakes

### Picking an autonomy tier by default instead of per workflow step

The team decides *"we're a tier-2 shop"* or *"we only ship tier-1 agents"* and the per-step calibration gets thrown out. A classification step gets saddled with a reviewer queue; an implementation step ships without one. The right pick is per step, per the question the step is answering. See [Chapter 2](02-the-four-autonomy-tiers.md).

### Reaching for an agent when a deterministic pipeline would ship

"Add an LLM to pick the branch" sneaks non-determinism into a workflow that did not need it, usually under the pressure of "we should be using more AI." The result is a system that is slower, pricier, and harder to debug than the switch statement it replaced — with none of the actual benefits of agency. Run the heuristic before you ask for an agent. See [Chapter 3](03-deterministic-workflows-vs-agentic-approaches.md).

### Writing the spec in prose instead of the five slots

A prose PRD skips the slots that are unglamorous to write. Decision boundaries and escalation paths are the ones most often missing, and they are the two that matter most on day 90 when the agent is quietly mis-handling the edge cases nobody named. Write all five slots. See [Chapter 5](05-the-five-slot-agent-spec.md).

### Confusing runtime literacy with runtime implementation

The PM reaches past the specification boundary and starts prescribing orchestration code, model-gateway behaviour, or tool-router internals. Engineering disengages; the system ships with the engineer's actual design wrapped in the PM's mis-specified language. The hand-off is: PM specifies the policy, engineer implements the mechanism. See [Chapter 6](06-the-agent-runtime-shape-at-the-pm-level.md).

### Treating the review surface as a backlog of tickets instead of as a product

A queue tacked onto the end of a build produces rubber-stamp fatigue, context-empty review, or a review process nobody actually runs. The review surface is where the autonomy upstream gets earned; it has its own UX work and its own throughput budget. See [Chapter 7](07-the-human-review-surface-as-a-product.md).

### Relying on humans to catch problems the agent could flag itself

Queues scale with signal quality, not with eyeballs. An agent that doesn't surface its own confidence, budget, and policy matches throws random items at reviewers hoping they'll catch the right ones. The three canonical triggers (confidence under threshold, tool-use budget exceeded, policy-category match) are the baseline — install them before shipping, not after. See [Chapter 8](08-agent-triggered-escalation-and-audit-trails.md).

### Shipping agents with no audit trail because "it's early"

The audit trail is cheaper to design on day one than to retrofit on day 180 when a regulator, a customer legal request, or an incident response needs to reconstruct what happened. Even a non-regulated product should ship with the baseline fields from Chapter 8. See [Chapter 8](08-agent-triggered-escalation-and-audit-trails.md).

### Scoping the agent too broadly

"Helpful assistant" or "handle support tickets" are not job descriptions — they are hopes. The agent drifts, the metrics are fuzzy, the escalation fires constantly or never, and every edge case is a surprise. A narrow outcome plus a named audience plus an operating window keeps the spec load-bearing. See [Chapter 5, slot 1](05-the-five-slot-agent-spec.md#slot-1--job-description).

## What this module does not cover

Mod-006 is deliberately narrow. These adjacent crafts pick up elsewhere.

### 1. Orchestration code, tool-router internals, model-gateway design

The deep implementation of the three runtime components from Chapter 6 — writing the planner loop, designing the tool sandbox, building the model gateway — is engineering work. The PM specifies and reviews; the engineer builds.

→ **`applied-ai-engineer`** (model serving, retrieval, gateway layers) and **`agentic-ai-engineer`** (orchestration frameworks, planner design, tool-registry maintenance) peer tracks.<!-- needs-research: confirm the canonical public URLs for the applied-ai-engineer and agentic-ai-engineer sibling curricula once they are published -->

### 2. Team-scale evals that feed agent iteration

The review surface's correction signal is the top of the eval funnel, but the eval pipeline itself — offline test sets, LLM-as-judge scoring, adversarial suites, regression dashboards, silent-model-regression detection — is its own craft.

→ **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md).**

### 3. Briefs and PRDs that produce the five-slot spec

The craft of writing the brief/PRD that the five-slot spec sits inside — context-density, acceptance-criteria shape, the "brief then prototype then refine" loop — is the subject of mod-003.

→ **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md).**

### 4. Responsible-AI framing at product scope

The regulatory regimes touched on in Chapter 8 (NIST AI RMF, EU AI Act, SR 11-7, HIPAA) are much bigger than their intersection with one agent's audit trail. Product-scope responsible-AI — fairness, transparency, privacy, disclosure norms, bias audits, impact assessments — is a module in its own right.

→ **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).**

### 5. Cross-functional handoff with the teams building the runtime

The hand-off discipline named throughout this module — PM specifies the policy, engineer implements the mechanism — is a specific instance of a broader partnership craft. Running the partnership well across design, PM, engineering, QA, legal, and compliance is treated at team level in mod-010.

→ **[mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md).**

### Also deferred

- **The strategic call of whether this agent should exist at all.** The copilot-to-agent continuum, build-vs-buy, model-class choice, investment sequencing live in **[mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).**
- **The per-task delegation reflex upstream of agent design.** The rubric from **[mod-001](../mod-001-the-delegation-decision/README.md)** is the prerequisite habit this module builds on.

## Before you move on

The four exercises are where the chapter content turns from reading into a design reflex. Do them in order; each one builds on the previous.

- **[Exercise 01: Place Ten Workflow Steps on the Autonomy Tier Ladder](exercises/exercise-01-place-ten-workflow-steps-on-the-autonomy-tier-ladder.md)** — decompose a real workflow into stages and tiers, so the per-step pick becomes concrete instead of abstract.
- **[Exercise 02: Five-Slot Agent Spec for One Workflow](exercises/exercise-02-five-slot-agent-spec-for-one-workflow.md)** — write a complete spec for one agent inside that workflow, pressure-tested against the determinism heuristic.
- **[Exercise 03: Design the Human Review Surface for One Escalation](exercises/exercise-03-design-the-human-review-surface-for-one-escalation.md)** — turn the spec's escalation path into a reviewer-facing product.
- **[Exercise 04: Write Agent-Triggered Escalation Rules](exercises/exercise-04-write-agent-triggered-escalation-rules.md)** — install the three canonical triggers (and one of your own) and pressure-test the ruleset.

The exercises assume you have read through the chapters. They are deliberately open-ended — the point is to produce an artefact that another PM, an engineer, and a QA reviewer could all work from.

## Summary

- Eight common mistakes to watch for — most of them are about *how* teams use the module's artefacts, not the artefacts themselves.
- Five adjacent crafts the module deliberately does not teach: runtime implementation (→ `applied-ai-engineer` / `agentic-ai-engineer`), team-scale evals (→ mod-002), briefs and PRDs (→ mod-003), product-scope responsible AI (→ mod-009), cross-functional partnership (→ mod-010).
- The four exercises are where the chapter content becomes design reflex. Do them in order.

Return to the [Module 06 index](README.md).
