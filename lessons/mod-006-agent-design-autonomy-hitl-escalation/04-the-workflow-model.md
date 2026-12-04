# The Workflow Model: Classification → Analysis → Implementation → Review

> **Chapter 4 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

Four stages, in order: **classification**, **analysis**, **implementation**, **review**. Most agent-assisted workflows fit this shape. The value of the shape is that each stage has its own question, its own typical autonomy tier, and its own metrics — so the design work breaks into four tractable problems instead of one soggy one.

## Motivation

"The agent does X" is not a spec. It is a one-line hope. The reason PM specs drift into vagueness is that most real workflows do several different things in sequence, and treating them as one thing hides where the design decisions actually live.

Vercel's writing on agent workflows names a four-stage split that gives you the handles.<!-- needs-research: confirm the canonical Vercel engineering-blog post, title, author, URL, publication date for the classification → analysis → implementation → review workflow model --> Classification. Analysis. Implementation. Review. Each stage answers a different question, and each stage can sit on a different autonomy tier (Chapter 2).

## The four stages

### 1. Classification — what kind of thing is this?

The first job is to sort the input into a class. Not to understand it in depth, not to act on it — just to figure out which downstream path handles it.

- **Example questions.** Which support category is this ticket? Which product does this feedback refer to? Which risk tier does this transaction belong to? Is this request in-scope for the agent at all?
- **Typical autonomy tier.** Tier 1 (AI decides/performs). Classification is usually high-verifiability — you can diff the agent's class against the resolution class after the fact — and low-stakes, because misclassification is corrected downstream.
- **Typical metric.** Classification accuracy against a held-out labelled set, confusion matrix, drift rate week over week.
- **Common failure.** The class set is wrong. The agent is forced to pick between eight buckets, none of which fits the actual request, and defaults to the most common wrong answer. Fix at the class set, not at the model.

### 2. Analysis — what's going on in this specific one?

Given the class, what's the read on this instance? The stage where the agent pulls context, computes features, and forms a position before it acts.

- **Example questions.** What has this customer tried already? What's their account tier, their history, their support interaction last month? What's the risk score on this specific transaction? What does the policy say about the specific claim?
- **Typical autonomy tier.** Tier 1 (if the analysis is purely read-only) or tier 2/3 (if the analysis itself has side effects — e.g., firing off API calls to systems with rate limits or costs).
- **Typical metric.** Calibration — when the agent says "high confidence," is it actually right more often? Context-retrieval precision and recall. Time to analysis complete.
- **Common failure.** Confident analysis built on wrong or stale context. The agent pulls the right record for the wrong customer, or uses a policy version that was superseded last week. Fix at the context plumbing, not at the model.

### 3. Implementation — act.

Now take the action the analysis pointed to. Draft the reply, update the record, open the PR, book the refund, send the email.

- **Example questions.** What exactly is the action? What's the parameterisation? Who's the counterparty? What side effects does this fire?
- **Typical autonomy tier.** Tier 2 or tier 3, depending on reversibility. Irreversible or externally visible actions (outbound emails, refunds, PR merges to production) usually sit at tier 2. Reversible or internal actions (auto-tagging, ticket routing, internal status updates) can sit at tier 3.
- **Typical metric.** Action-correctness on a sampled audit, side-effect-regret rate, time to action.
- **Common failure.** Right analysis, wrong action. The agent correctly reads that the customer wants a refund and incorrectly fires off the retention flow because the implementation step's tool mapping was ambiguous. Fix at the tool access (Chapter 5) and the five-slot spec's decision boundaries.

### 4. Review — did it go well?

The feedback stage. Was the action right in hindsight? Did the customer come back satisfied? Did the downstream process ingest the record cleanly? What signal does this run leave for the next run to learn from?

- **Example questions.** Did the reviewer approve or edit this? Did the customer re-open the ticket? Did the downstream system reject the update? Are we seeing a cohort of similar outcomes that drift from expected?
- **Typical autonomy tier.** Tier 2 (if a human reviewer is the review mechanism) or a mix (a sampled audit may be tier 1 for most items and tier 2 for flagged ones).
- **Typical metric.** Downstream re-open rate, reviewer edit rate, policy-violation catch rate, time to review, queue depth.
- **Common failure.** No review, or review signal that never feeds back. The agent runs, actions happen, nobody updates the eval set or the policy, and the system drifts silently. Fix at the learning loop (Chapter 7).

## The compact view

| Stage | Question | Typical tier | Typical metric | Common failure |
|---|---|---|---|---|
| Classification | What kind of thing? | 1 | Accuracy, drift rate | Wrong class set |
| Analysis | What's going on here? | 1–3 | Calibration, retrieval precision | Stale or wrong context |
| Implementation | What action advances the goal? | 2–3 | Action-correctness, side-effect regret | Right read, wrong tool |
| Review | Did it go well? | 2 (sampled 1) | Re-open rate, reviewer edit rate | No learning loop |

## Why this splits the design work

Three things get cheaper when you split a workflow into these four stages before you write the spec:

1. **Autonomy tiers are per stage, not per agent.** The classification stage can run at full autonomy while the implementation stage gates every action through a human reviewer. Trying to pick a single autonomy tier for the whole agent forces one of two bad compromises: too much friction on the cheap stage or too little oversight on the expensive one.
2. **Metrics and evals attach to stages.** A classification eval is a confusion matrix. An analysis eval is a calibration curve. An implementation eval is a sampled correctness audit. A review eval is a time-to-review and re-open rate. If the spec says "the agent is 95% accurate," you cannot tell which stage it is 95% accurate at — and more usefully, you cannot tell which stage is breaking when the number drops to 80%.
3. **Escalation attaches to stages.** The escalation triggers from Chapter 8 — confidence under threshold, tool-use budget exceeded, policy-category match — fire at specific stages. Confidence-under-threshold almost always fires at analysis. Tool-budget-exceeded almost always fires at implementation. Policy-match can fire at classification or at implementation; which matters because the review surface is different in each case.

## The move

When you sit down to write a spec or review a proposal:

1. Decompose the workflow into the four stages. If one stage is doing two things, split it further.
2. For each stage, pick an autonomy tier and name the specific metric you will watch.
3. Name the dominant failure mode for each stage and say which design artefact (tool access, review surface, escalation rule, audit field) defends against it.
4. Only then write the spec.

Chapter 5 is where that spec gets written.

## Summary

- Classification, analysis, implementation, review. Four stages in order.
- Each stage carries its own question, typical autonomy tier, and metric. Designing against stages is tractable; designing against a whole-agent blob is not.
- Autonomy tiers, evals, and escalation rules all attach to stages. The spec gets easier to write once the stages are explicit.

Next: [Chapter 5 — The Five-Slot Agent Spec](05-the-five-slot-agent-spec.md).
