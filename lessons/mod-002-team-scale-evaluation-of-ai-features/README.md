# Module 02: Team-Scale Evaluation of AI Features

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 01](../mod-001-the-delegation-decision/README.md)

Mod-001 gave you a personal verification habit — a check you run before you trust a model's output. This module scales that habit to a team shipping an AI feature. The scaled form has a name — **evals** — and a strict ordering: **you write the eval set before you write the spec.** Everything in this module hangs off that ordering.

An AI feature that ships without evals is a feature nobody can agree is done. A feature with evals that run on a schedule is one you can defend in a release review, in an incident retro, and against a frontier-model upgrade you didn't know was coming.

## Learning objectives

By the end of this module you will be able to:

1. **Write evals before specs** as a reflex — the ordering that senior AI-PM roles treat as a hire bar. Convert a feature intent into the one-page eval brief that gates the spec.
2. **Design an offline eval set** with three distinct populations (held-out typical, adversarial, long-tail), slice-specific pass rules, and a zero-tolerance list. Distinguish it from production quality gates and from acceptance testing.
3. **Commission LLM-as-judge scoring responsibly.** Name the known failure modes — self-preference, length, position, rubric drift, rubric sycophancy, scale compression — and design the human-review schedule that keeps the judge honest.
4. **Specify the AI metric panel** — quality, faithfulness, latency, cost-per-task, abandonment, retry, escalation, judge-human agreement — on the same dashboard as the business metrics, reviewed in the same meeting.
5. **Design the experiment** for a probabilistic-output product. Decide what ships behind a 50/50 flag, what ships behind a canary rollout, and what does not ship behind a flag at all.
6. **Detect model regressions under you** — a frontier upgrade, a provider API change, a hosted-model silent update, a RAG index drift — before customers detect them, and run the matching response runbook.
7. **Scope the eval-engineering work** you commission and review vs. what the `ai-eval-engineer` builds — write the one-page commissioning brief, review the delivered pipeline by running it rather than by reading code.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Evals Before Specs](01-evals-before-specs.md) | Why the ordering is load-bearing; what an eval set is and is not; the reflex to install. |
| 2 | [Designing the Offline Eval Set](02-the-offline-eval-set.md) | Held-out, adversarial, and long-tail slices; distinguishing from production gates and acceptance tests; the four PM-owned decisions. |
| 3 | [Commissioning LLM-as-Judge Scoring Responsibly](03-commissioning-llm-as-judge.md) | Six known failure modes, the human-review schedule, and who writes the rubric. |
| 4 | [AI Product Metrics as First-Class Dashboard Citizens](04-ai-product-metrics.md) | The AI panel underneath business metrics — quality, faithfulness, latency, cost, abandonment, retry, escalation, judge-human agreement. |
| 5 | [A/B Testing a Probabilistic-Output Product](05-ab-testing-probabilistic-outputs.md) | What carries over from classical experimentation and what breaks; the canary-plus-dashboard pattern. |
| 6 | [Catching Silent Model Regressions Before Customers Do](06-silent-model-regressions.md) | The four sources of regression under you and the runbook for each. |
| 7 | [What You Commission vs. What the Eval Engineer Builds](07-what-you-commission-vs-what-the-engineer-builds.md) | The split with the `ai-eval-engineer` peer; the one-page commissioning brief. |
| 8 | [Common Mistakes and What Mod-002 Does Not Cover](08-common-mistakes-and-whats-next.md) | Anti-patterns and the explicit hand-offs to mods 003–010. |

## Exercises

- **[Exercise 01: Write the Eval Before the Spec for One Feature](exercises/exercise-01-write-the-eval-before-the-spec-for-one-feature.md)** — convert a feature intent into a one-page eval brief with three slices, pass rules, a zero-tolerance list, and a release gate. *~3 hours.*
- **[Exercise 02: Audit an LLM-as-Judge Rubric for Bias](exercises/exercise-02-audit-an-llm-as-judge-rubric-for-bias.md)** — run the six-failure-mode checklist against an existing (or starter) rubric and propose fixes. *~2 hours.*
- **[Exercise 03: Define the AI Product Metric Dashboard](exercises/exercise-03-define-the-ai-product-metric-dashboard.md)** — specify the AI metric panel for one feature, with slices, overlays, and alert thresholds. *~3 hours.*
- **[Exercise 04: Detect a Silent Model Regression from Logs](exercises/exercise-04-detect-a-silent-model-regression-from-logs.md)** — triage a prepared log sample to identify which of the four regression sources produced the shift, and write the response. *~2 hours.*

## Resources

See **[resources.md](resources.md)** for primary sources on NIST AI RMF, LLM-as-judge research, online experimentation, and the citable eval-practice literature.

## Before you move on

Do all four exercises. The reflex "evals before specs" is not installed by reading Chapter 1; it is installed by writing a real eval brief for a real feature, discovering the properties you cannot define, and tightening the rubric in response. Mods 003 onwards assume the reflex is running.

Next: **[Module 03 — PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md).**
