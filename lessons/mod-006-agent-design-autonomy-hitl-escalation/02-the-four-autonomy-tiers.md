# The Four Autonomy Tiers

> **Chapter 2 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

Every step inside an agent-assisted workflow sits on one of four autonomy tiers. Picking the wrong tier is the single most common upstream reason agents either fail silently or get strangled by review friction. This chapter installs the ladder so you can pick deliberately, step by step.

## Motivation

A workflow is almost never "an agent that runs." A workflow is a chain of steps, each one of which can carry a different amount of human involvement. A support-ticket agent might classify at full autonomy, draft a reply at suggest-and-approve, send the reply at act-and-audit, and leave the final policy call entirely to a human. All four tiers show up in the same workflow.

Teams get themselves in trouble by picking a tier *for the agent* rather than *for the step*. "We're a human-in-the-loop shop" blocks the obvious automation of ticket classification. "We fully automate everything" sneaks the policy call past the reviewer. The right answer is almost always per-step.

## The four tiers

The framing below follows Wisdom's writing on agent autonomy — a four-step ladder that names each tier by who acts and who reviews.<!-- needs-research: confirm the canonical Wisdom engineering-blog post, title, author, URL, publication date for the four autonomy tiers framing -->

### Tier 1 — AI decides, AI performs

The agent chooses the action and takes it. No human in the loop for this step. A reviewer may see the result afterwards in an aggregate audit, or may never see it.

- **When right.** The decision is high-verifiability, the action is reversible or low-stakes, and the volume is too high for a human to touch every case. Classification of inbound tickets into known buckets, deduplication of records, format normalisation, routing.
- **Failure mode.** Hard-to-catch harms. The agent drifts, the drift ships, nobody is looking. Mitigated by audit sampling (Chapter 8) and by picking this tier only for genuinely low-stakes actions.

### Tier 2 — AI suggests, human approves

The agent proposes an action; a human clicks approve, edit, or reject before the action fires. The action does not happen without a human.

- **When right.** The action is irreversible or externally visible, the reviewer can make the call faster than they could originate it, and the volume is low enough that the queue stays current. Drafting outbound customer emails, proposing refund amounts, drafting PRs that touch production code, sending calendar invites on behalf of someone.
- **Failure mode.** Rubber-stamp fatigue. The queue fills up with nearly-identical items, the reviewer clicks approve on all of them, the one wrong one slips through. Mitigated by review-surface design (Chapter 7) and by volume calibration — if the reviewer cannot keep up, you are actually running tier 1 with a fig leaf.

### Tier 3 — AI acts, human audits

The agent takes the action immediately. A human reviews afterwards, on a cadence (per-run, weekly, sampled), and can roll back, correct, or escalate.

- **When right.** Latency matters, the action is reversible or auditable, and a delayed review is a credible deterrent to drift. Auto-tagging CRM records, sorting customer feedback into themes, coding invoices against the chart of accounts, drafting-and-publishing internal status updates where the author's name is on it.
- **Failure mode.** Unreviewed drift. The audit cadence slips, the signal gets stale, the agent diverges from what the team would have wanted. Mitigated by making the audit itself a tier-2 workflow — somebody owns the audit queue, somebody is on the hook for its cadence.

### Tier 4 — AI skipped, human only

No agent runs on this step. The human does the work from scratch.

- **When right.** The judgment is non-delegable (pricing calls, headcount decisions, escalations to the executive team), the context is implicit and unwritten, or the regulatory regime requires a named human (certain healthcare, certain credit decisions). Also: tasks where a team has evaluated agent fit honestly and decided the cost of verification would exceed the saving.
- **Failure mode.** Under-use of a capable tool. The team hand-codes work the model could have done in seconds, the focus budget empties on mechanical work, and the hard calls do not get made. The mirror image of mod-001's "under-delegate" failure mode, at a workflow scope.

## A compact comparison

| Tier | Who acts | Who sees it after | Review cadence | Typical failure |
|---|---|---|---|---|
| 1 — AI decides, AI performs | Agent | Audit sample (or nobody) | Weekly / monthly / incident-driven | Silent drift, hard-to-catch harm |
| 2 — AI suggests, human approves | Human (after review) | Reviewer | Per-item, synchronous | Rubber-stamp fatigue |
| 3 — AI acts, human audits | Agent | Reviewer | Per-run or periodic | Audit cadence slips |
| 4 — AI skipped, human only | Human | Normal workflow | N/A | Under-use, focus budget empties on mechanical work |

The column that matters most for your spec is "typical failure." Every tier has one, and the whole point of the design (surface, escalation, audit) is to buy you against *this specific tier's* failure mode. A tier-3 design that defends against rubber-stamp fatigue is defending against the wrong attack.

## The move — pick per step, not per workflow

Take the support-ticket example and walk it:

1. **Classify the inbound ticket** → tier 1. Classification against known buckets, verifiable against the eventual resolution, extremely high volume. Full autonomy, audit sample weekly.
2. **Pull related prior tickets and customer history** → tier 1. Read-only, reversible, verifiable. Audit on complaint, not by default.
3. **Draft a reply** → tier 2. Irreversible once sent. Human clicks approve, edit, or reject. Reviewer sees the drafted reply, the pulled context, the agent's reasoning for the reply shape.
4. **Send the reply** → part of tier 2 once approved, or tier 3 for low-risk templated replies the team has pre-approved as a class.
5. **Mark the ticket resolved and tag it for CSAT follow-up** → tier 3. Act immediately, audit weekly in aggregate.
6. **Decide whether to escalate the customer to retention for churn risk** → tier 4. A judgment about the account relationship and the current pricing negotiation that lives in a human's head.

One agent, one workflow, four tiers across six steps. That is the right shape most of the time.

## The deliberate pick

A per-step tier pick is a two-line decision:

1. What is the specific failure cost at this step if the agent is wrong and nobody notices for a day? A week? A month?
2. What is the specific review cost (reviewer seconds, elapsed latency, queue depth) of the next tier up?

If the failure cost at tier N dominates the review cost at tier N+1, move up. If the review cost at tier N dominates the failure cost, move down. Most steps settle within one iteration.

The call is *deliberate* when you can state both numbers — not precisely, but with a shape your reviewer and your engineer can push back on. "It looks like a 1-in-100 miss at tier 1 costs us roughly a refund" is a call. "I feel like we should keep a human in the loop" is not.

## Summary

- Four tiers: **AI decides/performs**, **AI suggests/human approves**, **AI acts/human audits**, **AI skipped/human only**.
- Pick per step, not per workflow. Most workflows span multiple tiers across their steps.
- Every tier has a signature failure mode. Design (surface, escalation, audit) is a defence against the failure mode of the tier you picked.
- A deliberate pick names both the failure cost at this tier and the review cost at the next tier up.

Next: [Chapter 3 — Deterministic Workflows vs. Agentic Approaches](03-deterministic-workflows-vs-agentic-approaches.md).
