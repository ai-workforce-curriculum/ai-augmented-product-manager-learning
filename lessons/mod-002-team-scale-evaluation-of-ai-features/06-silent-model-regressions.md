# Catching Silent Model Regressions Before Customers Do

> **Chapter 6 of 8 · Module 02: Team-Scale Evaluation of AI Features**

A non-AI feature is roughly stable between releases — the code you shipped is the code that runs. An AI feature is not. The model under your feature can change without a release on your side: a frontier upgrade, a quietly rolled hosted-model update, a provider API deprecation, a RAG index that drifted overnight. The regression lands on your customers before you deploy anything. The job is to **see it before they do.**

## The four sources of regression under you

| Source | What changed | Who changed it | How you notice |
|---|---|---|---|
| **Frontier model upgrade** | The provider released a new version of the model you call by name | The provider (Anthropic, OpenAI, Google, etc.), per their published policy | Provider changelog + your eval harness running on a schedule |
| **Hosted model silent update** | The specific version you call was patched or updated without a version bump | The provider (less common, but it happens) | Only your eval harness and production metrics; the vendor may not post |
| **Provider API change** | Request/response shape, rate limits, defaults (temperature, max_tokens, system prompt handling) changed | The provider | Integration tests failing + behavioural evals catching the knock-on effects |
| **RAG index drift** | The documents you retrieve from changed — content updated, re-indexed, re-chunked, re-embedded | You (or an upstream data team) | Your eval harness scheduled against the current index |

All four of these produce the same symptom at the customer: outputs that used to be fine are no longer fine, and nobody shipped anything. The four causes need different detection plumbing and different responses.

## Detection: the schedule-the-harness rule

The single most important commitment the PM makes in this chapter is the one-liner:

> **The eval harness runs on a schedule, not just on prompt changes.**

Scheduling is the detection. If evals only run when a developer pushes a prompt change, a model upgrade on Tuesday will be invisible until a developer happens to push on Friday. Scheduling means: the full held-out and adversarial slices run nightly (or more often for high-stakes features), the AI panel updates, and someone is paged when a tracked metric moves beyond threshold.

What the schedule should cover, at minimum:

- **Offline eval set, all three slices**, nightly on the production model/prompt/index combination.
- **Judge-human agreement sample**, weekly ([Chapter 3](03-commissioning-llm-as-judge.md)).
- **Production-sample quality score**, continuous (sampled from live traffic) with a daily rollup.
- **Cost-per-task and latency snapshot**, hourly on the production endpoint (these are the first metrics to shift on a provider-side change).

## Response: the four runbooks

Detection is only half the job. When the harness or the dashboard trips, you need a response fast enough to matter. Each of the four causes needs a specific runbook.

### Frontier model upgrade

**Trigger.** The provider announces a new version, or the harness shows a meaningful shift on a date you can correlate with a published model change.

**First moves.**

1. **Pin to the old version** if the SDK/API allows it. Most major providers support version-pinned model IDs (e.g. `claude-sonnet-4-6` vs. a floating alias); keep your production call on a pinned ID, not on the floating one.<!-- needs-research: confirm the current frontier-provider policy on pinned versions, floating aliases, and deprecation windows, including specific documentation links -->
2. **Run the new version through the offline eval set** on a dev endpoint. The three slices will tell you whether the upgrade is a win, a wash, or a regression — and on which specific categories.
3. **Treat the decision as a release candidate**, not an automatic adoption. Even a new model that scores better in aggregate often regresses on a specific slice that matters to a specific user segment.

**Longer move.** Negotiate internally for a provider-SLA that gives you a **version-pinned window** long enough for your eval-then-promote cycle to finish. If your business is on a provider whose default behaviour is "we upgrade, you adapt," make the pinned-version discipline a non-negotiable part of integration.

### Hosted model silent update

**Trigger.** No provider announcement, but the harness or dashboard shows a shift you can correlate with a date. Often the signal is subtle — a slight latency change, a small shift in output length or refusal rate.

**First moves.**

1. **Reproduce deterministically.** Can you re-run a specific case from before the shift and get a different output now? If yes, the model has moved. Log timestamps carefully.
2. **Contact the provider.** This is a status-page question, not a blog-post question — raise it with support and, for enterprise contracts, with the account team.
3. **Decide: adapt or escalate.** If the shift is tolerable, document it and adjust eval thresholds. If it is not tolerable, escalate to the account team; a silent update that breaks a paying integration is a contract conversation.

**Longer move.** Write your contracts to require notification of model changes within a defined window. Enterprise tiers from major providers typically offer this — if you are on a consumer tier for a production integration, the silent-update risk is baked in.

### Provider API change

**Trigger.** Integration tests failing or behaviour changing after a published provider changelog entry. Most providers publish deprecation notices with a timeline; the question is whether you were watching the feed.

**First moves.**

1. **Subscribe to the provider's changelog or status feed.** This is a team hygiene commitment, not a "someone noticed" commitment.
2. **Run both the integration tests and the offline eval set after any version bump.** API-shape changes can silently affect output distribution (e.g. a default max_tokens change truncates completions, which changes faithfulness).
3. **Treat a deprecation timeline as a release**, not a chore. Schedule the migration with offline evals and a canary rollout on the new API.

### RAG index drift

**Trigger.** Quality drop with no model change and no prompt change. Most common cause. Often correlated with a data refresh, a re-embedding on a new embedding model, a chunker upgrade, or a document update.

**First moves.**

1. **Re-run the offline eval set against the current index.** If quality dropped, the drift is confirmed.
2. **Diff the index.** Compare the current index to a snapshot from before the drift — what documents were added, removed, or re-chunked? The specific documents that changed are often a small list even when the index is large.
3. **Roll back the index** if the previous version is still available and the drift is unacceptable. Index versioning is cheap storage; make it a standing requirement of the retrieval system.

**Longer move.** Treat the RAG index as a versioned artefact with the same release discipline as the model: "this index version passed the eval set on this date." Index refreshes should be releases, not background jobs.

## The PM's standing commitments

The runbooks above are specific; the PM-level habits that make them work are two.

- **Keep a changelog of your own.** When the model version, prompt, retrieval index, embedding model, or any upstream data source changes, log it on the AI dashboard. Half of all "mystery regressions" are self-caused and visible in a changelog you didn't keep.
- **Subscribe to the upstream changelogs.** Provider model releases, API deprecations, embedding model updates, framework releases for any eval harness you use. This is a product-management function as much as an engineering one — the PM is the person accountable for the feature's quality, and the feature's quality depends on upstream state you have to watch.

## What not to do

- **Don't wait for customer complaints.** On a feature with any trust surface, complaints trail the regression by weeks. The eval harness and the AI panel are what close that gap.
- **Don't treat a judge-score dip as a quality regression without checking judge-human agreement.** It may be the judge that drifted, not the feature ([Chapter 3](03-commissioning-llm-as-judge.md)).
- **Don't let "the vendor will tell us" be your plan for silent updates.** Vendors often don't, even when they should. Your harness is the ground truth.
- **Don't roll back a model you can't roll forward from.** Pin specifically, deprecate deliberately — not "we need to upgrade eventually."

## Summary

- Four sources of regression that land under you without a release: frontier upgrade, hosted silent update, API change, RAG index drift. Each has a different runbook.
- The detection commitment is one line: **the eval harness runs on a schedule, not just on prompt changes.**
- Pin model versions; version your index; keep a changelog of upstream state; subscribe to provider changelogs. These are PM-level operational habits, not "someone in eng has a dashboard somewhere" assumptions.
- The win condition is finding the regression the morning it happens, not the week your customer success team notices.

Next: [Chapter 7 — What You Commission vs. What the Eval Engineer Builds](07-what-you-commission-vs-what-the-engineer-builds.md).
