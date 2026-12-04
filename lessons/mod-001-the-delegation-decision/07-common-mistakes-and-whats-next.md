# Common Mistakes and What Mod-001 Does Not Cover

> **Chapter 7 of 7 · Module 01: The Delegation Decision**

The rubric and the defaults are only useful if you also know the ways people commonly misuse them. This chapter names the mistakes, then names what this module explicitly does *not* cover so you know which module in the track picks each thread up.

## Common mistakes

### Treating "I prefer not to use AI for X" as the triage

Preferences drift into blanket rules — "I don't use the model for strategy," "I always use it for recaps." Preferences can be right or wrong; the four variables tell you which. Keep the variables live; let them override preferences when a specific instance disagrees.

### Delegating the decision, not the preparation

"Should we cut feature X?" is not a prompt — it is the thing the PM is supposed to decide. "Here's what cutting feature X would save and cost; what have I missed?" is a prompt. The second one is a delegation of a completeness check; the first one is confusing "producing text about a decision" with "making the decision."

See [Chapter 3](03-the-four-variables.md) on judgment load for the underlying distinction.

### Verifying only the parts that are easy to verify

If you only ever check numbers in tables and skim the prose, model drafts will drift the prose in ways nobody notices for months. Flip the verification order — start at the specific claims and the end of the document, not the intro. ([Chapter 5, trap 2](05-the-cost-of-verification.md#trap-2-verifying-the-easy-parts).)

### Writing everything down for the model

Context-transfer is work. Sometimes it is the *right* work — a durable brief, a reusable PRD template, a persistent profile of a customer segment. Sometimes it is cheaper to just do the task. Notice which you're in. A sign you are over-writing context is that you are spending more time on the prompt than you would have spent on the task.

The other side of this trap: writing *no* context down and pretending you have. See [Chapter 3](03-the-four-variables.md#context-availability).

### Confusing fluency with correctness

The single most load-bearing habit of this role. **A well-written paragraph is not a true paragraph.** If you only take one line from this module, take that one. Model output is engineered to sound right; reading-to-check must deliberately resist the "this sounds right" pull.

### Benchmarking the model against yourself on a good day

The real comparison is against the task you *would actually have done* — in the time you *actually had*, under the context load you *actually had*. Measured against the version of you who had two hours and full context, every model looks bad. Measured against the version of you who had fifteen minutes between meetings, many tasks look obviously delegable. The relevant counterfactual is what you'd really have produced, not the Platonic version of you.

### Treating one bad output as evidence to stop delegating a task type

One bad output on a high-verifiability task is exactly the outcome the rubric is designed for: you caught it, nothing shipped, carry on. The task type is not the problem; the brief probably was. Reach for "worse brief" before "worse task fit."

Conversely, a few good outputs are not evidence you can stop verifying. See [Chapter 5, trap 3](05-the-cost-of-verification.md#trap-3-stopping-verification-once-a-model-has-been-right-a-few-times).

### Delegating a task whose only win is "look, I used AI"

The reason to delegate is that the task scores for it on the rubric. The reason not to delegate is the opposite. Neither "I should be using AI more" nor "I should be using AI less" is a delegation reason — those are policy sentences, and the module is explicitly not about policy.

## What this module does not cover

Mod-001 is deliberately narrow. These are the five adjacent things it does *not* teach, and where each one picks up:

### 1. How to brief the model once you've decided to delegate

The delegation call precedes the brief. This module stops at "delegate this one." *How* to brief — the five-slot PRD structure (intent, decision boundaries, tool access, acceptance criteria, escalation path), writing acceptance criteria that survive a model's interpretation, the shift from "spec then build" to "brief then prototype then refine" — is its own craft.

→ **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md).**

### 2. How to evaluate model output systematically at team scale

The verification habit in [Chapter 5](05-the-cost-of-verification.md) is a personal-habit tool. A team shipping an AI feature to real users needs an eval pipeline, not a personal check — written *before* the spec, structured around offline held-out cases and adversarial cases, with LLM-as-judge scoring that knows its own failure modes (self-preference bias, length bias, drift), and dashboards that surface silent model regressions when a vendor upgrade shifts the behaviour under you.

→ **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md).**

### 3. How to prototype with AI as a PM

Daily hands-on fluency with a prototyping stack (Claude Code, Cursor, v0, Figma Make, Replit Agent, and equivalents), the intent-to-prototype loop end-to-end, when to ship a PR directly, and the "infinite loop with a slot machine" anti-pattern are all downstream of knowing the delegation call is clean.

→ **[mod-004: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md).**

### 4. How to shape an AI product strategy and roadmap

Deciding the roadmap for an AI surface — where AI genuinely changes the UX vs. where it is theatre, how to sequence investments across the copilot → agent continuum, the build-vs-buy call (frontier API vs. fine-tune vs. small model), attaching a verifiable success criterion to every bet — is the strategic layer above a single week's delegation calls.

→ **[mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).**

### 5. How to design an agent — autonomy tiers, HITL, escalation

When the delegation is to an *agent* with its own tools and runtime, "make the delegation call" becomes a design artefact — the agent's five-slot surface, its autonomy tier ("AI decides, AI performs" vs. "AI suggests, human approves" vs. "AI acts, human audits" vs. "AI skipped, human only"), its escalation triggers, and its audit trail.

→ **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md).**

### Also deferred

- **Which specific tool or model to use.** The delegation call is tool-agnostic. Pick a model whose behaviour you know and that your org permits for the sensitivity of the task.<!-- needs-research: link to this org's governance guidance on data handling for AI tools, once published -->
- **Responsible-AI framing at product scope.** Fairness, transparency, privacy, bias, AI-disclosure norms at the product surface, NIST AI RMF / EU AI Act literacy — deferred to **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)**.

## Before you move on

Do **[Exercise 01: Run the Delegation Rubric on This Week's Work](exercises/exercise-01-run-the-delegation-rubric.md)**.

The exercise asks you to apply the rubric to real tasks from your own queue, keep the result, and compare your calibration against the actual outcome a week later. The rubric is only useful once you discover where it misled you — which is what the week-later check is for.

Everything in mod-002 onwards assumes the triage is a reflex. The exercise is where the reflex gets built.

## Summary

- The seven mistakes to watch for are the ones the rubric does not catch by itself — mostly about how you use the rubric, not the rubric itself.
- Mod-001 is narrow on purpose. Five adjacent crafts — briefing, team-scale evals, prototyping, roadmap shaping, agent design — pick up in mods 003, 002, 004, 005, 006 respectively.
- The exercise is where the chapter content becomes a habit. Do not skip the week-later check — that is where calibration actually gets tuned.

Return to the [Module 01 index](README.md).
