# Common Mistakes and What Mod-004 Does Not Cover

> **Chapter 8 of 8 · Module 04: Prototyping with AI as a PM**

The craft is installed by weekly practice, but the first weeks of practice have a predictable shape of mistakes. This chapter names the ones that did not merit a chapter of their own, and then names — explicitly — the territory this module does *not* cover and where the depth lives instead. Both halves matter. The hand-off from a PM-level prototyping craft to an IC-level AI-assisted-engineering craft is a seam the career ladder cares about; getting the seam wrong in either direction (either over-reaching into engineering or under-reaching away from the PM's new scope) is a mis-positioning you can avoid by naming it.

## Common mistakes — the short field guide

Four anti-patterns did not get their own chapter but are worth naming so they are recognisable when they happen.

### 1. Treating the prototype as a feature design, not a learning instrument

The first prototype that looks good tempts a PM to promote it: "we've already done the design work." The design decisions encoded in the prototype were made by the model under a minute or two of context pressure. Many of them are fine; many of them are "the model picked the color/sort-order/empty-state that was most frequent in its training data." Promoting the prototype without passing its decisions through the normal design + review process is how a prototype becomes a UX regression.

The fix: when the learning lands, write the learning down. Then re-start the design conversation with the learning as input, not with the prototype as the spec. [Chapter 3](03-intent-to-prototype-loop.md)'s step 5 (log the learning) is specifically the handoff point; [Chapter 4](04-prototype-first-vs-spec-first.md) names when a prototype can *be* the PRD (narrow, concrete, fast-to-verify, low-reversibility, unregulated) and when it cannot.

### 2. Confusing speed in a tool with fluency in the craft

You are fast in Lovable. The team is impressed. But every feature on the roadmap gets prototyped there regardless of fit. [Chapter 4](04-prototype-first-vs-spec-first.md)'s decision matrix exists for exactly this reason: the tool-fluency is a cost-reducer, not a decision-maker. If the axes score a feature spec-first, *the tool-fluency does not change the answer*. The practice is reaching for the loop when the axes say yes, not reaching for it because the loop feels good.

### 3. Hoarding prototypes

A PM accumulates 30 Lovable URLs, 15 v0 components, 10 Cursor branches that never shipped. The intent was fine; the hoarding is the problem. A prototype that produced a learning is already delivered; the URL is just the receipt. Keeping every prototype "in case we come back to it" creates a cognitive load and dilutes the learnings that *did* matter. The fix: once the learning is logged, retire the prototype. If a future session needs the same artefact, run it again — the regeneration cost is low by construction, which was the whole point.

### 4. Treating "demonstrate during interviews" as a performance

The hire bar from [Chapter 1](01-why-prototyping-is-now-a-pm-skill.md) — GreenSky's *"Personal, hands-on experience building and shipping required; not theoretical knowledge. Must demonstrate during interviews."*<!-- needs-research: confirm GreenSky posting URL and quote --> — is read by some candidates as "I need an impressive polished prototype ready to show." The honest reading is different: the interviewer wants to watch your *fluency with the loop*, not your past work. Showing a polished Figma mock misses the bar. Opening Lovable, writing an intent paragraph, prototyping something from scratch in the room, running the dogfood check, and naming the kill verdict — in whatever time the interview grants — is the shape the bar is asking for. The muscle shows up on the day only if the weekly practice is the same shape.

## What this module explicitly does not cover

Two large territories were deliberately kept out of scope. Knowing this is part of the mis-positioning defence.

### The IC-level AI-assisted engineering depth

The following are *not* in scope for an AI-augmented PM; they are the subject of the `ai-assisted-software-engineer` track:

- **Repo-aware Cursor and Claude Code patterns at depth.** Large-refactor orchestration, multi-step planning agents, long-running autonomous harnesses, agent-choreography patterns for ambient coding.
- **Codebase-level context strategies.** Repo-aware context curation (what files to pin, what to index, how to prune), prompt caching strategies for repo-scale work, incremental compilation and context-window management across long sessions.
- **The interaction patterns for driving a coding agent through a hard change.** The specific moves an IC uses to decompose a tricky refactor into a sequence of safe steps — planning turns, verification turns, rollback plans, test-first discipline for AI-assisted changes.
- **Taste for when to use which agent at depth.** The coding IC's judgement on when to use a planner-executor split, when to use a reviewer agent, when to use a specialist agent for a specific subsystem — this is a craft layer below the four-category stack of [Chapter 2](02-the-modern-prototyping-stack.md).
- **Evaluation harnesses for coding agents.** How to run an agent against a benchmark, measure its actual throughput and regression rate on your codebase, pick models on the resulting signal.<!-- needs-research: link to the ai-assisted-software-engineer track's specific module when that repo is finalised -->

A PM should know *enough* about those territories to commission the work and review it. A PM should not be learning them in this module. If you are deep in a Claude Code session orchestrating a cross-cutting refactor, you are either (a) the IC on that change, in which case this module is the wrong one for the task, or (b) in the anti-pattern from [Chapter 7](07-infinite-loop-slot-machine.md) — the slot-machine lever has a new skin.

The hand-off conversation when work needs to cross this seam: you brief engineering ([mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md)), you dogfood the result ([Chapter 6](06-dogfood-and-log-triage.md)), you review the surface-level PR behaviour as a product owner. You do not drive the coding agent through the change yourself.

### Inner-loop prompting and model behaviour depth

The prompt is downstream of the brief ([mod-003 Chapter 1](../mod-003-prds-and-briefs-as-agent-context/01-why-briefs-change-when-the-executor-is-a-model.md) is explicit) and the model's behaviour at depth is another seam. [Mod-007: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md) is where the depth lives. Specifically:

- **Prompt engineering as a discipline.** Chain-of-thought patterns, few-shot examples, tool-use schemas at depth, structured-output formats.
- **Model-behaviour fluency.** Why a model picked what it picked; context windows and truncation; prompt caching; temperature and sampling; capability ceilings for the current frontier models.
- **Evaluation at the model level.** The detailed harness that mod-002 points at, with the failure modes the model specifically produces.

Mod-004's prototyping loop uses prompts and evaluates model behaviour at a working level — enough to run the loop in [Chapter 3](03-intent-to-prototype-loop.md) and diagnose failures in [Chapter 6](06-dogfood-and-log-triage.md). Mod-007 is the depth source when the diagnosis requires knowing *why the model chose what it chose*.

## Thread pickups in modules 005–010

The craft installed in mod-004 is a prerequisite for several threads later in the role's curriculum. A map so you know what the prototype you ran this week is setting up:

- **[Mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).** The discovery side of strategy — using prototypes as *discovery* moves, not just delivery moves. The two-hour loop from [Chapter 3](03-intent-to-prototype-loop.md) is the unit; mod-005 uses it to interrogate strategic bets before committing to them.
- **[Mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md).** The runtime shape of the agent the prototype exercises — autonomy level, HITL checkpoints, escalation paths. The dogfood-and-log-triage loop from [Chapter 6](06-dogfood-and-log-triage.md) is the specific feedback channel that keeps the agent design honest post-launch.
- **[Mod-007: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md).** The depth of model behaviour that mod-004 uses at working level.
- **[Mod-008: AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md).** Discovery using AI tools — related to prototyping-as-discovery but with a different artefact (research synthesis rather than a prototype).
- **[Mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).** The regulatory and risk axes from [Chapter 4](04-prototype-first-vs-spec-first.md), treated at depth. The spec-first side of the decision matrix is directly downstream of mod-009's framing.
- **[Mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md).** The engineering-PM relationship around AI features, with the PM-authored-PR practice from [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) as one of the specific affordances.

## The one-sentence self-check before you move on

A good hand-off check before starting mod-005:

> *"Have I run the two-hour loop on real work at least four times, had at least one kept prototype, at least one killed prototype, at least one dogfood-driven failure write-up, and at least one PM-authored PR that passed the responsibility checklist?"*

If yes: the craft is installed. Move on. If no, the specific gap tells you which exercise to repeat:

- No killed prototype → you are not grading honestly or the feature sampling is too cautious; redo [Exercise 02](exercises/exercise-02-intent-to-prototype-in-under-two-hours.md) with a more ambitious intent.
- No dogfood write-up → you are not running the Chapter 6 loop on any real failures; redo [Exercise 04](exercises/exercise-04-dogfood-log-triage-for-one-failed-agent-run.md).
- No PM-authored PR → the Chapter 5 checklist is either not finding an eligible change on your desk (the honest case, fine) or you are avoiding the practice (the common case, worth pushing through); redo [Exercise 03](exercises/exercise-03-ship-a-pm-authored-pr-responsibly.md) deliberately.
- No four-loop baseline → do the Chapter 3 loop on four real features before advancing. Fluency compounds from repetition.

## Common mistakes

- **Moving to mod-005 before the four-loop baseline exists.** The strategy module assumes you can prototype a bet cheaply enough to use prototyping as a discovery move. Without the baseline, "prototype the bet" reads as a theoretical option rather than a muscle.
- **Reading this chapter as the whole module.** The hand-offs are important; they are not the content. The content is Chapters 3, 5, and 6. If you have not run those loops in your actual work, this chapter cannot substitute.
- **Deciding the module is about tool fluency.** Tool fluency is table stakes; the module is about the five-step loop, the decision matrix, the diagnostic loop, and the anti-pattern exit. The tools change; the craft does not.

## Summary

- The four short-field-guide mistakes: promoting a prototype to a feature design; speed-in-tool without fit-to-feature; hoarding prototypes; performing for the interview instead of practising the loop.
- Explicit out-of-scope: IC-level AI-assisted engineering depth (hand-off to `ai-assisted-software-engineer`), inner-loop prompting and model behaviour depth (hand-off to [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md)).
- Threads pick up in [mods 005](../mod-005-ai-product-strategy-and-roadmap/README.md), [006](../mod-006-agent-design-autonomy-hitl-escalation/README.md), [007](../mod-007-llm-technical-fluency-for-pms/README.md), [008](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md), [009](../mod-009-responsible-ai-at-product-scope/README.md), and [010](../mod-010-cross-functional-partnership-with-ai-builders/README.md); the four-loop baseline from this module is the prerequisite.
- The one-sentence self-check: four loops, one kept, one killed, one dogfood write-up, one PM-authored PR. If any of those is missing, the gap is actionable; redo the specific exercise.

Next: **[Module 05 — AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).**
