# The Deterministic-vs-Agentic Conversation In-Flight

> **Chapter 5 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

[Mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) teaches the autonomy-tier call at design time: pick the tier, specify the agent's five-slot surface, author the escalation rules. This chapter is about the same call made mid-sprint, at standup, in a code review, in a Slack thread — where the design-time decision quietly drifts and the pod ends up shipping something with a different shape than was specified.

The in-flight version is harder because the stakes are lower per-incident and the drift is cumulative. Nobody announces "I'm redesigning this as an agent." The LLM call gets a tool, then the tool gets a retry, then the retry gets a planner, then the sprint ships a thing that looks like the original spec and behaves like a different product.

## Why PMs are the right line of defence

Engineers in an AI pod are optimising for the next milestone — the eval bump, the latency drop, the feature closure. Drift toward agentic (or back toward deterministic) often looks like local progress. The PM is the role positioned to see the drift against the original spec, because the PM is the role that wrote the original spec.

This is not a trust question. It is a vantage-point question. The engineer looking at the next commit doesn't see the compounding shape change; the PM looking at the sprint's shipped artefacts across the week does.

## The two drift directions

### Drift 1: deterministic → agentic

**What it looks like.** A workflow specified as a deterministic pipeline with an LLM call picks up a tool. Then the tool gets a retry. Then the retry gets conditional logic about *which* tool to use. By the end of the sprint the "LLM call" is a mini-agent selecting among tools, and nobody re-ran the autonomy-tier call.

**Why engineers do it.** It solves a real problem — the deterministic pipeline keeps failing on edge cases, and giving the model a tool looks like the obvious fix. It usually is the right fix *locally*. It is often the wrong fix *for the autonomy-tier call that was made at design*.

**The question that catches it.** "We specified this as 'AI acts, human audits' with no tool access. The commit from yesterday adds a tool. Does the human audit still catch what we expect it to catch, or do we need to re-run the tier call?" (The autonomy-tier framework is in [mod-006, Chapter 2](../mod-006-agent-design-autonomy-hitl-escalation/02-the-four-autonomy-tiers.md).)

### Drift 2: agentic → deterministic

**What it looks like.** A workflow specified as a true agent with planning gets constrained one capability at a time to make it testable. The planner gets replaced with a routing table. The multi-step trajectory gets collapsed to a single LLM call. By the end of the sprint the "agent" is a deterministic pipeline with an LLM call in it, and the eval set that was designed for agent behaviour is now scoring the wrong thing.

**Why engineers do it.** Agent behaviour is hard to evaluate reproducibly; the deterministic shape makes CI tests pass. Latency is also usually better. It is a reasonable local move that a PM has to catch *as a product-shape question*, not as a reversal of an engineering decision.

**The question that catches it.** "We specified this as an agent with planning because we wanted to handle the long-tail queries we couldn't enumerate. The routing table we added handles the enumerable ones; does the long tail still land on the planner, or did we just quietly scope those out of the feature?"

### The pattern both directions share

Both directions are the same mistake: the engineer solves a specific technical problem with a design change, and the design change has product-shape consequences the PM would raise if the PM saw it framed as a design change instead of as a commit.

The in-flight conversation is not about whether the engineer's local change is right. It is about whether the design change it implies is worth re-running the autonomy-tier call for.

## The in-flight question set

Keep these four questions on an index card. Ask at least two of them a week — at standup, in a code review, in a design-doc pass, whenever a change shows up that smells like a shape-shift.

### Q1: Does the tool-access surface still match the autonomy tier?

"The tier call we made says X. The code now does Y with tools we didn't list in the five-slot. What is the audit trail for the Y path and does it meet the governance review ([mod-009](../mod-009-responsible-ai-at-product-scope/README.md)) we signed off on?"

### Q2: Does the review surface still catch what we said it would catch?

"The review surface was designed around outputs of shape A. The new outputs are shape B. Is the reviewer going to notice when B is wrong, or does the review surface need to change to match?"

The human-review-as-a-product pattern is in [mod-006, Chapter 7](../mod-006-agent-design-autonomy-hitl-escalation/07-the-human-review-surface-as-a-product.md). Check against that spec, not against the current implementation.

### Q3: Does the eval set still score the behaviour we care about?

"The eval set was written for a workflow that did X. If the workflow now does Y, are we still scoring the thing the user cares about, or are we scoring the old thing by habit?"

This is the mod-002 feedback loop. An eval set that doesn't track the current product shape is the slowest, most invisible way for an AI pod to drift into shipping the wrong feature.

### Q4: Does the escalation path still fire on the right conditions?

"Our escalation triggers (confidence-under-threshold, tool-budget-exceeded, policy-match) were calibrated against the old design. If the design has shifted, are the triggers still catching the events we want escalated, or have they gone silent on the new failure modes?"

Silent escalation is the worst kind. Engineers notice a crash; they rarely notice an alert that stopped firing.

## Where to put the question

The in-flight conversation is a product-shape conversation, not a blocking review. Four good surfaces:

- **In the sprint review meeting,** when the demoed artefact is visibly different from the spec. "The demo shows the model using the invoice-lookup tool. We specified no tool access. Walk me through the reasoning for adding it."
- **In the Slack thread on the pull request,** if your team reviews PRs that way. "Design-shape question on this PR, not blocking: does this still satisfy the 'AI acts, human audits' tier call we made?"
- **In the weekly retro,** as a standing item when a drift has accumulated over multiple sprints. "We've added three tools to this pipeline over the last four weeks. Is this still the workflow we specified, or have we drifted toward agentic by accretion?"
- **In a short "design integrity" check** every third or fourth sprint, where the PM walks the current implementation of each AI feature against its original five-slot spec and flags the gaps. This is where cumulative drift gets caught before it ships.

Not a good surface: raising it in the first standup after discovering it, as a correction, before you have had time to think about whether the drift is right. The engineer who made the change has a local reason that is probably good; your job is to decide if the local good is worth the design shift, not to roll the change back reflexively.

## When the drift is right

Sometimes the drift is the right call. The engineer discovered something during implementation — the deterministic pipeline genuinely cannot handle a slice that matters, or the agent planner is genuinely unreliable for a use case nobody tested at design. The right PM response in those cases is not to roll back the change; it is to:

1. **Re-run the autonomy-tier call** with the new information.
2. **Update the spec** so the deployed shape matches the documented shape.
3. **Update the eval set** to score the new behaviour.
4. **Update the review surface** so reviewers see the right outputs.
5. **Update the escalation triggers** to fire on the new failure modes.
6. **Re-check the governance review** from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) if the autonomy tier changed.

Six steps looks heavy; in practice it is a 90-minute design-integrity session with the lead engineer and a document edit. The weight is the point — the weight is what keeps the design shift deliberate instead of accidental.

## The three in-flight antipatterns

- **"We'll decide after the sprint."** The sprint already decided. The spec is already stale. Decide now or decide to accept the drift explicitly.
- **"The engineer owns the implementation; I don't want to meddle."** Implementation is the engineer's; *shape* is the pod's. The PM is the only person watching the shape across commits, sprints, and features.
- **"We'll just update the spec at the end."** The spec that lives in a doc updated at the end is a document; the spec that lives in the eval, the review surface, and the escalation triggers is a product. Update those four together or not at all.

## Reading the pod's drift tendency

Pods drift in a direction, and the direction is usually a function of who holds the pen. A pod heavy on applied AI engineers coming from classical systems backgrounds tends to drift toward deterministic (more routing, fewer planners). A pod heavy on researchers or engineers from agent frameworks tends to drift toward agentic (more tools, more planning, broader scopes). Neither is wrong; both are drift.

Know your pod's tendency. If every design-integrity check surfaces a drift in the same direction, the tendency is real. Factor it into how you write the next spec — be explicit about the tier call, name the tools that are *not* allowed, name the planning the agent must *not* do.

## Summary

- The autonomy-tier call made at design drifts in the sprint, in two directions: deterministic picks up tools and becomes agentic, or agentic sheds planning and becomes deterministic. Both drifts are usually locally reasonable and globally shape-changing.
- The PM is the role positioned to see the drift against the original spec. Keep the four in-flight questions (tool-access, review surface, eval coverage, escalation triggers) on an index card.
- Raise the drift at the right surface — sprint review, PR comment, retro, design-integrity check — not in a reflex correction.
- When the drift is right, re-run the autonomy-tier call and update the four downstream artefacts: spec, eval, review surface, escalation triggers. Six steps keeps the shift deliberate.
- Pods drift in a direction; know yours and write next sprint's spec to resist it.

Next: [Chapter 6 — Engineer-Agent Collaboration Norms](06-engineer-agent-collaboration-norms.md).
