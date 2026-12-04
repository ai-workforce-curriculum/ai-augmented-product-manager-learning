# Exercise 02: Five-Slot Agent Spec for One Workflow

**Module:** [Module 06: Agent Design — Autonomy, HITL, and Escalation](../README.md) · **Time:** 90–120 minutes · **Output:** a complete five-slot spec + known-weaknesses paragraph

## Problem statement

The five-slot spec from [Chapter 5](../05-the-five-slot-agent-spec.md) is the PM's primary output artefact for this module. The exercise is to write one for a real agent — complete enough that four readers (another PM, an engineer, a QA reviewer, a support lead) could each pick it up and know what's theirs to do.

This exercise sits downstream of Exercise 01. You already have a decomposed workflow; now you pick one step inside it and specify the agent that would run that step.

The hard part of this exercise is not slot 1 or slot 2 — most PMs can draft a job description and a tool list. The hard parts are slots 3 and 4 (decision boundaries and escalation path). Those are the slots that get skipped in prose-style PRDs and that determine whether the agent ships safely or silently mis-handles the long tail.

## Prerequisites

- [Chapter 5](../05-the-five-slot-agent-spec.md) (the five-slot spec).
- [Chapter 3](../03-deterministic-workflows-vs-agentic-approaches.md) (deterministic vs. agentic) — you will pressure-test the spec against the "do we need an agent at all?" heuristic in step 5.
- The decomposed workflow from [Exercise 01](exercise-01-place-ten-workflow-steps-on-the-autonomy-tier-ladder.md). If you have not done Exercise 01, do that first — the spec requires a workflow context you have already thought about.

## Steps

1. **Pick one step.** From your Exercise 01 workflow, pick a single step where the autonomy tier is tier 1 or tier 2 (the two tiers where an agent is genuinely doing work). Avoid tier 4 (no agent) and be cautious about tier 3 (act-then-audit) for a first spec — tier 3 is often the right tier in production but is harder to specify well without an audit pipeline already in place.
2. **Write slot 1 — Job description.** One short paragraph. Name the outcome, the audience, and the operating window. If your draft reads like a system prompt ("You are a helpful…"), rewrite it as an outcome statement.
3. **Write slot 2 — Tool access.** Three sub-lists:
   - *Read-only tools* (named, with their purpose).
   - *Write tools* (named, with read/write semantics and whether they fire immediately or produce a draft for review).
   - *Explicitly off-limits* tools (named — not "everything else," but the specific tools someone might wire in that this agent should not touch).
4. **Write slot 3 — Decision boundaries.** Three sub-lists:
   - *Decides itself* (in-scope requests the agent handles without deferral).
   - *Defers* (in-scope requests where the agent has an opinion but must hand off anyway — e.g., legal-flagged language, high-dollar actions, below-confidence outputs).
   - *Out of scope entirely* (what gets routed away before the agent even starts — customer segments, time windows, languages, request types).
   - Aim for at least three specific items in each sub-list.
5. **Write slot 4 — Escalation path.** For each of the triggers you expect (preview of [Chapter 8](../08-agent-triggered-escalation-and-audit-trails.md); at minimum one confidence trigger, one budget trigger, and one policy trigger), specify four fields: trigger condition, target (who or what queue receives the escalation), surface (how the handoff arrives — Chapter 7's review surface in miniature), SLA (how fast review is expected and what happens if it is missed).
6. **Write slot 5 — Success measures.** Pick two to four. At least one must be an *offline* measure (computable on a held-out eval set, no human loop). At least one must be an *in-production* measure (observed in the real review surface with a human loop). Every measure must trace back to a specific claim in slot 1.
7. **Write a "known weaknesses" paragraph.** Name at least two failure modes this spec does NOT prevent. For each, name what you would add (a new eval case, a policy rule, a UI affordance, a tighter decision boundary) to close the gap. This paragraph is where honest specifications live or die.
8. **Pressure-test with the determinism heuristic from [Chapter 3](../03-deterministic-workflows-vs-agentic-approaches.md).** Walk through the four questions. Could a deterministic pipeline handle this step with no agency? If the answer leans toward "yes," rewrite your spec as a *pipeline brief* instead of an *agent spec* — the four slots that still apply are the job description, the tool list, the decision rules (as code, not boundaries), and the success measures. This is a legitimate completion of the exercise; the point is not to produce an agent, the point is to produce the right artefact for the step.

## Starter guidance

- **Use the worked example in Chapter 5 as a shape reference.** The hypothetical Tier-1 billing-reply drafter is calibrated to what a good five-slot spec looks like at this level of detail. Match the shape; vary the specifics.
- **Decision boundaries are the slot people skip.** Write them before you write the escalation path — the deferrals list in slot 3 is where slot 4's triggers come from.
- **Success measures must be computable.** "User satisfaction" is a hope, not a measure. "Weekly no-edits approval rate on a 200-item sample" is a measure. If the measure requires a new data pipeline to exist, say so in the spec — don't pretend the data is already there.
- **Keep the tool list short.** If you find yourself listing more than eight or nine tools, the agent is probably over-scoped. Split into two agents or narrow the job description.
- **Watch for ambient scope creep.** Every "while we're at it, it could also…" you add to the spec is a decision boundary you haven't drawn. Write it as a decides or defers or out-of-scope item, or leave it out.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **All five slots present and non-empty.** No TODOs, no "TBD after talking to engineering" placeholders for the slot content itself.
- **Decision boundaries slot has at least three items in each of the three sub-lists** (decides / defers / out-of-scope).
- **Escalation path slot specifies all four fields** (trigger, target, surface, SLA) for at least three distinct escalation triggers.
- **Success measures include at least one offline and one in-production measure**, each traceable to a claim in slot 1.
- **Known weaknesses paragraph names at least two failure modes** with a specific closing action for each.
- **The pressure-test from step 8 is on the page**, with either a one-line "pipeline is wrong here because X" or a rewritten pipeline brief if the pipeline shape won.

## Stretch goals

- **Peer test.** Hand the spec to another PM, an engineer, or a QA reviewer and ask them to attempt to write one eval case from the spec alone (no conversation, no follow-up questions). Where they can't, your spec is underspecified in that slot. This is the cheapest way to find the real gaps in your spec.
- **Spec vs. prompt.** Write the actual system prompt an engineer would hand the model for this agent. Compare: what did you say in the prompt that isn't in the spec? That's drift. Anything load-bearing in the prompt but not in the spec is a policy decision nobody signed off on.
- **Spec a sibling agent at a different tier.** Pick a different step from your Exercise 01 workflow (ideally one at a different tier) and write its spec. Compare the two — how does the tier shift the shape of the slots? Decision boundaries and escalation paths look very different at tier 1 vs. tier 2 vs. tier 3; seeing both side by side builds the tier-sensitive design reflex.

## Keep it

Save the spec. Exercise 03 builds the review surface for the escalation path you wrote in slot 4; Exercise 04 writes the full escalation rule set and audit schema around it. In a well-run sequence you are building one coherent artefact across four exercises — by the end, you have something an engineer could start building and a QA reviewer could start testing from.
