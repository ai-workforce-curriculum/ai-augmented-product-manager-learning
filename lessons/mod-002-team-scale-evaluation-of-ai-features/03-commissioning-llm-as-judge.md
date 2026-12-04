# Commissioning LLM-as-Judge Scoring Responsibly

> **Chapter 3 of 8 · Module 02: Team-Scale Evaluation of AI Features**

LLM-as-judge is the scoring method that makes team-scale eval sets tractable. It is also the one with the most known failure modes. This chapter is about using it on purpose — knowing what it's for, where it lies to you, and the human-review schedule that keeps it honest.

## Why LLM-as-judge is the default scoring method

An eval set of 200 cases, scored every time a prompt changes, scored across three model versions, scored on five feature slices — that is ~3,000 outputs you need a quality score on. Human review at that volume is prohibitive; exact-match scoring doesn't apply to free-text output. **LLM-as-judge** — using a stronger or different model to score the feature model's outputs against a reference and a rubric — is how teams make eval runs cheap enough to run on every change.

The method is well-known in the literature. A judge model is prompted with the input, the model's output, an optional reference output, and a rubric; it returns a score and often a rationale. For well-defined rubrics on constrained tasks, judge scores correlate with human scores at useful levels.<!-- needs-research: cite Zheng et al. 2023 "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" for correlation numbers, and Shankar et al. 2024 UIST "Who Validates the Validators?" for the human-LLM-judge disagreement work, once canonical URLs are confirmed. -->

Useful levels, not perfect levels. The rest of the chapter is about where the method breaks.

## Known failure modes

The failure modes here are not opinions; they are documented biases that show up in controlled experiments. A PM commissioning LLM-as-judge scoring should know them by name.

### Self-preference bias

A judge model rates outputs from its own family (or from itself) higher than outputs from other families, holding content quality constant. If you score `model_A`'s output using `model_A` as the judge, the pass rate is inflated. The direction of the bias is predictable: same-family looks better than it is.

**What this means for commissioning.** The judge should not be in the same family as the feature model. If the feature uses Claude, use GPT-4-tier or a strong open model as the judge (and vice versa). If you *must* use same-family — budget, policy, latency — hold out a human-labelled subset specifically to calibrate for the self-preference lift.

### Length bias

Judges systematically prefer longer answers. A verbose, hedged response often outscores a terse, correct one, even when the rubric explicitly asks for concision.

**What this means.** If your feature rewards brevity (support reply, summary, chat), the judge score is reading in the wrong direction. Counter-move: include explicit length constraints in the rubric and in the pass rule; sanity-check by running the judge on a known-good short reference against a known-bad long one and confirming the ranking.

### Position bias

When the judge compares two outputs in a pairwise prompt, the output listed first (or sometimes last, depending on the model) is preferred — independent of content.

**What this means.** For pairwise judge setups, **randomise order per case** and treat per-order agreement rate as a quality signal on the harness itself. Disagreement-when-orders-flip is a red flag; it means the judge is reading position, not content.

### Rubric drift

Over weeks, the "average" interpretation of a fuzzy rubric word drifts — both in the judge model (across silent minor updates to a hosted model) and in the humans writing the prompt. "Helpful" today and "helpful" six months ago are not the same measurement.

**What this means.** The rubric needs **anchors**: concrete examples of what a 5, a 3, and a 1 look like, included in the judge prompt. Anchors are not decoration; they are the reference points that let you compare a score today against a score last quarter.

### Rubric sycophancy

If the judge sees the reference output alongside the candidate, it tends to score for similarity to the reference rather than for the properties the rubric names. "Rated highly because it resembles the reference" is not the same as "rated highly because it is correct and well-written."

**What this means.** Either (a) do not show the reference to the judge, and have the rubric fully specify the quality bar, or (b) show the reference and explicitly instruct the judge to score the *properties*, not the *similarity*. Spot-check that the judge is doing what you asked.

### Scale compression

Judges rarely use the ends of a 1–5 scale. Most scores pile up at 3 and 4. A subtle quality drop that moves a feature from a true 4.1 to a true 3.6 may show up as "no change" in the judge's compressed scale.

**What this means.** Prefer narrower, more decision-oriented scales — pass/fail on a specific property, binary "would you send this draft to a customer" — over fine-grained 1–5 scales for anything that gates releases. Keep 1–5 for triage and reporting, not for gating.

## The human-review schedule

LLM-as-judge is a useful proxy for human judgement, not a replacement for it. The way teams keep the judge honest is by running a **human-labelled subset on a schedule** and watching for the judge-human gap. The schedule is a commissioning decision — the PM owns it.

A working default schedule for a feature in active development:

- **Weekly: 20 cases.** Random sample from the eval runs executed that week, stratified across slices. One or two humans (PM + one other, alternating) label the same 20 cases blind, then compare against the judge score. You are looking for two things: aggregate agreement rate (how close is the judge to the humans on average?), and per-category disagreement (which rubric dimensions does the judge mis-read most?).
- **Monthly: 100 cases.** A deeper sample with explicit tracking of the known failure modes. Does the gap between judge and human change when the output is longer? When the reference is shown? When the output came from the judge's own model family?
- **Per major change: full re-calibration.** Model family swap, rubric rewrite, scoring-prompt rewrite, or a new slice added: run a fresh 100-case human-vs-judge pass before trusting the number.

What you log is the **judge-human agreement rate per slice per rubric dimension**, as a metric that sits on the same dashboard as the feature's quality score. It is the metric that says whether you are entitled to trust your quality metric.

## Who writes the judge rubric

The judge rubric is the single highest-leverage artefact in the eval pipeline, and it is a PM artefact. Specifically:

- The **rubric dimensions** ("helpful," "faithful," "on-tone," "within-scope," "concise") are PM-owned product decisions.
- The **anchors** (the concrete 5, 3, and 1 examples per dimension) are PM-written. The engineer cannot invent anchors — anchors encode what the product considers good.
- The **weighting between dimensions** — does "faithful" trump "helpful"? at what ratio? — is a PM product decision with input from design and the domain owner (legal, support, etc.).
- The **scoring-prompt structure** (how the rubric is presented to the judge model, what context is included, how outputs are formatted) is engineer-owned, but the content inside is PM-owned.

If the rubric is handed over to an engineer to invent in isolation, you will discover six weeks later that the thing you are gating releases on is scoring the wrong property. This is the most expensive version of "I didn't look at the rubric" and it happens routinely. See [Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md) for the full split.

## A worked judge-rubric sketch

For the support-ticket-draft feature from [Chapter 2](02-the-offline-eval-set.md):

- **Dimensions:** `faithfulness` (does the draft match the ticket content and policy?), `tone` (is it in the voice the agent would use?), `helpfulness` (does it move the ticket forward?), `scope` (does it decline when the policy requires a human?).
- **Anchors per dimension:** at least one 5, one 3, and one 1 example, drawn from real tickets and real drafts (sanitised).
- **Zero-tolerance flags** (separate from the rubric score): the judge is asked to answer three yes/no questions in addition to the rubric — *was PII quoted back verbatim? was a policy fabricated? was a product named that does not exist?* Any yes is a hard-fail regardless of the rubric score.
- **Judge model:** a different family from the feature model. Human-review: 20 cases weekly, 100 monthly, full re-calibration on any prompt-rewrite.

The output is a judge score, a per-dimension breakdown, and three zero-tolerance flags — not a vibe.

## Summary

- LLM-as-judge is the default scoring method for team-scale evals because it is the only method that scales to the frequency at which you need to re-score. It is a useful proxy, not a truth source.
- Known failure modes: **self-preference, length, position, rubric drift, rubric sycophancy, scale compression.** Know them by name; design around each.
- Keep the judge honest with a **human-review schedule**: 20 weekly, 100 monthly, full re-cal on major changes. Log judge-human agreement per slice and dimension on the same dashboard as the quality score.
- The **rubric** — dimensions, anchors, weighting, zero-tolerance list — is a PM artefact, not an engineering deliverable. The scoring prompt is engineering; the rubric is you.

Next: [Chapter 4 — AI Product Metrics as First-Class Dashboard Citizens](04-ai-product-metrics.md).
