# The Four Variables

> **Chapter 3 of 7 · Module 01: The Delegation Decision**

For any task on your desk this week, the delegation decision reduces to four variables. You can score each from memory in under a minute. The exact numbers don't matter — what matters is that you looked at all four before you decided.

## Overview

| Variable | Question | Higher means |
|---|---|---|
| **Verifiability** | How easily can I tell whether the output is right? | more delegable |
| **Context availability** | Can I hand the model the context it would need? | more delegable |
| **Reversibility** | If this is wrong, how expensive is it to walk back? | more delegable |
| **Judgment load** | Does this depend on calls only I can make (people, politics, roadmap)? | less delegable |

The first three push toward delegating. The fourth pushes away. The rubric in [Chapter 4](04-a-working-rubric.md) combines them into a single number; this chapter explains what each one is pointing at and how a PM reads it.

## Verifiability

**The hinge of the entire decision.** If you can check the output cheaply, you can delegate almost anything. If you can't, delegating moves the task from "I haven't done it" to "I don't know if it's done" — which is worse, not better.

A task you can check in five minutes is worth delegating even if the model is wrong 40% of the time, because you catch the wrong 40% before it ships. A task that takes an hour to check and the model is wrong only 10% of the time is **worse than not delegating**: you now spend the hour anyway, plus you own an answer you didn't form.

**Common verifiability patterns in PM work.**

- **High (3):** summarising a doc you have; extracting entities (quotes, action items, dates, risks) from a transcript; generating variants of a user journey; translating between formats (markdown outline → JTBD statements → one-pager); reformatting; counting; de-duplicating.
- **Medium (2):** first-draft PRDs for a scoped feature where you will read every section; competitive analysis of named products you can spot-check against their own docs; naming and taxonomy proposals you will pressure-test with the team; customer-email drafts you will read before sending.
- **Low (1):** forecasts; time or cost estimates ("how long will this take"); claims about external systems you can't cross-reference; synthesis across data the model cannot see; summaries of recordings you have not watched; opinions presented as facts.

**The rule of thumb.** If your plan for checking the output is "I'll read it and see if it sounds right," verifiability is low, no matter how confident the prose is. Reading for fluency is not verification — [Chapter 5](05-the-cost-of-verification.md) covers why.

## Context availability

The model cannot see your Slack, your last roadmap review, the fact that Legal said no to this feature in June, or the tone your CEO used when she brought up the enterprise deal on Tuesday. Everything you expect the model to use, you must either write down or decide you're fine without.

Context has three states for any given task:

- **Available and transferable (3)** — the context exists in a doc, a transcript, or a message thread you can paste in. **Delegate.**
- **In your head, worth writing down (2)** — the briefing itself is a valuable artefact (a durable PRD, a reusable template, a onboarding doc). The brief-writing is the work. See [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) on briefs and PRDs as agent context.
- **In your head, not worth writing down (1)** — the context is implicit, situational, fast-changing, or politically loaded in a way that doesn't survive compression. **Keep the task.**

A task lives in the third state more often than people admit. "I'd need to explain the last four months of this account relationship" or "I'd need to re-create the room from yesterday's meeting" are tells that context is implicit. A triage habit forces you to notice.

**One trap worth naming.** Writing down the context is work you can choose to do or not — but *pretending* you did it when you didn't is where over-delegation sneaks in. A prompt that says "write a PRD for the pricing redesign" with no attached context is not a delegation of the PRD; it is a bet that the model will guess your context correctly. That bet usually loses.

## Reversibility

Some outputs are drafts that will be edited by you or reviewed by three other people before anything happens — effectively reversible. Others are messages you are about to send, decisions you are about to post, or artefacts a customer will see unaltered — less reversible.

**Delegation tolerance scales with reversibility.** A first-draft PRD that you will read line-by-line can take a model's draft; the review step is the safety net. A reply to an irate enterprise customer cannot — not because the model would write it badly, but because the recoverable cost of "slightly wrong tone" is higher than the time you saved.

**PM artefacts, ranked roughly by reversibility.**

- **High (3) — easily reversible:** internal drafts, brainstorm variants, meeting-prep notes, first-cut PRDs you will review, taxonomy proposals, Jira ticket drafts an engineer will read before touching.
- **Medium (2) — some friction to walk back:** stakeholder-update messages inside the team, posted decisions with a short comment window, team-visible PRDs once they are "approved," naming decisions that haven't yet shipped.
- **Low (1) — hard to walk back:** customer-facing emails, public announcements, decisions posted in a changelog, PRDs now in engineering build, anything a model generated that you forwarded verbatim.

Reversibility is not a property of the task type alone — it changes with where the output lands. A customer email is low-reversibility; a *draft* of the same email you will read before sending is high-reversibility. The scoring should reflect the actual path to delivery, not the artefact category.

## Judgment load

Some calls are only yours. "Do we pull feature X to make the deadline?" is not a research question; it is a trade-off against a context that is yours alone. Even if a model can produce a convincing memo recommending the decision, the decision itself is not delegable. Confusing "producing text about a decision" with "making the decision" is the core over-delegation trap.

**Signals of high judgment load in PM work.**

- The output changes who gets or loses something (headcount, scope, timeline, budget, political capital).
- The right answer depends on your read of specific people — their reliability, their incentives, their current workload, the room's politics.
- The decision has a narrative — a launch story, a repositioning, a trade-off against previous commitments — that only you are building.
- The answer is a judgment call with no external ground truth: "is this strategy right?", "is this team ready?", "should we do this now or in Q3?"

**The useful move.** Where judgment load is high, the useful move is not to ask the model to decide but to ask it to surface the considerations you might be missing, then make the call yourself. **Keep the decision; delegate the completeness check.**

That re-framing changes the prompt. "Should we cut the self-serve onboarding flow to hit the deadline?" is a request for a decision. "Here's what cutting the self-serve onboarding flow would save and cost — what have I missed?" is a delegation of a completeness check. The second one is useful; the first one is a trap.

## Reading all four together

A task is a *point* in a four-dimensional space, not a category. A PRD is not "delegable" or "not delegable"; the problem-statement paragraph scores V:3 C:3 R:3 J:1 (delegate confidently), and the trade-offs section of the same PRD scores V:2 C:1 R:2 J:3 (keep). The four variables are the cheap way to tell the two sections apart in under a minute.

The next chapter turns the scores into a decision.

## Summary

- Four variables: **verifiability**, **context availability**, **reversibility**, **judgment load**.
- Verifiability is the hinge — no cheap check → delegating hurts.
- Context availability names three states: transferable, worth-writing-down, implicit. Only the first two delegate well.
- Reversibility is set by the path to delivery, not the artefact type.
- Judgment load is what you keep; completeness-checking is what you still delegate.

Next: [Chapter 4 — A Working Rubric](04-a-working-rubric.md).
