# Module 10: Cross-Functional Partnership with AI Builders

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** generic PM cross-functional craft (Cagan — *Inspired*, *Empowered*; Lenny's newsletter); [mod-001](../mod-001-the-delegation-decision/README.md); the autonomy-tier framing from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md); enough LLM fluency from [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) to read a system-design doc.

Generic PM cross-functional craft — writing a crisp brief, running a healthy sprint, holding the room in a trade-off meeting — is the prerequisite, not the subject, of this module. This module teaches only what is **specifically different** about partnering with the AI-builder roles: ML engineers, data scientists, forward-deployed engineers, applied / agentic AI engineers, eval engineers, designers, and research teams. The specialisation lives in five places: the spec shape, the estimate shape, the upgrade cadence, the engineer-agent unit of delegation, and the customer-facing contract on probabilistic output.

**Estimated effort:** 10 hours.

## Learning objectives

By the end of this module you will be able to:

1. Translate a business ask into an AI-feature spec with all ten slots filled (user intent, target output, eval set, quality target with floor, latency/cost envelope, deterministic-vs-agentic call, autonomy tier, model identity, fallback, review surface) — not just the UX.
2. Translate a technical limit back to a GTM stakeholder in four moves (name the limit with a number, name the shape of the error, name the options with costs, make the recommendation) — without flattening the trade-off into "the model can't do that."
3. Run a healthy sprint and delivery cadence on an AI pod, accounting for the three estimate variables generic PM planning does not see (eval-threshold risk, data-availability risk, upstream-model risk) and the four extra standup questions they produce.
4. Recognise in flight when a workflow specified as deterministic has drifted toward agentic (or vice versa), and ask the question that reopens the autonomy-tier call from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) before the sprint delivers the wrong shape.
5. Author the engineer-agent collaboration norms your pod operates under — context, review tier, evidence of correctness, disclosure — and defend them in retro when the pod wants to loosen them.
6. Operate as the primary point of contact for a named-account AI deployment across four cadences (daily incident, weekly deployment, monthly product-shape, quarterly strategy), including the live-incident response shape when an AI output embarrasses the customer.
7. Run the 90-day model-upgrade cross-org walk from Module 00's scenario — knowing which line is yours, what you hand AI Engineering, AI Infrastructure, AI Governance, and business leadership, and what you expect back from each.
8. Scope this role against the step up ([`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) at L40 for multi-team and people-manager scope) and the builder-side peer tracks it partners with (applied / agentic / eval AI engineering at L30).

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [What This Module Adds to Generic Cross-Functional Craft](01-what-this-module-adds-to-generic-cross-functional-craft.md) | Why the module is narrow on purpose; five things that are specifically different when partnering with AI builders; what to read first if any prerequisite is soft. |
| 2 | [The AI-Builder Role Map](02-the-ai-builder-role-map.md) | Six functionally distinct roles you partner with (ML engineer, data scientist, FDE, applied/agentic AI engineer, eval engineer, designer, research), what each one is minimising, and what a good brief looks like to each. |
| 3 | [Two-Way Translation Between Business Asks and Technical Specs](03-two-way-translation-between-business-asks-and-technical-specs.md) | The ten-slot outbound spec, the hallucination-budget pattern, the four-move inbound translation, and the five translation failure modes to watch. |
| 4 | [Sprint Planning and Delivery Coordination in an AI Pod](04-sprint-planning-and-delivery-coordination-in-an-ai-pod.md) | The three AI-specific estimate variables, the seven-question AI standup, the two coordination moves (pair evals with features; keep model identity + fallback on the board), and the four kinds of sprint miss. |
| 5 | [The Deterministic-vs-Agentic Conversation In-Flight](05-the-deterministic-vs-agentic-conversation-in-flight.md) | How workflows drift from their design-time autonomy-tier call during a sprint, the four in-flight questions that catch it, when drift is right, and how to update the four downstream artefacts (spec, eval, review, escalation). |
| 6 | [Engineer-Agent Collaboration Norms](06-engineer-agent-collaboration-norms.md) | Why the PM owns the norms around how engineers delegate to coding agents; the four slots (context, review tiers, evidence of correctness, disclosure); the one-pager; and how to loosen norms with eval evidence, not fatigue. |
| 7 | [The Forward-Deployed PM Shape](07-the-forward-deployed-pm-shape.md) | Primary point of contact for a named-account AI deployment; four cadences (daily incident / weekly deployment / monthly product-shape / quarterly strategy); three live-incident failure patterns with a response shape per pattern; where the role scales up to L40. |
| 8 | [The 90-Day Model-Upgrade Cross-Org Walk](08-the-90-day-model-upgrade-cross-org-walk.md) | The six-org coordination problem from Module 00's scenario; what AI Workforce (you) owns; what you hand AI Engineering, AI Infrastructure, AI Governance, and business; the 90-day timeline and weekly cross-org meeting agenda. |
| 9 | [Common Mistakes and What Mod-010 Does Not Cover](09-common-mistakes-and-what-mod-010-does-not-cover.md) | Eight common anti-patterns, and the seven scope boundaries (generic PM craft, programme-level L40 scope, builder-side implementation, eval pipeline construction, responsible-AI frameworks, design-time agent architecture, vendor-specific career positioning). |

## Exercises

- **[Exercise 01: Translate One Business Ask to an ML-Engineer-Ready Spec](exercises/exercise-01-translate-one-business-ask-to-ml-engineer-ready-spec.md)** — pick a real or realistic business ask, work it through the ten-slot outbound translation, author six role-aware pitches, and run the inbound translation on the first technical limit. *~2 hours.*
- **[Exercise 02: Run the 90-Day Model-Upgrade Cross-Org Walk](exercises/exercise-02-run-the-90-day-model-upgrade-cross-org-walk.md)** — build a 6–12-row feature inventory, produce four handoff packets (Engineering, Infrastructure, Governance, Business), commit to a 90-day timeline, and write one week's cross-org meeting with the interactions it surfaces. *~3 hours.*
- **[Exercise 03: Author Engineer-Agent Collaboration Norms for Your Pod](exercises/exercise-03-author-engineer-agent-collaboration-norms-for-your-pod.md)** — write a one-pager specific to your pod, tie three norms to specific incidents, author replies to two pushbacks, and dry-run with a co-author. *~2 hours.*

## Resources

See **[resources.md](resources.md)** for the Cagan / Lenny prerequisites, the Anthropic / NIST primary sources, the MCP and agent-runtime references, and the peer-track cross-links.

## Before you move on

Do at least Exercise 01 before starting [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md). The outbound-translation craft is the one you will use daily; the other two are big-moment skills you will reach for every month or two. Exercise 03 doubles as a usable work artefact — the one-pager is a genuinely useful thing to bring to a pod next sprint.

The integration of this module with others happens in two of the course projects: **project-002** (agent-native workflow redesign) applies the engineer-agent-norms chapter and the role-map chapter directly; **project-001** (ship an AI feature end-to-end) applies the outbound-translation craft from Chapter 3 to a real spec. See [`CURRICULUM.md`](../../CURRICULUM.md) for project scope.
