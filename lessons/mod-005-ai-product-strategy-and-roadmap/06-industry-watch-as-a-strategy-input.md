# Industry Watch as a Strategy Input

> **Chapter 6 of 7 · Module 05: AI Product Strategy and Roadmap**

The frontier moves faster than most product roadmaps. A bet made on this year's models will be relitigated by next year's model release. The PM's job is not to chase every announcement; it is to maintain a watch loop disciplined enough to feed real signal into the roadmap at the right cadence.

## Motivation

Two failure shapes are common at this scope.

**No watch at all.** The roadmap was correct when it was written and is now out of date. A frontier release made a tier-2 bet suddenly feasible at tier-1 cost; a pricing shift broke the unit economics of a tier-3 bet; a provider deprecated the model the team is building against. None of these shocks are visible from inside a team that is not tracking the field — and the quarterly review is a late, embarrassing place to discover them.

**Watch as a hobby.** The PM reads every announcement, forwards every tweet, and starts every planning meeting with "did you see what dropped yesterday." No decision has ever been made as a result. The watch has become a time sink that signals attentiveness without informing the roadmap.

The useful middle is **a disciplined quarterly brief** read by the team, with action items tied to specific bets. This chapter is how to produce it.

## What to track

Five categories. Everything else is appendix or noise.

### 1. Frontier model releases

What the latest frontier models can do that last year's could not. Specifically:

- **Capability deltas** — tasks the new model handles reliably that the previous one did not. Agentic tool use, long-context reasoning, multimodal input, code-generation accuracy, instruction-following in non-English languages.
- **Reliability deltas** — the model is not notably "smarter" but refuses less, confabulates less, or recovers from errors better. This is often more valuable for a shipping product than a new capability.
- **Context-window expansions** — material changes in what fits in a single call. A 10x context expansion can collapse a tier-2 retrieval chain into a tier-1 direct prompt.

Primary source: the provider's model card and release notes. Secondary: independent benchmarks (with the caveat below).

### 2. Pricing and context-window shifts

Per-token prices (input and output), batch/cached prices, context-window expansions, free-tier changes, enterprise-tier changes. Pricing moves are often the biggest *strategic* signal — a 50% price drop changes the unit economics of every tier-2 and tier-3 bet in the portfolio.

Primary source: the provider's pricing page.

### 3. Benchmark shifts (with heavy skepticism)

Public benchmarks are game-able and do not always transfer to your task. A model that leads on a generic coding benchmark may not lead on your retrieval-augmented support-draft task. Treat benchmarks as a lead to investigate, not a conclusion.

Useful questions when a benchmark moves:

- Is the benchmark set published in full, or only the eval harness?
- Was the benchmark released before or after the model was trained? (Train-set contamination is common.)
- Does the benchmark test a capability shape close to your task?
- Have independent reproductions confirmed the numbers?

If you cannot answer those four, the benchmark is noise.

### 4. Provider deprecations and SLA changes

A deprecated model is a forced migration on your timeline. Provider SLA and data-handling changes alter the trust contract you depend on and can trigger a build-vs-buy re-evaluation (chapter 5).

Primary source: the provider's deprecation schedule, trust center, and SLA documentation.

### 5. Regulatory and policy signals

The EU AI Act obligations rolling out on a published schedule, state-level AI rules in the US, sector-specific guidance (healthcare, finance, defence), disclosure requirements, copyright/training-data case law. The *detail* of product-scope responsible AI lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md); the *tracking* belongs in the quarterly brief here because regulatory changes can force build-vs-buy moves and tier-downgrades on your timeline.

Primary source: regulator publications, bar-association bulletins, your legal team.

## What NOT to track

Not in the quarterly brief, and often not in the weekly skim either:

- **Every tweet about every new model.** Signal density is too low.
- **Indie benchmarks on social media.** Treat as lead-to-investigate, not evidence.
- **Vendor marketing before a shipped product.** "We will ship X" is not actionable until X has an API endpoint and a model card.
- **Hype-cycle framings.** AGI timelines, generic "productivity revolution" pieces. These change nothing about next quarter's roadmap.
- **Competitor PR about AI features.** Sometimes informative; usually not. Verify from product evidence, not press release.

The filter is strict on purpose. The brief is read; the appendix is not; the inbox is a distraction.

## Cadence

Three levels of effort, in order of increasing value.

- **Weekly, 30 minutes.** Skim the primary sources above. Add anything genuinely new to a running "watch log." Decide nothing. The purpose is to keep the raw material flowing.
- **Monthly, 1 hour.** Triage the watch log. Fold items into categories; drop the hype; note the two or three items worth revisiting before the quarterly brief.
- **Quarterly, 2-4 hours, team-facing brief.** This is the deliverable. One page. The team reads it; the roadmap changes on the basis of it.

A brief nobody reads is a brief that did not happen. If the team is not reading it, reduce the length, add action items, and link each so-what back to a bet by name.

## The brief template

One page. Four sections.

```
Quarter:              <YYYY-Q#>
Author:               <PM>
Audience:             <team: eng, design, applied-AI, PM leadership>

1. Changed since last quarter (3-5 bullets)
   - Factual delta. Citation to a primary source. Date.
   - e.g. "Provider X published model version Y on 2026-10-14; context window
     expanded from 128k to 1M tokens; per-input-token price unchanged."

2. So what for our roadmap (1-3 bullets)
   - Each bullet names a specific bet from our roadmap and the implied move.
   - e.g. "Bet 'Support ticket deflection at T2' assumed a two-stage
     retrieval chain for context length. The context-window expansion makes
     a single-call variant feasible; this is a potential infra-cost reduction
     and a prompt-simplification. Owner: <name>. Spike proposed."

3. Action items (0-3)
   - Each action is concrete, owned, and dated.
   - e.g. "Spike the single-call variant of the support-deflection chain in
     the next two weeks. Compare on the held-out eval set. Decision by
     2026-11-15."

4. Appendix
   - Sources, one line each.
   - Items that did not clear the signal filters, kept for reference.
```

The template is deliberately short. The constraint of fitting on a page is part of the discipline — it forces prioritisation and prevents the brief from becoming an unread newsletter.

## The three signal filters

Before an item makes it out of the appendix and into the "so what" section, run it through three filters.

### Filter 1 — Does it move the capability frontier for *my* task?

Not generically. Specifically. A model that leads on general reasoning benchmarks may not help a product that mostly does extraction into a known schema. A multimodal release is not relevant to a text-only workflow.

A specific way to apply the filter: can you name the eval case from your eval harness ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) that this change would move? If you can, it is probably relevant. If you cannot, it is probably not.

### Filter 2 — Does it change the economics of a bet we have?

Pricing changes are the most common hit on this filter. Context-window expansions, latency improvements, and tiered-pricing changes also qualify. Re-run the per-run cost check from [chapter 4](04-sequencing-bets-across-the-continuum.md#unit-economics-sanity-check) on each affected bet.

A pricing move that does not affect any current bet is still worth knowing about, but it belongs in the appendix, not the action items.

### Filter 3 — Does it change what a competitor can do cheaply enough to matter?

The frontier-is-cheap-now effect. Capabilities that used to be a moat sometimes become table stakes overnight. If a frontier release puts a competitor within a sprint of matching your differentiating capability, the strategic response may be to re-evaluate the bet itself, not to race.

A failure mode on this filter: assuming every competitor will immediately adopt the new capability. Most won't. Weight the signal by the specific competitors who move fastest.

If an item survives none of the three filters, it goes in the appendix with one line of context and does not touch the roadmap. If it survives one or more, write the so-what.

## Watch without panic

Frontier shifts are permanent; roadmaps are elastic. The right move is usually to delay, escalate, or re-sequence a bet — rarely to tear up the plan.

A short discipline that calms the pattern:

- **One frontier release should not cascade into six unrelated roadmap edits.** If the brief lists more than three action items, the author is probably reacting, not responding.
- **The brief does not need to have action items every quarter.** A quarter where the field moved but nothing in our roadmap needs to change is a real outcome; write that down instead of inventing busywork.
- **Delay-or-escalate is often the right move, not accelerate.** Faster movement of the frontier means the tier-3 bet you planned for H2 might be cheaper in H3 — delay with the tier-2 scaffolding you already had planned. That is not "the strategy slipped"; that is "the strategy adapted."

## Where this hands off

- **Reading the material.** The watch loop depends on the PM being able to read a model card, a benchmark description, and a pricing page without hand-waving. If you cannot, [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is the module to read in parallel with this one. A watch loop without technical fluency becomes a hype-cycle feed.
- **Product-scope regulatory response.** Tracking regulation is here; the design response at the product surface — disclosure, bias testing, documentation — lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).
- **Org-wide response to a frontier shift.** If the right response to a signal is a company-wide pivot, that is not this role. Escalate to `ai-enablement-lead` (L45) or the `chief-ai-officer` (L70); feed them your brief as input, not as a decision.

## Summary

- Track five categories: **frontier releases, pricing shifts, benchmark moves (skeptically), provider deprecations/SLA changes, regulatory signals.**
- Ignore the rest. The brief has to fit on a page; the filter is strict on purpose.
- Three cadences: weekly 30-minute skim, monthly triage, quarterly one-page brief. The brief is the deliverable.
- Three filters on every item: **does it move our capability frontier, change our bet economics, or change what a competitor can do cheaply?**
- Watch without panic. Frontier shifts are permanent and roadmaps are elastic; delay-or-escalate is often the right move, not tear-up-and-restart.
- Reading the primary sources requires technical fluency ([mod-007](../mod-007-llm-technical-fluency-for-pms/README.md)); product-scope regulatory response lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md); org-wide responses escalate up.

Next: [Chapter 7 — Every Bet Needs an Eval — And What Mod-005 Does Not Cover](07-every-bet-needs-an-eval.md).
