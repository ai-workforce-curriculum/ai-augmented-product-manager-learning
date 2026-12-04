# The Copilot → Agent Continuum

> **Chapter 3 of 7 · Module 05: AI Product Strategy and Roadmap**

Most roadmap arguments about "should we use AI here" dissolve the moment you stop treating AI as a yes/no toggle and start treating it as a tier. This chapter installs the module's load-bearing abstraction: four tiers, three questions to map any workflow step to a tier, and the move of splitting a workflow by step rather than by product.

## Motivation

Workflows are not monoliths. A support-ticket workflow is intake, classify, pull context, draft, review, send, follow-up — seven steps, each with a different verifiability, a different blast radius, and a different user seat. Asking "should the support workflow be AI?" is the wrong grain. The right grain is "what is the right tier for each step, today and in twelve months?"

The continuum is the vocabulary for that question. Once a team shares it, the roadmap stops being a debate about whether to use AI and starts being a conversation about *which steps move tier* and *when*.

## The four tiers

The continuum is a spectrum, but four named points are enough to run a strategy conversation on.

| Tier | User's seat | Who is accountable | HITL pattern | Infra shape | Right success criterion |
|---|---|---|---|---|---|
| **0 — Deterministic** | Operator | The person taking the action | N/A | Classical code, rules, forms, deterministic APIs | Task completion; latency; correctness against spec |
| **1 — Copilot / Assisted** | Operator, with a shoulder-tapper | The person who accepts/edits/rejects the suggestion | Human reviews each model output before acting | Model call per step; short prompts; small or no retrieval | Acceptance rate; time saved on the step; edit distance |
| **2 — Agent-assisted workflow redesign** | Reviewer at designed checkpoints | The team that designed the workflow; HITL at specific gates | Model owns a sub-chain; human approves at defined junctures | Multi-step chains; retrieval; tool calls; logging/replay; eval set | Human preference rate on held-out set; checkpoint pass rate; downstream task completion |
| **3 — Autonomous agent** | Auditor; policy-setter | The team that set the policy; audits + escalations, not per-run approval | Humans set guardrails and handle escalations; most runs have no human in the loop | Durable agent runtime; tool access; escalation channels; full audit trail; continuous eval | Task completion in production; escalation rate; drift detection on the eval harness |

A few things to notice in the table.

- **The user seat changes at each tier.** The same person who was an *operator* at tier 0 becomes a *reviewer* at tier 2 and an *auditor* at tier 3. If a tier-3 bet does not actually relieve the user of operating load, it has not moved up the tier — it has just added an agent on top of the old workflow, which is where tier-3 bets often go to die.
- **Accountability shifts, but does not vanish.** Tier 3 is not "the AI is responsible." A human team is always accountable for the policy, the escalation handling, and the audit. What changes is the *grain* at which the human is accountable — per run at tier 1, per checkpoint at tier 2, per policy at tier 3.
- **The success criterion changes shape at each tier.** Acceptance rate is the right metric for a copilot and a useless one for an autonomous agent (users do not "accept" tier-3 output; they get the outcome). Mis-matching the metric to the tier is a specific, common error.

## The three questions for step-level mapping

Pick any step in the workflow. Score it on three questions.

### Q1 — Verifiable right answer per run?

Can you tell, from the inputs and the output alone, whether this particular run was good? If yes, you can build an eval, and higher tiers become feasible. If no, tier 3 is a wall.

- **High (yes, cleanly).** Extraction tasks, classification into a known taxonomy, translation into a schema, retrieval against a source of truth.
- **Medium.** Summaries, drafts, synthesis where a human reviewer can score it against a rubric.
- **Low.** Judgement calls with no ground truth, taste-driven outputs, long-horizon synthesis across signals the model cannot see.

### Q2 — Bounded or open-ended?

Does the step have a clean definition of done, or does it unfold into other steps?

- **Bounded.** The input is defined, the output shape is defined, the exits are enumerated. Agents handle these.
- **Open-ended.** The step might need to delegate to another workflow, request information from a human, escalate to a different team. Policy, guardrails, and escalation design (see [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)) are the only way tier 3 survives.

Open-ended is not a disqualifier — it is a flag that the infra cost for tier 3 is higher than you think.

### Q3 — Blast radius if wrong?

If the model gets this step wrong and no human catches it, what breaks?

- **Low.** A draft gets slightly worse. A tag is wrong, user corrects it, nothing downstream notices.
- **Medium.** A user has a worse experience. The team spots the pattern in a weekly dashboard.
- **High.** Money moves. A customer sees output verbatim with your brand on it. A regulated decision is made. A contract is implied.

Tier 3 on high-blast-radius steps is a design project, not a roadmap bullet (see [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) on escalation and audit trails; see [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) on regulatory guardrails).

### The composite call

```
Pick the highest tier for which:
  - Q1 (verifiability) is at least Medium
  - Q2 (bounded) is at least mostly-bounded
  - Q3 (blast radius) is tolerable at the tier's HITL grain
Default to one tier LOWER than the ceiling you just found.
```

The "default to one lower" discipline is deliberate. Tier upgrades are cheap to run and expensive to undo in front of users; underestimating the tier at the strategy stage is the cheaper error.

## Worked example — a customer-support workflow

Take a customer-support SaaS whose users file tickets through a web form. The workflow today is tier 0 end-to-end: forms, round-robin routing, agents reading each ticket, replies typed by hand.

Decompose it into seven ordered steps and score each.

| # | Step | Q1 verifiable? | Q2 bounded? | Q3 blast radius | Today | 12-month target | Reasoning |
|---|---|---|---|---|---|---|---|
| 1 | Intake (user submits form) | High (schema) | Yes | Low | T0 | **T0** | A model here is theatre. Keep the form. |
| 2 | Deduplicate against existing tickets | High (match against DB) | Yes | Low | T0 | **T1 → T2** | Model is better than exact-match; move to tier 1 this quarter, tier 2 once eval is stable. |
| 3 | Classify into product area / severity | High (held-out eval set) | Yes | Medium (mis-route delays reply) | T0 | **T2** | Multi-label classification over a fixed taxonomy. Worth automating at tier 2 with a human-gated rare-class fallback. |
| 4 | Pull relevant context (docs, recent user activity, past tickets) | Medium (retrieval@k measurable) | Yes | Low (wrong context → worse draft, caught at draft) | T0 (agent doesn't do this) | **T2** | Retrieval + tool call. This is the tier-2 bet with the highest leverage; downstream drafts depend on it. |
| 5 | Draft reply | Medium (human-reviewer preference) | Yes | Medium (tone and accuracy matter) | T0 | **T2** | Model drafts, human reviews. Not tier 3 yet — voice/brand risk is live. |
| 6 | Review and send | Low (judgement) | No (may escalate, may edit) | **High** (customer-facing, verbatim) | T0 | **T1 → T2 at most** | Keep human-in-the-loop for the send. Tier 2 only once draft quality + a signed-off escalation policy are in place. For *recurring, boilerplate* reply types with a strict template, a narrow tier-3 slice is defensible. |
| 7 | Close out / follow-up | High (did the user respond "resolved"?) | Yes | Low | T0 | **T1 → T2** | Model drafts the follow-up prompt, human taps send until stability is proven, then tier 2. |

Three observations from the exercise.

- **The 7-step workflow has four distinct tier targets at twelve months, not one.** "Is support AI?" has no answer. "Which steps move tier?" has seven.
- **The step with the highest leverage is often retrieval, not drafting.** Step 4 is where the *quality* of steps 5-7 is determined. A team that invests in retrieval before drafting usually ships a better workflow than one that invests in prompting first.
- **At least one step stays at tier 0.** The intake form. Trying to move it (e.g., "chat-based intake") is a theatre risk (see [Chapter 2](02-ai-first-vs-ai-theatre.md)). Forms are good at being forms.

Three steps are tier 2. One is a candidate tier-3 slice. Three stay at tier 0 or tier 1. That is a realistic shape for a mature workflow. If every step moves to tier 3, you are not mapping; you are sloganing.

## The split-the-workflow move

The task-scale analogue in [mod-001 chapter 6](../mod-001-the-delegation-decision/06-per-task-type-defaults-for-a-pm-week.md) was "decompose the artefact and score the sub-tasks." At roadmap scale, the move is the same: a workflow is a stack of bets at different tiers.

Three practical consequences:

- **Roadmap items should name a step, not a workflow.** "Move ticket classification to tier 2 (eval-gated rollout to one product area in Q2)" is a roadmap item. "Make support AI" is not.
- **Each step move is its own bet** — with its own eval, its own kill criterion, its own build-vs-buy call (chapter 5). Bundling step moves into "the AI support initiative" hides the dependency structure that makes some of them land and some of them not.
- **Dependencies are visible.** Step 4 (retrieval) has to land before step 5 (draft) at tier 2 can hit its eval. Step 3 (classify) has to land before step 4 has a useful routing decision. The dependency graph *is* the sequencing (chapter 4).

## Triggers for a tier upgrade

A step earns a tier upgrade when:

- **Telemetry is stable.** The step has been running at the current tier long enough that the base-rate is understood, not inferred from a demo.
- **Eval is green with margin.** Not "it passed once." Passed the held-out set, including the adversarial slice, with a margin that will survive a vendor model upgrade.
- **Cost is steady.** Inference cost per step is not drifting in a way that breaks unit economics at projected volume (chapter 4).
- **User trust is built.** The user population expects the lower tier to work; a change in grain will not come as a shock.

## Triggers for a tier downgrade

And — a less-rehearsed move — a step earns a tier *downgrade* when:

- **Model regressions.** A vendor upgrade shifted behaviour and the eval harness caught it. Roll back the tier while you investigate. (The eval harness is from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md).)
- **Cost spike.** The pricing of the underlying model changed and per-run economics broke. See chapter 5 for mitigations; downgrade is one of them.
- **Reputational incident.** Users saw a bad output. Downgrade, communicate, re-build trust before upgrading again. Anti-pattern: silently keeping the tier the same and hoping.
- **Policy or regulatory change.** A new obligation makes the current grain untenable; drop to a tier with human-in-the-loop until the obligation can be met.

Tier downgrades are not failures. They are the planned response to the signals above. A roadmap that cannot downgrade is a roadmap that will eventually ship an incident.

## Where the agent *design* starts

Picking a tier is a strategy call. The mechanics that make a tier-3 agent actually work — autonomy knobs, HITL granularity, escalation triggers, audit trails, tool permissions — are agent design, not strategy. That is [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md). This chapter names the tier; mod-006 is how the tier is built.

Common error: writing "tier-3 autonomous agent for X" on the strategy doc and handing it to engineering without naming the escalation and audit policy. The design cannot be deferred all the way down; at a minimum, the roadmap should name the escalation shape and the audit requirements so engineering knows what they are designing for.

## Summary

- Four tiers: **deterministic / copilot / agent-assisted workflow / autonomous agent**. The user's seat, the accountability grain, and the right success metric all shift at each tier.
- A workflow is not one tier; it is a stack of tiers, one per step.
- Three questions per step: **verifiable right answer, bounded, blast radius.** Pick the highest tier all three allow, and default one tier lower.
- The split-the-workflow move: roadmap items name *steps*, not workflows. The dependency graph between step moves is the sequencing (chapter 4).
- Tier upgrades and downgrades are both planned. A roadmap that cannot downgrade is a roadmap that will ship an incident.
- Picking a tier is strategy. Making the tier work is agent design — [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md).

Next: [Chapter 4 — Sequencing Bets Across the Continuum](04-sequencing-bets-across-the-continuum.md).
