# Sprint Planning and Delivery Coordination in an AI Pod

> **Chapter 4 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

A generic PM already runs sprint planning, standups, and delivery coordination. This chapter is only about what is different when the pod is building AI — the three estimate variables generic playbooks don't see, the shape of a healthy AI-pod standup, and the two coordination moves that carry the most weight.

If you have never run a sprint, read Marty Cagan and come back. This chapter assumes the mechanics and only teaches the AI-specific deltas.

## What is actually different

A generic feature sprint has three sources of estimate error: scope, dependencies, and unexpected complexity. An AI-feature sprint has those *and* three more:

1. **Eval-threshold risk.** The model may not cross the target eval score this sprint. This is not a dependency and not scope creep — it is a probabilistic outcome you can plan around but not plan away.
2. **Data-availability risk.** The training, retrieval, or evaluation data the sprint depends on may not exist in the shape required, and discovering this is a sprint-shaped effort of its own.
3. **Upstream-model risk.** A frontier-model release, provider pricing shift, or capability change during the sprint can invalidate the design (or make it cheaper, or shift the eval numbers overnight). The ground under the feature moves, and not always at your tempo.

Generic sprint planning silently assumes all three variables are zero. Treating them as zero is the single most common reason AI-pod sprints slip while everyone on the pod reports "green" status on their tickets.

## The three variables in sprint planning

### Eval-threshold risk

**What to plan.** For every work item whose completion depends on a model behaving in a specific way, name the eval, the target, and the current reading. If the current reading is 80% and the target is 90%, the item is not "in progress" — it is a *bet* on the training or retrieval or prompting change the engineer is about to make. Treat the bet differently from a feature ticket.

**How to pace it.** Two handles:

- **Timebox the attempt.** "Two engineers, one sprint, aiming for a 7-point lift on the eval. If we don't cross 87% by end of sprint, we have a decision to make." The decision is not "do another sprint" — the decision is one of the options from [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md#the-four-moves): launch on a smaller slice, add HITL, re-scope, or buy another sprint with a different approach.
- **Have the fallback ready.** If the lift doesn't land, you need a shape for the launch that doesn't require it. Name this *before* the sprint, not at the end.

**What not to do.** Report the sprint as "slipping" when the lift doesn't land. The lift was uncertain on day one; the honest report at the retro is "we bet on a 7-point lift, we got 3, here's the call." A sprint-slip framing teaches the pod to over-commit on next sprint's eval target; a bet-outcome framing teaches calibration.

### Data-availability risk

**What to plan.** Before any sprint whose deliverable depends on data (training examples, retrieval corpus, eval set, labelled slices), spend 30 minutes with the data scientist or data engineer on the pod asking: *does the data exist, in the shape needed, with the permissions we have, labelled at the quality we need?* Four yeses or the pre-work becomes the sprint.

**How to pace it.** If any answer is uncertain, insert a **data audit sprint-item** before the model work. One engineer, one week, output is a go/no-go on the data shape with a scoped gap list. This is a cheap item compared to the one it de-risks.

**What not to do.** Assume data availability from prior features. AI features reach into slices other features never touched: the regulated vertical, the low-volume language, the outlier customer segment. Each new slice is a new data audit.

### Upstream-model risk

**What to plan.** Know which frontier-model releases are imminent and which of your in-flight work is sensitive to them. Not all work is sensitive — most product-layer code is largely model-agnostic. The sensitive parts are evals written against a specific version, prompts tuned to a specific version's quirks, agentic flows calibrated to a specific version's tool-use reliability.

**How to pace it.** Two moves:

- **Pin the model identity in the spec.** Every AI-feature spec names which model version it is written against (see [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md)).
- **Log the frontier release calendar.** If a release lands mid-sprint, you want to decide deliberately whether to adopt it in-sprint, defer it to the next sprint, or run both models in parallel. The 90-day upgrade walk in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md) is the formal version of this.

**What not to do.** Switch model versions mid-sprint without a rerun of the eval, because the regression surface is invisible until production. The pod will burn trust fast on a silent regression a user catches first.

## The AI-pod standup

Generic standups ask three questions: what did you do yesterday, what are you doing today, what is blocking you. An AI-pod standup adds four more because the work has slots the generic questions don't cover.

### The seven-question AI standup

1. **What did you do yesterday.** (Generic.)
2. **What are you doing today.** (Generic.)
3. **What is blocking you.** (Generic.)
4. **Where did the eval move since we last met?** Who ran what, on what set, what number did it land at. Even "no change" is an answer; "I haven't rerun it" is a flag.
5. **Did any data assumption change?** A new slice, a relabel, a permission question, a drift in the production distribution.
6. **Did any upstream provider change?** A frontier release, a pricing shift, a deprecated endpoint, a new rate limit.
7. **Are any agent or tool behaviours drifting from the autonomy-tier call we made at design?** The in-flight version of this question is [Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md).

Those four extra questions are cheap — most days, three of them are "no change." The one morning a week one of them is "yes, actually" is the morning the standup earned its keep.

### Shape of a good AI standup

- **Fifteen minutes, flat.** Longer than that and the engineers tune out and the useful signal gets drowned.
- **Dashboard on the screen.** If the eval dashboard is not up during standup, the answer to question 4 is a vibe rather than a number. Make the dashboard the single source of truth.
- **The PM asks 4–7; the engineers answer 1–3.** The AI-specific questions are the ones most likely to surface the cross-functional question that needs a PM call. The pod's engineers, left alone, will usually optimise for their own local progress and miss them.
- **The retro, not the standup, is where sprint-shape decisions get made.** The standup surfaces signals; the retro adjudicates. Do not derail the standup into redesign.

## The two coordination moves that carry the most weight

### Move 1: pair evals with features

Every feature ticket has a paired eval ticket. The eval ticket cannot land after the feature ticket; it must land *before* or *with* it. This is the team-scale version of the "eval before spec" rule from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md), applied at the individual-ticket level.

If your tracking tool (Linear, Jira, Shortcut, whatever) does not make this pairing visible, make it visible. A column for "eval exists," or a tag, or a rule that the feature cannot move to review without a linked eval ticket in the same state. Pick a mechanism and defend it in retro when the pod tries to drop it under deadline pressure.

The anti-pattern this prevents: the sprint ships five feature tickets, no evals get written, the sprint reads green, and two weeks later a customer catches a regression nobody's eval would have caught. "No eval" is itself a regression; it is not evidence of nothing being wrong.

### Move 2: keep the model identity and fallback visible on the board

Two columns in your tracking tool (or one shared doc pinned at the top of the board):

- **Current production model version(s), per feature.** Updated whenever you cut over.
- **Current fallback behaviour, per feature.** Updated whenever you change it.

Why on the board, not in a doc buried three clicks away? Because when a frontier release lands, when a customer calls in, when a governance partner asks for an inventory, the question "what are we running and what does it fall back to" needs an answer in ten seconds. The AI-Governance analyst upstairs ([mod-009](../mod-009-responsible-ai-at-product-scope/README.md)) will thank you; your on-call engineer definitely will.

## When the sprint delivers less than planned

A healthy retro on an AI-pod sprint distinguishes four kinds of miss:

1. **Scope miss.** The engineers underestimated the work. Standard generic PM response — adjust estimates, tighten scope.
2. **Eval-threshold miss.** The model didn't cross the target. Not a scope miss; it was a bet. Did we pick the right bet? Do we have the fallback ready?
3. **Data-availability miss.** A data assumption didn't hold. Was there an audit? Did we skip it? Is the fallback a smaller slice?
4. **Upstream-model miss.** A frontier release changed the picture mid-sprint. Did we adopt it, defer it, or run parallel? Was the decision deliberate?

Collapsing all four into "the sprint slipped" throws away the information that would make next sprint better. The retro is where you keep the four buckets distinct.

## When the pod wants to skip the AI-specific questions

Expect it. Someone will say in week three: "the eval question is slowing us down, we already know the eval moves, can we drop it from standup?" The right move:

- Drop it from standup *once you have a dashboard everyone reads daily without being asked.* The question's job is to install the habit; once the habit exists in another form, retire the question.
- Do not drop it *because the answer has been "no change" three days in a row.* "No change" for three days is a signal; "no change" for three weeks is a reason to ask whether anyone is looking.

## Summary

- An AI-pod sprint carries three estimate variables a generic sprint does not see: eval-threshold risk, data-availability risk, and upstream-model risk. Plan for each one; don't let them hide inside "normal" scope error.
- The standup gets four extra questions: eval movement, data assumption change, upstream provider change, agent behaviour drift. Keep it 15 minutes.
- Two coordination moves carry the most weight: pair every feature with an eval ticket, and keep model identity + fallback visible on the board.
- Retros that distinguish scope misses from eval, data, and upstream misses teach the pod to calibrate.

Next: [Chapter 5 — The Deterministic-vs-Agentic Conversation In-Flight](05-the-deterministic-vs-agentic-conversation-in-flight.md).
