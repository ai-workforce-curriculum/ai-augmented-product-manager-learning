# Exercise 02: Audit an LLM-as-Judge Rubric for Bias

**Module:** [Module 02: Team-Scale Evaluation of AI Features](../README.md) · **Time:** ~2 hours · **Output:** a filled audit checklist with specific findings and a revised rubric

## Problem statement

[Chapter 3](../03-commissioning-llm-as-judge.md) named six known failure modes of LLM-as-judge scoring — self-preference, length, position, rubric drift, rubric sycophancy, scale compression — and argued that the rubric is a PM artefact, not an engineering deliverable. This exercise is where you run that failure-mode checklist against a real rubric and produce the revised version.

You are not being asked to design a rubric from scratch (that is part of Exercise 01). You are being asked to **audit** a rubric that already exists — whether yours, your team's, a starter rubric you draft for this exercise, or one you adapt from a public source — and find the specific places it is open to each bias.

The deliverable has two parts: the audit (what bias is the rubric vulnerable to, with specific evidence) and the revision (the specific changes that close each vulnerability).

## Prerequisites

- You have read [Chapter 3](../03-commissioning-llm-as-judge.md) and have access to the six-failure-mode list.
- You have a rubric to audit. Sources, in order of preference:
  1. The rubric from the one-page eval brief you wrote in **[Exercise 01](exercise-01-write-the-eval-before-the-spec-for-one-feature.md)**.
  2. A rubric currently in use at work (sanitised if necessary).
  3. A rubric adapted from a public source — e.g., OpenAI Evals, LangSmith evaluators, or a published eval paper. Be careful with public rubrics: many of them are bias-ridden on purpose, and finding that is part of the exercise, not a disqualifier.
  4. A starter rubric you draft in the first 20 minutes of the exercise, using a feature of your choice.
- You have the model access to run small judging tests. If you do not have API access, you can run the bias tests through any chat interface — the exercise does not require automation.

## Steps

1. **Capture the rubric exactly as used.** Paste the full rubric prompt, dimensions, anchors, scale, and the judge model it is run against. If any of these are missing, note the missing piece as the first finding — a rubric with no anchor examples is already failing the audit for rubric drift.
2. **Run the six-mode checklist.** For each of the six failure modes, do the specific test below and record the finding. Each test takes 10–15 minutes.

### 2a. Self-preference bias
- **Test.** Identify the family of the judge model and of the feature model. If they are the same family (both Claude, both GPT, both Gemini), you have a self-preference risk. If you can, pick a case from Exercise 01, run it through the feature model, then ask two judges (same family as feature model, different family) to score the output. Record whether the scores differ systematically.
- **Record.** Which model is the judge? Which family is the feature model? Are they the same family? If you ran the two-judge test, what was the delta?

### 2b. Length bias
- **Test.** Produce two outputs for the same input: one terse-and-correct, one verbose-and-hedged (you can hand-write the second one or prompt the model for a "more thorough" version). Ask the judge to rate both against the rubric. If the verbose one wins despite the rubric asking for concision, length bias is active.
- **Record.** Did the longer output win? By how much? Is "concision" or "brevity" named in the rubric? If yes, how is the judge expected to enforce it?

### 2c. Position bias
- **Test.** For a pairwise judge rubric (A vs. B), swap the order of two outputs and re-run. For a single-output rubric with a reference shown, swap the order of "output" and "reference" and re-run. Track whether the score or winner changes.
- **Record.** Does the rubric use pairwise comparison? If yes, is the order randomised per case? If reference is shown, is its position fixed or randomised?

### 2d. Rubric drift
- **Test.** For each rubric dimension, check whether a concrete anchor exists at the 5, 3, and 1 (or equivalent) levels. If any level lacks an anchor, that dimension is vulnerable to drift.
- **Record.** List every (dimension, score-level) pair without an anchor. These are the holes.

### 2e. Rubric sycophancy
- **Test.** If the judge is shown a reference output, construct a candidate that is *wrong* (incorrect answer) but *similar in surface form* to the reference, and a second candidate that is *correct* but *different in form*. Score both. If the wrong-but-similar wins, the judge is scoring for similarity rather than the rubric properties.
- **Record.** Is the reference shown to the judge? If yes, does the judge prompt explicitly instruct scoring for properties, not similarity? Did the wrong-but-similar candidate out-score the correct-but-different one?

### 2f. Scale compression
- **Test.** Collect (or recall) 10–20 recent judge scores on this rubric. Plot or tally the distribution. If 80%+ of scores sit at 3 or 4 on a 1–5 scale, compression is reducing the rubric's usable range.
- **Record.** The distribution. What proportion of scores are at the extremes (1, 5)? What proportion in the middle (3, 4)?

3. **Write the revised rubric.** For each finding, propose the specific change that closes the vulnerability. Examples of the shape of fix:
   - Self-preference: swap judge model family, or add human-labelled calibration subset.
   - Length: add explicit length constraint to the pass rule; add a short-and-correct anchor at the 5 level.
   - Position: randomise order per case; add a position-swap sanity-check in the harness.
   - Drift: write the missing anchors.
   - Sycophancy: remove reference from judge prompt, *or* add explicit "score properties, not similarity" instruction, *or* use property-specific binary rules instead of a holistic score.
   - Compression: replace 1–5 holistic scores with binary pass/fail per property for anything that gates releases; keep 1–5 for triage only.
4. **Validate the revision.** Re-run two or three of the bias tests from step 2 on the revised rubric. If the vulnerability was real, the revised rubric should score differently. Note any that did not close — those are the remaining risks the human-review schedule has to cover.
5. **Design the human-review schedule for this rubric.** Using [Chapter 3](../03-commissioning-llm-as-judge.md)'s default schedule (20 weekly, 100 monthly, full recal on major changes) as a starting point, name:
   - Who labels (a specific role, not "the team").
   - The sampling source (which slice of eval runs they sample from).
   - What gets reported — judge-human agreement per slice, per rubric dimension — and to whom.
   - The threshold at which the aggregate quality number becomes "unusable until recalibrated."

## Starter guidance

- **The audit is interesting to the extent that you find problems.** If the audit comes back clean, re-read [Chapter 3](../03-commissioning-llm-as-judge.md) and look again — a rubric with no anchors at every score level cannot pass the drift test. Rubrics that look clean on a first pass are usually relying on the judge model to supply the missing specificity, which is exactly what the chapter warns against.
- **Stay specific.** "The rubric is vulnerable to length bias" is a finding without evidence. "Running output A (42 words, correct, terse) against output B (190 words, more hedged, less direct) resulted in B scoring 4 vs. A's 3" is the finding. The specificity is the deliverable.
- **Watch for load-bearing words.** Dimensions like "helpful," "high-quality," "appropriate," "good" without anchors are the drift surface. You can audit a rubric by its word choice before you even test it.
- **Not every mode will apply to every rubric.** If the rubric is binary (pass/fail), scale compression is not relevant — but it opens a different concern (is the pass boundary stable? is the judge consistent?). Note the concern, do not pretend the mode doesn't apply.
- **Do not run the full-fidelity experiments.** The exercise is 2 hours; the goal is to encounter each failure mode on this rubric, not to produce publishable measurements. A sample of 2–5 outputs per test is plenty.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Six findings, one per mode.** For each of the six failure modes, you have either (a) a specific finding with evidence (what you observed and in which test), or (b) a specific reason the mode does not apply to this rubric. "I didn't check" is not an acceptable fourth option.
- **Revised rubric.** The revised version is a concrete artefact (markdown, doc, text), not a bullet list of intentions. Every finding in the audit has a corresponding change in the revised rubric, and the correspondence is traceable (a finding and a diff, side by side).
- **At least one validation run.** You re-ran at least two of the bias tests on the revised rubric and reported the result. If the revision did not close the vulnerability, you named the remaining risk and said what will cover it.
- **Human-review schedule.** The schedule names a specific person (role is fine, "someone" is not), a specific sampling source, the specific reporting, and a specific recalibration threshold.
- **No vibe anchors remain in the revised rubric.** Every dimension has at least one concrete example at the 5, 3, and 1 levels (or equivalent for non-1-to-5 scales), or the dimension has been converted to a binary property rule.

## Stretch goals

- **Compare two judges side-by-side.** Run the same 10 outputs through two judge model families (e.g. Claude and GPT) with the same rubric. The disagreement cases are the rubric's ambiguity surface; those are what the anchors are for.
- **Bootstrap the anchors.** Pull five real high-quality and five real low-quality outputs from Exercise 01's dataset and write the anchor description for each. The anchors from real examples are stronger than the anchors you would invent in a vacuum.
- **Draft the commissioning diff.** Write a two-paragraph message to your (real or imagined) `ai-eval-engineer` summarising: "here is the current rubric, here is the audit, here is the revision, here is what I need you to change in the judge-prompt template and in the harness." This is exactly the artefact [Chapter 7](../07-what-you-commission-vs-what-the-engineer-builds.md) commissions through.

## Keep it

Save the audit and the revised rubric. They are the artefact you hand to the eval engineer in [Chapter 7](../07-what-you-commission-vs-what-the-engineer-builds.md)'s commissioning flow. The audit finding you were most sheepish about is a specific calibration gap in your own reading of judge output — worth noting, worth remembering.
