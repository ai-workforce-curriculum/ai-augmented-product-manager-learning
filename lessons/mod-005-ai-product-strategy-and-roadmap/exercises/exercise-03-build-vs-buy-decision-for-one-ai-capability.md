# Exercise 03: Build-vs-Buy Decision for One AI Capability

**Module:** [Module 05: AI Product Strategy and Roadmap](../README.md) · **Time:** 2 hours · **Output:** a filled rubric, a committed bucket choice with lock-in and revisit triggers, and a one-paragraph defence memo

## Problem statement

The four buckets from [Chapter 5](../05-build-vs-buy-for-ai-capabilities.md) — frontier API (A), fine-tune (B), small specialised model (C), specialised vendor (D) — and the five-axis rubric that sorts between them are only useful when you have put a *specific* capability through them and committed to one. Reading the chapter tells you the axes; committing to a bucket is where you discover whether your intuition matches the rubric.

You are not trying to design a perfect decision framework. You are trying to produce three artefacts:

- A filled rubric: five axes, each with a 1-3 score and a one-sentence justification.
- A committed bucket (A, B, C, or D) with explicit lock-in and an explicit revisit trigger.
- A one-paragraph defence of the choice against a skeptical reader who prefers a different bucket.

The commitment is non-negotiable. "We will decide later" is not a bucket.

## Prerequisites

- You have read [Chapter 5 — The Build-vs-Buy Call for AI Capabilities](../05-build-vs-buy-for-ai-capabilities.md). You know what each of the four buckets is, what the five axes are, and what each bucket locks in.
- Ideally you have completed [Exercise 02](exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md). The three bets you sequenced in exercise 02 each depend on at least one AI capability — one of those capabilities is a natural pick for this exercise.
- If governance (axis 5) scores a 2 or a 3 on your capability, skim [Mod-009](../../mod-009-responsible-ai-at-product-scope/README.md) for the product-scope regulatory framing before committing.
- If you cannot read a model card without hand-waving, review [Mod-007](../../mod-007-llm-technical-fluency-for-pms/README.md) in parallel; the axis 1 score depends on an honest read of current frontier capability for your task.

## Steps

1. **Pick one specific capability.** One. "AI search" fails — that is a feature family, not a capability. "Semantic search over our help-centre articles with a generated-answer synthesis" passes. If you did [Exercise 02](exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md), pick one of the capabilities the bets depend on. The more specific, the more useful the exercise.
2. **Write the one-sentence description of the capability.** Input, output, volume (orders of magnitude), latency requirement, data sensitivity. If you cannot fit it in one sentence, you have picked a feature family — narrow it.
3. **Score each of the five axes.** 1-3 with one-sentence justification per axis:
   - **Axis 1 — Capability frontier distance.** Is the capability right at the frontier, within it, or well-matured?
   - **Axis 2 — Data advantage.** Do you have proprietary data a generic model has not seen?
   - **Axis 3 — Differentiation.** Is the model's behaviour itself the product, a load-bearing ingredient, or a utility?
   - **Axis 4 — Cost / latency sensitivity per call.** Is per-run economics or latency a product constraint?
   - **Axis 5 — Governance / data-boundary constraints.** Can the data leave the trust boundary?
4. **Commit to one bucket.** A, B, C, or D. Not "A or B." If two axes point at different buckets, pick one and write why — usually the bucket that minimises lock-in you cannot easily reverse.
5. **Write the lock-in paragraph.** For the chosen bucket, name what the choice locks you into — the specific vendor relationship (A, D), the training-data pipeline (B, C), the model-ops burden (C), the integration surface (D). "What will be expensive to change about this choice six months from now?" Two or three sentences.
6. **Write the revisit trigger.** The specific signal — pricing shift, deprecation, capability frontier movement, eval drift, regulatory change, team ops maturity — that would force you to re-run the rubric. "We stay on A unless provider X's per-token input price rises by more than 2x OR until our monthly inference spend exceeds $Y OR a new frontier model drops that fails our held-out eval set." The trigger should be measurable, not vibes-based.
7. **Write the defence paragraph.** One paragraph. Addressed to a skeptical CTO who would have picked a different bucket. Address at least two honest counter-arguments — not strawmen. "They would say X; the response is Y."

## Starter guidance

- **Capability-level, not feature-level.** "Help-centre article retrieval" is a capability. "Making users feel supported" is not.
- **Score honestly on axis 1.** Many PMs over-estimate how close to the frontier their task really is. "A general-purpose model from a year ago would work" is the usual answer — and it points at A or D, not B or C.
- **Axis 2 is where most build-vs-buy conversations go sideways.** Teams often *claim* a data advantage that is, on inspection, "we have a few hundred examples we have not labelled yet." That is not a moat; that is a few-shot prompt. Score accordingly.
- **Axis 4 is where unit economics live.** If per-call cost at projected volume breaks the bet's unit economics, chapter 4's three-line check is a prerequisite to this exercise. Rework the capability (smaller model, routing layer, prompt tightening) or re-tier the bet.
- **Axis 5 is often binary.** Governance either forbids a bucket or it does not. If it is a 3, it usually dominates the decision.
- **Lock-in is not failure.** Every bucket locks something in. The point of writing it down is so you have not been surprised.
- **The revisit trigger is the escape hatch.** Teams that commit without a trigger quietly stay committed too long. Put the trigger on the quarterly brief from [Chapter 6](../06-industry-watch-as-a-strategy-input.md).

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Capability is one specific capability, not a feature family.** The one-sentence description names input, output, order-of-magnitude volume, latency requirement, data sensitivity.
- **All five axes have a 1-3 score and a one-sentence justification.** No blanks. "Unknown" is a legitimate justification if you have named why it is unknown (and what you would do to find out).
- **A bucket is committed.** A, B, C, or D. Not "we'll see." Not "A/B hybrid" without specifying what "hybrid" means at the integration layer.
- **Lock-in paragraph names specifics.** "Vendor dependency" is not specific; "dependency on provider X's pricing of model Y, with a 30-day deprecation notice in the SLA" is.
- **Revisit trigger is measurable.** "When prices change" is vague; "when input-token cost exceeds $N per million tokens OR when we exceed $M per month in inference spend OR when a new frontier release fails our held-out eval set by >N% against today's model" is measurable. Dates or conditions that are grounded in the industry-watch brief ([Chapter 6](../06-industry-watch-as-a-strategy-input.md)) pass; vibes-based triggers fail.
- **Defence paragraph addresses two honest counter-arguments.** Not strawmen. "A fine-tune would give us more voice control" is a real counter-argument that deserves a real response; "ML is hard" is not a real counter-argument.

## Stretch goals

- **Score a second capability.** Pick one more capability from your roadmap (another from exercise 02 is natural). Run it through the rubric and notice which axes dominate differently. Capabilities on the same surface often sort to different buckets, and the pattern is informative.
- **Rough the monthly inference cost.** For the chosen bucket, estimate the monthly inference run-rate at projected volume. Present-value the first year. Compare to the dev-cost of the next-best bucket.
- **Sketch the integration layer** so swapping providers would be a weeks job, not a quarter job. Specifically: how the prompts are versioned, how tool-calling schemas are kept provider-neutral, where the eval harness ([Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md)) sits in the swap flow.
- **Attach the revisit trigger to a calendar entry or dashboard alert.** A trigger that lives only in the strategy doc will not actually fire. Wire it into something.

## Keep it

Save the filled rubric, the lock-in paragraph, and the revisit trigger. The trigger is the deliverable most likely to actually change what you ship six months from now — it is the mechanism by which a rapidly moving industry updates the build-vs-buy call without a crisis.

The rubric is a reusable artefact. The next capability you commit to will go through it faster because you know what the axes mean on your surface. Over four or five capabilities, you will notice which axis you systematically mis-read (most teams mis-read axis 2) — that is the calibration the exercise is trying to buy.
