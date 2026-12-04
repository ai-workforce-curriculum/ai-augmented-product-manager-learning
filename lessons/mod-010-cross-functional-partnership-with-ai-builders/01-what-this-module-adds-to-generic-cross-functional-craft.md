# What This Module Adds to Generic Cross-Functional Craft

> **Chapter 1 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

Generic PM cross-functional craft — writing a crisp brief, running a productive sprint, saying no to the wrong stakeholder, holding the room in a trade-off meeting — is the prerequisite, not the subject, of this module. If you are new to that layer, read Cagan's *Inspired* and *Empowered* first and come back. This module adds only what is **specifically different** about working with AI builders.

## Motivation

The partnerships at the centre of this role look superficially like the ones a non-AI PM already runs: ML engineers, data scientists, forward-deployed engineers, designers, and research teams all sit at the same meetings as backend engineers, analysts, FDEs, designers, and UXR teams. The rituals are the same. The sprint board looks the same. The weekly cadences look the same.

What is different is **what the work actually is underneath**, and that difference quietly breaks the generic playbooks in half a dozen places:

- The **specification shape** is different. "Make the output correct" is not a definition of done for a probabilistic system — it is the opening of an eval conversation (see [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)).
- The **estimate shape** is different. A model will or won't cross a quality threshold on a held-out eval; "we'll know after the next training run" is a legitimate answer to "when will it be done" in a way "we'll know after the next sprint" is not.
- The **upgrade cadence** is different. The ground under the feature moves — a frontier-model release three weeks from now will change the quality, latency, and cost shape of a feature already in production (see [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md)).
- The **unit of delegation** is different inside the pod. Engineers in an AI pod increasingly hand work to *their own* coding agents (Claude Code, Cursor, Devin, the next thing). What a PM once treated as an engineer's internal process now shows up as a product risk ([Chapter 6](06-engineer-agent-collaboration-norms.md)).
- The **customer-facing contract** is different when the output is probabilistic. The forward-deployed PM shape — primary point of contact for a named-account AI deployment — is a job description that didn't exist at most firms three years ago ([Chapter 7](07-the-forward-deployed-pm-shape.md)).

Those five differences are what this module teaches around. The scaffolding — standups, retros, PRDs, stakeholder reviews — you already have.

## What this module explicitly takes as prerequisite

- **Generic cross-functional craft at the PM level.** Writing a scoped brief. Running a healthy sprint. Managing a stakeholder with a louder voice than evidence. Handling an exec review without panic. Saying no. Marty Cagan's *Inspired* (2nd ed., Wiley, 2017) and *Empowered* (Wiley, 2020) are the canonical references; Lenny Rachitsky's newsletter and course are the living practitioner version.
- **The delegation habit from [mod-001](../mod-001-the-delegation-decision/README.md).** You already know which pieces of your own work go to the model and which stay with you. This module scales the same question up to the pod.
- **The autonomy-tier framing from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md).** You already know how to pick an autonomy tier for an agent at design time. This module teaches you to defend that choice on a daily standup when an engineer wants to drift it.
- **Enough LLM fluency from [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md)** to read a system-design doc and ask the three right trade-off questions. You will do that in writing with engineers all week.

If any of those are soft, do them first. The chapters below assume them.

## What this module does *not* take as prerequisite

Two things people often expect to see in a cross-functional module and that this one explicitly does not demand:

- **IC-level ML or systems experience.** You don't need to have fine-tuned a model, written a retriever, or shipped an eval pipeline in code. You are partnering with the people who have.
- **People-management experience.** This track is IC-plus-product-leader at L30. Multi-team coordination and direct-report management defer up to the AI-Augmented Team Manager track (L40).

If you reach for either of those in a chapter, you have reached past the module. Close the tab and notice which module in the track actually covers the question.

## Why "AI-builder specialisation" is a real layer, not a disclaimer

A fair push-back on a module like this is: *isn't the only real content "work closely with engineers, write good specs, communicate well"?* The push-back is worth taking seriously, because a lot of AI-PM content really is generic PM content with "AI" bolted on top.

The specialisation is real, though, when you look at the artefacts. A PRD for a non-AI feature has a user intent, an acceptance-criteria list, and a rollback plan. A PRD for an AI feature additionally needs:

- A held-out eval set with scoring criteria (not a testing checklist — an eval set).
- An uncertainty budget on each proposed output: how often is it allowed to be wrong, and about what.
- A fallback behaviour for when the model refuses, hallucinates, or crosses a cost ceiling.
- A model-identity statement: *which* model version is this spec written against, and what happens when that version is deprecated.
- A human-review surface for the outputs that should not ship unattended.

None of those five lines belong to a generic PRD. Each of them is a real cross-functional conversation that a non-AI PM is not practised at running. Each of them involves a specific builder role (eval engineer, data scientist, applied AI engineer, ML engineer, UX designer) with a specific vocabulary you need to meet them in. That is what this module is about.

## What you will be able to do by the end

By the end of these chapters and the three exercises, you should be able to:

1. Translate a business ask into a spec an ML engineer or applied AI engineer can act on in a week, with the eval, data-availability, and latency/cost envelope all addressed — not just the UX.
2. Translate a technical limit back to a GTM stakeholder in a way that preserves the trade-off instead of flattening it to "the model can't do that."
3. Run a healthy sprint and delivery cadence on a pod of AI builders, including the three estimate variables generic PM sprint planning does not see (eval-threshold risk, data-availability risk, upstream-model risk).
4. Recognise in flight when a workflow that was specified as deterministic is drifting toward agentic (or vice versa), and ask the question that reopens the autonomy-tier call from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) before the sprint delivers the wrong shape.
5. Author the engineer-agent collaboration norms your pod operates under — context, review, trust — and defend them in a retro when the pod wants to loosen them.
6. Operate as the primary point of contact for a named-account AI deployment, including the live-incident shape when an output embarrasses the customer.
7. Run the model-upgrade cross-org walk from Module 00's scenario, knowing which line is yours and which lines sit in AI Engineering, AI Infrastructure, and AI Governance.

## Summary

This module is not a how-to on being cross-functional in general. Cagan, Lenny, and your own PM scar tissue are the sources for that. This module is a working guide to the five things that are specifically different when the pod is building AI: the spec shape, the estimate shape, the upgrade cadence, the engineer-agent unit of delegation, and the customer-facing contract on probabilistic output. Each of the next eight chapters covers one of those slices.

Next: [Chapter 2 — The AI-Builder Role Map](02-the-ai-builder-role-map.md).
