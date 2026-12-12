# Brief → Prototype → Brief: The New Loop

> **Chapter 4 of 8 · Module 03: PRDs and Briefs as Agent Context**

The PRD lifecycle most PMs trained on assumes a single direction of travel: **spec → build → test → ship**. The spec is the upstream artefact; the build reads it; the test checks against it; the ship meets it. The author of the spec resolves ambiguity *before* the executor starts.

That lifecycle quietly assumed two things: that writing a complete spec was cheaper than building a throwaway prototype, and that the executor would stop to ask clarifying questions when the spec was wrong. Neither assumption holds with a model as the executor. Writing is no longer cheaper than prototyping (an AI tool will build a usable first version in an hour), and the executor does not ask questions — it answers them, confidently, with text you may not notice is wrong.

The loop this chapter installs is: **brief → prototype → refine the brief → prototype → refine the brief → …** The brief and the prototype co-evolve. The brief gets edited when the prototype teaches you something; the prototype gets rebuilt when the brief tightens. Shipping happens when both have stopped surprising you.

## Motivation

A prototype in the AI-PM workflow is *not* a demo artefact for a stakeholder meeting. It is **the fastest way to see where your brief is wrong**. The questions you cannot answer sitting at your desk — "will this template actually make sense when the card number is a non-US card with a three-digit CVC note in the metadata?", "does the acceptance criterion `no other links` get tripped by the unsubscribe footer?", "does the escalation path produce a readable Slack message or an unreadable JSON blob?" — all answer themselves in the first ten minutes of running the brief against a prototype.

A PM who ships a brief and only sees the problems when the engineer (or the agent) shows up two days later is paying the cost of *stale feedback*. A PM who runs a prototype against the brief the same afternoon pays nothing: the cost of being wrong is one re-edit. In this lifecycle, the brief is the thing that gets edited the most, not the prototype.

## The loop

```
         ┌─> Brief (version N) ─> Prototype run ─> Observations ─┐
         │                                                       │
         └─────────────── Brief (version N+1) <──────────────────┘
```

Each turn through the loop follows the same four steps:

### 1. Run the brief against a prototype

A prototype here is whatever is cheapest to build that exercises the brief's decisions. For a PM-executed feature, this is often one of:

- An AI tool (Claude, Cursor, Lovable, v0, Bolt) wired up to a sandbox of the relevant tools, running against the brief as the prompt or the system message.
- A hand-driven dry-run — paste the brief into a model, paste a specific test input, read the output, decide pass/fail against the acceptance criteria you wrote.
- A short script the AI tool wrote that runs the brief against five representative inputs you supplied.

The point is not that the prototype is complete. The point is that the brief is being *exercised* — each of its five slots has to produce a behaviour, and you get to watch which slots were under-specified.

[Mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md) is the full treatment of the prototyping side. Here, the brief is the object; the prototype is the instrument.

### 2. Observe three things

For each run, record:

- **Where the model surprised you.** Not just where it was wrong — where it was *unexpected*. A surprising-and-right answer is often a sign that your brief left room for an answer you would not have chosen, and you got lucky this time.
- **Where the acceptance criteria were ambiguous.** A criterion that passes for an output you would reject, or fails for an output you would accept, is a criterion to rewrite. The disagreement is between the brief and your taste; one of them is wrong.
- **Where you had to fill in context in your head.** If reading the prototype's output requires you to remember the stakeholder conversation to judge pass/fail, that context belongs in the brief, not in your head.

### 3. Refine the brief

Edit the slots the prototype exposed. Specifically:

- A surprising-right output → tighten slot 2 (decision boundaries) or slot 4 (acceptance criteria) so next time, the brief *requires* the behaviour you got lucky with.
- An ambiguous criterion → rewrite it with the moves in [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md): input/output shape, worked example, edge-case listing, do-not-do.
- Context you filled in from memory → add it to the relevant slot (user intent, decision boundaries, or tool access). [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md) covers the specific move for the tribal-knowledge case.
- Tool calls that went wrong → tighten slot 3 (tool access). An agent that reached for a tool you didn't list means your tool list was treated as a suggestion, not a boundary.

Refining the brief **in-place** — editing the same file, bumping its version — is the move [Chapter 7](07-the-brief-as-a-living-document.md) covers. Do not fork a new brief for each loop turn; the whole point is that the brief is the single durable artefact.

### 4. Decide: another loop, or ship

The exit condition is **no new surprises**. If two consecutive runs produce no surprises, no ambiguous criteria, and no "I had to remember X" moments, the brief is done enough to hand off to engineering (or to deploy against the agent runtime, if that is the deliverable).

An exit condition that is *not* valid: "I ran out of time." A brief shipped mid-loop is a brief you know is wrong; shipping it is a choice, and one you should make with your eyes open, with the known gaps listed as explicit comments (`<!-- open: ... -->`) in the brief.

## A worked turn

Pick a small feature from [Chapter 2](02-the-five-slots-of-an-agent-ready-brief.md)'s dunning example — the one where the agent drafts the card-expiring-soon email.

**Loop turn 1.**

- *Brief v1* has user intent, a decision boundary ("may pick one of three templates, must escalate on VIP"), tool access (`email.send`, `crm.note_create`), and five acceptance criteria. The escalation path is "post to #dunning-bot-escalations with customer + reason."
- *Prototype run.* Feed the brief into a tool agent, run it on five seeded customers (one VIP, one non-US card, one with a null last-four, one with a replied-"cancel" history, one vanilla).
- *Observations.*
  1. The VIP case correctly escalated — but the escalation message was a 400-token JSON blob. Nobody on CS is going to triage that.
  2. The non-US card was handled fine, but the email body said "ending in XXXX" rather than "ending in 1234" because the brief's criterion was "reference the last four digits" with no stated format. The model paraphrased.
  3. The null-last-four case correctly escalated, and the escalation message named "card_lookup_null" — great; that *was* the right behaviour.
  4. The replied-cancel case *did not* escalate. The brief listed the condition verbally but did not tell the agent where to check.
  5. The vanilla case was fine.

**Refining to brief v2.**

- Escalation path now specifies the shape of the Slack message: a four-line human-readable summary with the customer ID, the triggered rule, the recommended action, and a link to the audit note. (Addresses observation 1.)
- Acceptance criterion rewritten: "email body contains the exact string `ending in` followed by a single space and the four-character substring from `card.last4`, e.g. `ending in 4242`." (Addresses observation 2.)
- Decision boundary adds: "the agent MUST query `crm.recent_replies(customer_id, last_n=3)` and escalate if any reply body contains the case-insensitive string `cancel`." The brief now tells the agent *where to check*, not just the rule. (Addresses observation 4.)
- Criterion 3 passed and so did the vanilla case; those slots are stable for now.

**Loop turn 2.**

- *Prototype run v2* re-runs on the same five customers plus two new edge cases (a customer whose last-four is partially masked in the CRM as `****` and a customer with the string "no, don't cancel" in a reply).
- *Observations.*
  1. The masked last-four case did NOT escalate — the agent found `****` and used it. Brief needs another criterion: `card.last4` must match `^[0-9]{4}$` or the agent must escalate.
  2. The "no, don't cancel" case DID escalate, because the new boundary was case-insensitive-contains. Brief needs a sharper rule — either match whole-word "cancel" or match on a more specific pattern.
  3. All five original cases pass.

**Refining to brief v3.** Two more criteria, each addressing the two new observations. Prototype run v3 is clean on all seven cases; two consecutive clean runs; hand off.

Three loop turns, maybe ninety minutes of PM time. A single "write a complete PRD" attempt would have produced a v1 with the first two observations hidden in the slots and found them a week later when the eng lead ran the agent in staging. The loop is strictly faster, even accounting for the time to build each prototype.

## Common mistakes

- **Building the prototype first and reverse-engineering the brief from it.** Tempting, especially when the prototype tool makes something that looks cool. The reverse direction skips the *intentionality* of the brief: the prototype encodes *an* answer for each slot, but not necessarily yours. Always write the brief first, even if it is thin. Let the prototype expose the thinness, not replace it.
- **Treating prototype feedback as "the prototype is wrong."** If the prototype did something you did not want, the first question is "does my brief require it not to do that?" Usually the brief is silent on the behaviour; the prototype guessed. The fix is in the brief, not in the prototype.
- **Looping forever.** The exit condition is two consecutive clean runs. If you are on loop turn five and still finding surprises, either the problem is larger than the brief is scoping (split the brief into two), or you are hitting genuine model-capability limits (which [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) covers). Keep going; do not pretend the surprises stopped.
- **Hiding the loop from your stakeholders.** The loop is the work, not a messy prelude to the "real" PRD. Show your stakeholders the brief with its change-log and the prototype with its observations, not just a polished final version. The loop is what justifies the shortened timeline; the evidence is the credibility.

## Summary

- The old lifecycle (spec → build → test) assumed a human executor who asked clarifying questions. A model does not; the lifecycle must be a loop.
- The loop is **brief → prototype → observations → refine brief**, repeated until two consecutive runs produce no surprises.
- Each run interrogates the five slots. Surprises point to slots that need tightening, not to prototype bugs to paper over.
- The brief is edited in place, not forked; [Chapter 7](07-the-brief-as-a-living-document.md) covers the discipline.

Next: [Chapter 5 — Acceptance Criteria That Survive a Model's Interpretation](05-acceptance-criteria-that-survive-a-models-interpretation.md).
