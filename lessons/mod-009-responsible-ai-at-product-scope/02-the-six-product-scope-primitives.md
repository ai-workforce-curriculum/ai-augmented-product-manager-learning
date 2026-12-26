# The Six Product-Scope Primitives

> **Chapter 2 of 8 · Module 09: Responsible AI at Product Scope**

Six concepts recur across every responsible-AI framework, vendor diligence questionnaire, and incident post-mortem a product manager will meet. You do not need to implement them from first principles. You do need to recognize each, write it into a PRD at the right altitude, and know what "this feature covers it" versus "we haven't thought about it" looks like.

The six are: **fairness**, **transparency**, **privacy**, **bias detection**, **audit trails**, and **explainability**. Each gets a definition, a product-scope manifestation, a worked PM example, and the route question that distinguishes "I own this" from "I bring this to a specialist."

## 1. Fairness

**Definition.** The property that a model's behaviour does not systematically advantage or disadvantage a group defined by a protected or sensitive attribute, on the dimensions the product cares about. Many formal definitions exist (demographic parity, equalized odds, calibration across groups); they disagree in important ways — a provable incompatibility — and it is almost never the PM's job to pick between them unilaterally. (For the canonical treatment, see Barocas, Hardt, and Narayanan, *Fairness and Machine Learning: Limitations and Opportunities*, [fairmlbook.org](https://fairmlbook.org/).)

**Product-scope manifestation.**

- The populations the feature serves well, serves badly, or silently excludes.
- The error-rate disparity across cohorts that a reasonable customer or regulator would notice.
- The "default assumption" the model makes about a user — what it assumes about their situation, language, context, device — and who that default leaves behind.

**Worked example — PM altitude.**

A resume-screening feature. The right PM move is not to pick between demographic parity and equalized odds; it is to **name the cohorts the feature must work across (seniority bands, geographies, non-native English applicants, non-traditional career paths), state the error-rate disparity the product will accept, and require a measurement plan before launch**. The specific metric is chosen by the risk engineer and the governance architect. The product requirement — "we measure disparity on these cohorts and we will not ship above threshold X" — is yours.

**Route question.** *Is the measurement framework and the specific metric already set by our AI governance partners?* If yes, cite the framework and work inside it. If no, [defer sideways](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md#the-routing-map) to the `ai-risk-engineer` and upward to the `senior-ai-governance-architect` for the choice.

## 2. Transparency

**Definition.** The property that users, operators, and reviewers can tell, at the right moment, that AI is involved; what it is doing; what data it uses; and what the limits of that involvement are.

**Product-scope manifestation.** This one is almost entirely the PM's. Transparency lives at the product surface — the moment the user meets the feature and the record the system leaves behind.

- **To users:** the disclosure copy and placement ([Chapter 4](04-ai-disclosure-at-the-product-surface.md) treats this in depth).
- **To operators / internal reviewers:** the labels on which actions were agent-taken versus human-taken.
- **To auditors:** the record of what the system did, when, and why ([Chapter 5](05-opt-out-and-human-review-as-responsible-ai-primitives.md) and [Chapter 7](07-diagnosing-and-communicating-ai-reliability-incidents.md)).

**Worked example — PM altitude.** A support agent that drafts replies. The transparency surface decisions:

- End-user sees "written with AI, reviewed by a human" label if the draft shipped unedited; sees nothing if the draft was substantially rewritten (because the output is now the human's).
- Reviewer sees a confidence score, the trigger that surfaced this item, and the three top sources the draft pulled from.
- Admin audit view shows, per ticket, whether the reply was agent-generated, agent-drafted-human-edited, or fully human.

Each of those is a product spec, not a model choice.

**Route question.** *Does our org have a baseline disclosure standard I must inherit from?* If yes, inherit — do not re-litigate. If no, see [Chapter 4](04-ai-disclosure-at-the-product-surface.md).

## 3. Privacy

**Definition.** The property that user data flowing through an AI system is collected, used, retained, and deleted consistent with user expectations and legal obligation. Includes specific concerns around **training-time use** (is my data training a model?), **inference-time leakage** (can the model expose someone else's data to me?), and **retention** (what is logged, where, and for how long?).

**Product-scope manifestation.**

- The consent surface: what is the user told about how their data is used, and when.
- The training-use opt-out: whether and how a user can decline having their inputs used to improve the model.
- The minimum-data principle: is the feature taking more data than it needs? If so, why?
- The retention policy: how long are prompts, outputs, and derived signals kept, and for what explicit purpose?
- The cross-tenant isolation guarantee (for B2B): whether a tenant's data can show up in another tenant's inference path. This is nearly always a hard "no" that your enterprise customers will insist you certify.

**Worked example — PM altitude.** A B2B document-summarization feature. The privacy spec in the PRD names: retention duration for prompts and outputs, the tenant-isolation guarantee, the training-use posture (default off for customer content, opt-in where offered), and the deletion path (how an admin removes a document and all derived indexes).

**Route question.** *Which decisions are policy-set, and which are per-feature?* Privacy posture is almost always org-level (set by a DPO, legal, or governance partner). The per-feature decisions are about what data the feature actually needs and surfaces; those are yours. Legal review before launch is non-negotiable; the review is faster when the PRD already names the above.

## 4. Bias detection

**Definition.** The ongoing practice of measuring whether a model's outputs or decisions exhibit unwanted correlations with sensitive attributes (fairness, from a measurement angle) or exhibit skew that would compromise the feature's usefulness or legitimacy. Bias detection is the **ongoing measurement arm** that keeps fairness honest after launch.

**Product-scope manifestation.** For a PM, bias detection is the muscle of **having a live measurement in production** rather than a one-time fairness audit at launch. Three product decisions sit here:

- **What is measured.** Cohorts, error metrics, outcome disparities — matched to the cohorts the fairness spec named.
- **How often.** Weekly, monthly, on every model version bump — pick a cadence matched to the rate the model can drift.
- **Who gets the alert and acts on it.** A dashboard nobody looks at is theatre. Name the owner and the escalation path.

**Worked example — PM altitude.** The resume-screening feature from §1. The bias detection spec: per-cohort false-positive and false-negative rates run weekly; a page to the risk engineer when disparity exceeds X; auto-rollback to the prior model version when disparity exceeds Y.

**Route question.** *Does the bias-detection pipeline exist already for other features?* If yes, slot into it with the specific cohorts your feature cares about. If no, flag that the feature is launching ahead of the measurement infrastructure — which is a [roadmap trade-off](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md), not a quiet omission.

## 5. Audit trails

**Definition.** The durable, queryable record of every consequential action an AI system takes, along with the inputs that led to it, the model version, and the policy context. Audit trails exist to answer two questions: *what happened to this one case?* and *what happened across all cases this month?*

**Product-scope manifestation.** Product-scope audit trails are a thinner version of what regulated-system auditors design, but the structure is similar:

- **Per-event log:** for every consequential action (ship a draft, approve a refund, change a user's status), record the input, the agent's output, the model/prompt version, the policy version in force, the human reviewer (if any), the reason the reviewer gave, and a stable identifier for the run.
- **Queryable surface:** a tool that lets a reviewer pull up a specific case *and* a cohort-level view. "What did the agent do on Tuesday to tickets mentioning refunds?" is a one-minute query, not a two-day engineering ticket.
- **Retention aligned with policy:** long enough for the customer-complaint and regulatory-inquiry window, no longer than privacy constraints allow.

Module 06 covers the agent-runtime side of this at [Chapter 8](../mod-006-agent-design-autonomy-hitl-escalation/08-agent-triggered-escalation-and-audit-trails.md). The mod-009 angle adds the responsible-AI framing — the audit trail is what makes transparency, bias detection, and incident response legible after the fact.

**Worked example — PM altitude.** The support-agent feature. Audit trail spec: every ticket-action records the inputs, the model version, the escalation triggers that did or did not fire, the review disposition, and the final action. Retained for the complaint window. Queryable by ticket ID, by cohort, and by trigger type.

**Route question.** *Will this trail satisfy the regulator we care about?* That is a question for the governance partner. *Will this trail answer our own incident questions?* That is yours. Build to the second; have the partner validate for the first.

## 6. Explainability

**Definition.** The property that a model's output can be accompanied by an account of *why* it took that output, in terms a reasonable audience can act on. Levels range from "the top three features that drove the decision" (for a classical ML model) to "a summary of the retrieval sources and the reasoning path" (for a modern LLM system). Note: "the model generated this text" is not an explanation — it is the artefact you are trying to explain.

**Product-scope manifestation.**

- **For the user** affected by the decision: a human-readable reason, at a depth appropriate to the stakes. ("Your application was declined because the model identified three factors in your recent activity. Here are the factors, and here is how to contest the decision.")
- **For the operator / reviewer:** a richer surface — the retrieval sources, the confidence score, the policy matches — so the reviewer can tell approve from reject at a glance.
- **For the auditor / regulator:** a reproducible path from input to output, often including the model and prompt version.

**Worked example — PM altitude.** A loan-eligibility feature in a fintech product. Explainability spec:

- User-facing: plain-language reason-codes, mapped from the model's feature-importance output by the risk team, surfaced in-app and in the adverse-action notice. (In the US, ECOA Regulation B, [12 CFR §1002.9](https://www.consumerfinance.gov/rules-policy/regulations/1002/9/), requires a creditor to state specific principal reasons for an adverse action, within 30 days — vague terms like "internal standards" do not satisfy the rule.)
- Reviewer-facing: the top-k features with weights, the comparable-decision history.
- Auditor-facing: the full inference record with model version and policy context, pulled from the audit trail.

The PM does not pick the feature-importance method. The PM specifies what each audience sees, at what depth, and at which moment.

**Route question.** *Is there a regulated explainability obligation on this decision?* If yes (credit, hiring, housing, some healthcare cases), the explanation surface is a compliance surface, not a UX surface — bring legal and the governance architect in before the first sketch.

## How to use these six in a PRD

The six primitives earn space in a PRD section titled *Responsible AI considerations* or similar. The right altitude is one paragraph per primitive the feature meaningfully touches, with:

- **What is in scope** (specific cohorts for fairness, specific user surfaces for transparency, specific data for privacy, and so on).
- **What is being measured** (and the owner of the measurement).
- **What the launch gate is** (a threshold, not a wish).
- **The route question for the open items** (who you have asked, who you are waiting on).

If the paragraph is one line and starts *"We will be mindful of..."* — that is theatre. The purpose of the primitives is to turn the mindfulness claim into a few concrete, checkable statements.

## The pattern across the six

The six are different in substance but share a structural pattern — each has a **product-surface manifestation** (the PM owns), a **measurement obligation** (shared with the risk engineer), and a **framework / policy framing** (deferred to governance). The right habit is to name all three in a PRD rather than conflate them. The next chapter installs the framework-vocabulary layer so that the third item has a shared language to defer *into*.

## Summary

- Six product-scope primitives recur: fairness, transparency, privacy, bias detection, audit trails, explainability.
- Each has a specific product-surface manifestation a PM can write into a PRD; each also has a measurement and framework layer that is routed to a specialist.
- The PRD section lives at paragraph-per-primitive depth, with scope, measurement, launch gate, and open-item route for each.
- The most common failure is conflating "we care about fairness" with "we have specified fairness." The former is a wish; the latter is a scoped, measured, routed product decision.

Next: [Chapter 3 — Governance Frameworks at a Vocabulary Level](03-governance-frameworks-at-a-vocabulary-level.md).
