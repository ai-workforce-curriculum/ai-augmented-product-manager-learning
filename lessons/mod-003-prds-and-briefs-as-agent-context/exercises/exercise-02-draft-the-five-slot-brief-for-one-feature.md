# Exercise 02: Draft the Five-Slot Brief for One Feature

**Module:** [Module 03: PRDs and Briefs as Agent Context](../README.md) · **Time:** ~2 hours · **Output:** a single, complete five-slot brief and a two-paragraph self-review

## Problem statement

[Exercise 01](exercise-01-rewrite-a-legacy-prd-for-an-agent-executor.md) rewrote an existing PRD. This exercise is different: pick a feature on your plate *right now* — something you have not yet written a spec for — and draft the five-slot brief from scratch, timeboxed. The exercise is a deliberate practice of the twenty-minute translation move from [Chapter 3](../03-translating-ambiguous-asks-into-scoped-work-fast.md) and the slot discipline from [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md).

The goal is not a polished brief. The goal is a *first-pass* brief — the kind of artefact you would hand to a prototype on the same afternoon as the stakeholder ask. [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md) is where this brief then enters the loop and gets revised against evidence.

## Prerequisites

- You have read [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md) and [Chapter 3](../03-translating-ambiguous-asks-into-scoped-work-fast.md). [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md) and [Chapter 6](../06-capturing-tribal-knowledge-as-structured-context.md) help; they are not required for this exercise's scope.
- You have a specific feature you are thinking about — not a vague theme, a *feature*. Candidates: a workflow step the team has been talking about, an improvement you want an agent to own, a stakeholder ask from the last two weeks. If you don't have one, pick a feature from one of the `projects/` in this track and treat it as the stakeholder ask.
- You have one hour of uninterrupted time for the drafting, plus an optional second hour for the self-review. Do not spread this over three days; the point is practicing the *speed* of the move.

## Steps

1. **State the stakeholder ask in one sentence**, verbatim if possible. This is the raw material. Examples: *"We want the agent to handle refunds end-to-end."* / *"Onboarding feels dumb; make it feel smarter."* / *"Can we auto-draft support replies for tier-1 tickets?"* If the ask is already more scoped than that, trim it to the fuzzy one-line form — that is the honest starting point.

2. **Open a new file.** Name it `<feature-slug>-brief.md`. Version header at the top: `Version: <today's date> / v1`. Stub out the five slot headings now, so you fill into structure rather than onto a blank page.

3. **Run the twenty-minute move from [Chapter 3](../03-translating-ambiguous-asks-into-scoped-work-fast.md).** Set a timer; stick to roughly four minutes per question:
   - *Who is the user, in one sentence?* Specific state, tier, cohort, or lifecycle moment. Write slot 1 (user intent).
   - *What is the trigger and the outcome?* Named event, named observable change. Flesh out slot 1 to a full paragraph.
   - *What decisions can the agent make? What must escalate?* Draft slot 2 (decision boundaries) with at least one MAY and one MUST ESCALATE.
   - *What tools does the agent need, and what must it not call?* Draft slot 3 (tool access) with both lists.
   - *What would a reviewer check?* Draft slot 4 (acceptance criteria) — three to five checks, each independently verifiable.

4. **Fill slot 5 (escalation path).** Name the channel, the recipient role, and the shape of the message. If you don't yet know the channel, tag it as `<!-- open: confirm channel with CS lead -->` and move on.

5. **Capture the gaps.** Before you stop, re-read the brief and mark every assumption you made with an inline `<!-- open: ... -->`. Do not fill the gaps with plausible answers — the explicit gap is part of the output. Common gaps: tribal knowledge you suspect but haven't confirmed, a tool name you don't actually know, a threshold ($100? $500?) you picked but should check with Finance.

6. **Self-review (optional second hour).** Read the brief with [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md)'s slot-failure table in front of you. For each slot, ask: *"what will happen if this slot is wrong in the direction I was tempted to leave it wrong?"* Write a two-paragraph note at the bottom:
   - Paragraph one: which slot is weakest, and what the most likely wrong-direction failure would be.
   - Paragraph two: which slot took the most *decisions* — not words — to fill, and what those decisions were.

## Starter guidance

- **Keep the timer honest.** Four minutes per question is the point. If you go over on slot 1, you will run out of patience on slot 5 and the escalation path will be thin — which, as [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md#slot-5--escalation-path) notes, is the slot where the agent silently fails in production.
- **Write the deny-list first for slots 2 and 3.** Starting with "what should the agent NOT do" surfaces the stakes-of-the-feature faster than starting with "what should it do." The MAYs in slot 2 are then the complement of the MUST ESCALATES, which is a natural way to write them.
- **Pick one plausible real input, mentally.** As you draft, keep one specific input in your head (a specific customer, a specific support ticket, a specific refund request) and ask "does slot N of my brief tell the agent what to do with *this* input?" That mental check finds the gaps faster than abstract review.
- **Do not reach for the mod-003 chapters mid-timer.** If a chapter reference would help, finish the current slot first and come back. The exercise is about the *per-task cost* of the briefing move; interruptions inflate the cost measurement.
- **Write "Done" at the end of the slot content, not the end of the brief.** It is tempting to keep tweaking slot 4 once slot 5 is open. Mark each slot as "done for v1" as you leave it; you can return in the self-review step. The habit prevents the brief from asymptotically polishing slot 1.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A single-file brief exists**, `<feature-slug>-brief.md`, with a version header and all five slots filled. Each slot has substantive content — a sentence of "TBD" does not count.
- **Timing honoured.** The initial draft took no more than 30 minutes of clock time (not elapsed time — if you took a break, pause the clock). The exercise is deliberately about the speed-of-translation move.
- **Slot 2 has an explicit MUST ESCALATE case.** Not "escalate if unsure" — a specific condition or threshold. The point of slot 2 is that at least one plausible-looking scenario is on the deny side.
- **Slot 3 has an allow-list and a deny-list.** The deny-list is not empty. If it is, go back and name one tool the agent must not touch.
- **Slot 4 has 3–5 independently checkable criteria.** A reviewer with only this slot in hand should be able to pass/fail an output without reading the rest of the brief.
- **Slot 5 names a channel, a message shape, and a recipient role.** Not "notify a human."
- **At least three explicit gap tags** (`<!-- open: ... -->`) appear in the brief. The gaps are a *signal of discipline*, not a failure. A brief with zero gap tags on v1 almost always has hidden-assumption failures instead.
- **Self-review paragraphs exist** (if you did the optional second hour). The weakest-slot paragraph names a specific slot and a specific failure direction. The most-decisions paragraph names at least three decisions by content, not category.

## Stretch goals

- **Run the brief against a model (tool allowed, not required).** Paste the brief into an AI tool and ask it to produce the first artefact the feature needs. Observe which slots were under-specified: you will find them by watching what the model guessed. This sets up [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md) directly.
- **Rewrite slot 4 using [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md)'s four moves.** Take the three to five criteria you wrote and, for the most important one, add input/output shape, a worked example, an edge-case listing, and a do-not-do list. That one criterion is what the model will fit against most tightly; the others can be lighter.
- **Share with a teammate and ask them to find the weakest slot.** A fresh reader will identify the slot you under-specified faster than you will; their answer beats yours. If their answer disagrees with your self-review paragraph, their answer is probably closer to right.

## Keep it

Save the brief. It is the input to [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md) — you will run two loop turns against it and watch the slots tighten. Keep the version number at `v1`; the next exercise bumps it to `v2` and `v3`.
