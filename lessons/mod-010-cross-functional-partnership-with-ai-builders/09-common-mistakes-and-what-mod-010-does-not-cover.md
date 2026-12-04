# Common Mistakes and What Mod-010 Does Not Cover

> **Chapter 9 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

The eight chapters give you the craft. This chapter names the ways it gets misused in practice, and the scope boundaries you should respect so this module does not try to be two other modules at once.

## Common mistakes

### Treating the pod as one audience

The role map in [Chapter 2](02-the-ai-builder-role-map.md) exists because the ML engineer and the applied AI engineer and the data scientist are not reading your PRD for the same slot. The anti-pattern: one brief, written mostly in applied-AI-engineer vocabulary, that the eval engineer and the data scientist both quietly ignore because it does not speak to their decision. Fix at the slot level in one doc, not by producing three docs.

### Flattening probabilistic output into "the model can't do that"

The inbound-translation move in [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md#the-inbound-translation-technical-limit--stakeholder-framing) is four steps: name the limit with a number, name the shape of the error, name the options with costs, make the recommendation. Skipping to step one and stopping ("the model can't do that") loses the trade-off. Stakeholders who hear only step one learn that engineering is a wall; they stop asking what is actually possible; they start commissioning features that can't ship.

### Letting the sprint silently absorb eval misses as "scope slip"

The four kinds of miss in [Chapter 4](04-sprint-planning-and-delivery-coordination-in-an-ai-pod.md#when-the-sprint-delivers-less-than-planned) — scope, eval, data, upstream — need to stay distinct in the retro. Collapsing them into "we slipped" teaches the pod to over-commit on next sprint's eval target. Keep the buckets separate; it is almost always worth the awkward retro.

### Correcting mid-sprint drift as a reflex

[Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md#when-the-drift-is-right)'s rule: when you catch a deterministic-to-agentic (or reverse) drift mid-sprint, your job is not to roll back the change. Your job is to decide whether the drift is right, and if so to re-run the autonomy-tier call and update the four downstream artefacts (spec, eval, review surface, escalation triggers). The reflex rollback throws away information the implementation surfaced about the design.

### Writing engineer-agent norms as a culture-war document

[Chapter 6](06-engineer-agent-collaboration-norms.md#how-to-introduce-the-norms-without-a-culture-war): co-author with the lead engineer, start from what the pod already does, tie to specific past incidents. Writing the norms as a decree from the PM produces compliance for a week, resentment for a month, and a shadow process after that.

### Promising a named-account customer that recurrence "won't happen"

The [Chapter 7](07-the-forward-deployed-pm-shape.md#the-live-incident-shape) rule: do not promise "it won't happen again." Promise faster detection and recovery, with evidence. Customers whose PM promised recurrence-impossible after an AI-behaviour incident tend to lose trust in both the PM and the product within two further incidents, because the next incident falsifies the promise.

### Running the 90-day walk as a status report

The weekly cross-org meeting in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md#convening-the-cross-org-call) is not where each org reads their own tracker. It is where the *interactions between org lines* surface. If your standing meeting is four monologues, it has become a status report and will not catch the "infrastructure says cost is 2x; engineering's eval doesn't weight cost" conversation that actually matters.

### Treating a bad agent-authored PR as evidence to stop using agents

[Chapter 6](06-engineer-agent-collaboration-norms.md#when-an-engineer-ships-something-wrong-that-an-agent-wrote): adjust the norm, not the tool. The failure is almost always a norm gap — missing context, wrong review tier, missing evidence-of-correctness check. Pulling back on the tool to fix a norm gap throws away the leverage and does not fix the gap.

### Confusing cross-functional partnership with multi-team coordination

An L30 PM partners with a pod. The pod has engineers, data scientists, designers, researchers. When you find yourself coordinating across *two pods*, across engineering AND marketing AND legal AND finance in a sustained way, you have reached into L40 scope. The symptom: your week stops being about a product and starts being about a programme. That is the step up, not an expanded version of this role.

## What this module does not cover

### 1. Generic PM cross-functional craft

Running a sprint. Writing a brief. Saying no to a stakeholder. Facilitating a design review. Handling an exec review. Managing stakeholder politics. All assumed as prerequisite; all covered better by the canonical generic-PM references than by any AI-specific module.

→ **Marty Cagan, *Inspired* and *Empowered*.** Lenny Rachitsky's newsletter and course. The PM-craft references in `resources.md`.

### 2. Multi-team coordination, programme management, people-manager scope

The moment you are coordinating across multiple pods, running a named-account programme (as opposed to one or two deployments), or holding direct-report management, you have stepped up a level.

→ **[`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (L40).** The chapter on forward-deployed PM scale ceiling in [Chapter 7](07-the-forward-deployed-pm-shape.md#scaling-how-many-accounts-can-one-forward-deployed-pm-hold) names the handoff explicitly.

### 3. Deep agent-framework implementation and prompt authoring

The in-flight autonomy-tier call is PM-shaped. Actually implementing a tool-calling flow, an agent runtime, a model gateway, or deep prompt authoring is not.

→ **[`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)** (peer level 30, AI Engineering family) for the build side. **[`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning)** (peer level 30) for deep prompt authoring.

### 4. Team-scale eval pipeline construction

This module repeatedly points at evals as the gate on cross-functional calls, but does not teach how to build an eval harness, author LLM-as-judge rubrics, run offline-and-production eval pipelines, or detect eval drift.

→ **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** for the PM-side craft. **[`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)** (peer level 30, AI Engineering) for the builder-side depth.

### 5. Responsible AI at product scope

The governance handoff in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md#to-ai-governance) names the artefacts you hand AI Governance; it does not teach the frameworks (NIST AI RMF, EU AI Act, OWASP LLM Top 10, ISO/IEC 42001), the product-level disclosure design, or the product-level fairness/bias/privacy literacy.

→ **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).**

### 6. Agent design, autonomy tiers, HITL, escalation at design time

The in-flight question set in [Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md) assumes the autonomy-tier framework is already in your head from mod-006. If it isn't, close the tab and go read that module first.

→ **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md).**

### 7. Specific vendor product management (Anthropic, OpenAI, Databricks, Vercel, etc.) for a PM considering those firms

"Forward-deployed PM at a frontier lab" is a career-move question, not a craft-chapter question. The shape of the role is addressed here; the positioning for it is addressed in [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md).

## What the three exercises do

Each exercise exercises one of the three load-bearing crafts from the module:

- **[Exercise 01](exercises/exercise-01-translate-one-business-ask-to-ml-engineer-ready-spec.md)** — the ten-slot outbound translation ([Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md)). Pick a real business ask, produce a spec that would survive handoff to an applied AI engineer on a Monday morning.
- **[Exercise 02](exercises/exercise-02-run-the-90-day-model-upgrade-cross-org-walk.md)** — the cross-org walk ([Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md)). Run the inventory, the sensitivity read, the per-feature handoff artefacts, the weekly agenda, for one realistic feature inventory.
- **[Exercise 03](exercises/exercise-03-author-engineer-agent-collaboration-norms-for-your-pod.md)** — the engineer-agent norms ([Chapter 6](06-engineer-agent-collaboration-norms.md)). Write the one-pager, defend it against two push-backs, tie each norm to a specific past (or plausible) incident.

The three together are the module's working output. The chapters put the ideas in your head; the exercises put them in your week.

## Before you move on

Do at least Exercise 01 (the smallest) before starting [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md). The translation craft is the one you will use daily; the other two are big-moment skills you will reach for every month or two.

Exercise 03 is also a worth-doing-at-work artefact — the one-pager you produce is a genuinely useful thing to bring to your pod next sprint, regardless of whether you treat it as a course exercise.

## Summary

- Eight common mistakes: treating the pod as one audience; flattening probabilistic output; absorbing eval misses as scope slip; reflex rollbacks of mid-sprint drift; writing norms as a decree; promising non-recurrence; status-report cross-org meetings; and treating agent failures as tool failures.
- Mod-010 explicitly does not cover generic PM craft, multi-team programme scope, deep builder-side implementation, eval pipeline construction, responsible-AI frameworks, design-time agent architecture, or vendor-specific career positioning. Each of those has its own module (or its own peer track).
- The three exercises are the module's output. Exercise 01 is the minimum; Exercise 03 doubles as a usable work artefact.

Return to the [Module 10 index](README.md).
