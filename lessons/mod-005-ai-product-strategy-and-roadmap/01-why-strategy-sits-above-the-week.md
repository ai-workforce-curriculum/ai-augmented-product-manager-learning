# Why Strategy Sits Above the Week

> **Chapter 1 of 7 · Module 05: AI Product Strategy and Roadmap**

Every delegation call you make in a week is a tiny bet about what the model is good for *today*. The roadmap is the multi-quarter stack of bets about what the model will be good for *next*. If you only run the weekly rubric from [mod-001](../mod-001-the-delegation-decision/README.md), you ship individual features well. If you only draw a roadmap and never run the rubric, you ship a slogan. Both fail. This module is about the top of that stack.

## Motivation

The hire bar for this role is not "uses AI in product work." That has been true at every level of PM for three years. The hire bar at L30 for the AI-Augmented Product Manager, phrased the way it tends to show up in job descriptions, is:

> *Own strategy and roadmap for an AI-first product. Balance short-term wins (human-assisted tools) with long-term bets (autonomous AI agents).*

Three things are embedded in that sentence:

1. **You own the roadmap.** Not "contribute to"; own. An engineer-written tech plan is not the artefact. A general PM template with a few AI bullets is not the artefact. The call about which workflows move up the continuum and when — that is the artefact, and this role authors it.
2. **The time horizon is the product surface, not the company.** Twelve to eighteen months. Long enough that a frontier model release will land inside it; short enough that you still ship something each quarter.
3. **The balance is explicit.** Short-term copilot wins AND long-term autonomous bets. Not either. A roadmap that is all copilots is theatre-adjacent. A roadmap that is only tier-3 agent moonshots has no scaffolding and will not land.

Every other chapter in this module is a tool for making that balance deliberate.

## The scope of the role at this level

A single product surface. A twelve-to-eighteen-month horizon. A team of engineers, designers, and (often) an applied-AI engineer or two.

What you own:

- The vision for what the surface does for the user next year.
- The sequencing across the copilot → agent continuum (chapter 3) — which workflows move tier, in what order, with what dependencies.
- The build-vs-buy call for the AI capabilities the roadmap depends on (chapter 5).
- The industry-watch loop that keeps the roadmap honest (chapter 6).
- The eval attached to every strategy bullet (chapter 7; the pipeline lives in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)).

What you defer **up**:

- **Multi-year, org-wide AI transformation framing** — how the company's workflows, hiring, and culture change — belongs to the `ai-enablement-lead` (L45). You contribute a product-surface read into their plan; you do not author it.
- **Enterprise AI strategy** across the whole portfolio — multi-product, multi-year, board-facing — belongs to the `chief-ai-officer` (L70). You feed signal up; you do not set direction at that scope.

If you find yourself drafting a slide titled "AI vision for the company," you have left your scope. Hand it over or compress it back to the surface.

What you defer **across and down**:

- **How to engineer the eval pipeline** → [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md). You name the contract; the pipeline is a separate craft.
- **How to design the tier-3 agent you just named** — the autonomy knobs, the HITL granularity, the escalation triggers → [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md). The strategy names the bet; the design is where it becomes a product.
- **How to brief the model for a specific feature** → [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md).
- **How to read a model card to make the industry-watch call honest** → [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md).
- **Product-scope responsible-AI framing** (fairness, disclosure norms, regulatory obligations) → [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).

Most of the "AI strategy content" circulating in the market is at the wrong altitude for this role — either mod-001's weekly delegation call dressed up as strategy, or L70 enterprise framing dressed down. This module is the band in between.

## Where this module sits in the track

The track builds in a stack. Each module below this one does a job the roadmap above it depends on.

- [mod-001](../mod-001-the-delegation-decision/README.md) built the weekly delegation reflex. The roadmap you write here is the policy layer that governs which delegations your team will even have the chance to make next year.
- [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) built the eval pipeline. Every strategy bullet in this module references an eval (chapter 7). Without mod-002, "eval" is a word on a slide.
- [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) built the briefing craft. The roadmap says *which* briefs the team will write; mod-003 says *how*.
- [mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md) built prototype fluency. Roadmap bets land faster when the PM can prototype before writing the brief.

Chapters 2-7 assume the reader has ridden the elevator through 001-004. If you are reading this before mod-002, the eval-contract idea in chapter 7 will land as an abstraction instead of a working artefact.

## Two roadmap-level failure modes to preview

The failure modes at this altitude mirror the ones in [mod-001 chapter 2](../mod-001-the-delegation-decision/02-the-two-failure-modes.md) but scale up, and — like the delegation failures — are invisible from inside them.

### The AI-flavoured business-as-usual roadmap

You take last year's roadmap, sprinkle "with AI" on three line items, and ship. The copilot features are modest; nothing moves tiers; the surface looks identical to what it was. In a review, each individual bet is defensible. In aggregate, the roadmap did nothing a non-AI PM could not have authored. Theatre by accumulation.

The tell: if you removed the word "AI" from every line, the roadmap would still read fine. That means the AI is decoration, not the strategy.

Chapter 2 is the lens for seeing this one.

### The boil-the-ocean autonomous-agent roadmap

The opposite drift. Three tier-3 agents named in Q4. No tier-1 or tier-2 bets underneath. No telemetry yet to tell whether the agents are working. No eval contracts attached. The slide looks ambitious; the engineering team looks pale.

The tell: when you ask "what do we need to land in H1 so the H2 tier-3 bet is feasible?" — and the honest answer is nothing — the H2 bet will not land.

Chapter 4 is the tool for sequencing out of this one.

Most roadmaps lean toward one of these drifts under pressure. Noticing which direction you drift is part of the work; the rest of the module is tools to catch the drift before it ships.

## What the rest of the module covers

One line per chapter — an index to run from memory when you sit down to draft.

- **Chapter 2 — AI-First vs. AI-Theatre.** The lens. A five-test diagnostic for telling a real AI bet from a feature that only exists so the launch note can say "AI."
- **Chapter 3 — The Copilot → Agent Continuum.** The load-bearing abstraction for the whole module: four tiers, three questions to assign a step to a tier, and the move of splitting a workflow by step rather than by product.
- **Chapter 4 — Sequencing Bets Across the Continuum.** Portfolio shape (rough default, not a rule), three-axis pricing of each bet (dev / infra / risk), and the sequencing move that makes tier-3 bets actually land.
- **Chapter 5 — Build vs. Buy for AI Capabilities.** Four buckets (frontier API, fine-tune, small model, specialised vendor), a five-axis rubric, and what each bucket locks you into.
- **Chapter 6 — Industry Watch as a Strategy Input.** What to track, what to ignore, a quarterly brief template, and three signal filters that keep the watch loop from eating your week.
- **Chapter 7 — Every Bet Needs an Eval.** The eval contract per strategy bullet, seven common mistakes, and the module's explicit hand-offs — including what is deferred up to L45 and L70.

## Summary

- The hire bar for this role is owning the roadmap for a single AI product surface over 12-18 months, balanced between short-term copilot wins and long-term autonomous bets.
- The role's scope stops at the surface. Multi-year, org-wide transformation is `ai-enablement-lead` (L45). Enterprise AI strategy is `chief-ai-officer` (L70). Agent design is [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md).
- Two roadmap-level failure modes are worth watching for from the start: the AI-flavoured BAU roadmap (theatre by accumulation) and the boil-the-ocean autonomous-agent roadmap (slogan without scaffolding).
- The rest of the module is the working toolkit for drawing the roadmap deliberately: the AI-first lens, the continuum, the sequencing move, the build-vs-buy rubric, the industry-watch loop, and the eval contract.

Next: [Chapter 2 — AI-First vs. AI-Theatre](02-ai-first-vs-ai-theatre.md).
