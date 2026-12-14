# Prototype-First vs. Spec-First: When the Prototype Replaces the PRD

> **Chapter 4 of 8 · Module 04: Prototyping with AI as a PM**

The loop in [Chapter 3](03-intent-to-prototype-loop.md) is cheap enough that an inexperienced PM reaches for it on every feature. That is the next failure mode. A prototype is the right starting artefact for many features and the wrong starting artefact for many others — and the cost of using it wrong is paid in weeks of rework, not in the two hours of the loop itself. This chapter draws the line.

The claim: for a specific class of features — **narrow, concrete, fast-to-verify** — the working prototype *is* the PRD, and writing a separate PRD first is waste. For another class — **cross-surface roadmap bets, regulated features, high-reversibility outputs, anything needing an eval set first** — the prototype is a supporting artefact at best and a trap at worst. The spec still has to come first, in roughly the shape [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) treats.

## The four axes that decide

For any feature on your desk this week, score it on four axes. The axes compose; a feature's placement on *all four* is the signal, not any single axis.

### 1. Scope: narrow vs. cross-surface

- **Narrow.** One screen, one flow, one endpoint, one agent action. A prototype can exercise the whole thing.
- **Cross-surface.** Changes touch three or more surfaces (web app + mobile + support console, say) or three or more teams' domains. A prototype of one surface misleads — the behaviour the user sees is a composition of all three surfaces, and a single-surface prototype does not expose the seams.

**Prototype-first axis:** narrow. **Spec-first axis:** cross-surface.

### 2. Concreteness: fast-to-verify vs. slow-to-verify behaviour

- **Fast-to-verify.** You can look at the prototype's output and know whether it is right within seconds. "The list sorts by recency." "The email body contains the card's last four digits in the required format." "The empty state shows a CTA."
- **Slow-to-verify.** The output's correctness depends on an evaluation you cannot do in-head. "The model picks the right template 90% of the time across a representative sample." "The pricing recommendation is within 3% of the target in production." "The agent escalates in all 17 of the identified high-risk cases."

**Prototype-first axis:** fast-to-verify. **Spec-first axis:** slow-to-verify (and the spec in this case leans on [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)'s eval set, which is a prerequisite, not a replacement).

### 3. Reversibility: low vs. high output risk

- **Low-reversibility output.** The prototype or the shipped feature produces outputs whose cost of being wrong is bounded. A slightly-off empty-state copy. A sort order that could be reverted. A search ranking that could be re-tuned.
- **High-reversibility output.** Outputs you cannot easily recall — money moved, emails sent to customers at scale, legal disclosures, credit decisions, medical content, moderation actions. [Mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) covers the agent-design side; the product-side version is: if an off-by-one in the prototype could embarrass your company or create a regulatory issue, the prototype cannot be the first artefact.

**Prototype-first axis:** low-reversibility. **Spec-first axis:** high-reversibility.

### 4. Regulatory and compliance posture

- **Unregulated.** Internal tooling. Experimental consumer features behind a flag. Discovery prototypes not shipped.
- **Regulated.** Anything inside a compliance regime your company has committed to — PCI, HIPAA, GDPR, SOC 2, sector-specific rules. The *spec* is the artefact Legal and Compliance review; a prototype is not one they can sign off against.

**Prototype-first axis:** unregulated (and internal). **Spec-first axis:** regulated.

## The decision matrix, applied

Score the feature on all four axes. The honest rule:

- **All four axes on the prototype-first side.** Prototype-first. Write the intent paragraph from [Chapter 3](03-intent-to-prototype-loop.md), run the loop, let the kept prototype *be* the PRD-equivalent artefact for engineering. The learning log and the brief that the prototype was built from together carry the information a PRD would have carried.
- **Three of four on the prototype-first side, one on the spec-first side.** Depends on which. If the "one" is reversibility or regulatory, spec-first: the dimension is a veto. If the "one" is scope or concreteness, still prototype-first, but prototype *the narrow concrete slice* and brief engineering on the full thing.
- **Two of four or worse on the spec-first side.** Spec-first. The prototype is a supporting artefact — use it to exercise the brief ([mod-003 Chapter 4](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md)), not to replace it.

### Worked examples

- **"Add a filter to the admin search by date range."** Narrow, fast-to-verify, low-reversibility, unregulated. All four on the prototype side. Build it in Lovable or v0, show the admin team, hand off the component to engineering with the prototype as the specification. No separate PRD needed.
- **"Rework our dunning email system to use an agent that picks from three templates."** Narrow (one feature) but *slow-to-verify* (template choice correctness is a distribution, not a single right-answer check), *high-reversibility* (emails to paying customers), and *regulated* (consumer-messaging compliance in most jurisdictions). Three of four on the spec side. Spec-first, with the eval set from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) as a prerequisite. A prototype is fine in the brief → prototype loop of [mod-003](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md); it is not the artefact that goes to Legal.
- **"Build a CSAT dashboard for support leadership."** Cross-surface (data pipelines + web UI + possibly mobile), fast-to-verify (the chart is right or wrong), low-reversibility, unregulated. One axis on the spec side (scope). Prototype the UI slice in Lovable, brief engineering on the pipeline. The PRD is small — closer to a brief — and the prototype carries the UI decisions.
- **"Expose the user's credit limit calculation in-app."** Narrow (one screen), slow-to-verify (the calculation is a model output you cannot judge at a glance), high-reversibility (a wrong credit limit is a lending decision), regulated (consumer credit). Three on spec side. Spec-first, with the eval set and the compliance review upstream.

## The anti-pattern: prototype-first on a spec-first feature

The failure mode is specific and expensive. A PM runs the two-hour loop on a feature that scored spec-first, keeps the prototype, declares victory, and hands the prototype to engineering with "it works, please build this." Three things happen:

1. **Legal or Compliance raises an objection that invalidates the prototype's whole approach.** The prototype did not know the constraint; the PM did not surface it; two more loop runs do not fix the gap.
2. **The eval the model needs to pass does not exist.** The prototype performed well on the five cases the PM hand-picked; it fails on 30% of the real distribution. Now the team is debugging a shipped feature instead of catching the gap in review.
3. **The surface the prototype did not touch breaks.** A cross-surface feature where the prototype covered 1 of 3 surfaces discovers at launch that the mobile app's auth flow cannot surface the new state. Rework is weeks.

The prototype-first path is not "faster at all costs." It is *faster when the axes support it* and *strictly slower* when they do not.

## The anti-pattern: spec-first on a prototype-first feature

The opposite failure mode is cheaper per instance but more common in aggregate. A PM writes a 6-page PRD for a narrow, concrete, low-reversibility feature; engineering builds the thing; the PM looks at it and immediately sees three design decisions they would have caught in two hours with a prototype.

The tell: the PRD contains speculation — "the user will probably want X" — about questions the prototype could have answered in an hour. If you are speculating on prototype-first axes, stop the PRD and run the loop. The prototype is cheaper than the paragraph you are writing.

## The ordering: evals before specs, specs before prototypes (sometimes)

[Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) names the ordering **evals-before-specs** for features where model behaviour is the product. This module is downstream of that ordering. For a feature that lands on the spec-first side because of slow-to-verify behaviour, the sequence is:

1. **Eval set** (mod-002). What does "correct" mean across the real distribution?
2. **Spec / brief** (mod-003). Given the eval definition, what is the five-slot brief that lets the model execute against it?
3. **Prototype against the brief** (this module, [Chapter 3](03-intent-to-prototype-loop.md)). The prototype exercises the brief against the eval set, in the loop from [mod-003 Chapter 4](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md).

The prototype is still present; it is just *downstream* of the eval and the spec, not a replacement for them. For prototype-first features, the prototype is upstream and the brief condenses out of it.

## How to tell in five minutes

The honest five-minute diagnostic for a feature on your desk:

1. Can I describe the correct behaviour in one sentence a reviewer could check by looking at output? → fast-to-verify.
2. Does changing this feature require coordinating across more than two surfaces or teams? → cross-surface.
3. If the prototype is wrong and we ship it, is the recovery cost bounded? → low-reversibility.
4. Does Legal, Compliance, or Security need to sign off on *this specific feature* before it ships? → regulated.

Four quick answers. The composite tells you where to start.

## Common mistakes

- **Scoring only one axis.** Narrow but regulated is spec-first; fast-to-verify but cross-surface is spec-first for the cross-surface parts. The composite matters.
- **Using reversibility as the only axis.** Reversibility is the easiest to argue about and the one most often used to rationalise a prototype-first move on a spec-first feature. "The customer-visible blast radius is small" is a fine starting argument; "and the three other axes agree" is what makes the decision.
- **Confusing the exercise axis with the deliverable axis.** A prototype can exercise a brief without replacing it. [Mod-003 Chapter 4](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md)'s loop uses prototypes on *every* feature, including the spec-first ones; the difference is the artefact that goes to engineering and to stakeholders.
- **Letting the fluency of the loop decide.** The temptation is: "I know how to prototype in Lovable, so I will prototype." Fluency with the loop is not a licence to misapply it. The axes decide; the fluency is a cost-reduction, not a decision-maker.

## Summary

- Four axes decide prototype-first vs. spec-first: scope (narrow / cross-surface), concreteness (fast / slow-to-verify), reversibility (low / high), regulatory posture (unregulated / regulated).
- All four on the prototype-first side → prototype is the PRD. Two or more on the spec-first side → spec-first, with the prototype as a supporting artefact for the brief → prototype loop.
- The ordering is strict for spec-first features: evals before specs ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)), specs before prototypes ([mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md)). The prototype does not jump the queue.
- The five-minute diagnostic — four questions — is cheap enough to run on every feature before the loop starts.
- The failure mode "prototype-first on a spec-first feature" is expensive; the inverse is wasteful. The axes keep both from happening.

Next: [Chapter 5 — Shipping PRs as a PM — Responsibly](05-shipping-prs-as-a-pm-responsibly.md).
