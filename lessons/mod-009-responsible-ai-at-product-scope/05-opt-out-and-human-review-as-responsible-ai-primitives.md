# Opt-Out and Human Review as Responsible-AI Primitives

> **Chapter 5 of 8 · Module 09: Responsible AI at Product Scope**

Two linked surfaces: the **opt-out** (the user's affordance to decline AI's involvement for a specific action) and the **human review handoff** (the system's commitment that certain cases will not be completed by an agent alone). Both show up in mod-006 as HITL and escalation design. This chapter adds the responsible-AI framing — when the surface is a UX nicety versus when it is a load-bearing commitment to a user, a regulator, or a cohort you cannot afford to get wrong.

## Why these two together

Opt-out and human review look like different features (one is a user choice, the other is a system behaviour), but they share a property: **they are the "I will not do this alone" surfaces of your AI system.** One is the user's version of that promise; the other is the system's. Both only matter if they are honoured, which is why they get a joint chapter.

A product that offers opt-out but routes every opt-out through a worse experience has an opt-out in name. A product that promises human review but the queue sits six days deep has human review in name. The responsible-AI lens on both is the same: *is this available in practice, not in theory?*

## Opt-out as a product surface

An opt-out is a user's affordance to say "I don't want AI involved in this specific action." Three features of a credible opt-out:

### 1. It is available at the right moment

Not buried in a settings page the user will never find. Not in a weeks-old email. **At the surface where the AI is about to engage** — the "Draft with AI" button has a nearby "Compose yourself" option; the "Summarize" feature has a "Show full text instead" option.

The right-moment test: if the user *first* notices the AI is involved when the output appears, the opt-out should be available in the output view, not only pre-action. Give them a credible way to undo their accidental opt-in.

### 2. It is not a degraded alternative

An opt-out that routes the user into a worse product (a slower experience, missing features, harder-to-find surface) is a coerced opt-in. The user will pick AI not because they want it but because the alternative was built to punish them for declining.

Test the opt-out path end-to-end. If the "write it myself" button produces a cramped text box with no formatting while the AI-drafted version is beautiful, you have a theatrical opt-out. The right responsible-AI posture is: **the opt-out path is at least as usable as the AI path, even if slower or less magical.**

### 3. It is honoured persistently if the user wants

Some opt-outs are one-shot (this action). Some are standing (this feature, forever). Decide which. If standing, the system remembers the preference and does not re-ask, does not nag, does not revert on an app update. Opting out should not require the same courage every week.

### What opt-out is not

- It is not permission to collect less data. Privacy minimization is a separate concern ([Chapter 2](02-the-six-product-scope-primitives.md#3-privacy)). A user who opts out of AI involvement may still be subject to your data-collection policy.
- It is not a license to deliver a lower-quality outcome on the non-AI path. The product still owes the user a good experience.
- It is not the same as a training-use opt-out. The user asking "don't use AI to help me do this task" is a different question from "don't train your model on my data." Treat them as separate decisions with separate affordances.

## Human review as a responsible-AI primitive

[Mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) covers the agent-design mechanics of HITL in depth — the review surface, the escalation triggers, the autonomy tiers. This chapter frames the subset where review is **load-bearing** for responsible AI, not just for product quality.

The load-bearing cases are the ones where completing alone would be a specific harm:

### 1. Decisions with disparate-impact risk

Any decision that could systematically disadvantage a cohort (hiring, lending, housing, benefits, grading, medical triage, school admissions). These are the places a confident-but-biased agent produces exactly the kind of outcome that gets a company sued. Human review on the near-miss cases is not just UX — it is the mechanism by which the disparate-impact risk is mitigated.

### 2. Irreversible or hard-to-reverse actions

Terminating an account, canceling a service, flagging a user to law enforcement, issuing an adverse-action notice. The cost of a wrong action is asymmetric with the cost of a reviewed action. Human review here is a reversibility insurance policy.

### 3. Regulated-category outputs

Health advice, financial advice, legal advice, child-safety-adjacent decisions, political speech moderation. The regulatory regime around these effectively requires human oversight, and the product's position is almost always safer with explicit human-in-the-loop than with autonomous action.

### 4. Novel or out-of-distribution cases

The agent is confident and wrong on inputs it has never seen. The novelty detection surfaces these cases to a human reviewer even when the confidence score looks fine. This is the specific use of [mod-006, Chapter 8](../mod-006-agent-design-autonomy-hitl-escalation/08-agent-triggered-escalation-and-audit-trails.md)'s triggers in the responsible-AI frame.

## The distinction between "complete alone" and "act alone"

A terminology point that matters. In the autonomy-tier language from [mod-006, Chapter 2](../mod-006-agent-design-autonomy-hitl-escalation/02-the-four-autonomy-tiers.md):

- **Tier 1 (AI decides, AI performs).** The agent both decides and acts. No human on the critical path.
- **Tier 2 (AI suggests, human approves).** The agent proposes; a human must approve before action.
- **Tier 3 (AI acts, human audits).** The agent acts without blocking; a human samples or reviews after the fact.
- **Tier 4 (AI skipped, human only).** No AI involvement.

Mod-009's framing adds: **for the load-bearing cases above, tier 1 and tier 3 are off the table.** Even if the agent is accurate at 99.5%, the half-percent that lands on the wrong user is not a throughput cost — it is a specific, cohort-shaped harm that the review surface is designed to catch. The responsible-AI framing refuses the "we sample 10% in audit" claim for cases where disparate impact or irreversibility is on the table.

## Human review surface quality — the responsible-AI tests

Mod-006 names three failure modes of the review surface (rubber-stamp fatigue, escape velocity, learning-loop collapse). Add three responsible-AI tests on top:

### Cohort audit

Does the reviewer see enough context to notice when the cases flagged for review systematically come from — or systematically miss — a particular cohort? A review surface that produces 95% approvals is either very well calibrated or is approving systematically-wrong items from the cohort the model is worst at. Cohort audit on the review queue itself is a measurement, not a one-time check.

### Appeal path

Every adverse action produced through the system has a specific, discoverable path for the affected person to contest. "Email support" is not an appeal path for a regulated decision; it is a passing-the-buck path. The appeal path is a product surface, with SLAs, with a route to a human with authority to reverse.

### Explainability to the reviewer

The reviewer sees not just the agent's output but the **reasoning they need to approve or reject responsibly**. For a loan decision, the reviewer sees the features that drove it; for a moderation decision, the policy clause that was matched. A reviewer who is approving outputs they cannot explain is an approve-click, not an oversight mechanism.

## When the surface meets a regulatory obligation

In some jurisdictions and domains, the human review or opt-out surface is not a choice — it is the mechanism by which the product meets a legal obligation. Three to recognize:

- **EU AI Act Article 14 — human oversight.** High-risk systems must be effectively overseen by natural persons. The review surface is how this is implemented. See [Chapter 3](03-governance-frameworks-at-a-vocabulary-level.md#article-14--human-oversight).
- **GDPR Article 22 — automated decision-making.** Article 22(1) provides that a data subject "shall have the right not to be subject to a decision based solely on automated processing, including profiling, which produces legal effects concerning him or her or similarly significantly affects him or her." The *solely* criterion is load-bearing: the human-in-the-loop surface is how many products bring themselves outside the Article 22 scope, but the human involvement must be meaningful, not a rubber stamp.
- **U.S. ECOA and Regulation B adverse-action rules.** For credit decisions, [12 CFR §1002.9](https://www.consumerfinance.gov/rules-policy/regulations/1002/9/) requires written notification — generally within 30 days of a completed application — that states the action taken and either the specific principal reasons for the adverse action or the right to request those reasons. Vague terms (e.g., "internal standards") do not satisfy the rule. The specific-reason explanation and the appeal path are legal requirements, not UX choices.

The common thread: when the surface is meeting a legal obligation, "good UX" is not the only standard. Legal review before launch is mandatory, and the surface design should be reviewed by counsel plus the governance architect, not shipped with a product-manager sign-off alone.

## Decision brief — a reusable PRD section

A short, reusable template. Fill in before the first wireframe:

```
Feature: <name>

Opt-out
- Available at: <the surface(s) where the user can decline>
- Alternative path quality: <how we're ensuring the non-AI path is not degraded>
- Standing vs. per-action: <which, and why>
- Persistence test: <how we verified the opt-out survives app update, model swap>

Human review
- Is this a load-bearing (responsible-AI-mandated) review, or product-quality review?
- If load-bearing: which category — disparate-impact / irreversible / regulated / novel?
- Which autonomy tier is off the table because of this?
- Trigger specification: <link to the mod-006, Chapter 8 trigger list>
- Review surface spec: <link to the mod-006, Chapter 7 review-surface design>
- Appeal path: <where the affected user contests>
- Cohort audit cadence: <weekly, monthly, who owns>

Regulatory link
- Is this surface meeting a specific obligation? <Article, clause, statute>
- Legal sign-off: <date, counsel>
```

## Common failures

- **Opt-out that's a 1-800 number.** The only route to decline AI is a phone call to support. Technically available; practically not. This is a theatrical opt-out.
- **Review queue nobody staffs.** The spec says every flagged case gets a human review. The queue has 4,000 items and three reviewers. The fifth-percentile wait time is nine days. The commitment is dead.
- **Appeal path that loops back to AI.** The user contests a decision and gets a reply drafted by the same agent that made the original decision. This is a literal failure of appeal.
- **Reviewer who cannot override.** The review surface shows the agent's output and offers a "confirm" button but no "overturn" button, or only "escalate" — which goes to a queue that also cannot overturn.

Each failure is a product decision pretending to be an engineering constraint.

## Putting it with Chapter 4

Disclosure ([Chapter 4](04-ai-disclosure-at-the-product-surface.md)) tells the user AI is involved and what they can decide. Chapter 5 is the "what they can decide" half made real — the opt-out that actually exists, the human review that actually happens, the appeal that actually reverses. Disclosure without these is a notification; these without disclosure are an unused feature. Together they are the operational version of transparency and oversight.

## Summary

- Opt-out is the user's "do this without AI" affordance. It must be available at the right moment, not a degraded path, and honoured persistently.
- Human review is a responsible-AI primitive when the case is in one of four categories: disparate-impact, irreversibility, regulated, or out-of-distribution. In those cases, autonomy tiers 1 and 3 are off the table.
- Three responsible-AI tests sit on top of mod-006's three failure modes: cohort audit on the review queue, a discoverable appeal path, explainability to the reviewer.
- Both surfaces can be meeting a regulatory obligation (EU AI Act Article 14, GDPR Article 22, ECOA / Regulation B for credit). When they are, legal review is mandatory, not optional.

Next: [Chapter 6 — Regulated-Domain Defaults](06-regulated-domain-defaults.md).
