# Exercise 01: Rewrite a Legacy PRD for an Agent Executor

**Module:** [Module 03: PRDs and Briefs as Agent Context](../README.md) · **Time:** ~3 hours · **Output:** one rewritten brief (v1) and a short diff-note

## Problem statement

Pick a PRD you have — one you wrote in the last twelve months, one a colleague wrote, or a representative public example — that was authored on the assumption a human engineer would implement it. The PRD "worked" (someone shipped it), which is precisely what hides the gaps the briefing craft is supposed to close.

Your job in this exercise is to **rewrite that PRD as an agent-ready brief** — the five slots from [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md), filled in for the specific feature the legacy PRD described — and then to **diff the rewrite against the original**, so the moves [Chapter 1](../01-why-briefs-change-when-the-executor-is-a-model.md) describes become concrete on a real artefact.

You are not critiquing the original PRD. The original was a fit for a human executor and a specific room. The exercise is about seeing what the room was silently supplying, and writing it down.

## Prerequisites

- You have read [Chapter 1](../01-why-briefs-change-when-the-executor-is-a-model.md) through [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md). [Chapter 6](../06-capturing-tribal-knowledge-as-structured-context.md) and [Chapter 7](../07-the-brief-as-a-living-document.md) help but are not required for this exercise.
- You have access to a real legacy PRD. If you do not have access to one from your own work, usable substitutes: a published PRD example from a reputable PM blog, a PRD template a vendor has made public, or the PRD section of one of the `projects/` in this track. Pick one you can read in full.
- You have access to the people who actually implemented or stakeholders who approved the original, for a 15-minute question round in step 5. If you are learning without a live team, simulate this with a senior PM mentor or by writing out your best-guess answers and flagging them explicitly.

## Steps

1. **Read the legacy PRD end-to-end. Twice.** The first read is for content; the second read is for *what the author assumed the reader would bring*. Highlight (in whatever medium you work in) every sentence where you, reading, had to fill something in from your own context. Those highlights are the data you will act on.

2. **Enumerate the silent context.** On a scratch page, list every piece of context the PRD *did not contain* but that an engineer implementing it would have needed. Use the typology in [Chapter 1](../01-why-briefs-change-when-the-executor-is-a-model.md): project history, stakeholder reads, technical constraints, taste, non-goals. Aim for at least six items. If you cannot find six, re-read — you are glossing.

3. **Open a new file for the rewrite.** Name it `<feature-slug>-brief.md`. At the top, write a version block: `Version: <today's date> / v1`. Leave space for the five slots from [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md) and a change log.

4. **Fill the five slots.** In order:
   - *User intent.* Translate the PRD's problem statement and user stories into one paragraph: a specific user state, a specific trigger, a specific outcome. Follow the shape in [Chapter 2's Slot 1](../02-the-five-slots-of-an-agent-ready-brief.md#slot-1--user-intent).
   - *Decision boundaries.* Enumerate what the executor may do without review and what it must escalate. Draw on the silent-context list from step 2 — many of the "obvious" rules from a human-PRD reader's head belong in slot 2.
   - *Tool access.* Name the specific APIs, services, data sources the agent may call. **Also name a deny-list.** If you don't know the real tool names, write plausible ones with the annotation `<!-- open: confirm the real tool name -->`.
   - *Acceptance criteria.* Write three to five criteria at the slot level now; you will deepen them in [Exercise 03](exercise-03-author-acceptance-criteria-with-worked-examples.md). Each criterion must be checkable by a reviewer who did not read the rest of the brief.
   - *Escalation path.* Name who, name the channel, name the shape of the hand-off message.

5. **Round-trip with implementers or stakeholders.** Take 15 minutes with someone who worked on the original (or with a senior PM mentor if you are working outside a live team). Show them the rewrite. Ask the three questions from [Chapter 6](../06-capturing-tribal-knowledge-as-structured-context.md#2-ask-the-three-when-have-you-questions):
   - "When have you seen something like this go wrong in the past?"
   - "What would you not do here, even though it looks reasonable?"
   - "If I only had time to check one thing before shipping, what would you check?"

   Update the brief with what you learn. Note each change as an inline comment on the slot: `<!-- added after RT with <name>: <rule>. Reason: <history>. -->`

6. **Write the diff-note.** In roughly one page, answer:
   - *Which slot took the most work to write?* Why — was the context missing, or was it present but scattered?
   - *Which piece of silent context surprised you most?* The surprise is the signal: it is the context a reader would have brought that the legacy PRD left implicit.
   - *What would the model have done wrong if handed the legacy PRD as-is?* Pick one or two concrete failures the rewrite closes.
   - *Where did the round-trip in step 5 change your answer?* The interesting change is the one you wouldn't have written without the conversation.

## Starter guidance

- **Resist "tidying" the PRD.** Your instinct will be to clean up the legacy PRD's prose. Do not. The exercise is about the *structural* shift to the five slots and the *content* additions for context — not about writing cleaner sentences. A rewrite that is "the same words, in a better order" has missed the point.
- **If the original PRD is large, scope down.** A 20-page PRD is not a single brief; it is three or four. Pick one feature area within it and rewrite that. The exercise cost scales with the scope you pick; be deliberate.
- **Write the deny-list before the allow-list.** This is a useful hack. Starting with "what should the agent NOT touch?" surfaces the tribal-knowledge rules faster than starting with "what should it touch?" — the former provokes reactions in a way the latter does not.
- **Use explicit gap tags.** If a slot requires information you don't have, write `<!-- open: ... -->` with the specific question. The gap tag is itself a useful artefact — it is what you take to the round-trip in step 5.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A single file brief exists**, named `<feature-slug>-brief.md`, with a version header at the top (`Version: <date> / v1`) and the five slots clearly labeled and filled.
- **Each slot is non-trivial.** Slot 1 (user intent) names a specific user state, trigger, and outcome. Slot 2 (decision boundaries) has at least one MAY and one MUST-ESCALATE. Slot 3 (tool access) has both an allow-list and a deny-list, with at least one entry in each. Slot 4 (acceptance criteria) has 3–5 criteria, each independently checkable. Slot 5 (escalation path) names a channel, a message shape, and a recipient role.
- **At least six pieces of silent context from step 2** are explicitly represented somewhere in the brief — either in a slot or in an inline comment with a reason.
- **At least one round-trip change is captured** as an inline comment with the reviewer's name and the reason. If you simulated the round-trip, this still applies — write out the question you asked, the answer you gave as the stand-in, and the slot that moved.
- **A one-page diff-note** answers the four questions in step 6 specifically — with named slots, named failures, and a named surprise. "It was good to think about context" does not count.
- **Explicit gap tags remain.** If any slot has information you genuinely don't know, that gap is captured as `<!-- open: ... -->` rather than filled in with a plausible-sounding guess. Explicit gaps are a *signal of honesty*, not a deficit.

## Stretch goals

- **Run the rewrite against a model.** Paste the brief into an AI tool and ask it to produce the first artefact the brief describes (an email, a decision, a short piece of code — whatever the feature produced). Observe what it does. Which slot's gaps show up as output failures? This is a preview of the loop in [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md).
- **Compare with a peer.** Trade brief rewrites with another PM who rewrote a different legacy PRD. Where do the slot structures converge across very different features? Where do they diverge? The convergent slots are universals of the briefing craft; the divergent ones are usually feature-specific escalation or tool-access decisions.
- **Score the original PRD on the five slots.** Which slots did the legacy PRD implicitly fill (strongly, weakly, not at all)? Writing the scores gives you a repeatable triage for PRDs you inherit.

## Keep it

Save the rewrite and the diff-note. The brief is the starting artefact for [Exercise 02](exercise-02-draft-the-five-slot-brief-for-one-feature.md) (if the feature you chose is also a live one on your plate) and the input to [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md)'s loop. The diff-note is what you re-read before you write your next PRD from scratch — the gap it names is the gap you catch earlier the second time.
