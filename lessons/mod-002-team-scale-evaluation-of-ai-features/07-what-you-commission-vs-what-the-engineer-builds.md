# What You Commission vs. What the Eval Engineer Builds

> **Chapter 7 of 8 · Module 02: Team-Scale Evaluation of AI Features**

Chapters 1–6 described the evaluation discipline: datasets, judge scoring, dashboards, experimentation, drift detection. A natural reading of that content is "the PM now does all of this." That reading is wrong. **You commission and review; the eval engineer builds.** This chapter draws the line, because teams that blur it end up either with a PM pretending to do IC eval-engineering work or with an engineer silently making product calls the PM should have owned.

## Why this role exists

At team scale, an AI feature needs infrastructure the PM is not the right person to build: scoring harnesses that run in CI, dataset-curation pipelines, sampling-and-labelling tooling, drift detectors, dashboards, retention of case histories with model/prompt/index versioning. That work is an IC craft — in this org's career framework it is held by the **`ai-eval-engineer`** role.<!-- needs-research: confirm the canonical `ai-eval-engineer` role title and the link-out destination in this org's role index; adjust if the role name has settled differently. -->

Where the two roles meet is the eval set as a product artefact. The PM commissions the eval set in the same way a PM commissions any feature: deciding what it needs to do, what good looks like, and reviewing the delivered artefact against those criteria. The engineer builds the eval set in the same way an engineer builds any feature: with the discretion over implementation that a PM should not have opinions about.

## The split, in one table

| Area | PM commissions (and reviews) | Eval engineer builds |
|---|---|---|
| **Dataset** | Slice definitions; coverage targets per slice; sourcing policy (production sample vs. curated vs. synthetic); refresh cadence | Sampling pipeline; de-duplication; privacy/redaction; storage and versioning; sampling stratifiers |
| **Rubric** | Dimensions; weighting; anchor examples at each score level; zero-tolerance list | Judge-prompt template; model routing; batching; retry/error handling |
| **Scoring** | Pass rules per dimension; aggregate pass rule per slice; release gate thresholds | Harness code; parallelism; caching; score aggregation; per-case tracebacks |
| **Human review** | Which cases get human-labelled; the schedule; who labels; inter-rater calibration process | Sampling tool for labelling; labelling UI or workflow; agreement computation; dashboards |
| **Dashboards** | Which metrics; the slices they're broken down by; which overlays matter (release markers, provider changelog); who is reviewing them in which meeting | Dashboard implementation; data pipelines; alert thresholds (based on PM-set SLOs); on-call rotations |
| **Experiments / canary** | Which changes are candidates; the rollout tiers (5/25/50/100); the stop conditions; the reversal plan | Flagging infrastructure; variant assignment; exposure logging; readout automation |
| **Drift monitoring** | Which upstream sources to watch (provider changelogs, index refreshes); the escalation ladder when a shift is detected | Automated harness schedule; diff tooling; alerting; incident tooling |
| **Deprecations / provider changes** | Timeline negotiation with stakeholders; risk assessment for the business; sign-off on migration plans | Migration implementation; compatibility shims; test coverage of the new provider surface |

Read the table as: **the PM owns the "what for" and "when it's good," the engineer owns the "how it's built."** Where the two leak into each other is where most of the dysfunction lives.

## Three leakage patterns to recognise

### PM writes the harness

A PM who finds themselves writing Python scoring code is almost always doing one of two things: covering for a missing eval engineer (which is a hiring problem, not a role problem), or escaping from the harder upstream work of writing the rubric and the zero-tolerance list (which is a focus problem).

The IC skill of writing good scoring code — reliable, parallel, versioned, re-runnable — is non-trivial and under-appreciated. A PM filling in for it under a deadline will produce a scoring pipeline nobody else can maintain and that the team quietly stops trusting.

**The move.** If you find yourself writing scoring code, stop and ask: *what commissioning work am I avoiding?* Usually the answer is the rubric anchors ([Chapter 3](03-commissioning-llm-as-judge.md)), which are harder to write than code and which no engineer can write for you.

### Engineer writes the rubric

An engineer handed a vague "write some evals for this feature" will write a rubric. That rubric will encode the engineer's intuitions about the product, which may or may not be the product's intended behaviour. Six weeks later, you discover you have been gating releases on "was the response grammatical and on-topic" when the product bar was "the response addresses the specific question the user asked and refuses out-of-scope asks."

**The move.** Never hand off "write the rubric." The engineer writes the *judge prompt that implements the rubric*. The rubric — dimensions, weighting, anchors, zero-tolerance list — is on you. See [Chapter 3](03-commissioning-llm-as-judge.md).

### PM approves the dashboard without reading the signal

A PM who "owns" the dashboard without being the person who looks at it every morning is not owning it. The eval engineer builds the dashboard; the PM looks at it on a schedule the PM sets, and raises specific questions to the engineer when a signal is unclear. If nobody is reviewing the dashboard against the AI feature's business metrics, nobody is catching regressions — see [Chapter 4](04-ai-product-metrics.md) and [Chapter 6](06-silent-model-regressions.md).

**The move.** Put the AI dashboard review on a regular standing agenda that you, personally, attend. The quality-review cadence is a PM commitment that the dashboard tool merely serves.

## How to commission an eval set

A one-page commissioning document is enough. The sections it should contain:

- **Feature and intent.** One paragraph on what the feature does and what it is for. This is the top of the brief, because every eval decision cascades from it.
- **Slice definitions.** The three slices from [Chapter 2](02-the-offline-eval-set.md) — held-out typical, adversarial, long-tail — with the specific subcategories you want inside each.
- **Pass rules.** For each slice and each sub-category, the property an output must satisfy to count as a pass. Stated operationally.
- **Zero-tolerance list.** 2–5 named failure modes, a single occurrence of which fails the release.
- **Rubric sketch.** Dimensions, weighting, 1–3 anchors per dimension (can be iterated with the engineer; start with a sketch).
- **Judge choice.** The model family for the judge, chosen to avoid self-preference bias on the feature model's family ([Chapter 3](03-commissioning-llm-as-judge.md)).
- **Human-review schedule.** Who labels, how many per week, how agreement is reported.
- **Release gate.** The aggregate and per-slice thresholds, and the zero-tolerance flag rule.
- **Dashboard specification.** The lines from [Chapter 4](04-ai-product-metrics.md), the slices, the overlays.
- **Open questions.** Anything the engineer is being asked to recommend on.

Hand this to the eval engineer. They come back with a design, implementation estimate, and the places they want you to decide something you haven't yet. The back-and-forth is the artefact.

## How to review the delivered pipeline

Reviewing the pipeline is a PM responsibility, not a rubber stamp. The reviewer's job is not to read the code; it is to **run the harness and interrogate its outputs**.

- **Randomly spot-check 10 cases** from the scoring output. Does the judge score on each case agree with your own judgement on each case? If the judge is systematically disagreeing with you on a specific category, that is a commissioning problem (your rubric was wrong) or a judge problem (your rubric is right but the judge model is mis-reading it). Distinguish before you fix.
- **Run the harness against a "known-good" and a "known-bad" output on the same input.** The harness should rank the known-good higher. If it doesn't, something is upside-down.
- **Deliberately leak a case**: label an input in a way that should score 5 by rubric but shouldn't by taste (e.g. fluent but off-topic). Confirm the harness catches it. Confirm the human-review process flags it.
- **Read the dashboard with fresh eyes.** Ask: if I had never seen this feature, what would I conclude from this page? If the answer is "it's broadly fine," the dashboard is under-specified; the AI panel should let you distinguish quality drift from cost drift from latency drift at a glance.

## Where this role boundary gets re-negotiated

The split in this chapter is a working one, not a universal one. Three places where the boundary legitimately moves:

- **Very small teams** — the PM may do more of the dataset work directly because there is nobody else. Treat it as temporary scaffolding, not a long-term division.
- **Deeply technical AI PMs** — some PMs can and should write harness code. The question is still whether it is the highest-leverage use of their time; usually the answer is "write the rubric instead."
- **Research-adjacent teams** — in teams where the ML engineer is also doing research, "eval engineer" and "research engineer" collapse into the same role. The PM's commissioning job is unchanged.

The general shape — PM commissions and reviews, engineer builds — is the version to install. Move off it deliberately, not by default.

## Summary

- The eval set is a joint artefact: the PM commissions and reviews; the `ai-eval-engineer` builds the harness, dataset pipeline, and dashboards.
- The PM-owned content is **the dataset's slices, the rubric's dimensions and anchors, the zero-tolerance list, the human-review schedule, the release gate, and the dashboard specification.** Not the code.
- Three common leakage patterns to recognise: PM writes the harness (usually avoiding the rubric); engineer writes the rubric (encodes the wrong product bar); PM approves the dashboard without reading the signal (no review cadence).
- Commission with a one-page brief with named sections; review by running the harness and spot-checking its scores, not by reading code.

Next: [Chapter 8 — Common Mistakes and What Mod-002 Does Not Cover](08-common-mistakes-and-whats-next.md).
