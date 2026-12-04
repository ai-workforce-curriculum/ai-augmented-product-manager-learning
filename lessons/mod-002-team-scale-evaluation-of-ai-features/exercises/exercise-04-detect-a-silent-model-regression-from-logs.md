# Exercise 04: Detect a Silent Model Regression from Logs

**Module:** [Module 02: Team-Scale Evaluation of AI Features](../README.md) · **Time:** ~2 hours · **Output:** a triage note naming the regression source, the evidence, and the runbook

## Problem statement

[Chapter 6](../06-silent-model-regressions.md) named four sources of regression that can land under you without your team shipping anything: frontier model upgrade, hosted model silent update, provider API change, RAG index drift. Each one leaves a different fingerprint in the logs. This exercise is where you practice reading those fingerprints and running the matching response.

The scenario: you walk in on a Monday morning. Your on-call engineer has flagged that *something feels off* with the AI feature over the weekend. You have the dashboard from [Chapter 4](../04-ai-product-metrics.md) and raw log samples from Friday and Monday. Your job is to identify which of the four regression sources caused the shift, assemble the evidence, and write the next 60 minutes of action.

This is a reading exercise, not a coding exercise. The skill being drilled is **triage under incomplete information** — distinguishing the regression sources from their fingerprints, naming the right runbook, and saying out loud what you cannot yet rule out.

## Prerequisites

- You have read [Chapter 6](../06-silent-model-regressions.md) and have the four-regression-source table at hand.
- You have access to (or will construct) a log sample. There are three options, ranked:
  1. **Use real logs** from a feature you work on, if you can get a 48-hour window of request/response/metrics data with any noticeable shift. This is the highest-fidelity version of the exercise.
  2. **Use a project brief in `projects/project-001-ship-an-ai-feature-end-to-end/`** that includes a simulated log file — follow that brief's data.
  3. **Construct your own scenario.** Pick one of the four regression sources, then hand-write a 10-line "Friday" log with normal behaviour and a 10-line "Monday" log with the fingerprint of that source. Swap scenarios with a peer who constructed a different one. Triaging a peer's scenario blind is closer to the real exercise than triaging your own.
- You have the dashboard spec from **[Exercise 03](exercise-03-define-the-ai-product-metric-dashboard.md)** — the metrics you specified there are what you will be reading.

## Steps

1. **Read the signal in one pass.** Before diagnosing, write down three things, in one sentence each: (a) which metrics on the dashboard moved, (b) when they moved (day/hour, not "over the weekend"), and (c) which did not move. The three negative signals — "DAU is flat, cost-per-task is flat, latency is unchanged" — are as diagnostic as the positive ones.
2. **Match the fingerprint to one of the four sources.** For each source, the signature is roughly:
   - **Frontier model upgrade.** Model ID changed (if you were on a floating alias) or provider announced a new version. Quality score may be up, down, or sideways; latency may shift; refusal rate often shifts; output length distribution often shifts. The giveaway: date correlates with a public announcement.
   - **Hosted model silent update.** No announcement. Subtle shift in output distribution — length, refusal rate, formatting conventions, tool-call frequency — that cannot be explained by a prompt or index change on your side. The giveaway: no release markers on your overlay, no provider changelog entry, but the distribution moved on a specific date.
   - **Provider API change.** Integration-level signal — error rate up, specific endpoints returning different shapes, default parameter changes (max_tokens, temperature). The giveaway: it often reads as an engineering issue first; evals degrade *because* API behaviour changed, not because the model did.
   - **RAG index drift.** Model-level metrics look fine. Faithfulness drops. Cited passages are different from Friday's. The giveaway: no model change, no API change, but the retrieval results are not the same as last week.
3. **Write the differential.** Even when one source looks obvious, the remaining three should each have a one-sentence "ruled out because..." or "cannot yet rule out — would need to check..." attached. This is the triage habit that keeps you honest; an obvious answer is an obvious answer right up until it isn't.
4. **Run the matching runbook.** Open [Chapter 6](../06-silent-model-regressions.md)'s section for the source you identified. Write the first three moves you would make in the next 60 minutes, in the order you would make them, with specifics. "Pin the model version" is not a move; "change the production call from `claude-opus-latest` to `claude-opus-4-6` in the config file, open a PR, confirm the pre-change evals still pass, roll" is a move.
5. **Write the escalation.** One paragraph (under 150 words) to the AI feature's broader stakeholders — engineering lead, feature owner, and whoever runs the AI-review meeting. Title it, name the metric that moved, state the diagnosis, name the action, name the next check-in time. This is the standing communication artefact of a drift incident; practise writing it in the format you would actually send.
6. **Write the post-incident learning.** Half a page. Three questions:
   - *What specifically was in (or missing from) my dashboard that let me — or would have let me — catch this on Monday morning instead of Monday afternoon?*
   - *What upstream signal (changelog, data refresh notice, index-refresh alert) would have surfaced this earlier, and is my team subscribed to it?*
   - *If this regression had landed on a customer-visible surface instead of a monitored one, what is the blast radius, and what gate would have reduced it?*

## Starter guidance

- **Resist the obvious diagnosis.** The fingerprints are similar enough that the first guess is often wrong — a quality drop with no release marker reads as "silent model update" until you check the retrieval index and discover the data team refreshed it on Friday. Discipline is the triage order, not the first guess.
- **Negative signals are evidence too.** "Latency is flat" rules out several scenarios. Write them down with the positives.
- **Pay attention to the *rate of change*.** A step-function change (Friday 5pm → Monday 9am, sharp discontinuity) is a release-shaped event. A slow drift (Friday-Monday, continuous slope) is more consistent with an index that is being updated continuously or with a model that was gradually rolled out across a provider's fleet.
- **The runbook is the drill.** Skipping the runbook and writing "we would roll back" is the 3-am mistake. The exercise is to write out, specifically, the sequence — because the 3-am version of you will not remember the ordering.
- **Timebox step 1 to 10 minutes.** The reading-the-signal step is where PMs under-practise. Giving it a short, bounded chunk is how the triage reflex gets built — in the real version you will have 10 minutes before the first update message is expected.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Signal reading.** Step 1 produced three sentences, in the required shape: which metrics moved, when, and which did not. The timing is a specific window, not "over the weekend."
- **Diagnosis plus differential.** One of the four sources is named as the primary diagnosis, with evidence. The other three each have a one-sentence "ruled out because..." or "cannot yet rule out — would need to check..." attached. "I think it's X" without a differential is not a complete diagnosis.
- **First-three-moves runbook.** Three specific, sequenced, in-the-next-60-minutes actions, written at a level someone else could execute from. "Check the dashboard" is not an action; "pull the Friday 2pm and Monday 9am sample slices and compare refusal rate" is.
- **Escalation paragraph.** Under 150 words, titled, with a named next check-in time.
- **Post-incident learning.** Half a page answering the three questions, each with a specific answer. "I would add more alerts" is not a specific answer; "the escalation-rate alert was set to fire only on absolute threshold, not week-over-week delta, which is why a 40% drop was invisible" is.

## Stretch goals

- **Run the scenario a second time with a different regression source.** The reflex you are installing is distinguishing the four. Running one scenario is the start; running three is the installation.
- **Swap triage notes with a peer.** Peer blind-triages your scenario; you blind-triage theirs. Compare diagnoses, differentials, and first three moves. The disagreements are the dashboard-ambiguity and runbook-ambiguity you cannot see by yourself.
- **Write the "after the dust settles" change list.** Five bullets. Each one is a specific change to the dashboard spec from [Exercise 03](exercise-03-define-the-ai-product-metric-dashboard.md), to the eval set from [Exercise 01](exercise-01-write-the-eval-before-the-spec-for-one-feature.md), or to the human-review schedule from [Exercise 02](exercise-02-audit-an-llm-as-judge-rubric-for-bias.md) that would have caught this regression earlier. This is the actual learning deliverable for a real incident; the exercise is to practise writing it when nothing is on fire.

## Keep it

Save the triage note. Pair it with the dashboard spec from Exercise 03 and the eval brief from Exercise 01. These three artefacts are the full commissioning package you would hand to an `ai-eval-engineer` ([Chapter 7](../07-what-you-commission-vs-what-the-engineer-builds.md)) if you were ramping a new feature today. The post-incident learning from step 6 is also the artefact the retro meeting is usually missing — treat the habit of producing it as a standing commitment, not a special-incident deliverable.
