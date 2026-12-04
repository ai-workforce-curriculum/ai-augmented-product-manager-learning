# The 90-Day Model-Upgrade Cross-Org Walk

> **Chapter 8 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

The scenario at the end of [Module 00](../00-your-relationship-to-the-model/README.md) is that your vendor ships a new frontier-model version and deprecates the one you run in production in 90 days. Nobody owns this end to end. Each of the six sibling orgs owns a line; if any one line is skipped, the upgrade fails in a way the others cannot see from where they sit.

This chapter is the working walk-through of that scenario from your side. What you (AI Workforce) own. What you hand AI Engineering, AI Infrastructure, and AI Governance. What you expect back from each. The timeline, the handoffs, and the two failure modes the walk is built to prevent.

The other sibling orgs (AI Startup, ML Engineering) also play; they are referenced but not deeply detailed, because this is a PM-side chapter.

## The two failure modes the walk prevents

**Failure mode 1: the silent regression.** The new model is adopted on schedule, passes the offline eval, and ships. Three weeks in, customers notice a specific class of output is worse. The eval did not cover that class because the eval was designed against the old model's weaknesses. The upgrade "succeeded" in every org's dashboard and regressed in the product.

**Failure mode 2: the missed deprecation.** The old model is deprecated; the pod did not cut over because the eval for the new model was never finished; production falls over on the deprecation day. An incident response ensues; the team adopts the new model under pressure with none of the preparation.

The walk is designed to make both of those visibly expensive to fall into, which is how a 90-day timeline survives the four other fires that show up during it.

## What AI Workforce (you) owns

The Module 00 line is: *re-check the everyday workflows built on the old model (prompts, review habits, team playbooks), spot where output quality shifted, and update the guidance people actually follow.*

That sentence is doing a lot of work. Unpacked into real deliverables for a PM:

1. **An inventory of every production AI feature and workflow that depends on the deprecated model.** The feature, the surface the user sees, the autonomy tier, the escalation triggers, the eval that gates it, the people who look at its output. Living doc; updated as features ship.
2. **A read, feature by feature, on how sensitive each one is to a model swap.** Most product-layer code is largely model-agnostic. The sensitive parts are the ones built on specific quirks of the old model — prompt structures tuned to its instruction-following patterns, agent flows calibrated to its tool-use reliability, eval sets written with its failure modes in mind.
3. **An eval-rerun plan per feature,** coordinated with AI Engineering. On which eval set, against what target, on which timeline. For each feature, a go/no-go on whether the new model can be adopted at the current autonomy tier, or whether the tier needs to shift.
4. **A communication plan for internal users,** for AI-augmented workflows your team owns (not customer-facing features). Which habits change, which do not, when the cutover happens, what the fallback is.
5. **A communication plan for named-account customers,** for forward-deployed deployments. The customer gets told about the swap, the expected changes, and the monitoring plan — before the swap, not after. This is the [Chapter 7](07-the-forward-deployed-pm-shape.md) disclosure-is-the-deposit move at scale.
6. **The go/no-go call for each feature, on the cutover date.** You do not make this call alone — AI Engineering, AI Governance, and the pod's engineering lead sign the same decision — but you are the one convening it.

## What you hand each sibling org

Four handoffs. Each one has a specific artefact that lands on the counterpart's desk.

### To AI Engineering

**What they own.** Re-run product evals, re-tune prompts and tool definitions that regressed, roll the new model out behind a flag with a rollback path.

**What you hand them.**

- The inventory from deliverable #1 above, with product-shape context on each feature.
- The eval sets, with the slices that must not regress and the hallucination budgets from [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md#the-hallucination-budget-pattern).
- The autonomy-tier call per feature. If the new model shifts the eval numbers enough that a tier should change, you want the engineering team to surface it at the eval rerun, not at launch.
- A priority ordering — which features cut over first, which wait, which might not cut over at all.

**What you expect back.**

- Per-feature eval readings on the new model, on the specified eval set, broken out by slice.
- Flagged regressions with a proposed mitigation (prompt tune, tool-definition change, retrieval rework, autonomy-tier shift, HITL addition).
- A cutover plan with rollback.

**Typical peer at this handoff.** The applied / agentic AI engineer leading the pod, and in larger orgs the AI eval engineer.

### To AI Infrastructure

**What they own.** Stand up serving for the new version, capacity-plan GPUs or rate limits, shift traffic gradually, watch latency, error, and cost dashboards.

**What you hand them.**

- Per-feature latency and cost envelopes from the specs (see [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md)).
- The expected production traffic shape per feature — peaks, slices, time-of-day.
- The fallback behaviour on infrastructure failure (which features can tolerate which kinds of degradation; which cannot).

**What you expect back.**

- Cost and latency readings on the new model at the production traffic shape.
- A rate-limit and capacity plan for the cutover window.
- A rollback mechanism and the time-to-rollback SLO.
- Alerts on cost, latency, and error-rate drift.

**Typical peer at this handoff.** The AI/ML Platform Engineer or similar infra-side counterpart (nearest counterpart per Module 00).

### To AI Governance

**What they own.** Re-run risk and safety evaluations on the new version, update the model inventory and documentation, and sign off (or block) the release.

**What you hand them.**

- Per-feature autonomy-tier spec and audit-trail documentation.
- The hallucination-budget commitments and the slices where they must hold.
- Any AI-disclosure obligations at the user surface (from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md)).
- Named-account deployment specifics where a customer's regulatory posture (e.g. regulated vertical) requires a bespoke review.

**What you expect back.**

- A go/no-go per feature from a governance read of the new model.
- A list of conditions that, if the new model regresses on them, re-open governance review.
- An updated model card / inventory entry you can reference internally and externally.

**Typical peer at this handoff.** The AI Agent Governance Engineer or similar (nearest counterpart per Module 00).

### To AI Startup (business side)

**What they own.** Decide whether the upgrade is worth it now: cost, customer commitments, roadmap. Tell customers what changes and when.

**What you hand them.**

- Per-feature expected cost delta (from AI Infrastructure's reading) and quality delta (from AI Engineering's eval rerun).
- Customer-commitment exposure: which features are in a signed deal, which are in a QBR promise, which are in an SLA.
- A recommendation on timing: cut over on the deprecation date? Early? Late? Per-feature phased?

**What you expect back.**

- The business decision on cutover timing per feature.
- The customer-comms strategy (who tells which customer, what, when).
- The commercial decisions on anything that costs more or less under the new model.

**Typical peer at this handoff.** The business-side PM leadership — VP of Product, CPO, or the operations-governance peer for startups (Startup Operations & Governance per Module 00).

### To ML Engineering

Included for completeness; most PM teams at L30 have a lighter handoff here than the four above, but it exists.

**What they own.** Re-validate any fine-tunes, distillations, or in-house models that depended on the old version, and benchmark the new one on the team's own data.

**What you hand them.** The list of features that use fine-tunes or distillations, and the data slices each one is tuned against.

**What you expect back.** Whether the fine-tunes still apply to the new base, whether a re-tune is needed, and the timeline for either.

**Typical peer at this handoff.** The AI Data Engineer or similar ML-side counterpart (nearest counterpart per Module 00).

## The 90-day timeline

Days are indicative — the shape matters more than the exact spacing. Adjust to the actual deprecation date and the size of your inventory.

### Days 0–7: inventory and sensitivity read

- Lock the inventory of production AI features/workflows on the deprecated model.
- Score each one for model-swap sensitivity (low / medium / high).
- Share the list with AI Engineering, AI Infrastructure, AI Governance, and business leadership. Name who owns each line.

### Days 7–21: eval readings on the new model

- AI Engineering runs each feature's eval set against the new model. Per-slice readings land.
- You classify features into three buckets: *clean swap* (passes eval at current target), *swap-with-mitigation* (passes with a prompt/tool/retrieval change), *swap-blocked* (fails eval, needs product-shape change or does not cut over).
- Infrastructure runs cost and latency readings on the production traffic shape.

### Days 21–45: mitigations land

- Engineering ships the prompt/tool/retrieval changes for the swap-with-mitigation features.
- Governance signs off per feature as it clears eval.
- For swap-blocked features, you convene the product-shape decision: re-scope, add HITL, delay beyond the deprecation date with a rollback path, kill the feature.
- Customer comms draft lands for forward-deployed accounts.

### Days 45–75: shadow traffic and staged cutover

- New model runs in shadow (or behind a flag at 1%, 5%, 25% traffic) on each feature.
- Dashboards watched. Rollback triggers calibrated.
- Named-account customers briefed. Internal users briefed.
- Final governance go/no-go per feature.

### Days 75–90: cutover

- Traffic shift completes per feature.
- Post-cutover dashboards watched daily for the first week, weekly thereafter.
- A retrospective at day 85 captures what the walk got right and wrong — input to the next upgrade, because there is always a next upgrade.

## Convening the cross-org call

The one-hour weekly standing meeting from day 0 to day 90. Not a long one. The point is not to work through the detail — the detail lives in each org's own rituals — but to surface the handoffs that are slipping.

**Attendees.** AI Workforce PM (you, convener). AI Engineering lead. AI Infrastructure lead. AI Governance counterpart. Pod engineering lead. Business-side PM if commercial decisions are open.

**Standing agenda.**

1. Inventory delta since last week (features added, removed, re-scoped).
2. Eval readings since last week, by bucket (clean / mitigation / blocked).
3. Infrastructure readings (cost, latency, rate-limit risks).
4. Governance signoff status per feature.
5. Named-account comms status.
6. Decisions needed this week.

**What not to do.** Turn it into a status report where every attendee reads from their own tracker. The meeting earns its keep by surfacing *interactions between org lines*. "Infrastructure says the new model is 2x cost at peak; Engineering says the eval readings assume cost is irrelevant — we need to decide." That decision happens in the meeting; a status-report cadence misses it until week eight.

## What to tell the user

For user-facing AI features, the model swap is a product-shape event, which means the disclosure question from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) applies. Three heuristics:

- **No user-visible shape change: silent cutover.** The model is a different version; the output shape is the same; the quality on the user's slices is the same or better. No disclosure needed beyond the internal product changelog.
- **User-visible quality improvement: optional disclosure.** The model is better on the thing the user cared about. A release note is appropriate; a push notification is overkill.
- **User-visible quality change on a sensitive slice: disclose.** A regulated-vertical slice got worse on a specific metric; a hallucination budget shifted; a feature moved autonomy tiers. Disclose before cutover, with the shape and the mitigation.

A principle: the model-identity statement in the spec (from [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md)) is internal; the *impact* of changing it is what the user sees. Disclose impact, not identity.

## Common failure modes during the walk

- **The feature that nobody evaluates because it is "stable."** Stable features often depend on specific old-model quirks. They are first on the regression list, last on the eval list. Flag them in week 1.
- **The pod that treats the swap as an infrastructure task.** Cutover timing then ignores eval readings; the swap ships on the day the infra was ready and the quality lands where it lands. Hold the go/no-go at the feature level, convened by you.
- **The forward-deployed account that learns about the swap from a shipped change.** Guaranteed trust-collapse. Named-account comms happen in weeks 2–5, not weeks 11–12.
- **The governance review that lags because nobody sent the autonomy-tier doc.** Govern-blocked features at week 10 are a crisis; at week 3 they are a scope decision. You own the send.
- **The vendor slips the deprecation deadline.** Treat the slip as a gift, not a reason to pause. Keep the schedule; absorb the extra margin into the cutover week where you want the most buffer.

## Summary

- The 90-day model-upgrade walk is a six-org coordination problem. AI Workforce owns the workflow-side recheck, the per-feature inventory and sensitivity read, the priority ordering, the forward-deployed customer comms, and the go/no-go convening.
- You hand AI Engineering a priority-ordered inventory with evals and autonomy-tier calls; AI Infrastructure the latency/cost envelopes and traffic shapes; AI Governance the autonomy-tier spec and disclosure obligations; AI Startup (business) the cost/quality deltas and customer-commitment exposure; ML Engineering the fine-tune dependencies.
- The timeline runs inventory (week 1) → eval readings (week 1–3) → mitigations (week 3–6) → shadow / staged cutover (week 6–11) → full cutover (week 11–13) → retrospective.
- A one-hour weekly cross-org standing meeting is the coordination surface. The meeting earns its keep by surfacing interactions between org lines.
- Disclose impact to users, not model identity. The question is what changed for them, not what model you swapped.

Next: [Chapter 9 — Common Mistakes and What Mod-010 Does Not Cover](09-common-mistakes-and-what-mod-010-does-not-cover.md).
