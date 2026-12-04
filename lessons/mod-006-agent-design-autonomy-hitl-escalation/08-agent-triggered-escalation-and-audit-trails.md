# Agent-Triggered Escalation and Audit Trails

> **Chapter 8 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

Two linked topics in one chapter. **Agent-triggered escalation** is the discipline of having the agent raise its own hand when it should not be acting unreviewed. **Audit trails** are the evidence the system leaves behind of every decision, so later review (internal or regulated) can reconstruct what happened. Neither is useful alone; together they are the paper trail that makes autonomy at tier 1 and tier 3 defensible after the fact.

## Motivation

A tier-1 (AI decides/performs) or tier-3 (AI acts/audits) agent is acting without a human on the critical path. The whole justification for that autonomy is that the agent is being accurate enough that the review-sampling cost is less than the throughput win. Two things must be true to keep that justification:

1. The agent flags its own uncertainty, budget overruns, and policy hits — so that review goes to the right subset, not a random one.
2. A complete record of every action exists, so that audit sampling, customer-complaint lookup, and regulatory inquiry can all reconstruct any single decision.

Teams that skip either of these tend to find out they skipped it from a lawyer or an incident post-mortem. The chapter installs both before you need either.

## Part 1 — Agent-triggered escalation

The principle: **an agent should propose its own escalation rather than relying on a human to catch problems after the fact.** The agent knows things the reviewer doesn't — its own internal confidence, its own tool budget, its own policy matches — and must surface them as signals the review surface (Chapter 7) can act on.

### The three canonical triggers

Three triggers cover most of what a well-run agent should raise its hand for. Your spec should name a concrete version of each, with a threshold, a source of truth, and a recalibration cadence.

#### Trigger 1 — Confidence under threshold

Fire when the agent's confidence on this decision drops below a specified level.

- **The metric.** Pick one and commit: model-returned logprob on the chosen output, a calibrated head trained on labelled outcomes, a downstream validator's confidence, or (most honest) a composite you can defend.
- **The threshold.** Pick a number. "0.65" or "0.80" is a product decision tied to the autonomy tier — lower threshold means more items pass without review (higher throughput, higher miss rate); higher threshold means more items escalate (safer, more reviewer load). Calibrate against the sustainable reviewer workload from Chapter 7.
- **Recalibration cadence.** The threshold drifts as model versions change, as the input distribution changes, and as the eval set grows. Review quarterly at minimum; more often if the backing model version changes or the business shifts the mix of traffic.
- **What the trigger emits.** A payload with the confidence score, the metric that produced it, the model version, and the input shape. Enough that a reviewer and later an auditor can see why this item was flagged.

Common failure: confidence thresholds set by vibe, never re-visited, that drift silently as model behaviour changes.

#### Trigger 2 — Tool-use budget exceeded

Fire when the agent has spent its allotted tool calls, seconds, or dollars on this task without converging.

- **The budget.** Pick a unit — tool calls is the most common, but seconds or dollars may fit better. State the number. "15 tool calls per task" or "60 seconds wall clock" or "$0.50 per task" are all concrete, defensible budgets.
- **The action at exhaustion.** Three options: stop-and-escalate (default; hand off with the partial state), stop-and-fail (return an error to the user, no human loop), or continue-with-annotation (keep going but flag the run for post-hoc audit). Stop-and-escalate is almost always right for tier-2 and tier-3 workflows.
- **What the trigger emits.** The run's tool-call history, the budget the run was given, the state at exhaustion, the step the agent was on when it ran out. A reviewer can decide whether to resume, abandon, or re-plan.

Common failure: no budget at all, so runaway loops burn dollars and quietly degrade latency. The budget is a correctness mechanism, not just a cost mechanism — a run that cannot complete in its budget is a run that should be reviewed, not a run that should be given more budget.

#### Trigger 3 — Policy-category match

Fire when the request or action matches a pre-flagged policy category that requires human review regardless of confidence or budget.

- **The category list.** Specify explicitly: what categories trigger this escalation? Common ones:
  - Legal or threatening language ("my lawyer will contact you," "I will report this to the FTC").
  - High-dollar actions (over $X, where X is policy-set per workflow).
  - Named sensitive customer segments (VIPs, at-risk churn accounts, named political or press contacts).
  - Named competitor references (where the response policy is "hand off to legal / comms").
  - Regulated topics (health claims, financial advice, immigration advice — whatever your industry's regulated-topic list is).
- **The source of truth for each category.** A policy document with an owner, not a prompt string. When legal adds a new category, where does it go, who updates the list, when does the agent pick it up?
- **Cadence of review.** Policy lists stale; review quarterly at minimum.
- **What the trigger emits.** The matched category, the specific text that matched, the policy version, and the full input that produced the match.

Common failure: policy categories hard-coded into the system prompt, never versioned, never reviewable. When legal asks "what are we flagging today?" nobody can answer.

### Why agent-triggered beats human-caught

Queues scale with signal quality, not with eyeballs. A review queue that gets 10% of traffic flagged with high-quality reasons (confidence 0.4, chargeback-language policy, over-budget) is a queue that can be worked through with care. A review queue that gets 50% of traffic flagged by a human spot-checking at random is a queue nobody can keep up with — and the hit rate on actual problems is worse, because the human doesn't have the signals the agent had.

The agent is the most informed party about its own run. Making the agent responsible for raising its own concerns is the only design that scales.

### Pressure-testing the rules

Three questions to pressure-test your escalation ruleset before shipping:

1. **What's the expected trigger rate per rule?** If every rule fires on 30% of traffic, the queue melts. Estimate the hit rates (sampling your eval set is enough), sum them, and check against the sustainable reviewer workload from Chapter 7. If the sum exceeds the budget, tighten thresholds or narrow policy categories before go-live, not after.
2. **What happens when two rules fire at once?** An item that is both low-confidence and policy-matched — which queue does it land in, which reviewer handles it, which SLA governs? Decide the precedence rule in advance.
3. **What do you miss?** Name at least one failure mode none of your rules catches. For most workflows, it's the "the agent was confident and wrong about something outside the policy list." That's a gap you accept, not a gap you ignore — write it down in the spec and watch for it in the sampled audit.

## Part 2 — Audit trails

Every agent action leaves a record. The record has two audiences — **internal review** (your team) and **external review** (regulators, customers through legal process, incident response). The design of the record must satisfy both.

### What every agent action logs

A minimum log entry for one agent run should contain:

- **Timestamp** (start, end, each tool call).
- **Agent identity** (name and semantic version).
- **Model version(s) used** (every model call the gateway served, with provider and specific version).
- **Inputs received** (or hashes of inputs, if PII redaction requires it — but the hash must be reproducible so a later reviewer can confirm which input this was).
- **Tools invoked** (name, parameters, result or error, latency, cost per call).
- **Decisions made** (classification label, confidence score, action taken or proposed).
- **Escalation status** (did any trigger fire? which? what payload did it carry?).
- **Reviewer handling** (if a human saw this: who, when, what action they took, any reason-code or edit).
- **Final outcome** (action completed successfully / failed / rolled back / abandoned).
- **Cost** (total tokens, total dollars).

Enough that a later reviewer — minutes, days, or years later — can reconstruct the decision without needing to re-run the agent.

### Two audience tiers

#### Internal review

Your PM, engineering, QA, incident-response, and support teams. They need:

- Structured logs, searchable by run id, user id, customer id, outcome, and trigger.
- Correlation across runs (user X had three runs today, which ones escalated and why).
- Dashboards for the common questions (daily volume, escalation rate by rule, reviewer approve/edit/reject rates, model-version mix).
- Access controls that let support see enough to help a customer and keep legal from seeing more than they should.

This is table-stakes observability. The point is not sophistication — the point is that someone asking "what happened on run #88230" gets a clear answer in minutes, not days.

#### External review

Regulated-industry audits, legal discovery, customer data requests. Shape changes depending on which regime applies to the product:

- **Model-risk management in financial services** (SR 11-7 in the US).<!-- needs-research: confirm SR 11-7 remains the canonical Fed guidance for model risk management and the current URL on federalreserve.gov --> Expects documented model development, validation, ongoing monitoring, and specific inventory of models in use. For an agent: which models, which versions, what validation was done, what ongoing monitoring runs.
- **High-risk systems under the EU AI Act.** Article 12 requires automatic recording of events over the lifetime of the system; Article 14 requires effective human oversight. Both specify shape; neither specifies "how" — that's where the audit trail design lives.<!-- needs-research: confirm the EU AI Act Regulation (EU) 2024/1689 article numbers and canonical URL on eur-lex.europa.eu -->
- **Health-information handling** under HIPAA (US) — logging access to protected health information with retention and access-control requirements.<!-- needs-research: confirm HIPAA audit-trail requirements for AI systems touching PHI -->
- **Sector-specific norms** (credit decisions, employment decisions, housing — each with its own regulatory expectations on auditability).

The PM's job is **not** to implement the compliance. The PM's job is to:

1. Know which regime applies to the product.
2. Specify the audit-trail fields and retention periods that regime requires, ideally after talking to legal or a compliance officer.
3. Verify in review that engineering's implementation matches the specification.

Deeper framing of these regimes lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md); this chapter is specifying the agent-level artefact that feeds into that framing.

### Where the logs live

Three decisions to pin down with engineering:

- **Storage.** Where do logs go, how long are they retained, how are they protected? Retention is often set by regulation (seven years is common in financial contexts<!-- needs-research: confirm typical regulated retention periods by sector -->) or by internal policy. Tamper-evidence matters more for regulated contexts than for internal ones.
- **Access.** Who can query the logs? Support can see the run shape but not raw PII; legal can see everything with a documented request; the agent's PM can see aggregate but not individual by default. The access policy is a product decision in that different access is different liability.
- **Export and format.** When a regulator or a customer legal request asks for "everything about this interaction," what's the export, and in what format? The engineering team should not be improvising this during an incident.

### The hand-off

PM specifies: what fields log, where logs live, who reads them, retention. Engineering implements the logging pipeline, the storage, the access controls, the export. Same division of labour as the rest of the module.

## Putting the two together

Escalation rules and audit trails are two sides of the same discipline. Escalation rules shape the signal that goes to a human in real time; the audit trail is the record every escalation (and every non-escalation) leaves behind. An escalation without an audit trail is an unreviewed action; an audit trail without escalation rules is a log of silent drift.

A tier-1 agent *can* ship, defensibly, if:

- Its escalation rules route the right subset of runs to human review.
- Its audit trail captures every run so that a sampled audit (and any later inquiry) can reconstruct what happened.

Without either, tier-1 is a liability waiting to surface.

## Summary

- **Agent-triggered escalation**: three canonical triggers — confidence under threshold, tool-use budget exceeded, policy-category match. Each needs a concrete threshold, source of truth, and recalibration cadence.
- Pressure-test the ruleset before shipping: expected trigger rates, precedence between rules, failure modes the rules don't catch.
- **Audit trails** carry both internal review and (where applicable) external/regulated review. Specify fields, retention, access.
- The PM specifies what must be logged and which regime applies; engineering implements the pipeline. Deeper regulatory framing lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).

Next: [Chapter 9 — Common Mistakes and What Mod-006 Does Not Cover](09-common-mistakes-and-what-mod-006-does-not-cover.md).
