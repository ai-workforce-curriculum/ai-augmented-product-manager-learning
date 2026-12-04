# Exercise 02: Sequence Three AI Bets with Eval Success Criteria

**Module:** [Module 05: AI Product Strategy and Roadmap](../README.md) · **Time:** 3 hours · **Output:** three filled bet templates, a 12-18 month sequencing diagram, and a one-paragraph narrative

## Problem statement

The bet template in [Chapter 4](../04-sequencing-bets-across-the-continuum.md#the-bet-template) and the eval contract in [Chapter 7](../07-every-bet-needs-an-eval.md) are only useful once you have put three concrete bets through them for the same product surface. Reading the chapters tells you the fields; filling them in is where you discover which of your roadmap ideas are wishes.

You are not trying to design the perfect roadmap. You are trying to produce three artefacts:

- Three filled bet templates — one tier 1, one tier 2, one tier 3 — for the **same** surface.
- A sequencing diagram over 12-18 months showing when each bet ships and which bets depend on which.
- A one-paragraph narrative: what the user can do next year that they cannot do today, because of the three bets together.

The eval contracts are non-negotiable. A template with "TBD" in the threshold field is a wish, not a bet (chapter 7).

## Prerequisites

- You have read [Chapter 4 — Sequencing Bets Across the Continuum](../04-sequencing-bets-across-the-continuum.md), especially the three-axis pricing (dev/infra/risk) and the bet template.
- You have read [Chapter 7 — Every Bet Needs an Eval](../07-every-bet-needs-an-eval.md), especially the five-field eval contract (metric, baseline, threshold, kill, cadence).
- You have ideally completed [Exercise 01](exercise-01-map-one-user-workflow-on-the-copilot-to-agent-continuum.md). The ranked step moves from exercise 01 are the natural source of the three bets here.
- You have skimmed [Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) enough to know what a held-out eval set, a human-reviewer panel, and an LLM-as-judge are. You will *reference* each eval shape; you will not *engineer* it.

## Steps

1. **Pick the surface.** One product surface. The same one you mapped in exercise 01, or a different one if you deliberately want the independent practice. The three bets must be for the same surface — if they are for three different products, you have written three different roadmaps and the sequencing exercise does not happen.
2. **Pick one candidate bet per tier.** One tier-1 (copilot/assisted), one tier-2 (workflow redesign), one tier-3 (autonomous). If the natural sources are exercise 01's ranked moves, use them. If your mapping had no tier-3 candidate, pick the workflow where a tier-3 slice would be defensible and attach it here as the "longest-term bet."
3. **Fill in the bet template for each.** All nine fields from [Chapter 4](../04-sequencing-bets-across-the-continuum.md#the-bet-template):
   - Bet name
   - Tier
   - Workflow and step
   - User outcome (write the "user can now ___" sentence — chapter 2, test 2)
   - Success criterion (the five-field eval contract from chapter 7: metric, baseline, threshold, kill, cadence)
   - Dev-cost (S/M/L)
   - Infra-cost (S/M/L), with a one-line per-run cost estimate at projected volume
   - Risk-cost (S/M/L)
   - Dependencies (which lower-tier bets or data must land first)
   - Kill criterion (yes, this is a repeat of the eval-contract kill — keep it explicit for the sequencing diagram)
   - Opportunity cost (one sentence: what we are *not* doing by taking this slot)
4. **Sequence the three bets on a 12-18 month timeline.** A simple quarter-by-quarter chart is enough. Mark which bets must land first for the next to be feasible. The tier-3 bet should almost always come after the tier-1 and tier-2 bets — if it does not, write the explicit reason the surface does not need the scaffolding.
5. **Run the unit-economics check on the tier-2 and tier-3 bets.** For each, write the per-run inference cost estimate and the per-run revenue or cost-of-serving it replaces. If the ratio is wrong, iterate the bet (cheaper path, tighter prompt, routing layer, smaller tier) until the economics work — or acknowledge that the bet does not work at the assumed volume and adjust.
6. **Write the opportunity-cost sentence for each bet honestly.** "By committing a quarter to this bet, we are not shipping [the next-best alternative]." This is the field most often left blank; fill it in, and notice whether your ranking is still correct afterwards.
7. **Write the one-paragraph narrative.** Three to five sentences. The user can do something next year they cannot do today, *because of the three bets together*. The narrative is the test of whether the three bets are strategically coherent or just three features that happened to be colocated on the roadmap.

## Starter guidance

- **One-metric discipline.** Each eval contract has *one* metric, not three. Chapter 7 is explicit about this. If you cannot pick the headline metric, your bet does not have a clear user outcome yet.
- **Baseline before threshold.** Measure (or estimate honestly) the baseline today before writing a threshold. "Better than baseline" is a wish; "from 8 hours to 1 hour" is a bet.
- **Threshold ≠ Kill.** These are different numbers. The threshold is "worked"; the kill is "stop." A bet can be running, not yet passing, without hitting the kill. If the two numbers are the same, the bet has no room to be in flight.
- **Cost bands are rough on purpose.** S/M/L is enough at this stage. Resist the urge to produce fake-precise numbers; the exercise is about shape and trade-offs.
- **The tier-3 bet can be ambitious.** It can also look naive at first draft. That is fine — the point of the dependency structure in step 4 is to make the tier-3 bet *land-able* by scheduling the tier-1 and tier-2 scaffolding before it.
- **Kill criteria that are honest.** If the honest kill criterion would embarrass you in a review ("we would stop if the metric stays within 10% of baseline for the first two months"), that is still the honest kill criterion. The embarrassment is the bet's cost of being on the roadmap, not a signal to soften the criterion.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **All three bets are for the same surface.** If the tier-1 bet is for product A, the tier-2 is for product B, and the tier-3 is for product C, the exercise did not happen.
- **One tier-1, one tier-2, one tier-3.** No substitutions.
- **Each bet has a non-empty eval contract with all five fields.** "Users love it" fails the acceptance check. Each metric must be measurable; each baseline must be a specific number or a labelled estimate; each threshold and kill must be specific; each cadence must be named.
- **Each bet has a dev-cost, infra-cost, and risk-cost band.** Infra-cost must include a per-run cost estimate at projected volume (even if order-of-magnitude), and the tier-2 and tier-3 bets must have passed the unit-economics check.
- **Dependency structure is explicit.** The tier-2 bet references at least one dependency that must land first (data, infra, telemetry, or an earlier bet). The tier-3 bet references the tier-1 and tier-2 bets as scaffolding — unless you have explicitly justified why the surface does not need them.
- **Opportunity-cost sentence on every bet.** Non-blank. Specific about what is *not* being funded.
- **Narrative paragraph names a user-visible capability a year out.** "The user can now [verb] [object] without [friction]" — same shape as [Chapter 2](../02-ai-first-vs-ai-theatre.md), test 2.
- **Eval shape points to a measurement path.** Telemetry? Offline eval set? Human-reviewer panel? LLM-as-judge? Not just a number — a way the team will actually measure the number.

## Stretch goals

- **Add a fourth "shadow bet" you rejected.** Write it up with the template, including the two or three reasons you rejected it. Shadow bets make the strategy more honest, because they expose the trade-offs you made.
- **Draw the budget shape.** Across four or six quarters, estimate the dev weeks and the infra cost run-rate for the three bets. Where do they stack? Does the total exceed what the team can actually fund?
- **Stress-test with a skeptical engineer.** Share the three bets with an engineer who has not been in the discussion. Log the two push-backs you found hardest to answer. Update the templates with the fixes.
- **Attach a build-vs-buy call** for the capability each bet depends on (preview of [Exercise 03](exercise-03-build-vs-buy-decision-for-one-ai-capability.md)). Even a one-line answer ("A — frontier API, because axes 1 and 4 both point there") makes the bet more real.

## Keep it

The three filled templates and the sequencing diagram are the base artefact you will carry into the planning conversation this quarter. They are also the input to [Exercise 03](exercise-03-build-vs-buy-decision-for-one-ai-capability.md) (which picks one capability from these bets to run through the build-vs-buy rubric) and [Exercise 04](exercise-04-write-the-industry-watch-brief-your-team-can-act-on.md) (whose action items should point at these bets by name).

Revisit the eval contracts at the end of the quarter. For each bet, ask: did the baseline hold? Did the threshold turn out to be set at the right level, or too easy or too hard? Where it was off, what were you optimistic or pessimistic about? That retrospective is where your eval-writing calibration actually gets tuned — the kind of judgment the chapters can describe but only reps can install.
