# Carrying Responsible AI Through Roadmap Trade-offs — and What This Module Does Not Cover

> **Chapter 8 of 8 · Module 09: Responsible AI at Product Scope**

The hardest thing about responsible AI is not learning the primitives or memorizing the Article numbers. It is **holding the position through the quarter**, when the ship date is slipping, the eng lead wants to cut the eval work, and the sales lead is promising a feature the audit trail cannot yet support. This chapter names the three recurring trade-offs where responsible-AI positions get traded away quietly, gives a pattern for defending them, and lands with the routing map and the explicit list of what this module does *not* cover.

## Why trade-offs are the test

The primitives from [Chapter 2](02-the-six-product-scope-primitives.md) are easy to agree to in the abstract. "We care about fairness" and "we will have audit trails" are free sentences. The test is what happens when:

- The launch slips by a week if the eval set is complete, and the sales lead has committed to a customer demo.
- A new feature expands the system's reach in a way the current provenance tracking does not cover.
- An autonomy upgrade (moving a workflow from tier 2 to tier 1) would save reviewer hours, but the audit trail isn't ready for a post-hoc defense.

In each case, the responsible-AI position is a real cost — time, scope, reviewer hours — against a visible benefit. A PM who always takes the responsible-AI side will slow the roadmap unacceptably; a PM who always takes the velocity side will ship things they cannot defend when the regulator or the customer or the user asks. The job is **making the trade-off visible and holding a defensible position**, not optimizing for either direction in the abstract.

## Three recurring trade-offs

### Trade-off 1 — Ship date vs. eval maturity

The feature is functional. The eval set has 40 of the 80 cases the PM scoped. Launching with 40 lets the demo happen on Monday. Launching with 80 pushes it two weeks.

The question is not "should the evals be complete." The question is **what the launched state commits the team to if a specific cohort or a specific failure mode shows up at scale.** Two positions are defensible, both named explicitly:

- **"Ship with 40; we commit to 80 in the first two weeks post-launch, and we gate the roll-out to 10% until we hit it."** A specific, measured, reversible commitment. Not a wish.
- **"We slip two weeks to 80 because \<specific risk\> is above our acceptable level."** A specific risk, not "we don't feel ready."

The anti-pattern is the shrug — "we'll do the rest of the evals when we can." That version does not come back. By the time the gap shows up, the team has moved on to the next thing.

### Trade-off 2 — Feature expansion vs. provenance coverage

The product works end-to-end on documents the user uploads. The eng team wants to add retrieval across the user's prior documents — a compound feature that will drive engagement. The current provenance system logs "the agent used source X"; it does not yet log "the agent used source X and also, in the background, pulled the three most similar prior documents, two of which were from another tenant via a misconfigured index."

The anti-pattern is treating provenance as something that scales behind the feature. It does not. Every feature expansion that widens the sources, broadens the tool surface, or deepens the retrieval opens a new question — can we tell, after the fact, where an output came from? And if we cannot, the responsible-AI primitives from Chapter 2 regress silently.

Defensible positions:

- **"The expansion ships only after provenance covers the new source set."** The feature is scoped to what the audit trail can cover. This is the responsible-AI-first call.
- **"The expansion ships behind a feature flag to a controlled cohort, with the provenance gap documented and a time-bound commitment to close."** Not a theatrical commitment — a specific cohort and date.
- **"The expansion does not ship."** Sometimes the right answer. Not every planned feature survives the provenance review.

The question is not whether the feature is valuable. The question is whether the system can answer "where did this output come from?" for every case it ships.

### Trade-off 3 — Autonomy expansion vs. audit-trail readiness

The agent has been running at tier 2 (suggests, human approves) for a quarter. The approval rate is 98%. The reviewer team is bored; the eng team wants to upgrade to tier 3 (acts, human audits). It would save hours.

The responsible-AI question is not "is the model accurate enough?" It is **"can the audit trail support defense of the autonomy tier, both internally and externally, if the 2% is cohort-shaped?"** Three related sub-questions:

- Does the audit trail let us reconstruct a specific case months later? ([Chapter 2, §5](02-the-six-product-scope-primitives.md#5-audit-trails))
- Can we run a cohort audit that catches disparate-impact patterns in the sampled subset? ([Chapter 5, §Cohort audit](05-opt-out-and-human-review-as-responsible-ai-primitives.md#cohort-audit))
- Is the appeal path discoverable for a user whose adverse outcome was auto-decided?

If the answer to any is "not yet," the autonomy upgrade is premature. The right conversation is which audit-trail commitments gate the upgrade, with dates.

Defensible positions:

- **"Upgrade to tier 3 for the subset of cases where the audit-trail commitment is met today; stay at tier 2 for the rest."** Partial upgrades are often right.
- **"Upgrade in Q+1 after \<named audit-trail deliverable\> ships."** Specific, dated, falsifiable.
- **"Do not upgrade. The 2% is exactly the band we most want a human on."** Sometimes the right call; revisit on a specific cadence.

## Pattern for defending the position

Three moves that make the responsible-AI position defensible in roadmap conversations:

### 1. Pre-stated commitments

The position is easier to hold if it was stated before the pressure started. "We committed to coverage threshold X at the start of the quarter; we are now below it." That sentence is a conversation about returning to the prior commitment, not a new negotiation.

The right moment to state the commitment is the kickoff, with the team, with the sign-off of the governance partner. [Chapter 3](03-governance-frameworks-at-a-vocabulary-level.md) and your org's AI policy are both sources of those commitments.

### 2. Specific trade-off, not a value claim

"We care about fairness, so we can't launch" is a value claim and loses in a roadmap conversation. "The current eval set covers cohort A but not cohort B; launching without B means we would not catch an issue affecting ~15% of the target population until it accumulated in support tickets, which costs us a worse remediation window and a weaker position with \<regulator or customer\>" is a specific trade-off and wins.

Make the cost of the responsible-AI shortcut specific in the same currency as the benefit. "Two weeks of delay vs. two weeks of post-launch firefighting if we are wrong" is an apples-to-apples trade. "Two weeks of delay vs. doing the right thing" is not, and doesn't land.

### 3. Documented decision

Whatever the team decides, write it down. "On \[date] we decided to launch with eval coverage at 50% of the scoped set because \[reason], contingent on reaching 100% by \[date] with \[owner]." The document is a forcing function for the follow-through and an artefact for the next regulator or auditor review.

Decisions made in a hallway on Thursday become "we never decided that" by the next regulator inquiry. The document is cheap insurance.

## Common mistakes

### Treating responsible AI as a launch gate only

A responsible-AI review at launch, then nothing for six months. Model versions swap, policies change, new cohorts enter, the audit trail grows gaps. The quarterly review of the responsible-AI primitives is as much a part of the role as the weekly product review.

### Confusing framework alignment with compliance

"We align with NIST AI RMF" is a stance, not a certification. Writing "aligned with NIST AI RMF" on a one-pager when the Manage function barely exists is the sentence a regulator will quote back to you. Align, with specifics; claim what is true.

### Letting the risk engineer own the product trade-off

The risk engineer's job is to make the risk legible. The PM's job is the trade-off. Teams that hand the trade-off to the risk engineer end up with either over-cautious roadmaps (risk engineer defaults to safety) or theatrical caution (risk engineer flags, PM overrules quietly, nothing is documented). The right pattern: risk engineer scopes, PM decides, both sign.

### Shipping the disclosure and forgetting the review surface

The user sees a nice disclosure; the reviewer queue is six days deep. The disclosure is now actively false — it promises an oversight the system is not providing. Keep [Chapter 4](04-ai-disclosure-at-the-product-surface.md) and [Chapter 5](05-opt-out-and-human-review-as-responsible-ai-primitives.md) in sync at all times. The disclosure cannot outrun the operational reality it describes.

### Over-indexing on one framework and under-indexing on the others

A team that reads every EU AI Act article and nothing else will miss the ISO/IEC 42001 clauses a procurement team asks about. The vocabulary from [Chapter 3](03-governance-frameworks-at-a-vocabulary-level.md) is explicitly multi-framework because the review conversations in enterprise are.

## The routing map

Three deferral directions, named explicitly for reuse in the rest of the role:

### Up to `senior-ai-governance-architect` (level 50)

- Architecting the governance program — the model-risk framework, the responsible-AI policy structure, the fairness-audit toolchain.
- Picking between formal fairness definitions.
- Deep interpretation of ISO/IEC 42001 clause coverage, NIST AI RMF function implementation.
- Cross-portfolio policy that spans multiple products.

The pattern: **architecture-level questions, not single-feature decisions.**

### Up to `head-of-ai-governance` (level 60)

- Whether the company is willing to operate in a specific regulated domain at all.
- Response to a regulator inquiry, major incident, or external audit.
- Board-level reporting on AI risk.
- Public commitments about the responsible-AI posture.

The pattern: **program-leadership questions with external consequences.**

### Sideways to `ai-risk-engineer` (your peer, level 25)

- Red-team design and execution.
- Adversarial evals, prompt-injection testing, jailbreak testing.
- Implementation of safeguards (content filters, policy classifiers, confidence calibrators).
- Incident forensics and root-cause analysis for AI-specific failure modes.

The pattern: **engineered-risk work with technical depth beyond the PM's bar.**

The common failure is collapsing these three into one message to one person. When in doubt, say "I have a product-scope responsible-AI question — can you point me to the right partner?" and let the partner redirect. That is faster than guessing, and it teaches you the routing for next time.

## What this module does not cover

Mod-009 is deliberately scoped. Five adjacent crafts it does *not* teach, and where each one picks up:

### 1. Formal fairness-metric selection

Picking between demographic parity, equalized odds, calibration across groups, counterfactual fairness, individual fairness. These definitions disagree in important ways; picking among them is a research-grade question that belongs with the `senior-ai-governance-architect` and the `ai-risk-engineer`. The PM's job is to scope the cohorts and name the threshold; the metric choice is deferred.<!-- needs-research: cite Chouldechova 2017 or similar on the impossibility of satisfying multiple fairness definitions simultaneously -->

### 2. Red-team methodology

Designing and executing adversarial testing — prompt injection, jailbreaks, data-exfil attacks, model-inversion attacks — is a specialist discipline. The PM scopes what failure modes matter at product level; the risk engineer runs the methodology.

→ Partner: `ai-risk-engineer`.

### 3. Model-card authorship

The model card is the technical artefact that documents the model's characteristics, intended uses, performance, and limitations. The PM contributes product context; the model-development team authors.<!-- needs-research: cite Mitchell et al. 2019 "Model Cards for Model Reporting" -->

→ Owned by: ML engineering and governance; PM contributes product scope.

### 4. Impact-assessment authorship

Formal impact assessments (algorithmic impact assessment, data-protection impact assessment, EU AI Act conformity-assessment preparation) are typically owned by a governance or legal function. The PM contributes product context and user-impact scope.

→ Owned by: governance and legal; PM contributes product scope.

### 5. Regulatory interpretation

Deciding what a given statute or article requires of your product is legal counsel's job, not the PM's. The PM contributes recognition and routing.

→ Partner: legal counsel and the `senior-ai-governance-architect`.

### Also deferred

- **Team-scale eval design and operation.** Covered by [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md). Responsible AI references it; does not re-build it.
- **Agent design and HITL mechanics.** Covered by [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md). Responsible AI frames specific cases where the mechanics are load-bearing; does not re-author.
- **Cross-functional partnership mechanics.** Covered by [mod-010](../mod-010-cross-functional-partnership-with-ai-builders/README.md). Responsible AI identifies the right partner; mod-010 teaches how to work with them.

## Before you move on

Do the four exercises in this module.

- **[Exercise 01 — Map one product feature to NIST AI RMF functions](exercises/exercise-01-map-one-product-feature-to-nist-ai-rmf-functions.md).** Vocabulary into practice.
- **[Exercise 02 — Write the AI disclosure copy for one user surface](exercises/exercise-02-write-the-ai-disclosure-copy-for-one-user-surface.md).** The chapter-4 brief, applied.
- **[Exercise 03 — Design the opt-out flow for one AI feature](exercises/exercise-03-design-the-opt-out-flow-for-one-ai-feature.md).** The chapter-5 surface, applied.
- **[Exercise 04 — Incident diagnosis to customer communication walkthrough](exercises/exercise-04-incident-diagnosis-to-customer-communication-walkthrough.md).** The chapter-7 muscle under simulated pressure.

The exercises are where this module's concepts become reusable moves. Reading the chapters without running them is the same anti-pattern as reading mod-001 without scoring your own tasks.

## Summary

- Three recurring roadmap trade-offs — ship date vs. eval maturity, feature expansion vs. provenance coverage, autonomy expansion vs. audit-trail readiness. Each gets a defensible, specific, documented position.
- Three defense moves: pre-stated commitments, specific trade-offs expressed in the same currency as the benefit, documented decisions.
- Three deferral directions — up to the governance architect for architecture, up to the head of governance for program leadership, sideways to the risk engineer for engineered risk.
- Five things this module does not cover: formal fairness-metric selection, red-team methodology, model-card authorship, impact-assessment authorship, regulatory interpretation. All deferred, named, routed.

Return to the [Module 09 index](README.md).
