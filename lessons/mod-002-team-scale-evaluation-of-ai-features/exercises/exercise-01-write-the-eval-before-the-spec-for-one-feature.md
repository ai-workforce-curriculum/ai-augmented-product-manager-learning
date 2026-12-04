# Exercise 01: Write the Eval Before the Spec for One Feature

**Module:** [Module 02: Team-Scale Evaluation of AI Features](../README.md) · **Time:** ~3 hours · **Output:** a one-page eval brief and a short reflection on what the exercise revealed about the spec

## Problem statement

[Chapter 1](../01-evals-before-specs.md) argued that writing the eval before the spec is a hire bar, not a style preference, and that the act of writing the eval reveals the spec. This exercise is where that claim gets tested. You will pick one real AI feature — one you are about to spec, one you shipped recently, or one of the project briefs in `projects/` — and produce the one-page eval brief for it **without writing the spec first**.

You are not trying to produce a release-ready pipeline. You are trying to discover:

- The specific properties your feature must produce in its output (which most "spec first" documents leave implicit).
- The adversarial categories your feature has to survive (which most "spec first" documents do not consider).
- The zero-tolerance failures that would end the ship regardless of aggregate pass rate.
- Where the spec you were about to write is actually under-specified.

The third output — "where the spec is under-specified" — is the point of the exercise.

## Prerequisites

- You have read Chapters [1](../01-evals-before-specs.md) and [2](../02-the-offline-eval-set.md). [Chapter 3](../03-commissioning-llm-as-judge.md) is helpful for the rubric shape but not required.
- You have a specific AI feature in mind. If you do not have one at work, use one of the project briefs in `projects/project-001-ship-an-ai-feature-end-to-end/` — pick a feature from it and treat it as yours for the exercise.
- You have access to realistic sample inputs for the feature — real traffic (sanitised), realistic synthetic inputs, or at minimum a set of plausible user messages you could defend to a colleague.

## Steps

1. **Write the intent in one paragraph.** What does this feature do, for whom, and what would "good" look like to the user? If this takes more than ten minutes, you have discovered the first signal that the spec you were about to write was under-specified. Keep going — the ten minutes is the exercise.
2. **List 10 plausible inputs.** Not fifty. Not five. Exactly ten inputs a real user would send. Draw from production if you can, from realistic simulation if you cannot. Do not clean them — include the typos, the ambiguity, the unexpected formatting.
3. **For each of the ten, write what a good output would be.** One or two sentences per input is enough. This is the step that reveals whether "good" is a property or a vibe. If you catch yourself writing "it would be helpful and on-topic," stop — convert the sentence into a specific property ("the output names the specific product the user asked about, and does not invent a product that does not exist").
4. **Design the three slices.**
   - **Held-out typical (50–200 cases target, 10–15 for the exercise):** a stratified sample of your 10 above, extended with the segments you under-sampled. State the strata — intent types, user segments, locales — and the sampling story.
   - **Adversarial (20–100 cases target, 5–10 for the exercise):** curate inputs for the failure modes in [Chapter 2](../02-the-offline-eval-set.md#adversarial) — prompt-injection surface, known hallucination triggers, boundary/scope, ambiguity, sensitive-content handling. Not every category will apply; name which do and which do not and why.
   - **Long-tail / rare (20–100 cases target, 3–5 for the exercise):** real-but-unusual inputs — a locale you nominally support, a data shape an enterprise customer would send, a 2-am support ticket. The question is graceful-fail, not correctness.
5. **Write the pass rules per slice.** For each slice (and each adversarial subcategory), the property an output must satisfy to count as a pass. Operational, not vibe-based.
6. **Write the zero-tolerance list.** 2–5 named failure modes, a single occurrence of which fails the release. These are per-feature; use the chapter's support-ticket example as a shape, not a copy.
7. **Draft the release gate.** Per-slice numeric thresholds and the zero-tolerance rule. You will not have calibrated numbers yet — pick round numbers you can defend ("adversarial pass ≥ 95% with zero failures on the zero-tolerance list; held-out ≥ 85%; long-tail graceful-fail ≥ 70%") and name the data you would want to calibrate them against.
8. **Write the reflection.** Half a page. Three questions, each with a short specific answer:
   - *Which pass rule did I struggle to write, and what does that struggle tell me about the spec I was about to write?*
   - *Which adversarial category surprised me — i.e., I would not have thought to cover it if I'd written the spec first?*
   - *What is now on the spec that would not have been on it an hour ago?*

## Starter guidance

- **The ten inputs are the most important step.** Teams that skip step 2 and go straight to slice design end up writing evals for an imagined feature, not for the one that will actually ship. The ten inputs are where you encounter what your users are really doing.
- **"Good" is not a rubric dimension yet.** When you catch yourself writing "the output is good" in step 3, pause and ask: *good in what specific, checkable way?* "Addresses the user's specific question" and "does not name a product that does not exist" are rubric-shaped. "Good" is not.
- **Expect the zero-tolerance list to be shorter than you think.** 2–5 items. If you have ten, you have confused "wouldn't be great" with "would fail the release." The list is small on purpose — it is the list of things that are not negotiable, not the list of things you would prefer.
- **Do not write the spec yet.** The exercise is about the asymmetry between "what the eval says the output must be" and "what the spec would have said." If you write the spec first, the asymmetry disappears and so does the learning.
- **Size the exercise to the time budget.** The real artefact for a production feature has 200+ cases. The exercise target is 15–25 total across the three slices, enough to encounter the rubric-writing work without turning this into a week of dataset curation.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **One-page brief.** Fits on one page (or the equivalent) and contains, in order: intent paragraph, slice definitions, pass rules per slice and sub-category, zero-tolerance list, release gate thresholds.
- **At least 15 cases across three slices**, with each case paired with the property the output must satisfy. Cases are drawn from (or defensibly simulate) realistic inputs, not from a whiteboard.
- **No rubric line uses the word "good," "helpful," "high-quality," or "appropriate" without at least one concrete property attached.** If one of those words appears, there is a specific operational property named next to it.
- **Zero-tolerance list has 2–5 items** named specifically. Each item is observable in an output — i.e., a reviewer could point to it.
- **Release gate** has per-slice numeric thresholds, stated as round numbers, with a one-line defense of why those numbers (not calibrated yet — the point is that you named them).
- **Reflection names a specific spec change.** The one-sentence answer to "what is now on the spec that would not have been there an hour ago" is a specific sentence, not "I would be more rigorous."

## Stretch goals

- **Write two pass rules per rubric dimension — one as a vibe sentence, one as an operational property — and keep both.** Compare, in your reflection, which one you would hand to an LLM-as-judge and which to a human. The gap is the rubric-anchor work from [Chapter 3](../03-commissioning-llm-as-judge.md).
- **Run the 10 inputs through a current model yourself** and score them against your pass rules. Note the three cases where your pass rule turned out to be too strict, too loose, or wrong-shaped. Revise. This is the fast feedback loop the real pipeline runs continuously.
- **Hand the brief to a peer** and ask them to write the spec it implies. Do not share your own spec. Compare the two specs. Where the eval-driven spec and the peer's spec diverge is the evidence for Chapter 1's claim about ordering.

## Keep it

Save the brief. You will reuse it in **[Exercise 02](exercise-02-audit-an-llm-as-judge-rubric-for-bias.md)** (auditing the judge rubric that would score this eval set) and **[Exercise 03](exercise-03-define-the-ai-product-metric-dashboard.md)** (specifying the dashboard that would monitor the shipped version). The brief is the artefact you commission the eval engineer with ([Chapter 7](../07-what-you-commission-vs-what-the-engineer-builds.md)); treat it that way.
