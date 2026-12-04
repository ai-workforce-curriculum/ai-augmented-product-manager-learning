# Exercise 01: Place Ten Workflow Steps on the Autonomy Tier Ladder

**Module:** [Module 06: Agent Design — Autonomy, HITL, and Escalation](../README.md) · **Time:** 60–90 minutes · **Output:** a decomposed workflow with tier picks + one-paragraph reflection

## Problem statement

Chapter 2 named four autonomy tiers (AI decides/performs, AI suggests/human approves, AI acts/human audits, AI skipped/human only). Chapter 4 named four workflow stages (classification, analysis, implementation, review). Reading them is not the exercise. Taking a real workflow apart, placing each step on the tier ladder, and noticing where adjacent steps mismatch is the exercise.

You are not trying to design the finished system. You are trying to see:

- Where the right tier is obvious and where it is not.
- Which stages of the workflow cluster at which tiers.
- Where two adjacent steps are at tier mismatches that will produce handoff friction in production.

Those three outputs are the point.

## Prerequisites

- Chapters [2](../02-the-four-autonomy-tiers.md) (autonomy tiers), [3](../03-deterministic-workflows-vs-agentic-approaches.md) (deterministic vs. agentic), and [4](../04-the-workflow-model.md) (four-stage model).
- Familiarity with the mod-001 four-variable rubric (verifiability, context availability, reversibility, judgment load). Recent runs of the delegation rubric are useful calibration.
- A workflow to work from. One of:
  - A workflow from your current PM context with at least ten discrete steps (support-ticket intake-to-resolution, PRD drafting-to-launch, user-interview-to-insight pipeline, incident response, sales-call-to-CRM-note, marketing-launch approval, onboarding flow for new customers).
  - If you are learning this role without a live workflow to pull from, use one of the projects in `projects/` as a stand-in, or a realistic simulated workflow of your own composition.

## Steps

1. **Pick one workflow.** Name it in one sentence. Name who performs it today (which role, which team, which system). Name why it is a candidate for agent assistance at all — what is painful about running it manually?
2. **Decompose into 10–15 discrete steps.** Each step should be a single, self-contained action or decision — small enough that one person (or one agent) can do it, big enough that it is worth naming. Walk the workflow end-to-end. Distribute the steps across all four Vercel stages (classification, analysis, implementation, review). If one stage has only one step and another has eight, revisit your decomposition.
3. **For each step, pick one of the four Wisdom autonomy tiers.** Record in a plain markdown table: `step | stage | tier | 1-sentence justification`. The justification must name which of the mod-001 four variables drove the tier choice: verifiability (V), context availability (C), reversibility (R), or judgment load (J). This is how mod-006 connects back to the delegation reflex.
4. **Find at least one tier-mismatch between adjacent steps.** A tier-mismatch is a handoff where the tier of step N creates a problem for step N+1. Examples: a tier-1 classifier feeding a tier-2 implementation (the queue can't keep up), a tier-3 analysis feeding a tier-1 implementation (the agent acts on unreviewed analysis), a tier-4 approval blocking a tier-1 downstream step (the human becomes the bottleneck). Name one explicitly and write two sentences on why it will produce friction.
5. **Pressure-test for the determinism trap.** For each step you placed at tier 1 or 2, ask: could a deterministic pipeline handle this step without any LLM involvement? If yes, note it. A workflow where four steps are "LLM-powered" but three of them could be a switch statement is a workflow in the accidental-agent anti-pattern from [Chapter 3](../03-deterministic-workflows-vs-agentic-approaches.md).
6. **Write the one-paragraph reflection.** Answer three questions: (a) *Where did your gut agree with the deliberate-pick from the two-question test in [Chapter 2](../02-the-four-autonomy-tiers.md#the-deliberate-pick) (failure cost vs. review cost)?* (b) *Where did the two disagree?* (c) *Which single tier-mismatch from step 4 would you fix first, and how?*

## Starter guidance

- **Keep the table plain.** A markdown table with four columns (`step | stage | tier | justification`) is enough. Don't over-format.
- **Score from the gut.** The rubric is supposed to be cheap. If you spend more than 90 seconds picking a tier for one step, you are overthinking it; write the pick, move on, and surface the uncertainty in the reflection.
- **Watch for the tier-4 trap.** PMs under-use tier 4 (AI skipped) when the step genuinely belongs there, and over-use it when a lower tier would ship. The judgment variable from mod-001 is the right lens — if the step changes who gets or loses something material and the answer depends on context only in a specific human's head, tier 4 is often right.
- **Watch for the tier-1 trap.** A step that scores V:3 C:3 R:3 J:1 (high delegability) usually belongs at tier 1 — but only if the audit cadence is actually credible. Tier 1 without audit is drift waiting to happen; if nobody is going to look, pick tier 3 or move up to tier 2.
- **If no tier-mismatches surfaced in step 4,** you probably haven't decomposed finely enough. Go back to step 2.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **One named workflow** at the top of the artefact, with a one-sentence description and the "why automate this" framing.
- **10–15 decomposed steps** covering all four Vercel stages. No stage has zero steps; no stage dominates with 70%+ of the steps.
- **A tier pick for each step** with a one-sentence justification naming one of the four variables (V, C, R, J).
- **At least two tiers represented** across the workflow. A workflow that is all tier 1 or all tier 4 means you are either over- or under-automating, and the exercise hasn't exposed the real design surface.
- **At least one tier-mismatch between adjacent steps** named and explained in two sentences.
- **One-paragraph reflection** answering the three questions in step 6 with specifics, not general feelings.

## Stretch goals

- **Run the workflow under a regulatory constraint.** Assume the product is subject to EU AI Act Article 14 (human oversight for high-risk systems) or a similar regime. Re-score each step. Which tier-1 steps must move up? Where does the reviewer workload (from [Chapter 7](../07-the-human-review-surface-as-a-product.md)) start to strain? This is a useful calibration for the responsible-AI layer in [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md).
- **Compare with a peer.** If you can, trade decompositions with another PM who ran the same workflow. Where did your tier picks diverge? A divergence on the *same* step is a signal about the step; a divergence pattern across multiple steps is a signal about each PM's drift direction (over-automator vs. under-automator).
- **Score the same workflow six months out.** Which tier picks do you expect to shift as the model gets better, as the eval set grows, as the reviewer team scales? The tier ladder is not a fixed assignment; mark the two or three steps you expect to move within six months.

## Keep it

Save the decomposed workflow. It is the input to Exercise 02 — picking one step from this ladder to write a full five-slot spec for. In a well-run module sequence, the four exercises stack on one workflow; by Exercise 04 you have a complete design artefact for one agent in one workflow, ready to show an engineer.
