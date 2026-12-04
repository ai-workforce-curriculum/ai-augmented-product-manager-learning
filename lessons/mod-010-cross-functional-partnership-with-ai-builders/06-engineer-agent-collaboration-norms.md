# Engineer-Agent Collaboration Norms

> **Chapter 6 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

[Mod-001](../mod-001-the-delegation-decision/README.md) taught you to run the delegation rubric on your own work. This chapter extends the same lens to your pod's engineers, who increasingly hand their *own* work to coding agents — Claude Code, Cursor, Devin, Codex, and whatever ships next quarter. What was once an engineer's internal process is now a product-shape risk, and the PM is the right person to shape the norms around it.

## Why this is a PM problem

If the first reaction to "engineers using agents to write code" is "that's an engineering-team concern, not a PM one," notice three things:

1. **The failure modes land on the PM's doorstep.** Bugs that are plausible-but-wrong in a way the engineer skimmed past will show up in production at the eval, the launch review, and the customer call.
2. **The verification surface is a product decision.** How much review an agent-authored PR gets, which agent outputs ship without a human in the loop, what counts as "trusted" output — these are quality-and-risk calls, which is the PM's remit.
3. **The context the agent gets is the context the PM already shapes.** The PRD, the acceptance criteria, the eval cases, the five-slot brief from [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) — these are what the engineer pastes into the agent. If the brief was good for the engineer, it is also good for the agent; if it was vibes, the agent will produce vibes-code.

You do not need to tell engineers *how* to use their agents. You do need to shape the pod-level norms around *what counts as done* when an agent wrote some of the code, and *what context the agent needs to be given* to produce code worth reviewing.

## What the norms need to cover

Four slots. Keep them in a one-pager pinned where the pod reads it.

### Slot 1: context norms

**What context does the agent need to be given, for each kind of task.**

- For a scoped feature ticket: the acceptance criteria, the file paths, the reference code the agent should match style against, the test cases that must still pass.
- For a bug fix: the reproduction, the suspected scope, the invariants that must hold.
- For a refactor: the before-state spec, the after-state spec, the behavioural tests that pin the behaviour.
- For *any* AI-feature code (prompts, agent runtime, eval harness): the five-slot brief from [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md), the eval set the change will be scored against, and the model version the code is targeting.

The common failure mode this guards against: an engineer pastes "add a retry to the invoice-lookup tool" and the agent writes a retry that silently swallows a failure the escalation triggers needed to see ([Chapter 5, Q4](05-the-deterministic-vs-agentic-conversation-in-flight.md#q4-does-the-escalation-path-still-fire-on-the-right-conditions)).

### Slot 2: review norms

**What review shape does agent-produced code get, before it counts as done.**

Three tiers, matched to blast radius:

- **High-trust tier — agent output can merge with an engineer skim.** Pure refactors in well-tested modules, mechanical renames, test-coverage additions, documentation. The merge requires the engineer to attest they read every change and the tests still pass.
- **Standard tier — agent output gets the same review as human-authored code.** Most feature work. Standard PR review by another engineer, plus the eval linked to the feature ticket from [Chapter 4](04-sprint-planning-and-delivery-coordination-in-an-ai-pod.md#move-1-pair-evals-with-features).
- **High-scrutiny tier — agent output requires the authoring engineer to trace every line to a requirement or test before it can go into review.** Prompt changes, agent-runtime code, eval harness code, escalation-rule changes, anything touching the autonomy-tier call. These are the slots where "plausible but wrong" is production-breaking.

The norm is explicit per slot. "Which tier does this PR fall under" is answered in the PR template, not left to taste.

### Slot 3: trust norms

**What counts as evidence the agent-produced thing works.**

Not the same thing as "the tests pass." Three stronger signals:

- **The engineer can explain the change end-to-end without reading it to you.** If the engineer cannot, the review has not actually happened — the agent reviewed itself.
- **There is at least one test that would have caught the thing the engineer was worried about.** Agent-authored code often has agent-authored tests that test what the agent did, not what the feature should do. The signal is a test tied to a *user-level* behaviour, not a code-level one.
- **For AI-feature code, the paired eval has been rerun and did not regress.** The eval is the ground-truth check; a passing CI without the paired eval re-run is not enough for AI code.

The norm this prevents: "it compiles and the tests pass" being treated as evidence of correctness when the agent wrote both the code and the tests.

### Slot 4: disclosure norms

**What the pod tells each other, and the rest of the org, about agent authorship.**

Internal: commits or PR descriptions name when an agent was the primary author, so code archaeology next year has honest provenance. This is a lightweight habit, not a disciplinary tool.

External (to governance, legal, customers): the pod's agent-use policy ties into the responsible-AI-at-product-scope thread from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md). If a customer or regulator asks "was this code written by AI," the pod has a consistent answer.

External (to the user): a separate question. "Did an agent write the code behind this feature" is almost never user-facing. "Is this output generated by AI" always is, and the AI-disclosure norm from mod-009 is where that lives.

## The one-pager

A template. Adapt it to your pod, but keep all four slots.

> **Pod agent-use norms (v1.0)**
>
> **Context given to coding agents.** We give every coding agent at minimum: the acceptance criteria, the file paths in scope, and the test cases that must pass. For AI-feature code, we additionally give the five-slot brief, the paired eval set, and the model version.
>
> **Review tiers.**
> - *High-trust (agent output + engineer skim merges):* pure refactors, renames, tests, docs.
> - *Standard (agent output gets the same review as human code):* most feature work; paired eval re-run required for AI-feature changes.
> - *High-scrutiny (authoring engineer traces every line before review):* prompt changes, agent runtime, eval harness, escalation rules, autonomy-tier-adjacent code.
>
> **Evidence of correctness.**
> 1. The engineer can explain the change end-to-end without reading it.
> 2. A user-level test exists that would catch the change if wrong.
> 3. For AI-feature code, the paired eval was rerun and did not regress.
>
> **Disclosure.**
> - PRs note agent authorship when the agent was the primary author.
> - Our agent-use policy for governance/legal is documented at [link].
> - User-facing AI disclosure is governed by the responsible-AI thread, not by this doc.

## How to introduce the norms without a culture war

Three moves that keep the introduction cooperative:

- **Co-author with the pod's lead engineer, not alone.** The norms are not a decree from the PM; they are the pod's working agreement. The PM runs the pen because the PM holds the product-shape concern; the lead engineer runs the pen on the technical reality of how agents are used.
- **Start from what the pod is already doing.** Most pods have unstated norms already. Writing them down is less friction than inventing new ones. Add rigour only where incidents or near-misses argue for it.
- **Tie them to specific past incidents.** "The retry-swallow bug last month would have been caught if the prompt-change PR had been high-scrutiny tier." Specific incidents turn abstract norms into concrete trade-offs the pod will defend.

Expect the first retro on the norms to surface disagreements. That is useful — the disagreement is the norm being pressure-tested against real work. Keep the four slots; edit the detail.

## When an engineer wants to loosen the norms

Expect that too. "The high-scrutiny tier is slowing us down; can we move prompt changes to standard tier?" Possible answers:

- **Yes, if the eval coverage is stronger than when the norm was written.** If the pod now has a prompt-regression eval with tight gates, high-scrutiny tier is double-counting. Loosen deliberately.
- **No, if the eval coverage has not changed.** Loosening because the pod is tired is the recipe for a silent regression. Hold the line until the eval evidence does.
- **Scope it.** "High-scrutiny stays on prompts for regulated-vertical slices; standard on everything else." Scoping the norm is often the right answer.

The norm is a contract between the product shape and the delivery velocity. It gets renegotiated with evidence, not vibes.

## When an engineer ships something wrong that an agent wrote

A bug ships. The agent wrote it; the engineer missed it in review. The right PM response:

1. **Treat it as an engineer error, not an agent error.** The agent did what the context told it to; the engineer was accountable for what the agent produced. This is the mod-001 habit at team scale.
2. **Ask which norm failed.** Context was incomplete? Review tier was wrong? Evidence-of-correctness check was skipped? Disclosure was missed? The norm-level question is the useful one.
3. **Adjust the norm, not the person.** If the norm did not catch this class of mistake, the norm is incomplete. Add the missing check. Write it down.
4. **Do not swing to "no more agents."** That throws away a real productivity gain to avoid a specific norm gap. Fix the norm; keep the leverage.

This is the pod-level version of the common-mistakes framing in [mod-001, Chapter 7](../mod-001-the-delegation-decision/07-common-mistakes-and-whats-next.md). One bad output is evidence to tune the process, not evidence to abandon the tool.

## Summary

- Engineers increasingly delegate work to coding agents. The PM is the right role to shape the pod-level norms around that delegation, because the failure modes, verification surfaces, and context sources are all product concerns.
- Four slots: context norms (what the agent is given), review norms (three tiers by blast radius), trust norms (three evidence signals that beat "CI passes"), disclosure norms (internal, governance, user-facing).
- A one-pager pinned where the pod reads it. Co-authored with the lead engineer. Introduced from existing practice, not invented from scratch.
- Loosen the norms with eval evidence, not fatigue. When something ships wrong, adjust the norm, not the person.

Next: [Chapter 7 — The Forward-Deployed PM Shape](07-the-forward-deployed-pm-shape.md).
