# Exercise 01: Translate One Business Ask to an ML-Engineer-Ready Spec

**Module:** [Module 10: Cross-Functional Partnership with AI Builders](../README.md) · **Time:** ~2 hours · **Output:** a filled ten-slot spec, a two-page inbound-translation write-up, and a self-critique against the known failure modes

## Problem statement

The outbound translation from [Chapter 3](../03-two-way-translation-between-business-asks-and-technical-specs.md) is the daily craft of this role. Read on its own, it reads obvious. Running it on a real (or realistic) business ask is where you discover that at least three of the ten slots are not in your usual PRD and that filling them changes the conversation with the pod before the first commit lands.

This exercise asks you to pick one business ask, walk it through the ten-slot outbound translation to a point where an applied AI engineer could pick it up on a Monday morning and start work, and then do the reverse translation on the first technical limit you hit.

You are not trying to produce a perfect spec — you are trying to notice *which slots you naturally reach for and which slots you naturally skip*. The gap between the two is the calibration output.

## Prerequisites

- You have read Chapters [1](../01-what-this-module-adds-to-generic-cross-functional-craft.md)–[3](../03-two-way-translation-between-business-asks-and-technical-specs.md) of this module. In particular, the ten-slot shape, the hallucination-budget pattern, and the four-move inbound translation.
- You have read [mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md) at least at the chapter-summary level, since the five-slot brief sits inside the ten-slot AI-feature spec.
- You have read [mod-006](../../mod-006-agent-design-autonomy-hitl-escalation/README.md) at least through the autonomy-tier chapter, so slot 7 of the ten-slot is not new to you.
- You have an AI-feature business ask to work with. Three good sources:
  - A real ask from your current product (strongly preferred).
  - An ask reconstructed from a public product roadmap or launch note.
  - One of the project briefs in `projects/` (project-001 and project-002 both seed suitable asks).

## Steps

1. **Capture the ask as received.** One paragraph. Write the ask exactly as a non-technical stakeholder would say it. Do not pre-translate; the "as received" version is the input to the exercise. Examples: *"Can we use AI to triage support tickets?"* / *"Can the model draft the first version of our weekly customer summary?"* / *"We want the agent to handle refund requests under $50 without a human."*
2. **Fill the ten-slot spec.** Work through the ten slots from [Chapter 3](../03-two-way-translation-between-business-asks-and-technical-specs.md#what-a-builder-ready-ai-spec-actually-contains). For each slot, either write the resolved answer or write *"unresolved — needs resolution from [role/person]"* with a one-sentence note on what resolution would look like. Do not fake answers; unresolved slots are more useful than invented ones.
3. **Mark the budgets.** For slot 4 (quality target with floor) and the hallucination-budget pattern, name at least one named slice where regression is unacceptable and one slice where the budget can be softer. Do not skip this — a single global budget usually hides the slice where the real risk lives.
4. **Author the fallback.** Slot 9. Write explicitly what happens when the model refuses, hallucinates past budget, hits the latency ceiling, or the tool call fails. If the answer is "we'll figure it out," write that — but note that this means the spec is not yet done.
5. **Write the five-sentence role-aware pitch.** For each of the six AI-builder roles in [Chapter 2](../02-the-ai-builder-role-map.md), write one sentence that would catch that role's interest on first read — the slot in your spec they would care about. If you cannot find such a sentence for a role, that role's decision is not yet in your spec.
6. **Simulate the inbound translation.** Pick the first likely technical limit the spec would hit on first read — eval miss on a slice, latency over budget, data not yet labelled, cost too high on the current frontier model. Write a 3–4 paragraph stakeholder-facing framing of that limit, using the four moves from [Chapter 3](../03-two-way-translation-between-business-asks-and-technical-specs.md#the-four-moves): name the limit with a number, name the shape of the error, name the options with costs, make the recommendation.
7. **Self-critique against the failure modes.** From [Chapter 3](../03-two-way-translation-between-business-asks-and-technical-specs.md#translation-failure-modes-to-watch) and [Chapter 9](../09-common-mistakes-and-what-mod-010-does-not-cover.md#common-mistakes), check your spec and inbound-translation write-up for each of the named failure modes: compressing a rate to a vibe, flattening a latency to "slow," erasing data staleness, promising a frontier upgrade, framing probabilistic output as an intermittent bug. Note where your draft slipped.

## Starter guidance

- **Choose a concrete ask, not a representative one.** "Help the support team" is vague enough to pass this exercise without doing the work. "Triage inbound support tickets so the on-call ops rep sees billing-dispute escalations in the right queue within 10 seconds" is specific enough to force the ten slots into real content.
- **Slot 3 (eval set) is the most-skipped slot.** If you have not named an eval set — even "ten hand-labelled examples I will author on Friday" — your spec is not done. Do not accept "we'll write it once we see the behaviour."
- **Slot 7 (autonomy tier) is often answered implicitly.** If your spec implies an autonomy tier without naming it, name it. "AI acts, human audits" and "AI suggests, human approves" produce very different artefacts; the decision belongs in the spec, not in the engineer's head.
- **Slot 9 (fallback) is the one that catches production incidents.** A spec with no fallback is a spec whose first incident will become a launch blocker on fallback design. Pay for it up front.
- **For step 5, writing one sentence per role is a hard discipline.** If the eval engineer's sentence and the designer's sentence are the same sentence, one of them is actually unaddressed. Distinct roles need distinct sentences.
- **For step 6, keep the inbound translation the length of a Slack message, not a memo.** The craft is in the compression. A stakeholder who gets a two-page memo on a Tuesday afternoon will read the first paragraph; the first paragraph is the recommendation.

## Acceptance criteria

You have completed this exercise if all of the following hold:

- **Ten slots filled or marked unresolved.** Every slot has either a resolved answer or a specific *"unresolved — needs resolution from [named role]"* note. No slot is silently empty. Unresolved slots must specify who would resolve them.
- **At least one slot you naturally skipped.** The self-critique explicitly names at least one slot you had to go back and add after your first pass. (If you did not skip any, re-read the spec against a sceptical ML engineer's mental model — you almost certainly did.)
- **A named slice with a hard budget.** Slot 4 names at least one slice where the quality target is a hard floor, and names what happens if the model regresses past that floor.
- **An explicit fallback.** Slot 9 is specific — "on refusal or timeout, do X" — not "handle gracefully."
- **Six role-aware sentences.** The pitches in step 5 are distinct across the six roles and address each role's actual decision slot.
- **The inbound translation uses all four moves.** Named limit with a number, named error shape, named options with costs, named recommendation. None skipped.
- **The self-critique names at least one failure-mode slip.** From the translation failure modes in [Chapter 3](../03-two-way-translation-between-business-asks-and-technical-specs.md#translation-failure-modes-to-watch). *"I wrote 'the model is slow' in the first draft of step 6; replaced with 'P95 at 8.2s, 2.2s over budget'."* is a good self-critique note.

## Stretch goals

- **Run the spec past an actual builder.** If you have an ML engineer, applied AI engineer, or data scientist within Slack range, send them the spec and ask the question they would ask on first read. Their first question is the slot your spec left softest.
- **Pair with a non-AI-fluent stakeholder for step 6.** Read them the inbound translation. Watch where they lean in and where they glaze over. The glaze points are where the four moves need sharper numbers.
- **Run the exercise on three asks of increasing abstraction.** A concrete ticket-triage ask, a medium-abstraction agent-workflow ask, a high-abstraction "we need AI in our onboarding" ask. Notice how the ten-slot shape forces specificity faster on each pass.
- **Score your six role-aware pitches with [mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md)'s eval instincts in mind.** If the eval engineer's pitch does not name a *testable* behaviour, it is not a real pitch for that role.

## Keep it

Save the filled ten-slot spec and the inbound-translation write-up. When you run this exercise at work next month with a real deployment, compare what you wrote here against the slots that actually blocked the sprint. The exercise is less about this one spec than about tuning your sense of which slots you naturally skip. That sense gets sharper only by catching yourself skipping them and seeing what shipped wrong because of it.
