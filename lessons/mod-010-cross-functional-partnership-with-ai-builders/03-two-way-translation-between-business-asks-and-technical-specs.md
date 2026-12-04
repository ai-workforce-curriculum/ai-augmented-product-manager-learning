# Two-Way Translation Between Business Asks and Technical Specs

> **Chapter 3 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

The most load-bearing day-to-day craft in this role is translation. In one direction: an ambiguous business ask becomes a spec an ML engineer, data scientist, or applied AI engineer can act on in a week. In the other: a technical limit — latency ceiling, data-availability gap, hallucination rate that won't fall below 3% on this quarter's model — becomes a stakeholder-readable framing that preserves the trade-off instead of flattening it to "the model can't do that."

Both directions get bungled the same way: by losing the *variable the other side cares about* in the restatement.

## Why two-way, not one

PMs with a backend background sometimes think of their job as the first direction only — take the vague ask, make it concrete, hand it to engineering. In an AI pod that is the easy half. The harder half is the reverse. An ML engineer tells you the model crosses 92% accuracy on the held-out eval but not 95%; you need to walk into the launch review and translate that into a decision the VP of Sales can make without pretending the 3-point gap is "a bug we're fixing."

If you only translate one way, you become a conduit from the business to the builders and a wall going back. Stakeholders learn to stop asking you what is actually possible, which means they start commissioning features that can't ship and losing trust when they don't.

## The outbound translation: business ask → spec

### What a builder-ready AI spec actually contains

A spec an AI builder can act on contains, at minimum:

1. **The user intent in one sentence.** Who is the user, what are they trying to accomplish, and what would "success" look like *for them* (not for your metric).
2. **A target output.** What the system should produce. The shape: a label from a known set? A free-text draft? A tool call with arguments? A multi-step agent trajectory?
3. **A held-out eval set, or a plan for one.** Even if the eval is ten hand-labelled examples at the start, it must exist. [Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) covers how to grow it. If you cannot name the eval, you cannot name "done."
4. **A quality target with a floor.** Not "high accuracy" — "≥90% on the held-out set, and no regression on the regulated-vertical slice." See the hallucination-budget pattern below.
5. **A latency and cost envelope.** The budget per request. "P95 under 2s, under $0.03 per call on the current frontier model."
6. **A deterministic-vs-agentic call.** Is this a deterministic workflow with an LLM call inside, or is this a true agent with tool access and multi-step planning? [Mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) is the canonical reference; [Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md) is the in-flight version.
7. **An autonomy-tier call.** Which of AI decides/AI suggests/AI acts-and-audits/AI skipped is this. If the answer is "depends on the output," the spec must name the condition that routes between tiers.
8. **A model identity.** Which model version is this spec written against, and what happens when that version is deprecated. See [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md).
9. **Fallback behaviour.** What happens when the model refuses, hallucinates past the budget, hits the latency ceiling, or the tool call fails. Do not skip this slot. The instinct to leave it for later is the single biggest source of production incidents.
10. **A review surface.** For outputs not shipped unattended: who reviews, in what interface, with what SLA. Ties to the human-review-as-a-product pattern in mod-006.

A non-AI PM's PRD does not have lines 3, 4, 5, 6, 7, 8, or 9 — or if it does, they are implicit and wrong. The habit this chapter is installing is making all ten explicit.

### Worked example: "Help our ops team triage support tickets"

**Business ask (as received).** "The support team is drowning. Can we use AI to triage tickets so the urgent ones get to the right queue?"

**Outbound translation.** The ask has seven buried questions. Resolving each one before you hand this to a builder:

| Question | Resolved by |
|---|---|
| Who is the user — the ops rep, the customer, the manager? | Ops rep (first pass). Customer never sees it. |
| What counts as "urgent" in the training data we have? | 90-day sample of tickets with analyst-tagged severity; 4-class label. |
| What is the acceptable error shape — false-urgent (over-escalate) or false-non-urgent (miss)? | False-non-urgent is unacceptable in the billing-dispute slice; false-urgent is tolerated at <15%. |
| What's the latency and cost envelope? | Within 10 seconds of ticket arrival; under $0.01/ticket at current volumes. |
| Deterministic workflow or agent? | Deterministic classifier + routing. No tool access beyond queue assignment. |
| Autonomy tier? | "AI acts, human audits" on routing. Weekly human audit of a 5% sample. |
| What model, what fallback? | Named frontier model v`<X>`. On refusal/timeout: route to the current default queue with an `ai_triage_failed` tag. |

Now a builder-ready spec writes itself. Before this resolution the spec said "triage tickets." After, it is a spec an applied AI engineer can hand to a teammate and go to lunch.

### The hallucination-budget pattern

For any AI feature whose output is text or a decision, allocate an explicit **error budget in the spec** — the shape "the system is allowed to be wrong on this much of this slice in this way." Three common patterns:

- **Hard budget on a named slice.** "≤2% false-non-urgent on billing-disputes." Any model release that regresses past this fails launch review.
- **Soft budget with mitigation.** "≤5% hallucinated citations on summarisation, and every citation must be clickable to the source so the user catches the rest."
- **Zero-budget-with-fallback.** "Legal-copy generation must never ship unreviewed." The model may draft; a human attorney review is the gate.

Without a budget slot, the eval conversation at launch becomes a vibes conversation. With one, the evidence is in the eval report and the launch call becomes a yes/no on the reported number.

## The inbound translation: technical limit → stakeholder framing

The second half of the craft is harder because the audience has lower patience for probabilistic framing and higher penalty for sounding evasive. A technical limit — latency ceiling, data gap, eval floor — walks over from the pod. Your job is to walk it to a stakeholder in a way that preserves the trade-off.

### The four moves

1. **Name the limit with a number.** Not "the model has trouble with this." "The model lands at 88% on the regulated-vertical slice this quarter; our launch bar is 95%; the gap is 7 points." A number is a conversation; a hedge is a wall.
2. **Name the shape of the error.** "When it misses, it mostly under-flags — it misses 1 in 10 of the urgent tickets in this slice." The shape tells the stakeholder whether the error costs money, time, or compliance.
3. **Name the options with costs.** "We can launch now on an easier slice and iterate, launch now with a human-review pass that costs 4 FTE-hours a week, delay the launch two sprints for more training data, or re-scope to exclude the hard slice." Each option is a decision the stakeholder can make.
4. **Make the recommendation.** Do not deliver an options list and walk away. You are closer to the trade-off than anyone else; you owe a recommendation. Expect pushback. The recommendation gives the pushback something to engage with.

### What this looks like

**Technical limit (from the ML engineer, Tuesday afternoon).** "On the regulated-vertical slice we're at 88% accuracy. The next frontier model release might buy us 2–4 points; another training run on cleaner data might buy us another 3. Both would need 2-3 weeks."

**Bad translation (to the VP of Sales, Wednesday 9am).** "The model isn't ready for the regulated vertical yet; we need more time."

**Good translation (same audience).** "On the regulated vertical specifically we're at 88% accuracy. Our launch bar is 95% because the cost of missing an urgent ticket there is a compliance call-out, and we're 7 points short. We have three options: (a) launch on the non-regulated slice now and add the regulated one in Q2, (b) launch everywhere with a weekly human audit of the regulated slice — we've modelled this at 4 FTE-hours/week — or (c) delay launch two sprints for a retraining pass we think gets us to 94%. My recommendation is (a): we get the GTM moment now, prove it on the easier slice, and have a cleaner story when we add the regulated vertical. Open to being pushed on (b)."

The second version is not longer because the PM is hedging. It is longer because the trade-off has shape, and the PM is the only person in the room who can give it shape.

### When the stakeholder wants a probability you cannot honestly give

"What's the chance the model regresses after we ship?" is a fair question with no honest point estimate. The move is not to invent a number; it is to redirect to the *monitoring and fallback* that make the question less load-bearing. "We don't know. We do know how we'd *detect* regression — the eval dashboard at [link] — and what the rollback looks like. The thing you can bank on is that we'd catch it fast, not that it won't happen."

This is where the responsible-AI framing from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) earns its keep. The decision framework for "ship or delay" shifts from "guarantee of correctness" (which doesn't exist) to "quality of detection and recovery" (which can be designed).

## Translation failure modes to watch

- **Compressing "the model is wrong 5% of the time" to "the model works."** The 5% is the point. Keep the number.
- **Flattening "the latency is 8 seconds P95 on the current model" to "it's slow."** The 8 seconds is a design constraint; "slow" is a complaint.
- **Erasing "the data for this slice is 3 months old" to "the data is a bit stale."** The three months may be the reason the eval floor is where it is.
- **Promising the frontier upgrade will fix it.** You don't know what the next model does. See [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md) on what you can and cannot promise around a model release.
- **Framing probabilistic output as "intermittent bug."** A hallucination budget is a product shape, not a quality bug the team is about to close. Stakeholders who think the next sprint fixes it will never fund the eval investment that actually caps it.

## Two-way translation on one page

When the week is busy, this is the whole chapter in six lines:

**Outbound:** user intent, target output, eval set, quality target with floor, latency/cost envelope, deterministic-vs-agentic, autonomy tier, model identity, fallback, review surface.

**Inbound:** name the limit with a number, name the shape of the error, name the options with costs, make the recommendation.

**Both directions:** keep the variable the other side cares about in the restatement.

## Summary

- The outbound translation is a ten-slot spec. Non-AI PRDs skip at least five of those slots; AI features ship wrong when they do.
- The inbound translation is four moves: name the limit with a number, name the shape of the error, name the options with costs, make the recommendation.
- Translation fails when the restating side drops the variable the other side was using to make their decision.
- Hallucination budgets and monitoring-and-recovery framings turn probabilistic systems into decidable product trade-offs.

Next: [Chapter 4 — Sprint Planning and Delivery Coordination in an AI Pod](04-sprint-planning-and-delivery-coordination-in-an-ai-pod.md).
