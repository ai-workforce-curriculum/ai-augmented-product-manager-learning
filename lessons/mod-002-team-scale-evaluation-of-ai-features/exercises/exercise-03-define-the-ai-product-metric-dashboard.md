# Exercise 03: Define the AI Product Metric Dashboard

**Module:** [Module 02: Team-Scale Evaluation of AI Features](../README.md) · **Time:** ~3 hours · **Output:** a dashboard specification, with slice definitions, alert thresholds, and a review cadence

## Problem statement

[Chapter 4](../04-ai-product-metrics.md) argued that AI product metrics — quality, faithfulness, latency, cost-per-task, abandonment, retry, escalation, judge-human agreement — belong on the same dashboard as the business metrics, reviewed in the same meeting by the same people. This exercise is where you specify that dashboard for one real feature at the level of detail that a data engineer or BI analyst could build it from.

You are not building the dashboard. You are writing the spec for it: which metrics, which slices, which overlays, which thresholds, which owners, which meeting. The output is the artefact you hand to a dashboarding engineer — in the same spirit as the one-page eval brief from Exercise 01 is the artefact you hand to the eval engineer.

## Prerequisites

- You have read [Chapter 4](../04-ai-product-metrics.md), and ideally Chapters [2](../02-the-offline-eval-set.md), [3](../03-commissioning-llm-as-judge.md), and [6](../06-silent-model-regressions.md) — the slice definitions, the judge-human agreement number, and the drift-detection hooks all show up on this dashboard.
- You have a specific feature in mind. Reuse the feature from **[Exercise 01](exercise-01-write-the-eval-before-the-spec-for-one-feature.md)** by default — it gives you the slice definitions for free.
- You have at least rough knowledge of the business metrics this feature is supposed to move. If you do not, state the assumption in the spec and move on.

## Steps

1. **Name the feature and the business metrics it is supposed to move.** One paragraph. The business metrics are the top panel of the dashboard — they already exist, you are not re-specifying them, but they have to be named so the AI panel underneath can be read against them.
2. **Specify the AI panel.** For each of the lines below, write the following columns:
   - *Metric name* (as it will appear on the dashboard).
   - *What it measures* (operational, not vibe).
   - *Computation* (what data source, what aggregation, what sampling).
   - *Default view* (aggregate line, slice breakdown, p-value, etc.).
   - *Alert threshold* (the number at which someone is paged, and who).

   The lines:
   - **Quality score** (production sample, not offline eval)
   - **Faithfulness / hallucination rate**
   - **Latency: first-token p50 / p95** and **final-output p50 / p95**
   - **Cost-per-task**
   - **Abandonment rate** (split: mid-generation vs. post-generation if distinguishable)
   - **Retry rate**
   - **Escalation / handoff rate**
   - **Judge-human agreement** (the number from [Chapter 3](../03-commissioning-llm-as-judge.md))
   - Any feature-specific metric that belongs here (e.g. refusal rate, citation-coverage, policy-flag rate). Name at least one if the feature has one.
3. **Define the slices every metric is drillable by.** Use the slices from Exercise 01 where they apply (intent types, user segments, locales, enterprise vs. consumer). The spec is: "every metric in step 2 is drillable by {intent, segment, locale, tier}." Name the slices once; do not restate them metric by metric.
4. **Specify the overlays.** The vertical-line overlays on the time-series views. At minimum:
   - Prompt version changes
   - Model version changes
   - RAG index refreshes
   - Provider changelog entries
   - Experiment arm expansions (canary 5% → 25% → 50% → 100%)
   State the source of each overlay — where does the dashboard get the "a release happened at this timestamp" data from? If it is "someone updates a spreadsheet," say so and name a less brittle option.
5. **Design the alert rules.** For each metric in step 2, name:
   - The threshold (static or relative — e.g. "cost-per-task > $0.20" or "quality score dropped > 10% week-over-week").
   - Who is paged (a role; and whether it is page-level or email-level).
   - The response runbook they are expected to follow (link to the closest one from [Chapter 6](../06-silent-model-regressions.md), or write a two-line one if none applies).
6. **Design the review cadence.** Three things:
   - *Who* reviews this dashboard, on what schedule.
   - *Which meeting it lives in*. A dashboard that is not on a standing agenda is a dashboard nobody reads; name the meeting.
   - *What decision each review is authorised to make*. "Decide to roll back a release," "decide to accept the drift and move the threshold," "decide to escalate to incident." Reviews without decisions are vanity.
7. **Write the one-page spec.** One to two pages of markdown (or the dashboarding tool's native format). Section headers: Feature, Business metrics panel, AI panel (metrics table from step 2), Slices, Overlays, Alerts, Review cadence, Open questions.

## Starter guidance

- **The slice list is where most of the information density is.** Dashboards without slice-drilling look clean and tell you nothing — the aggregate hides the enterprise segment doing poorly. Name every slice you would actually need to filter by.
- **Threshold numbers start as guesses.** You do not have calibrated data yet. Name the number anyway — the discipline is in having a number you would defend, not in having the right one. Thresholds get re-calibrated after a quarter of data.
- **Watch for "when it moves, I'll look at it" as an alert rule.** That is not an alert rule. A threshold is a specific number; a page is to a specific person; a runbook is a specific sequence. If you are tempted to say "we'll figure it out when it happens," convert the sentence into a specific threshold-and-runbook pair.
- **Overlays are the single highest-leverage dashboard feature and the most often skipped.** A release-marker overlay converts most "mystery dips" into one-glance diagnoses. Specify the source of the overlay data; "someone updates a spreadsheet" is OK only if you also name what replaces it.
- **The review cadence is the part that fails most often.** Specify the meeting, the owner, and the decision authority. If no meeting exists, this exercise is also the exercise of creating one.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Business metrics are named.** The top panel is not spec'd in detail (it already exists) but the metrics are named explicitly — "DAU," "7-day retention," "revenue per active user," not "business metrics."
- **AI panel is a filled table.** Nine lines (or more, with feature-specific additions). Each line has the five columns. No vibe entries.
- **Slices are named once.** The slice list is stated once, globally, and the spec confirms every AI-panel metric is drillable by that slice list.
- **Overlays are named with a source.** Five categories of overlay (prompt, model, index, provider, experiment), each with the data source for the overlay marker.
- **Alert rules are specific.** Every metric has a threshold (a number or a relative-change rule), a pager target (a role), and a runbook (a link or a two-line script).
- **Review cadence is a meeting, an owner, and a decision authority.** Not "the team reviews this regularly."
- **Open questions are listed.** Three to six items naming what you do not know yet and would want the engineer or the data team to answer — threshold calibration, data-source availability, sampling methodology, etc. An honest open-questions list is more useful than a confident spec that papers over unknowns.

## Stretch goals

- **Sketch the dashboard layout.** One screen; two panels; label every tile. Pen-and-paper is fine. The visual layout surfaces co-location problems ("the latency tile and the abandonment tile are on different scroll positions") that the metric list does not.
- **Walk a hypothetical incident through the spec.** Pick one of the four regression sources from [Chapter 6](../06-silent-model-regressions.md) and write the sequence: what is the first metric that moves, which alert fires, who gets paged, what runbook do they follow, which overlay helps them diagnose, what decision do they make in the next 30 minutes. If the spec supports the walkthrough, it is doing its job. If it breaks, note where and fix the spec.
- **Sanity-check against a feature you have shipped.** If this exercise is for a feature currently in production, check whether the metrics you specified are actually computed anywhere today. The delta between "specified" and "computed" is the engineering ask.

## Keep it

Save the spec. It is the second artefact in the commissioning sequence after [Exercise 01](exercise-01-write-the-eval-before-the-spec-for-one-feature.md). [Exercise 04](exercise-04-detect-a-silent-model-regression-from-logs.md) will put the dashboard you specified to work — you will triage a prepared log sample through the metrics you named here and see which ones were useful, which were missing, and which fired on the wrong thing.
