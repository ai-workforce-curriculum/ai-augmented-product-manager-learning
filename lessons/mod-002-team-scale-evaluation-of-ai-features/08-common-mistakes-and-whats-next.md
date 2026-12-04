# Common Mistakes and What Mod-002 Does Not Cover

> **Chapter 8 of 8 · Module 02: Team-Scale Evaluation of AI Features**

The discipline in Chapters 1–7 fails in predictable ways. This chapter names the failures, then hands off the adjacent threads that this module explicitly scopes out.

## Common mistakes

### Writing the spec first and the eval "once we have time"

The single most common failure. The spec gets written under deadline, the eval gets deferred to "sprint 2," the feature ships against a demo check, and the first time anyone measures quality is when a customer complains. By then the backlog of prompt-and-model changes without eval coverage is large, and installing the eval set retroactively reads as slower than just shipping.

**The move.** Treat "we agree on the eval set" as the readiness gate for spec work, not a parallel activity. See [Chapter 1](01-evals-before-specs.md). If the eval set is not written, the spec is not ready to write.

### Treating a single number as the release gate

"87% pass on the eval set" rolls up three slices with different pass bars into a number that tells you nothing. The held-out typical passing at 92% and the adversarial slice passing at 61% and the zero-tolerance list firing once are three different ship decisions, hidden behind one average.

**The move.** The release gate is **per-slice with named zero-tolerance flags**, not aggregate. See [Chapter 2](02-the-offline-eval-set.md).

### Trusting the LLM-as-judge score without the human-review schedule

Judge-score drift is one of the easier regressions to miss because it moves the measurement rather than the measured. The feature is actually getting worse, but the judge has also drifted in a direction that compensates — net zero on the dashboard.

**The move.** The judge-human agreement number lives on the same dashboard as the quality score; it is the entitlement to trust the quality score. If agreement drops below threshold, the quality number above it is unusable. See [Chapter 3](03-commissioning-llm-as-judge.md).

### Keeping AI metrics on a separate dashboard from business metrics

Latency-per-task on an engineering dashboard and DAU on a growth dashboard never get read together, so the correlation that gives them meaning never surfaces. A regression that drops quality by 5% and lifts abandonment by 12% looks like "latency slightly up" on one page and "DAU unexplained-ish" on the other.

**The move.** One dashboard. Two panels. One meeting. See [Chapter 4](04-ai-product-metrics.md).

### Running a 50/50 A/B test on a probabilistic treatment and declaring the result at a week

Business metrics on AI features lag quality signals; the variance from stochastic output inflates the sample size you need; spillover is more likely than on a non-AI feature. A one-week 50/50 that doesn't move DAU often moves nothing because nothing had time to move, not because the variants were equivalent.

**The move.** Canary rollout, watch the AI panel for 24–48 hours, then expand. Settle with the business metric at the end, not the start. See [Chapter 5](05-ab-testing-probabilistic-outputs.md).

### Discovering a frontier upgrade from a customer complaint

The provider changed the model. You weren't watching their changelog. Your eval harness only runs on prompt changes. The regression landed on customers for three weeks before anyone looked.

**The move.** Harness runs on a schedule, not just on changes. Model IDs pin to specific versions, not floating aliases. Someone — specifically, the PM — watches the provider changelog. See [Chapter 6](06-silent-model-regressions.md).

### Confusing "the PM owns the eval set" with "the PM writes the harness"

The PM finding themselves writing Python scoring code is almost always covering for a rubric decision they haven't made. The IC work of the harness, the dataset pipeline, the dashboards is the `ai-eval-engineer`'s craft; the rubric, the slices, the pass rules, the schedule are the PM's.

**The move.** Commission the pipeline with a one-page brief; review by running the harness and spot-checking its scores. See [Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md).

### Scoring the vibe instead of a property

A rubric that uses the word "helpful" without an anchor is a vibe check. The judge fills in a reading, the humans fill in a different reading, and six weeks later you cannot explain what your pass rate actually measures.

**The move.** Every rubric dimension has at least three concrete anchors — a 5, a 3, a 1 — drawn from real outputs. "Addresses the user's specific question" is a property; "helpful" is a vibe. Convert the latter into the former before shipping. See [Chapter 3](03-commissioning-llm-as-judge.md).

### Letting the eval set grow stale

An eval set that was held out six months ago and never refreshed is now scoring the feature on a distribution that no longer resembles production. The number goes up over time without the feature getting better; the team learns to distrust the number.

**The move.** Quarterly refresh, with versioned retirement of inputs that are no longer representative. The eval set is a living artefact, not a one-time deliverable. See [Chapter 2](02-the-offline-eval-set.md).

### Using the same model for feature output and judge scoring

Self-preference bias is well-documented; using the feature model as its own judge reliably inflates scores. If a release decision is close, that inflation makes the close call into a false ship.

**The move.** Judge model from a different family than the feature model. If constrained by budget or policy, hold out a human-labelled subset specifically to calibrate for the self-preference lift. See [Chapter 3](03-commissioning-llm-as-judge.md).

## What this module does not cover

Mod-002 is deliberately bounded. Six adjacent crafts it does not teach, and where each one picks up.

### 1. How to write the brief that drives the feature in the first place

The eval set reveals the spec; the spec is still a separate artefact you have to write. Writing briefs and PRDs that the model can act on — the five-slot structure (intent, decision boundaries, tool access, acceptance criteria, escalation path), the acceptance-criteria craft, the shift from "spec then build" to "brief then prototype then refine" — is its own thing.

→ **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md).**

### 2. How to prototype with AI as a PM

Hands-on tool fluency — Claude Code, Cursor, v0, Figma Make, Replit Agent, and equivalents — and the intent-to-prototype loop end-to-end. Evals gate the prototype's path to production; this module scopes evals, not the prototype craft itself.

→ **[mod-004: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md).**

### 3. How to sequence AI bets on the roadmap

The strategy question that sits above a single eval set: which features get the eval investment, which are build-vs-buy, where AI genuinely changes the UX vs. where it is theatre.

→ **[mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).**

### 4. Agent-design: autonomy tiers, HITL, escalation

The escalation rate in the AI panel ([Chapter 4](04-ai-product-metrics.md)) is a measured output; the *design* of when the agent should escalate — the autonomy tier, the HITL approval path, the audit trail — is a different craft.

→ **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md).**

### 5. Responsible AI at product scope

The zero-tolerance list in [Chapter 2](02-the-offline-eval-set.md) is a mechanism; the *policy* that decides which categories belong on it — the fairness lens, the privacy lens, the NIST AI RMF and EU AI Act framing, the disclosure obligations at the product surface — is a different craft.

→ **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).**

### 6. The cross-functional partnership craft with the `ai-eval-engineer`

[Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md) names the role boundary between the PM and the eval engineer. How that partnership actually runs — the weekly rhythms, the escalation paths, the handoffs with ML research, data engineering, SRE — is a broader cross-functional craft.

→ **[mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md).**

### Also deferred

- **LLM technical fluency.** Chapter 3's treatment of judge bias assumes some familiarity with how LLMs score, decode, and drift. The deeper technical literacy — tokenisation, context windows, decoding parameters, sampling strategy, fine-tuning vs. prompting — lives in **[mod-007: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md).**
- **AI-assisted discovery and research synthesis.** Using AI to sample, cluster, and summarise user interviews lives in **[mod-008: AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md).**

## Before you move on

Do the four exercises in order. They build on each other:

- **[Exercise 01: Write the Eval Before the Spec for One Feature](exercises/exercise-01-write-the-eval-before-the-spec-for-one-feature.md)** — convert the shape from [Chapter 1](01-evals-before-specs.md) into a real one-page eval brief for a feature you are about to spec.
- **[Exercise 02: Audit an LLM-as-Judge Rubric for Bias](exercises/exercise-02-audit-an-llm-as-judge-rubric-for-bias.md)** — take an existing rubric and run the failure-mode checklist from [Chapter 3](03-commissioning-llm-as-judge.md) against it.
- **[Exercise 03: Define the AI Product Metric Dashboard](exercises/exercise-03-define-the-ai-product-metric-dashboard.md)** — specify the AI panel from [Chapter 4](04-ai-product-metrics.md) for a specific feature, with slice definitions and alert thresholds.
- **[Exercise 04: Detect a Silent Model Regression from Logs](exercises/exercise-04-detect-a-silent-model-regression-from-logs.md)** — work through a prepared log sample and identify which of the four regression sources from [Chapter 6](06-silent-model-regressions.md) produced it.

Everything in mods 003 and later assumes you have done these four. The downstream modules read differently when "evals before specs" is a reflex than when it is an aspiration.

## Summary

- The nine mistakes to watch for: eval-as-afterthought, single-number release gate, trusting the judge without the schedule, split dashboards, premature A/B calls, silent frontier upgrades, PM-writes-the-harness, vibe-rubrics, stale eval sets.
- Mod-002 bounds at: evals, scoring, dashboards, experimentation, drift detection, and the PM/engineer split. The adjacent crafts — briefing, prototyping, roadmap, agent design, responsible AI, cross-functional work, technical fluency, research synthesis — are picked up by their own modules.
- The four exercises are where the reflex gets installed. Running the harness on a schedule is the reflex; the exercises build the feel.

Return to the [Module 02 index](README.md).
