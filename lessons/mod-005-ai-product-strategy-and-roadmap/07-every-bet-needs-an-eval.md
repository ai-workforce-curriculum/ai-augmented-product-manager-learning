# Every Bet Needs an Eval — And What Mod-005 Does Not Cover

> **Chapter 7 of 7 · Module 05: AI Product Strategy and Roadmap**

A strategy bullet without a named eval is a wish. This chapter states the rule, names the seven common mistakes that keep roadmaps full of wishes, and closes the module with its explicit hand-offs — what is deferred up to L45/L70 and what is picked up by the rest of the track.

## The rule

> *If you cannot name the number the bet is trying to move, the baseline today, the threshold at which "worked" is true, and the number at which "stop" is true — the bet is not on the roadmap. It is a wish.*

The eval is what makes the bullet falsifiable. Without falsifiability, the strategy document is marketing. Everything else in this module — the AI-first lens, the continuum, the sequencing, the build-vs-buy call, the industry watch — produces outputs that are only as honest as the eval attached.

The rule is boring on purpose. Boring rules survive planning cycles; clever rules do not.

## What an eval contract looks like at strategy-doc scope

[Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) is the engineering craft of evals: offline cases, adversarial cases, LLM-as-judge selection, dashboards, silent-regression detection. That is the pipeline. The strategy-doc eval contract is five fields; it is lighter than the pipeline but non-negotiable.

```
Metric:         The number the bet moves. One number, not a dashboard.
Baseline:       Today's value. Not "unknown." Measure it first if necessary.
Threshold:      The value at which this bet "worked."
Kill:           The value (or condition) at which the team stops.
Cadence:        How often the number is re-measured.
```

Notes on the fields.

- **Metric.** One. If you have three, you have none — at decision time the team will choose whichever one supports the choice already made. If the bet requires multiple metrics, pick the headline metric and relegate the others to secondary.
- **Baseline.** Measure it. "We don't know what the baseline is" means the eval starts with a measurement bet before the product bet. That's fine, but acknowledge the sequence.
- **Threshold.** Not "better than today." A specific value. The threshold is where you'd shake hands on "this worked."
- **Kill.** A different number than the threshold. The kill is where the bet is honest: if the metric is below the kill at the checkpoint date, the team stops and reassesses — not "keeps pushing because we're close."
- **Cadence.** Weekly or monthly for in-flight bets; quarterly for stable ones. A cadence that is never-again is a check, not a contract.

## Seven common mistakes

### 1. Vibes-based success criteria

"Users love it." "Customers are excited." "Qualitative feedback is positive." These are feelings, not evals. They pass surface review because the eng lead is sceptical and the PM says "but have you seen the reactions."

**Fix.** The success criterion must survive the question *"what number, measured how, between what dates."*

### 2. Vanity metrics for AI features

"N% of users clicked the AI button." "Sessions with AI feature used is up 3x." Click-through does not tell you whether the feature produced value; it tells you the button is visible. Early-usage numbers are especially misleading because novelty drives engagement that decays within weeks.

**Fix.** Tie the metric to a *task outcome*, not an interaction. "Tickets resolved without agent escalation" beats "users who clicked the suggest-reply button."

### 3. Benchmarks as targets

"We will beat the current top score on benchmark X." Benchmarks are research goals and research goals are not product bets. Users do not experience benchmarks; they experience your feature on their tasks. A model that leads on a public benchmark can underperform on your retrieval-augmented support-draft task.

**Fix.** Benchmark performance can be an *input* to a build-vs-buy call (chapter 5), but the roadmap bet's eval has to be on *your* task with *your* eval set.

### 4. The post-launch eval

The team ships, celebrates, and then — asked for the eval — builds one that confirms the launch was successful. This is ratification, not evaluation. The eval must exist *before* the bet is work, not after.

**Fix.** Write the eval contract into the roadmap entry when the bet is proposed. The engineering team should be able to point at it during kickoff, not after demo.

### 5. The one-shot eval

An eval that runs once and never again is a check. It catches launch-day quality but not the regression that happens six weeks later when the vendor updates the backing model and the eval drift is invisible. The bet decays silently.

**Fix.** Every contract has a cadence. "Weekly against the held-out set in CI" or "monthly manual review of 50 cases" is fine; "once at launch" is not.

### 6. The eval that cannot fail

The threshold is set so low the model trivially passes. "We will summarise the ticket into English text" — of course it will. The eval exists but it does not discriminate.

**Fix.** The threshold should be set such that today's model would *not* pass. If the model trivially passes, the bet is not stretching the capability and probably does not belong on the strategic roadmap.

### 7. Confusing SLO with product eval

"Latency < 500ms" and "99.9% availability" are service-level objectives. They are necessary. They are not the product eval for an AI bet. A bet that hits the SLO but produces useless output is a bet that failed.

**Fix.** Keep SLOs in the engineering plan. Product evals belong to the PM, measure whether the user got value, and are the content of the strategy-doc contract.

## Attaching an eval to a bullet — one paragraph

A worked phrasing. Compare the two.

**Before (wish).**

> We will ship an AI assistant for release notes in Q3.

**After (bet).**

> We will ship an AI release-notes draft assistant for the engineering team in Q3. **Metric:** median time from "ready to ship" to published release notes. **Baseline:** 8 hours (measured over the last two quarters). **Threshold:** under 1 hour. **Kill:** above 4 hours at the end of Q3 OR fewer than 60% of drafts published with fewer than 30% edits from the original. **Cadence:** weekly, tracked in the Q3 roadmap dashboard.

The second one is a contract. The first one is a line item.

A roadmap full of the first shape is marketing. A roadmap of the second shape is a plan whose outcomes you can grade honestly at the end of the quarter.

## Common mistakes beyond evals

Five patterns that keep showing up at the roadmap level even when the evals are in place.

### Treating "AI" as a slogan, not a sequencing decision

"We are investing in AI" is not a strategy. It is a press release. The strategy is which workflows move tier, in what order, with what budget — see chapters 3 and 4. If the one-sentence strategy is a slogan, the roadmap will drift in the slogan's direction, which is usually theatre.

### Updating the roadmap on every frontier release

Chapter 6's watch loop is the fix. A quarter where you did not update the roadmap because the frontier shift did not move anything on it is a healthy outcome, not a missed one.

### Delegating the eval contract to engineering

"They'll figure out what to measure." Engineering can design the measurement; they cannot own the *contract*. If the metric, threshold, and kill are not the PM's writing, the eval will quietly become an SLO (mistake 7) because that is what engineers measure by default.

### Shipping the tier-3 bet before the tier-1 and tier-2 scaffolding

Named as an anti-pattern in chapter 4. Shows up again here because PMs sometimes re-sequence under quarterly pressure to "show the AI story." The tier-3 bet without scaffolding is the one that produces the public incident or the silent miss. Keep the sequence.

### Not writing down what the roadmap deliberately *excludes*

The exclusion section is as informative as the inclusion section. "We will not do X because Y" tells the reader what trade-offs the strategy is making. A roadmap without an exclusion section implies a strategy with no trade-offs, which is suspicious at best.

## What Mod-005 Does Not Cover

This module is deliberately narrow. Seven adjacent crafts are **explicitly out of scope**; here is where each one picks up.

### 1. How to engineer the eval pipeline

Offline held-out cases, adversarial cases, LLM-as-judge selection and its known biases (self-preference, length, drift), dashboards, silent-regression detection across model versions — the whole engineering stack of evals.

→ **[Mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md).**

This module names the eval contract; mod-002 is how the contract is engineered.

### 2. How to design the agent you just named

Autonomy knobs, HITL granularity, escalation triggers, audit trails, tool-permission scopes. A tier-3 bet in this module's roadmap becomes a design artefact in mod-006.

→ **[Mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md).**

The strategy names the bet; the design is where it becomes a product.

### 3. The LLM-technical reading required for industry watch

Model cards, benchmarks, context-window implications, tool-use mechanics, latency trade-offs — the material the quarterly brief from chapter 6 is built on.

→ **[Mod-007: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md).**

### 4. Product-scope responsible AI

Fairness testing, transparency and disclosure norms, bias audits at the product surface, NIST AI RMF product-scope reads, EU AI Act product obligations, sector-specific compliance.

→ **[Mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).**

### 5. How to partner with engineering / research on delivery

Collaboration patterns with the applied-AI engineers, research scientists, and ML-ops partners who will build the bets this module names.

→ **[Mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md).**

### 6. Multi-year, org-wide AI transformation

The strategy for how the *company* changes to become AI-native: hiring, workflow redesign across teams, culture, enablement, training programmes.

→ **Deferred up to `ai-enablement-lead` (L45).**

This role contributes the product-surface read into their plan; it does not author the plan.

### 7. Enterprise AI strategy

Portfolio-wide direction across all products, multi-year, board-facing, investment-committee-shaped.

→ **Deferred up to `chief-ai-officer` (L70).**

This role feeds signal up; it does not set direction at that altitude.

### Also deferred

- **Weekly task-level delegation** — the triage this module's roadmap governs happens at the week level. → [Mod-001](../mod-001-the-delegation-decision/README.md).
- **Briefing craft** for the features the roadmap names. → [Mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md).
- **Prototyping fluency** that lets the PM test bets before writing the brief. → [Mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md).
- **Discovery and research synthesis** that feeds candidate bets into the roadmap. → [Mod-008](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md).
- **Career positioning** as an AI PM. → [Mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md).

## Before you move on

Four exercises are attached to this module. The recommended order:

1. **[Exercise 01](exercises/exercise-01-map-one-user-workflow-on-the-copilot-to-agent-continuum.md)** — Map one user workflow onto the continuum. Three hours. This is the one to do first; it grounds every other decision in a real workflow.
2. **[Exercise 02](exercises/exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md)** — Sequence three bets with eval contracts. Three hours. Uses the output of exercise 01.
3. **[Exercise 03](exercises/exercise-03-build-vs-buy-decision-for-one-ai-capability.md)** — Build-vs-buy on one capability. Two hours. Usually a capability from exercise 02's bets.
4. **[Exercise 04](exercises/exercise-04-write-the-industry-watch-brief-your-team-can-act-on.md)** — Write a one-page quarterly brief. Two hours. Tie the action items to a bet from exercise 02.

If you do only one, do exercise 02. The eval-contract discipline is the most load-bearing habit this module installs.

## Summary

- A strategy bullet without an eval is a wish. The eval contract has five fields: **metric, baseline, threshold, kill, cadence.**
- Seven eval-attached mistakes: vibes, vanity metrics, benchmarks as targets, post-launch ratification, one-shot evals, can't-fail thresholds, and SLO-as-eval confusion.
- Five roadmap-level mistakes beyond evals: slogan strategy, over-reactive watch loop, delegated eval ownership, tier-3 without scaffolding, and no explicit exclusions.
- This module stops at the single product surface and the 12-18 month horizon. Multi-year org-wide transformation is `ai-enablement-lead` (L45); enterprise AI strategy is `chief-ai-officer` (L70).
- Seven adjacent crafts are out of scope and have explicit hand-offs — mod-002, mod-006, mod-007, mod-009, mod-010, and up to L45/L70.

Return to the [Module 05 index](README.md).
