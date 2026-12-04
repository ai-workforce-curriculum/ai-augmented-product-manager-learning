# Exercise 03: Design the Human Review Surface for One Escalation

**Module:** [Module 06: Agent Design — Autonomy, HITL, and Escalation](../README.md) · **Time:** 90–120 minutes · **Output:** a review-surface item sketch + three-failure-mode pressure test + reviewer workload note

## Problem statement

Chapter 7 installed the frame that the review surface is a product in its own right. The exercise is to design one review-surface item in enough detail that an engineer could start wireframes and a support lead could start reasoning about reviewer workload.

You are picking ONE escalation case — from the escalation path you wrote in Exercise 02, or from a fresh hypothetical — and specifying the moment a human reviewer sees it. That moment is where autonomy is earned or lost; it is worth spending an hour on the design.

## Prerequisites

- [Chapter 7](../07-the-human-review-surface-as-a-product.md) (review surface as a product).
- [Chapter 2](../02-the-four-autonomy-tiers.md) (autonomy tiers — specifically the tier 2 and tier 3 failure modes).
- Ideally, your Exercise 02 spec — one of the triggers you wrote in slot 4 is the natural source for the escalation case in this exercise. If you do not have a prior spec, invent a realistic hypothetical case clearly labelled as such.

## Steps

1. **Describe the escalation case.** One paragraph. What agent is running? What was it about to do (or did it do, if the tier is 3)? What signal triggered the escalation — the specific rule from Chapter 8 that fired? Who is the reviewer — role, context, typical work mix? What decision do they have to make, in one sentence?
2. **Sketch the review-surface item.** For the four required pieces from Chapter 7, write out the content in prose or as an annotated plain-markdown list. No ASCII art needed; prose is fine.
   - **Action line.** The one-sentence summary the reviewer's eye lands on first. Scannable in under two seconds.
   - **The WHY block.** The trigger that pulled this item into review, plus the agent's reasoning for its action — three bullets is enough. Not a full chain-of-thought dump.
   - **Affordances.** The specific set of buttons / keyboard actions / form fields the reviewer uses. Pick the smallest set that matches the workflow (from the five canonical ones in Chapter 7: approve, edit, reject, escalate-further, defer).
   - **Reviewer context.** The customer / request / policy context the reviewer needs that they don't already carry in their head. List the three items shown by default; name what is behind a one-click expansion.
3. **Pressure-test for the three failure modes from Chapter 7.**
   - **Rubber-stamp fatigue.** How does your design prevent the reviewer from clicking approve in under 2 seconds without reading? Name the specific element — a diff-from-typical indicator? a batch/not-batch mode? a cognitive-friction pattern?
   - **Context-empty review.** How does your design let the reviewer check the agent's work without re-doing it? Name the specific content in the WHY block that makes the check fast.
   - **No learning loop.** When the reviewer edits or rejects, what happens with that signal? Pick at least one of the three paths from Chapter 7 (eval case, policy rule, spec amendment) and name the owner and cadence.
4. **Size the reviewer workload.** Quantify:
   - **Items per reviewer per hour** this design is calibrated for (sustainable, not sprint speed).
   - **Expected arrival rate** of items from this trigger (your rough estimate is fine — order of magnitude).
   - **Escape hatch** when the queue exceeds the sustainable rate. What happens — pager for a secondary reviewer? Auto-approve low-risk items with a note? Agent pauses? Decide in advance, not during the surge.
5. **Write the degraded-mode question.** Not required for passing the exercise, but push yourself to answer: what does this surface look like when the agent's confidence signal is unavailable — the model is returning NaN, the calibration is stale, the policy-match service is down — and every item is escalating? The reviewer can't handle 10x normal volume; what triages the queue when the automated triage is broken?

## Starter guidance

- **Use the worked sketch at the end of Chapter 7 as shape reference.** The billing-chargeback example is calibrated to what a good single-item design looks like. Match the shape; vary the specifics.
- **Start with the action line and work out.** If you can't write a scannable one-sentence action line, the escalation case is not well-scoped — the agent might be doing more than one thing in this step, or the trigger might not be well-defined.
- **Reviewer context is the slot that absorbs scope creep.** The temptation is to show everything. Three items by default, with one-click expansion for the long tail. If you find yourself showing eight items by default, prune hard.
- **Reviewer workload is a hard constraint, not aspirational.** If your design is calibrated for 40 items per hour and the trigger will produce 400 per hour, the design is incoherent. Either the trigger is too aggressive (tune up thresholds), the surface is too slow (simplify affordances or context), or you need multiple reviewers. Decide which.
- **The learning loop is the slot that gets skipped.** "Someone will look at the rejects" is not a learning loop. Name the person, the path (eval case / policy rule / spec amendment), and the cadence.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Escalation case paragraph** names agent, action, trigger, reviewer role, and the decision in one sentence.
- **All four pieces of the review item** (action line, WHY, affordances, reviewer context) are present and specific.
- **Three failure modes pressure-tested** with specific defences for each — or an honest admission that one is unmitigated with a specific "what I'd add to fix it."
- **Reviewer workload quantified** — sustainable items/hour, expected arrival rate, escape hatch all named with numbers (even rough ones).
- **Learning loop named** with path, owner, and cadence.

## Stretch goals

- **Design the mobile variant.** Many review surfaces have a mobile reviewer context (support lead pulled in from a Slack ping, on-call rotation). What changes when the reviewer has a phone and 60 seconds between other tasks? Which affordances fall away? What has to be scannable in one glance?
- **Write the reviewer training note.** In 150 words, what do you tell a new reviewer about this surface on their first day — specifically, what should they NOT approve on glance, and how will they know? If you can't write it, the surface itself doesn't communicate it.
- **Design for queue aging.** Items that sit in the queue past their SLA need a different treatment than fresh items. Add aging semantics to your design — do stale items get re-routed, re-prioritised, auto-escalated? What's the visual signal?
- **Trace the rejection-to-eval path end to end.** When a reviewer clicks reject with reason "wrong category," what exact pipeline carries that signal into an eval case for the next model release? Cross-link [mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) if you have read it.

## Keep it

The review-surface sketch feeds Exercise 04 — the escalation rules you write there will each need to trace into a surface element you have already designed. By the end of the four exercises you have a complete design artefact: a decomposed workflow (Ex. 01), a five-slot spec (Ex. 02), a review surface (Ex. 03), and the full escalation ruleset + audit schema (Ex. 04). Hand it to an engineer; see what they build.
