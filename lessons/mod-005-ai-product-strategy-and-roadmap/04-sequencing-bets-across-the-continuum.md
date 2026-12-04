# Sequencing Bets Across the Continuum

> **Chapter 4 of 7 · Module 05: AI Product Strategy and Roadmap**

The continuum in [Chapter 3](03-the-copilot-to-agent-continuum.md) tells you which tier each step belongs at. This chapter turns the tier assignments into a time-shaped roadmap — what lands when, what has to land first, and what each bet actually costs.

## Motivation

A tier-3 agent announced for Q4 that has no tier-1 or tier-2 bets underneath will not land. A tier-1 roadmap that never escalates is theatre by accumulation (see [Chapter 2](02-ai-first-vs-ai-theatre.md)). Both extremes are common; both come from treating the continuum as a destination instead of a sequence.

The Wisdom hire bar for this role ([Chapter 1](01-why-strategy-sits-above-the-week.md)) names the balance explicitly: *short-term wins with human-assisted tools and long-term bets on autonomous agents*. This chapter is the tool for drawing that balance deliberately.

## The time-shaped roadmap

Twelve to eighteen months, three bands of bets:

- **Short-term (this quarter, next quarter).** Tier-1 copilot features. Low-infra, low-risk, measurable on standard product metrics. Ship them quickly; they build the telemetry and user trust the medium-term bets depend on.
- **Medium-term (two to four quarters out).** Tier-2 workflow redesigns. The real strategic bets of this role. They take a quarter or two of design and eval work; they change the user's seat on the workflow; they unlock the kind of leverage the copilot tier cannot.
- **Long-term (four to eighteen months out).** Tier-3 autonomous bets. One or two per surface, maximum. They are patient-capital bets. They depend on the tier-1 and tier-2 bets to have shipped first — not for narrative reasons, but for infrastructural ones.

## A default portfolio shape

A rough starting point, not a rule:

| Band | Share of the roadmap | Typical count per quarter |
|---|---|---|
| Tier 1 (short-term) | ~60% | 3-5 bets |
| Tier 2 (medium-term) | ~30% | 1-2 bets |
| Tier 3 (long-term) | ~10% | 0-1 bet in flight |

The ratios bend with the surface. A mature AI surface — one with a working eval harness, a thick telemetry layer, and two years of production inference — can safely tilt further toward tier 2 and 3. A surface that is new to AI entirely should spend the first two quarters disproportionately on tier 1, not because it is more valuable but because the scaffolding is being built.

**Three signals the ratios are off.**

- The tier-3 share is above ~20% and none of the bets have shipped prototypes. The roadmap is a slogan; the counter-move is to swap one tier-3 bet for two tier-2 bets that generate the data and the eval harness the tier-3 bet actually needs.
- The tier-1 share is above ~80% and nothing moves tiers all year. The roadmap is theatre-adjacent; the counter-move is to pick the single workflow with the best Q1/Q2/Q3 scores from chapter 3 and commit to a tier-2 bet.
- There is no tier-3 bet at all in a surface where one is strategically obvious. This is often a sign the PM is avoiding a hard eval conversation. Name the bet, attach the eval, and start the scaffolding — even if ship date is eighteen months out.

## Three-axis pricing

Every bet carries three costs. If the roadmap lists only the first, it is a plan, not a budget.

### Dev-cost

Engineering weeks, PM time, design time, research/applied-AI time, data-labelling pipeline, eval harness build. This is the cost people are used to pricing.

For AI bets specifically, dev-cost is almost always *under*-estimated on three line items:

- **Eval harness.** Building an offline eval set (held-out cases, adversarial cases, LLM-as-judge if used) is a specific craft and takes real weeks ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)). PMs who have not shipped an AI bet before tend to budget zero for it.
- **Observability and replay.** Tier-2 and tier-3 bets fail in opaque ways. Logging the full call graph, saving the prompts, and enabling replay is infrastructure the first bet inherits an obligation to build.
- **Prompt and chain iteration.** The "it works in the demo; now let's ship it" gap. Shipping a reliable tier-2 chain usually takes 5-10x the prompting time of the demo.

### Infra-cost

Inference cost per run, retries on failed outputs, retrieval infrastructure, vector stores, cache layer, logging/replay storage, observability, the ongoing cost of running the eval harness itself.

The unit that matters is **per-run cost at projected volume**, not per-month platform cost. A bet whose per-run cost is below revenue-per-task works at scale. A bet whose per-run cost exceeds revenue-per-task does not work no matter how good the output is; the unit economics kill it before the eval does.

A short discipline: for every tier-2 or tier-3 bet, write the per-run inference cost (even as an order-of-magnitude estimate) against the per-run revenue or cost-of-serving. If the ratio is wrong, the bet needs either a cheaper model (chapter 5), a tighter prompt, a routing layer, or a different tier. Discover this in planning, not in the margin review.

### Risk-cost

Rough shape:

```
Risk-cost ≈ Reputational blast radius × P(failure at launch)
            + Ongoing vendor/model-shift risk over the bet's lifetime
```

Reputational blast radius is a function of tier and surface — a tier-3 agent sending unreviewed output to enterprise customers is maximal; a tier-1 copilot internal to the team is minimal. Vendor risk is the quiet one: a bet that depends on a specific capability of a specific provider will be relitigated whenever that provider raises prices, deprecates the model, or ships a behaviour change the eval catches.

A rough pricing table for the three tiers:

| Tier | Dev-cost | Infra-cost (per run) | Risk-cost |
|---|---|---|---|
| **1 — Copilot** | S-M (weeks per feature) | Low (one short call) | Low (human reviews each output) |
| **2 — Workflow redesign** | M-L (quarters) | Medium (chains, retrieval, replay) | Medium (checkpoint failure is visible; design absorbs it) |
| **3 — Autonomous agent** | L (quarters-to-year) | Medium-High (longer chains, tool calls, retries) | High (per-run human oversight is gone; incidents are public) |

Prices are shape, not numbers. The actual numbers come from the team's historical velocity, the chosen build-vs-buy bucket (chapter 5), and the surface's unit economics.

## The sequencing move

The move that makes tier-3 bets actually land is *scaffolding*. A tier-3 bet in Q6 usually needs:

- A tier-1 version of the same workflow in Q1-Q2 that generates the user interactions, the "good examples" dataset, and the trust signal.
- A tier-2 workflow redesign in Q3-Q4 that builds the eval harness, the retrieval infrastructure, the observability and replay, and the escalation policy.
- An agent-design pass (see [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)) that turns the tier-2 chain into a tier-3 autonomous surface with policy and audit.

Written as a dependency graph:

```
Q1-Q2:  [T1 copilot on workflow X]    ─┐
                                        ├──► [T3 autonomous slice of X]  (Q5-Q6)
Q3-Q4:  [T2 workflow redesign of X] ────┘
```

This is why a tier-3 line item that stands alone on the roadmap is a yellow flag. It is only a green light when the roadmap also shows the tier-1 and tier-2 bets that make it feasible, scheduled earlier, with their evals attached.

## Three anti-patterns in sequencing

### Anti-pattern 1 — The slogan roadmap

"Autonomous agents by Q4." No tier-1 or tier-2 bets underneath. No data pipeline named. No eval harness budgeted. The slide reads well; the engineering team looks pale; the tier-3 bet does not ship.

**Counter-move.** For every tier-3 bet, write the two scaffolding bets that precede it with dates. If you cannot, the tier-3 bet has not been thought through — move it right by two quarters and backfill the scaffold.

### Anti-pattern 2 — The all-copilot roadmap

Twelve quarters of tier-1 features. Nothing escalates. Every bet passes the "eval exists" test individually, but the surface looks the same a year from now as it does today.

**Counter-move.** Pick one workflow and commit to a tier-2 redesign. The hardest part of the counter-move is political — tier-2 bets look slower in the quarterly review because their value compounds. Stakeholders who keep score on features-shipped rather than workflows-moved will push back. Show the dependency graph instead of the feature count.

### Anti-pattern 3 — The ladder with no exits

Every bet escalates in scope; none has a verifiable off-ramp. A tier-3 bet is scheduled; a tier-2 bet is scheduled; a tier-1 bet is scheduled; no bet has a kill criterion. When the eval goes sideways mid-flight, there is no process for backing out; the ladder keeps climbing because nobody wrote the exit.

**Counter-move.** Every bet on the roadmap has an attached kill criterion — a number or a condition that would tell the team to stop and reassess. The template below has a slot for it; fill it in before the bet goes on the roadmap. (This is the strategy-scale analogue of [mod-001's](../mod-001-the-delegation-decision/README.md) verification budget: you budget the stop condition in advance, not after.)

## Unit economics sanity check

A tier-2 or tier-3 bet whose per-run inference cost exceeds the per-run revenue (or cost-of-serving replacement) at projected volume *is a bet that does not work*. The eval can be perfect and it still loses money.

A three-line check to run on every tier-2 and tier-3 bet before it goes on the roadmap:

1. **Per-run inference cost at projected volume.** Model, prompt length, retrieval, retries.
2. **Per-run revenue or cost-of-serving it replaces.** The number for a support deflection is the cost of a human-handled ticket. The number for a user-facing bet is ARPU-per-use or the marginal revenue the feature unlocks.
3. **Ratio.** If per-run inference ≥ per-run value, the bet needs a cheaper path (model swap, prompt tightening, routing to a smaller model for the easy cases) before it goes on the roadmap.

PMs who skip this check often discover the unit-economics problem after the eval has already passed — which is the worst possible moment, because the team has invested in a bet that will never ship profitably.

## The bet template

Every bet on the roadmap should fill in this template. Exercise 02 asks you to run three bets through it.

```
Bet name:                   <short, user-outcome-centric>
Tier:                       1 / 2 / 3
Workflow and step:          <which workflow, which step of it moves>
User outcome:               The user can now [verb] [object] without [friction].
Success criterion:
  - Baseline:               <today's number>
  - Threshold (worked):     <the number we need>
  - Eval shape:             <telemetry, offline set, human-reviewer panel, etc.>
Dev-cost (S/M/L):           <engineering weeks, PM time, eval build>
Infra-cost (S/M/L):         <per-run inference at projected volume>
Risk-cost (S/M/L):          <blast radius × P(fail at launch) + vendor shift>
Dependencies:               <lower-tier bets or data that must land first>
Kill criterion:              <the number or condition that tells us to stop>
Opportunity cost:           <what we are NOT doing by taking this slot>
```

Three practical notes on filling it in:

- **User outcome.** If you cannot write the "user can now ___" sentence (test 2 from [Chapter 2](02-ai-first-vs-ai-theatre.md)), the bet is not ready for the roadmap. Fix the user outcome before you fix anything else.
- **Success criterion vs. kill criterion.** These are not the same number. The success criterion is what "worked" looks like; the kill criterion is what "stop" looks like. A bet can be running — not yet passing — without hitting the kill criterion.
- **Opportunity cost.** The hardest field to fill in honestly. Filling it in anyway is where strategy stops being a list and becomes a budget.

## Scaffolding without theatre

The counter-argument to "scaffolding bets" is that they look like theatre (see [Chapter 2](02-ai-first-vs-ai-theatre.md)). A tier-1 copilot shipped to build the dataset for a tier-3 agent is still a tier-1 copilot; if that is the whole case, the five tests from chapter 2 still apply to it. Scaffolding is a legitimate second reason to ship a bet — not the only reason.

The discipline: if a bet is on the roadmap for *scaffolding* reasons, write the scaffolding reason down. "This tier-1 draft-assist ships in Q2 because we need the user-edit dataset by Q3 for the tier-2 workflow redesign in Q4-Q5." That sentence keeps the scaffolding move honest.

## Summary

- Short-term tier 1, medium-term tier 2, long-term tier 3. Rough default portfolio: ~60 / ~30 / ~10, bending with surface maturity.
- Every bet has three costs: **dev** (engineering, eval build, observability, prompt iteration), **infra** (per-run at projected volume), and **risk** (blast radius × failure rate + vendor shift).
- The sequencing move: tier-3 bets need tier-1 and tier-2 scaffolding bets in front of them, with explicit dependencies on the roadmap.
- Three anti-patterns to watch: slogan roadmap (no scaffold), all-copilot roadmap (no escalation), ladder-with-no-exits (no kill criterion).
- Unit economics run first. A bet whose per-run inference exceeds per-run value does not work no matter how good the eval is.
- The bet template has nine fields. Fill in all nine before the bet goes on the roadmap; "opportunity cost" is the one most often skipped and the most informative.

Next: [Chapter 5 — The Build-vs-Buy Call for AI Capabilities](05-build-vs-buy-for-ai-capabilities.md).
