# The Human Review Surface as a Product

> **Chapter 7 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

The human review surface is a first-class product with its own UX. Not a backlog of tickets, not a pager-duty queue, not an Admin tool tacked onto the end of a build. If you treat it as a bolt-on, tier-2 (suggest-and-approve) and tier-3 (act-and-audit) agents collapse into either "rubber-stamp everything" or "ignore the queue." Either way, autonomy that was supposed to be gated stops being gated.

## Motivation

The review surface is where the autonomy tiers actually get earned. The spec may say "tier 2, human approves," and the escalation rules may say "fire on confidence below 0.65" — but the only thing that makes those real is the moment a human looks at a review item and makes a call. If that moment is too slow, too context-empty, or too obviously identical to the item before it, the review stops being a review. The agent is effectively running at a tier higher than you said it would.

Wonderschool's engineering writing on review as a product — the second half of their five-slot framing — treats the review surface as the design work that *earns* the autonomy upstream.<!-- needs-research: confirm the canonical Wonderschool engineering-blog post on the review surface, title, author, URL, publication date --> This chapter installs that frame.

## The anatomy of a review item

Every review surface item shows a reviewer four things, usually at a glance plus one click to go deeper:

### 1. The action

What did the agent do (tier 3) or propose to do (tier 2)? One sentence, scannable in under two seconds, specific enough to tell "approve" from "reject" without reading the rest.

- **Good.** *"Draft refund of $148.00 to Customer #4821 for order #99231 — shipping damage claim."*
- **Bad.** *"Agent processed ticket."*

The action line is what the reviewer's eye lands on first. If it is vague, the reviewer has to click through for every item, which murders throughput; if it is wrong in a way that is only visible after a click, the reviewer approves on glance and the item ships wrong.

### 2. The why

Why did this item land in front of a human? Two pieces: the trigger that pulled it out of autonomous handling, and the agent's reasoning for the action it took or proposed.

- **The trigger.** *"Confidence 0.58 on classification (threshold 0.65)."* Or *"Mentions a flagged competitor name."* Or *"Dollar amount above $100."* The reviewer should see immediately *why* this item was escalated, because that shapes what they are checking.
- **The reasoning.** Not a full chain-of-thought dump — a short, structured summary of what the agent concluded and what inputs it used. Three bullets is plenty. The point is that a reviewer can check the agent's work, not re-do it from scratch.

Items that show the action without the why are the fastest way to rubber-stamp. The reviewer doesn't know what to look for, so they default to "it looks fine."

### 3. The affordances

What can the reviewer do? Pick the *smallest set that matches the workflow*, and make them keyboard-reachable.

- **Approve** — fire the action. Default on tier 2.
- **Edit** — change the action before firing. The edit signal is the most valuable one for the learning loop (see below) — this is where the reviewer tells you *how* the agent was wrong.
- **Reject** — do not fire. Usually combined with a reason-code from a short list ("wrong category," "off-tone," "customer not eligible," "policy hit") so the signal is categorised.
- **Escalate further** — hand off up a tier. For items where even this reviewer shouldn't be approving (legal threat, high-dollar policy call). Not every surface needs this; include it where the escalation path from Chapter 5 says it should exist.
- **Defer** — park for later, with a reason. Useful for items that need information the reviewer doesn't have yet. Not a dumping ground; deferred items should re-appear with a specific trigger (information arrived, SLA breach).

Five affordances is the ceiling for a well-designed review item. If the surface needs six or seven, the workflow is probably two workflows wearing a trench coat.

### 4. The reviewer context

What context does the reviewer need that they don't already carry in their head? Prior tickets from this customer, the policy at issue, the account tier, the full input the agent received. Surface it as expandable sections, not as a wall of text.

The design question is calibration. Too little context, and the reviewer re-does the agent's work; too much, and the reviewer skims. A good rule of thumb: show the top three context items the reviewer will need in 80% of cases, and make everything else one click away.

## Reviewer workload is a design constraint

A review surface serves a specific throughput. If 400 items land on one reviewer in a day and each item needs 90 seconds of genuine attention, the system is over its budget by six hours before lunch. Three things to specify in the design:

- **Items per reviewer per hour, sustainable.** State the number. "40 per hour, sustainable" is not a nice-to-know; it is a design constraint that gates every upstream decision about escalation rates. If your escalation rules (Chapter 8) are producing 200 per hour per reviewer, either the rules are too aggressive or the review surface is designed for a volume the team cannot staff.
- **The escape hatch when the queue backs up.** What happens when the queue exceeds its sustainable load? Does a secondary reviewer get paged? Does the system auto-approve the oldest low-risk items with a note? Does the agent stop acting until the queue drains? The answer is a product decision; make it before the surge, not during it.
- **Batched vs. individual workflows.** Some items (templated low-risk approvals, bulk re-categorisations) are faster handled in batches of 20 with a single approve-all. Others (high-dollar actions, sensitive customer contacts) must be individual, with the slower flow deliberate. A surface that treats everything as individual wastes reviewer time; a surface that batches everything is where rubber-stamp fatigue lives. Mix deliberately.

## The learning loop

A review surface without a learning loop is a surface where the agent keeps making the same mistake and the reviewer keeps correcting it, forever. Design the loop in from the start, even if the first version is manual.

Three paths the correction signal takes:

1. **Eval case.** A reviewer rejection with a reason-code becomes a row in the next offline eval set. The next model release is scored against it. See [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) for the full eval-pipeline treatment; the review surface is the top of its funnel.
2. **Policy rule.** A pattern of rejections for the same reason — "wrong category on tickets mentioning PO numbers" — becomes a new hard rule in the classifier or in the policy-match escalation trigger. Policy rules close the loop faster than model retraining.
3. **Spec amendment.** Sometimes the pattern reveals a hole in the five-slot spec from Chapter 5 — an out-of-scope case that was never flagged as such, a tool the agent should not have been given, a confidence threshold calibrated wrong. The PM's job is to notice the pattern and amend.

At least one of the three paths must be owned by a named person. "Someone will look at the rejects" is not a learning loop; it is a wish.

## The three failure modes

Chapter 2 named the failure modes of the autonomy tiers. The review surface has its own three.

### Rubber-stamp fatigue

**Symptom.** Reviewer approves 97% of items, usually under three seconds each. The 3% that are actually different look exactly the same at a glance, and the one that was wrong goes through.

**Defences.** (a) Surface the *diff from typical* — if this item is unusually high-dollar, unusually long, unusually from a sensitive customer, mark it visually so the reviewer's eye catches it. (b) Batch the obvious approvals so attention concentrates on the hard ones. (c) Keep the volume inside the sustainable budget. (d) Rotate reviewers so pattern-blindness doesn't set in.

### Context-empty review

**Symptom.** Reviewer has to re-do the agent's work to know whether the item is right. Throughput collapses; the reviewer gets frustrated; items either sit or get rubber-stamped out of exhaustion.

**Defence.** Show the WHY every time. The agent's reasoning, the inputs it used, the trigger that fired. One-click depth for the long tail. Design the expansion to be fast, not comprehensive — a reviewer wants three bullets, not a transcript.

### No learning loop

**Symptom.** Same mistake every week. Reviewer corrections never feed back into the agent, the eval set, or the policy list. Morale on the review team quietly collapses because they can tell they are a correction channel with no upstream effect.

**Defence.** Pick at least one of the three paths above (eval case, policy rule, spec amendment), name the owner, name the cadence. First version can be a weekly meeting; later it is a pipeline.

## A worked sketch

A review surface item for the Chapter 5 example agent (Tier-1 billing-reply drafter) might look like this:

> **[BILLING] Draft reply to Customer #4821 — refund request**
>
> **Trigger:** Policy-category match (chargeback-language detected).
>
> **Action proposed:** Send drafted reply explaining refund timeline and escalation options.
>
> **Agent reasoning:**
> - Customer tagged request as "billing," ticket mentions "chargeback" and "dispute with my bank."
> - Pulled policy article KB-442 on chargeback prevention; drafted reply follows the template, offers refund if customer withdraws dispute.
> - Confidence on classification: 0.81 (above threshold). Escalated anyway because of chargeback-language policy hit.
>
> **Reviewer context:**
> - *This customer:* Business plan, 14 months tenure, no prior chargebacks. 2 prior tickets, both resolved without refund.
> - *This policy:* chargeback-language policy was updated three weeks ago — review the current version in KB-442 before approving.
>
> **Affordances:** Approve · Edit draft · Reject (reason: wrong-category / off-tone / policy-mismatch / other) · Escalate to Tier-2 · Defer
>
> **Elapsed since intake:** 00:23

That item takes a trained reviewer about 60 seconds. It would take 5 minutes without the pulled context and 15 without the reasoning. The design *is* the review throughput.

## Summary

- The review surface is a first-class product. Treating it as a backlog is the fastest way to collapse your autonomy tiers.
- Every review item shows four things: **action**, **why**, **affordances**, **reviewer context**. Each one has a right shape.
- Reviewer workload is a design constraint — specify sustainable items/hour, the overflow behaviour, and the mix of batched vs. individual flows.
- A learning loop (eval case, policy rule, or spec amendment) is mandatory. "Someone will look at the rejects" is not a loop.
- Three signature failure modes — rubber-stamp fatigue, context-empty review, no learning loop — and a specific defence for each.

Next: [Chapter 8 — Agent-Triggered Escalation and Audit Trails](08-agent-triggered-escalation-and-audit-trails.md).
