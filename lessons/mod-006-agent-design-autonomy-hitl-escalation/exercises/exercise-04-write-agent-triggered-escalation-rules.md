# Exercise 04: Write Agent-Triggered Escalation Rules

**Module:** [Module 06: Agent Design — Autonomy, HITL, and Escalation](../README.md) · **Time:** 60–90 minutes · **Output:** escalation rule table + audit-log schema + over-escalation pressure test

## Problem statement

Chapter 8 installed the three canonical escalation triggers (confidence under threshold, tool-use budget exceeded, policy-category match) and the audit-trail requirements that hang off them. The exercise is to write the actual rule set for one agent — concrete enough that an engineer could encode each rule as a test-able condition and a QA reviewer could write eval cases against it.

The exercise also forces you to sit with the trade-off between escalating more (safer, higher queue load) and escalating less (faster, more drift risk). That trade-off is a product call; this exercise is where you make it, explicitly, with numbers you can defend.

## Prerequisites

- [Chapter 8](../08-agent-triggered-escalation-and-audit-trails.md) (agent-triggered escalation + audit trails).
- Your Exercise 02 spec, or another agent specification of your own choosing. The escalation path you sketched in slot 4 of Exercise 02 is the starting point; this exercise expands each trigger into a complete rule.
- Your Exercise 03 review surface — each rule's payload needs to land as something the surface can render.

## Steps

1. **Pick your agent.** Name the agent and attach a one-sentence job description (from Exercise 02 slot 1 if applicable).
2. **Write at least one rule per canonical trigger.** For each rule, specify six fields in a row of a rule table:
   - **Trigger id** — a short identifier so you can reference it elsewhere (e.g., `conf-below-065`, `budget-15-calls`, `policy-chargeback-language`).
   - **Trigger condition** — a testable-as-a-unit-test expression (not natural language). *"model_confidence < 0.65"*, *"tool_call_count >= 15"*, *"regex-match on chargeback-language patterns in ticket body"*. If a human cannot look at the condition and know whether it fires on a given run, it is not specific enough.
   - **Threshold / parameters** — the specific number(s). For confidence: the number and the metric that produces it. For budget: the unit (calls / seconds / dollars) and the number. For policy: the specific pattern list and the source-of-truth document.
   - **Action at firing** — stop-and-escalate / stop-and-fail / continue-with-annotation. The default for tier-2 and tier-3 workflows is stop-and-escalate.
   - **Target queue / surface** — where the item lands when this trigger fires. Reuse the surface from Exercise 03 where applicable.
   - **Audit payload** — the specific fields the audit trail captures when this rule fires. At minimum: trigger id, inputs-hash, model-version, confidence (or budget state, or matched pattern), timestamp, run id.

   Fill at least one row per canonical trigger (confidence, budget, policy). Policy rules should have at least three distinct categories enumerated — this is where regulated-topic handling lives.

3. **Add one agent-anticipated rule not on the canonical list.** Something specific to your workflow that benefits from being surfaced — a known-customer-complaint match, a VIP-customer segment detection, a weekend-off-hours dispatch policy, a mention of a pending incident in the request text. Name it, specify the trigger as above, and write one sentence on why this is a rule-that-the-agent-should-raise rather than a check-the-human-should-do-later.
4. **Draft the matching audit-log schema.** One block (JSON Schema shape or a labelled list — either is fine) naming every field every audit-log entry carries, regardless of which rule fired. From Chapter 8's minimum list: timestamp, agent identity and version, model version, inputs (or hashes), tools invoked with parameters/results, decisions made with confidence, escalation status, reviewer handling if any, final outcome, cost. Call out which fields may be redacted under PII handling and which must remain unredacted for the audit to be useful.
5. **Pressure-test for over-escalation.** For each rule you wrote, estimate the expected trigger rate (fraction of total traffic that fires this rule). Order-of-magnitude estimates are fine — sample your eval set, extrapolate from a prior workflow, or reason from policy coverage. Sum the expected trigger rates:
   - If two rules can fire on the same item, decide the precedence rule in advance (which queue does it land in?).
   - If the total trigger rate exceeds the reviewer-workload budget from your Exercise 03 surface, name which rule(s) to tighten.
   - If the total rate is suspiciously low (< 5% of traffic), check whether a real regression would fire these rules at all — rules that never fire are rules that silently drifted out of calibration.
   Write this as a short paragraph with the numbers in it. Rough numbers are better than no numbers.
6. **Decide the recalibration cadence.** For each rule, name when and by whom the thresholds / pattern lists / categories get reviewed. Quarterly is the default; name specific triggers for off-cycle review (model version upgrade, policy change, incident).

## Starter guidance

- **Test-ability beats readability.** A condition like "the agent is unsure" reads well and is useless to an engineer. "Model-returned logprob on chosen class < -0.5" is the same idea, specified. Prefer the second form everywhere.
- **Thresholds need a source.** Don't pick a confidence threshold out of the air. Either (a) pick based on your eval set — the threshold at which precision crosses a specified bar — or (b) pick a starting value and explicitly mark it for recalibration in the first 30 days. Both are defensible; a vibes-picked threshold with no plan for calibration is not.
- **Policy lists live in documents, not prompts.** If your policy rule says "match on the chargeback-language patterns," the patterns live in a versioned document with an owner. Name the document (even if it's a placeholder — `POLICY-CBK-v1.md`). Hard-coding the list in the agent's prompt is the anti-pattern.
- **One canonical trigger missing per spec is a red flag.** If your agent has no confidence trigger, your confidence metric is probably wrong (or missing). If your agent has no budget trigger, your orchestrator is probably going to runaway-loop at some point. If your agent has no policy trigger, you are probably going to find out about a regulated-topic failure from legal.
- **Watch for rule interaction.** Two rules that both fire on 40% of traffic sum to 80% of traffic flagged — which melts the queue. Precedence matters; design it before build, not after.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **At least one rule per canonical trigger category** (confidence, budget, policy), each with all six fields filled in the table.
- **Policy rules enumerate at least three specific categories** with a source-of-truth document for each.
- **One agent-anticipated rule** is included, with the one-sentence justification.
- **Audit-log schema** present with at least the minimum fields from Chapter 8, with redaction notes where applicable.
- **Over-escalation pressure test** has numeric estimates (rough is fine), a sum across rules, and a calibration decision — either tightening or an explicit accept of the current rate.
- **Recalibration cadence** is specified per rule.

## Stretch goals

- **Trace a rule-firing end to end.** Pick one rule. Walk through: trigger fires → audit log entry → review surface item (Exercise 03) → reviewer takes an action → learning loop (eval case / policy rule / spec amendment). What specific data moves at each hop? Where does it live afterwards? If any hop is a black box, that's your next design task.
- **Design the rule-change review.** When a PM wants to drop a confidence threshold from 0.65 to 0.55, who reviews that change before it ships? What evidence do they look at? This is model-risk-management thinking at the agent level; cross-link [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md) if you have read it.
- **Simulate a regression.** Pick a plausible failure (the model version upgraded, your calibration drifted, so now 30% of items fire the confidence trigger instead of 8%). What breaks first — the review queue, the audit storage, the reviewer SLA, customer response time? Name the three signals you would watch to catch this in production and name where each signal would surface.
- **Trade with a peer.** Hand your rule table to another PM. Ask them to find one rule that is either (a) going to over-fire, or (b) going to under-fire and miss a real failure mode. If they find one, that's the one to tighten before it ships. If they find none, either your rules are well-calibrated or the peer is being polite — assume the second until proven otherwise.

## Keep it

The rule set and audit schema are the fourth artefact in the stack. You now have — across four exercises — a decomposed workflow, a five-slot spec, a review surface, and the full escalation + audit design for one agent. The whole stack should be legible to a working engineer as the input to a build. If it isn't, the gap is in one of the four artefacts; find it, patch it, and run the stack by a peer or an engineer directly for calibration.
