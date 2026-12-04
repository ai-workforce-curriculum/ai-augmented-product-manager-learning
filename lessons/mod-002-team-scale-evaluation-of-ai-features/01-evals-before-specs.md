# Evals Before Specs

> **Chapter 1 of 8 · Module 02: Team-Scale Evaluation of AI Features**

Mod-001 installed a personal habit: budget verification before you delegate a task to the model. This module scales that habit to a team shipping an AI feature. The scaled form has a name — **evals** — and a strict ordering: **you write the eval set before you write the spec.**

## Motivation

When the output is deterministic — a button click, a form submission, a SQL query — a spec is enough. The engineer implements it, QA tests it against the spec, the feature ships. The spec is the acceptance criterion.

When the output is probabilistic — a model-generated summary, a drafted reply, a classification, a retrieval answer — a spec by itself is not enough. "Summarise this transcript" has no single right answer. The spec can describe the *shape* ("3–5 bullets, each with a speaker tag") but not the *quality*. Without a way to measure quality, you have no release gate, no regression signal, and no shared definition of "done." You ship vibes.

The eval set is how a team closes that gap. It is a held-out collection of inputs, expected behaviours, and scoring methods that lets you say — with a number — whether a new prompt, a new model, or a new retrieval index made the feature better or worse. The spec describes what it should do; **the eval describes what it means to do it well.**

## Why the order matters

The claim — "write evals before the spec" — is doing real work. It is not a style preference. Two things fall out of getting the order right:

1. **You cannot write an eval you don't have a theory for.** The act of writing the eval forces you to define the quality bar in operational terms. "Helpful summary" is not an eval. "The summary names every speaker who contributed and no speakers who did not; it includes every explicit decision and no inferred ones" is. If you cannot write that second sentence, you do not know what the feature is for yet. The eval reveals the spec.
2. **The spec written against an existing eval is tighter than the spec written in a vacuum.** When the eval exists first, every spec sentence is immediately answerable: "will this pass the adversarial-cases slice?" "which rubric dimension does this trade off?" The spec stops being a list of vibes and becomes a set of changes that move specific numbers.

The reverse order — spec first, eval later — is how most teams start, and it is also how they end up with the symptoms the rest of this module addresses: drift under a frontier upgrade they didn't notice, demos that looked good shipping features that regressed in production, dashboards full of DAU and no latency-per-task or hallucination-rate line.

## This is a named hire bar

The AI-PM job market treats "writes evals before specs" as a signal of seniority, not a nice-to-have. Posts calling this out explicitly are now the norm, not the exception.<!-- needs-research: cite specific job posts (Wisdom AI, Accordion) that call out "writes evals before specs" as a hire bar once a stable, linkable source is identified. The track-level JOB_REQUIREMENTS.md file is where these should be aggregated. -->

What the posts are pointing at is not the artefact — the eval set — it is the *ordering*. A PM who writes specs first and then asks an engineer to "put together some evals" is one role. A PM who writes the eval set on paper during the problem-definition phase and treats "we agree on this eval" as the readiness gate for spec work is a different role. Mod-002 trains the second one.

## What an eval set is (and is not)

For the rest of this chapter, a working definition.

An **eval set** is three things:

1. **A dataset** — a held-out collection of inputs to your AI feature, each paired with either a reference output, an expected property, or a set of acceptable behaviours. Sized for coverage, not volume — a well-chosen 50 is worth more than a scraped 5,000.
2. **A scoring method** — a way of assigning each model output a score against its reference. Scoring can be exact-match, programmatic (regex, schema validation, embedding similarity), LLM-as-judge, or human. Most real eval sets use several. Chapter 3 is about LLM-as-judge specifically.
3. **A release gate** — a rule that says "this score on this slice must be ≥ X for the feature to ship." Without the gate, the eval is a vanity metric. With it, the eval is the release.

An eval set is **not**:

- **Unit tests for prompts.** Unit tests check code paths. Evals check behaviour on realistic inputs — a different population, scored differently.
- **A benchmark.** Public benchmarks (MMLU, HELM, HumanEval, etc.) tell you about a model; your eval tells you about your *feature*. The two overlap only accidentally.
- **Acceptance testing.** Acceptance testing is a one-shot check at build time. An eval set runs continuously — on every prompt change, every model version bump, every index refresh. It is the release gate for probabilistic systems.
- **Production monitoring.** Production monitoring tells you what happened to real users yesterday; the eval tells you what will happen to a release candidate before any user sees it. Both matter — Chapter 2 separates them cleanly.

## The reflex this module installs

Three lines you should be able to write, from memory, on the back of a napkin, when someone pitches you an AI feature:

1. **The 10 inputs you would score it on.** Not the 10,000 — the 10. Coverage, not volume.
2. **The one or two properties each output must satisfy.** The non-negotiables, the ones you would fail a release for.
3. **The release gate.** "≥ 80% pass on the held-out set, ≥ 60% on adversarial, zero regressions on the always-passed slice from last quarter."

If you cannot write those three lines, you are not ready to write the spec, let alone ship. The rest of the module unpacks how each line gets filled in with enough rigour to actually gate releases.

## Summary

- The deterministic-output playbook — spec, build, acceptance-test, ship — breaks on probabilistic output. The eval set is what replaces the acceptance test as the release gate.
- Writing the eval **before** the spec is a hire bar for the role, not a style preference. The eval reveals the spec; the spec written against an existing eval is tighter than a spec written in a vacuum.
- An eval set is three things: a dataset, a scoring method, and a release gate. Missing any of the three and you have a vanity metric, not an eval.
- The reflex to install: the 10 inputs, the 1–2 properties each output must satisfy, the release gate. Memorise that shape; the rest of the module is how to fill it in.

Next: [Chapter 2 — Designing the Offline Eval Set](02-the-offline-eval-set.md).
