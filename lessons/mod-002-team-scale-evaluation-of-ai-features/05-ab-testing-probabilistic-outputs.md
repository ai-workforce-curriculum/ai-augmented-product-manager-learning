# A/B Testing a Probabilistic-Output Product

> **Chapter 5 of 8 · Module 02: Team-Scale Evaluation of AI Features**

Online experimentation is still the right default — you want to know what the real users do, not what your eval set predicts they'll do. But the setup needs changes. A/B frameworks built for deterministic surfaces (which headline? which button colour?) carry assumptions that break in subtle, expensive ways when the surface is an AI feature. This chapter is about what carries over, what needs to be redesigned, and what you simply cannot ship behind a flag on a probabilistic product.

## What a flag does on a deterministic feature

A standard online controlled experiment: route 50% of users to variant A (the control), 50% to variant B (the candidate), measure a business metric over an exposure window, decide. The assumptions quietly baked into the standard setup:

- Variant assignment is stable (a user in A stays in A).
- The treatment itself is deterministic (variant B is the same for every user in B).
- The business metric responds within the exposure window (days, usually).
- The two arms are mutually exclusive — no spillover between users.

For a non-AI feature, most of those hold. For an AI feature, several of them fracture — and the ones that still hold are often holding for the wrong reason.

## The four assumptions, in order

### 1. The treatment itself is not deterministic

The B variant is "prompt v2 with model X." Two users assigned to B who type exactly the same input will get two different outputs, because the model is stochastic. The *treatment* is a distribution over outputs, not an output.

This has consequences:

- **The business metric is noisier at a given sample size.** You need more exposures to detect the same effect size — often substantially more. "The metric didn't move" after a week is weak evidence on a probabilistic feature; it may need several weeks.
- **You cannot reproduce a single bad outcome.** When a support manager escalates a specific complaint, "look, user X got this output," the output is not reliably reproducible. Instrumentation needs to log the prompt, context, model version, decoding parameters, and the actual completion — not just the user action.

### 2. Business metrics lag quality metrics

Retention responds to "did the user trust the feature?" Trust responds to "did the feature give good outputs over many sessions?" Trust takes weeks to form and weeks to erode. A business metric that doesn't move in a two-week window on a quality-sensitive AI feature is often moving — you just can't see it yet.

**The move.** A/B tests of AI features should report both a business metric (slow, trailing) and a **production-quality metric sliced by variant** (fast, leading) from the AI panel in [Chapter 4](04-ai-product-metrics.md). The quality metric is what you watch for the first 48 hours; the business metric is what settles the decision at the end.

### 3. Spillover is more likely than you think

If the AI feature is a chat assistant, and the variant is "better retrieval," users in B share their outputs with users in A (screenshots, links, Slack). The arms are not clean. For multi-user products (collaboration tools, shared workspaces), the spillover is structural, not incidental.

**The move.** Prefer cluster-randomised assignment (randomise at the workspace or team, not the user) for any feature where users talk to each other about outputs. This is standard for consumer social features; it is still underused for AI collaboration features, where it should be the default.

### 4. Variance across runs is itself a dependent variable

For a deterministic feature, variance between users is noise. For an AI feature, the model's own run-to-run variance (same input, different output) is part of what the user is experiencing — and is itself something you can design and test. "B has lower variance" can be a win even when the mean quality is the same, because consistency is itself a quality.

**The move.** Report per-user variance alongside per-user mean in the quality panel. "Two features of equal mean quality, one with half the variance" is a different ship decision than the headline mean suggests.

## What you can ship behind a flag

**Yes, with the right instrumentation and rollout:**

- **Prompt-only changes.** The riskiest-feeling, easiest-to-test class. Variant B is the same model with a new system prompt. Route traffic, watch the AI panel, promote or revert.
- **Retrieval changes** — new index, new chunking, new re-ranker. Same model, different context. Expect latency and faithfulness shifts; expect subtle quality shifts you'll see in the judge score and in abandonment before you see them in DAU.
- **UX changes around the AI output** — the regenerate affordance, the streaming indicator, the inline edit, the escalation button. These are closer to classical A/B tests; the business metrics move faster because the user behaviour is deterministic even if the underlying model isn't.
- **Model swaps within a well-understood band** — e.g. a cost-reduction swap to a cheaper model from the same family where the offline eval set already shows the swap is non-regressive. A/B confirms production parity you already predicted offline.

**Yes, but with reservations:**

- **Frontier model upgrades (major version jumps).** These carry latent behaviour changes that an A/B test on the current sample may not surface — see [Chapter 6](06-silent-model-regressions.md). Use canary rollouts (5% → 25% → 50%) and watch the AI panel, not just the business metrics. Be ready to revert.
- **Changes that affect data flows or privacy.** Even if the variant performs better, the arm that ships the data differently is a policy change; coordinate with the policy owner (see [mod-009](../mod-009-responsible-ai-at-product-scope/README.md)) and gate the test, not just the launch.

**No — do not ship these behind a flag:**

- **Zero-tolerance policy changes.** If the feature's policy says "do not produce X," variant B that produces X some of the time is not an A/B candidate; it's a regression. Policy is a hard gate, not a treatment arm.
- **Changes to the eval set itself.** Changing how you measure cannot be A/B tested against users — users do not experience your eval. Measurement changes are debated, documented, versioned, and rolled forward explicitly.
- **Irreversible outputs being different between arms.** If an AI feature in B writes customer-visible content that A would not have written (or vice versa), and the content cannot be rolled back (sent emails, posted replies), the "test" is a real-world intervention with no clean rollback. For reversibility-low surfaces, use offline evals plus a staged rollout to one tolerant cohort, not a classical A/B.

## The canary + eval-panel pattern

For most non-trivial AI feature changes, the right pattern is not a classical A/B but a **canary-plus-dashboard** rollout:

1. **Offline eval set must pass** on all three slices — held-out, adversarial, long-tail ([Chapter 2](02-the-offline-eval-set.md)). This is the pre-flight.
2. **Canary cohort (5%)** gets the new variant. The AI panel shows both arms; watch for 24–48 hours. The leading indicators (quality score, retry rate, abandonment, latency) move fast; the business metrics do not.
3. **Expand to 25%, then 50%.** Each expansion holds until the panel's leading indicators are stable or better.
4. **At 50%, classical A/B for the business metric.** Now you have enough sample and a clean comparison for the slower-moving numbers. The decision that comes out of this stage is "ship to 100%" or "revert."

The pattern is slower than "flag at 50% and call it on Monday." It is also the only reliable way to catch the regression that passes offline evals and still degrades the live product — which is enough of them to care.

## What to report when the experiment ends

An AI feature experiment readout should have the following, at minimum, or you cannot responsibly make the decision:

- **Both panels** — business metrics and AI metrics, per variant, with confidence intervals.
- **Quality by slice** — not just aggregate, because an aggregate quality tie across an enterprise-slice regression is still a regression.
- **Zero-tolerance flag counts** per variant. If any variant produced a single zero-tolerance failure, the experiment is over regardless of the aggregate.
- **Cost-per-task delta.** Margin matters.
- **Qualitative sample** — 10–20 side-by-side outputs from each arm, read by a human. The numbers are a filter; the sample is the sanity check.
- **Reversal plan.** If the ship breaks something subtle after the decision, what is the time-to-revert, and what is the cohort that gets the revert?

## Summary

- Classical A/B assumes deterministic treatment, fast business-metric response, no spillover, and variance-as-noise. All four break for AI features in ways that silently inflate variance and delay signal.
- Watch leading indicators on the AI panel during the test, settle with business metrics at the end.
- What ships behind a flag: prompt changes, retrieval changes, UX around the output, within-band model swaps. What ships behind a flag with care: frontier upgrades, privacy-adjacent changes. What does **not** ship behind a flag: policy-level changes, measurement changes, irreversible-output arm divergences.
- The right default for a non-trivial AI feature change is a canary + dashboard rollout, not a classical 50/50 A/B.

Next: [Chapter 6 — Catching Silent Model Regressions Before Customers Do](06-silent-model-regressions.md).
