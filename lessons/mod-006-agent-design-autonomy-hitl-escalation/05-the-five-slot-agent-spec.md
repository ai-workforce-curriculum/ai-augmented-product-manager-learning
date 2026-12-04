# The Five-Slot Agent Spec

> **Chapter 5 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

This chapter installs the canonical spec artefact of the module. Every agent gets five slots filled in; if a slot is empty, the agent is not yet specified. The slots are what you hand to engineering, what QA writes evals against, and what support reads when something goes wrong.

## Motivation

A prose PRD can be read by humans. An agent spec needs to be read by *four* audiences: the PM who wrote it, the engineer who implements it, the QA/eval reviewer who tests it, and the support person who gets the escalations when it misbehaves. Prose rarely survives that many readers intact.

The Wonderschool engineering writing names a five-slot specification that works as the backbone for all four audiences.<!-- needs-research: confirm the canonical Wonderschool engineering-blog post, title, author, URL, publication date for the five-slot agent spec --> The slots are: **job description**, **tool access**, **decision boundaries**, **escalation path**, **success measures**. Fill them in; move on.

## Slot 1 — Job description

What is this agent supposed to accomplish, for whom, under what conditions?

A good job description is one short paragraph that names the outcome, the audience, and the operating window. A bad one reads like a system prompt from a how-to post ("You are a helpful assistant that…").

- **Good.** *"Draft a first-pass reply to Tier-1 support tickets tagged `billing` or `account-access`, in the voice of our support team, for English-language North American customers on Business and Enterprise plans. Ready for a human reviewer to approve, edit, or escalate within one business hour."*
- **Bad.** *"You are a helpful support agent."* No outcome, no audience, no scope, no bar.
- **Good-looking but hides a problem.** *"Handle Tier-1 support tickets."* Looks concrete; is actually unbounded. "Handle" could mean draft, could mean send, could mean resolve, could mean escalate. Different engineers will build four different agents from this.

The job description is the one slot where vagueness is immediately expensive — everything downstream (tool access, decision boundaries, escalation path, success measures) refers back to it.

## Slot 2 — Tool access

Which tools can the agent invoke? Which are explicitly off-limits? What's the shape of each tool's input and output?

List the tools explicitly, by name, with their read/write semantics:

- **Read-only tools.** Knowledge-base lookup, ticket history query, customer-record read, policy-document retrieval, prior-ticket search.
- **Write tools.** Draft-reply (creates a draft, does not send), set-ticket-category, attach-knowledge-base-article, mark-ticket-pending-review.
- **Explicitly off-limits for this agent.** Send-reply (requires reviewer approval at Chapter 7's review surface), refund-issue (tier-2 handoff to a different agent/workflow), modify-customer-plan (never automated, tier-4).

Spelling out "off-limits" is as load-bearing as spelling out what's allowed. An agent with no explicit no-list drifts; every new feature request becomes a "while you're at it, can it also…" that nobody said no to.

**The hand-off boundary.** The PM writes the tool list. The engineer implements the governed tool invocation layer (Chapter 6) that enforces it. You do not design the sandbox; you specify what the sandbox must prevent.

## Slot 3 — Decision boundaries

What is the agent allowed to decide by itself? What must it defer? What's in scope and what's out?

Three sub-lists, written tightly:

- **In scope and decided by the agent.** The ticket category, which knowledge-base article is most relevant, the shape and tone of the draft reply, whether to pull the customer's prior tickets, whether the draft is ready for review.
- **In scope and deferred.** Any ticket mentioning legal threats, chargebacks, or specific competitor names on a pre-flagged list — escalate for human triage even if the agent has an opinion. Any draft whose confidence is below the threshold defined in the escalation rules.
- **Out of scope entirely.** Enterprise accounts — hand off to the named account rep. Tickets older than 72 hours — hand off to the delayed-response specialist. Non-English tickets — hand off to the localisation team.

The most common failure here is skipping the second sub-list. "Make the agent decide X" is not a spec until you have also written "except when Y, in which case defer to Z." The deferral list is where review-surface design (Chapter 7) and escalation rules (Chapter 8) hook in.

## Slot 4 — Escalation path

When the agent can't or shouldn't proceed, what happens next?

A complete escalation path specifies four things:

1. **Trigger.** What condition fires this escalation? Confidence under 0.6? Tool-call budget exceeded? Policy-category match on legal-threat language? A reviewer explicitly flagging a prior similar case? (See Chapter 8 for the canonical triggers.)
2. **Target.** Who receives the escalation? The on-duty Tier-2 support agent? A specific named queue? A specific Slack channel? A page?
3. **Surface.** Through what UX does the handoff arrive? (Chapter 7 is the full treatment.) At minimum: the item appears with the agent's action, its reasoning, the trigger that fired, and the affordances the reviewer has.
4. **SLA.** How quickly is the escalation expected to be handled, and what happens if it isn't? Does the ticket re-escalate to a different queue? Does the customer get a status email?

An escalation path with three of four fields filled in is an escalation path with a specific gap that engineering will either paper over or quietly guess at. Fill all four.

## Slot 5 — Success measures

How do you tell this agent is working?

"Measurable" and "verifiable" are the bar. "User satisfaction" is neither; neither is "accuracy." Both are post-hoc labels for something you still have to define.

Pick two to four measures that are:

- **Specific.** Not "accuracy" but "percent of Tier-1 billing drafts approved by the reviewer with no edits, measured weekly against a 200-item rolling sample."
- **Verifiable without heroics.** The data to compute the measure exists, is accessible, and can be computed cheaply enough that the team actually looks at it.
- **Tied to the job description.** Each measure maps back to a specific claim in slot 1. If the job description says "ready for reviewer approval within one business hour," one of the measures is time-to-review-ready.

Include at least one *offline* measure (computable on a held-out eval set, no human in the loop) and one *in-production* measure (observed in the real review surface, with a human in the loop). The offline measure catches regressions between releases; the in-production measure catches reality drift the offline set didn't anticipate. This two-measure pairing is the backbone of the mod-002 eval pipeline the agent will feed into.

## A worked example

Below is a tight five-slot spec for a hypothetical agent. Use the shape; vary the specifics for your workflow.

> **Agent: Tier-1 Billing-and-Account Reply Drafter**
>
> **Job description.** Draft a first-pass reply to inbound support tickets tagged `billing` or `account-access`, in the support team's voice, for English-language North American customers on Business and Enterprise plans. Draft must be ready for human reviewer approve/edit/reject within one business hour of ticket intake.
>
> **Tool access.**
> - *Read-only:* knowledge-base lookup, customer-record read, prior-ticket search, policy-document retrieval.
> - *Write:* draft-reply (no send), set-category, attach-kb-article, mark-ticket-pending-review.
> - *Off-limits:* send-reply, refund-issue, plan-modify, enterprise-escalation-queue.
>
> **Decision boundaries.**
> - *Decides:* category (from eight-class list), KB-article relevance, draft shape and tone, context pull.
> - *Defers:* tickets mentioning legal threats, chargebacks, or any of the four competitor names on the legal-flagged list; drafts with confidence below 0.65 on classification; drafts over 400 words.
> - *Out of scope:* enterprise accounts, tickets older than 72 hours, non-English, tickets escalated from Tier-2.
>
> **Escalation path.**
> - *Triggers:* (a) confidence below 0.65 on classification; (b) tool-call budget over 15 calls per draft; (c) policy-category match on legal-flag or competitor-name list.
> - *Target:* on-duty Tier-2 queue; separate legal-flag queue for category-c triggers.
> - *Surface:* review-queue item with agent action, reasoning, trigger, pulled context, approve/edit/reject/escalate affordances.
> - *SLA:* 2 business hours to review; re-escalate to Tier-2 supervisor queue if unreviewed.
>
> **Success measures.**
> - *Offline:* classification accuracy ≥ 92% on a 500-item labelled eval set, refreshed quarterly.
> - *In-production:* reviewer-approve-no-edits rate ≥ 60% on a weekly 200-item rolling sample.
> - *In-production:* reviewer time-to-approve ≤ 90 seconds median on sampled items.
> - *Guardrail:* customer re-open rate on approved tickets ≤ 8% within 7 days of resolution.

Four readers — PM, engineer, QA, support — can each pick up this spec and know what's theirs to do. That is the whole bar.

## Common failures

- **Skipping decision boundaries.** The most common gap. The agent ships, and every "edge case" that comes up is really a deferral the spec never named. Fix by writing the deferral list before engineering starts, not after.
- **Writing a job description that reads like a system prompt.** "You are a helpful…" is not a specification — it is a tone instruction. Put the outcome, audience, and scope in the job description; let engineering write the system prompt from it.
- **Success measures that cannot be computed.** "Customer satisfaction" cannot be computed from the support stack as-is. "Weekly no-edits approval rate on a 200-item sample" can be. If the measure needs a new data pipeline to exist, say so in the spec — don't pretend the measure is already available.
- **No off-limits list.** Tools that are not explicitly forbidden tend to get wired in by a well-meaning engineer who notices the agent would run a bit smoother with them. The off-limits list is the fence; it has to be written.

## Summary

- Five slots: **job description**, **tool access**, **decision boundaries**, **escalation path**, **success measures**.
- Every slot must be filled; empty slots become engineering guesses that nobody signed off on.
- The specification is for four audiences — PM, engineer, QA, support. Each one should be able to pick up the spec and know what's theirs.
- The five-slot spec is the PM's output artefact for this module. Chapter 6 covers the runtime literacy you need to review the engineering proposal that comes back.

Next: [Chapter 6 — The Agent + Runtime Shape at the PM Level](06-the-agent-runtime-shape-at-the-pm-level.md).
