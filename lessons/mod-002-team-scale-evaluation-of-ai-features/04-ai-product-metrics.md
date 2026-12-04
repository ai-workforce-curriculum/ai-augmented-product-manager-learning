# AI Product Metrics as First-Class Dashboard Citizens

> **Chapter 4 of 8 · Module 02: Team-Scale Evaluation of AI Features**

A non-AI feature has a ship-metric story: DAU, conversion, retention, revenue. An AI feature has the same story *plus* a layer underneath — quality, cost-per-task, latency, hallucination rate, abandonment, retry, escalation — that determines whether the business metrics above it are real. This chapter is about putting the AI-specific layer on the same dashboard as the business layer, and the practical consequences of that.

## Why the AI layer has to be first-class

A non-AI product's dashboard rolls up the mechanism inside the metric: conversion already incorporates whether the button worked, whether the latency was tolerable, whether the server returned a 500. For AI features, those sub-properties are *themselves* variable release-to-release and even hour-to-hour. A quality drop from a silent model upgrade can leave DAU unchanged for weeks while trust rots. A latency drift from a provider's rate-limit queueing can lift abandonment two days before the business metric notices.

If the AI-specific metrics are "an engineering concern on a separate dashboard," you will learn about a quality regression from customer complaints. If they are on **the same dashboard** as the business metrics, you will catch most regressions the morning they happen. That co-location is the point of this chapter.

## The AI product metric panel

The right default is a shared dashboard with two panels — business metrics on top, AI-specific metrics directly underneath — reviewed in the same meeting by the same people. The AI panel has the following lines, at minimum, for every AI feature the team ships.

| Metric | What it measures | Why it's on the same dashboard |
|---|---|---|
| **Quality score** | Aggregate pass rate on the production-scoring sample (LLM-as-judge or human-sampled) | The question the business metrics implicitly assume is already answered. It is not. |
| **Faithfulness / hallucination rate** | % of outputs containing a verifiable false claim relative to source-of-truth, on a sampled slice | The specific failure mode that erodes trust fastest; trust loss precedes retention loss by weeks |
| **Latency (p50, p95)** | Time from user intent to useful first token / final output | AI latencies are highly non-uniform and are the dominant driver of abandonment for streaming UX |
| **Cost-per-task** | Total model + retrieval + tool-call spend divided by number of completed tasks | The unit economic that does not appear on a non-AI dashboard; margin on AI features lives here |
| **Abandonment rate** | % of sessions where the user abandoned mid-generation or immediately after | The product's most honest signal on user-perceived quality, even when the quality score looks fine |
| **Retry rate** | % of outputs the user re-generated or re-prompted | Dissatisfaction that didn't rise to abandonment; a leading indicator |
| **Escalation / handoff rate** | % of sessions where the AI handed off to a human | The feature knowing its own limits — up or down is interpretable; constant is suspect |
| **Judge-human agreement** | Agreement between the LLM-as-judge rubric and sampled human labels ([Chapter 3](03-commissioning-llm-as-judge.md)) | Tells you whether you are entitled to trust the quality score sitting next to it |

These are not vanity metrics; each one makes a specific release decision tractable. "Quality held and latency doubled" and "quality held and cost tripled" and "quality held and retry rate jumped 40%" are three different releases, all of which "worked" by the business-metric reading alone.

## Each metric, in a bit more detail

### Quality score

The aggregate pass rate from the scoring method in [Chapter 3](03-commissioning-llm-as-judge.md), computed on a **production sample**, not on the offline eval set. The offline set gates releases; the production sample monitors the live feature. Keep them separate — if you score only the offline set you will miss the drift that started an hour after rollout.

A production quality score has a cadence (continuous sampling plus a daily rollup), a sample size that the judge-human agreement number is trustworthy at, and a direction (higher is better, with a zero-tolerance flag separate from the aggregate — [Chapter 3](03-commissioning-llm-as-judge.md)).

### Faithfulness / hallucination rate

Pulled out of "quality" because it has a different cost structure. One hallucination in a recipe suggestion is annoying; one hallucination in a drafted reply to a regulator is a lawsuit. The rate can be measured with:

- **Reference-check scoring** — the output's claims are checked against the retrieved source documents; any claim not grounded is flagged.
- **Fact-extraction + verification** — the output's atomic claims are extracted and each checked by a verifier.
- **Human spot-check sampling** — a human reviews a daily sample.

Some mix of all three is usual. Report the rate per slice (support tickets, retrieval-answering, summarisation) — the aggregate rate hides the slice that matters.

### Latency (p50, p95)

Report at minimum p50 and p95, ideally p99 for anything synchronous. **First-token latency** and **final-token latency** are both important for streaming UX — the user's perception of speed is first-token, the actual completion is final-token.

The AI latency distribution is long-tailed in a way most engineers are not used to. A p95 of 5s with a p99 of 45s is a product that mostly works and occasionally hangs. The business metric ("DAU") will not surface this; the latency panel will.

### Cost-per-task

The denominator is "completed tasks," not "model calls." A feature with a retry loop that fires 2.5 model calls per completed task has a cost-per-task of 2.5× the per-call price. Include retrieval costs, tool-call costs, and any guardrail-model costs — the full stack adds up. See [mod-005](../mod-005-ai-product-strategy-and-roadmap/README.md) for the strategic use of this metric in build-vs-buy decisions.

Report the metric against **unit revenue or unit cost-savings** where you have one — "the drafted reply costs $0.11 and saves ~4 minutes of agent time" is a different conversation from "the drafted reply costs $0.11."

### Abandonment rate

Operationalise the word carefully. For streaming output, "abandoned mid-generation" (user closed the pane before completion) is a different signal from "no follow-up action within 30s of completion." Both are useful; track both, name them differently.

Abandonment often leads quality score. Users abandon because the output feels off; the judge may not have noticed because fluency scores as "fine." That pattern — abandonment up, quality flat — is one of the strongest signs that your judge has drifted.

### Retry rate

The user re-generated the output (clicked "regenerate" or re-submitted a slightly modified prompt). A rising retry rate is dissatisfaction with free text that did not rise to leaving. It is one of the most leading indicators you have.

An **unusually low** retry rate can also be a signal — if the regenerate affordance is hard to find, you are measuring UX, not quality.

### Escalation / handoff rate

The feature chose to involve a human — or the user asked it to. This is the metric that encodes "the feature knows its own limits." See [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) for the agent-design treatment of escalation; here, the dashboard job is to spot sudden changes.

A sudden drop in escalation rate without a quality improvement is a red flag: the feature has stopped escalating cases it should. A sudden rise can mean quality dropped or policy tightened — both of which should be explainable.

### Judge-human agreement

The number from [Chapter 3](03-commissioning-llm-as-judge.md), on this dashboard. It tells you whether the quality score sitting above it is trustworthy at this point in time. If judge-human agreement drops below the threshold you set, the quality score above it is **unusable** until recalibrated.

## Panel discipline

Three things make this dashboard actually get used, instead of becoming yet another page nobody opens.

- **Co-located with business metrics, same meeting, same owner.** If AI metrics are on an engineering dashboard and business metrics are on a growth dashboard, nobody sees them together and the correlation that gives them meaning disappears.
- **Slice-visible.** Each metric should be drillable by the feature's named slices (intent types, user segments, locales). Aggregate hallucination rate of 1.2% that is 8% in the enterprise-tier slice is a different problem than it reads as.
- **Annotated with releases.** Overlay a vertical line on the dashboard every time a prompt, model, or retrieval index changes. Most "mystery" metric shifts are release-driven and the overlay makes causation one glance away.

## What this dashboard replaces vs. supplements

A few PM habits this panel rearranges:

- **Replaces "demo looked good."** Every AI feature demos well on the five inputs you demo'd. The quality + abandonment + retry triplet, over a sample, replaces demo quality as the readiness signal.
- **Supplements business metrics.** DAU, conversion, retention still matter — they are what the AI feature exists to move. The AI panel is the mechanism check that says *why* the business metric moved (or why it didn't yet, despite the quality score saying it should).
- **Enables honest discussion of trade-offs.** "This candidate is 2% better on quality, 15% slower, and 40% more expensive" is a decision. "This candidate is better" is not.

## Summary

- AI features need an AI-metrics panel sitting directly under the business-metrics panel on the same dashboard, reviewed in the same meeting.
- Minimum lines: quality score, faithfulness / hallucination rate, latency (p50/p95 first-token and final-token), cost-per-task, abandonment, retry, escalation, judge-human agreement.
- Each line replaces a specific thing that goes wrong when it's missing — co-location of AI-mechanism metrics with business metrics is what buys you catching drift the morning it happens instead of the week after.
- Three disciplines make the panel usable: co-located with business metrics, slice-visible, annotated with release events.

Next: [Chapter 5 — A/B Testing a Probabilistic-Output Product](05-ab-testing-probabilistic-outputs.md).
