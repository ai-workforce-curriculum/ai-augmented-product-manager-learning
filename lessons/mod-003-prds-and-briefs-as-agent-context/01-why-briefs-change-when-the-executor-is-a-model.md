# Why Briefs Change When the Executor Is a Model

> **Chapter 1 of 8 · Module 03: PRDs and Briefs as Agent Context**

[Mod-001](../mod-001-the-delegation-decision/README.md) left you with a working triage: of every piece of work on your desk this week, which parts go to the model. This module answers the question that follows: **when the answer is "the model," what does the brief have to look like?**

The short answer: it has to carry the context a human colleague would have supplied silently.

## Motivation

For twenty years, the shared assumption of PRD writing was that an engineer would read the spec, notice what was missing, and either ask ("what should we do if the user has no payment method on file?") or supply the answer from context ("obviously we don't send the dunning email to annual customers; everyone on the team knows that"). The PRD was a *starting point for a conversation*, not a complete artefact. The best engineers made the best PRDs by what they added to them in their head.

A model does not do this. A model will not pause on a missing clause; it will fill it with a plausible-sounding default. A model will not borrow context from the Slack thread you had with Legal in June; it will not know that thread exists. A model will not notice that your "obvious" acceptance criterion contradicts the spec three paragraphs up; it will cheerfully implement both.

The briefing craft this module teaches is the one that produces a PRD that works when the executor is not a person who has been in the room for the last four months.

## What a human teammate silently supplied

Pick any PRD you've written in the last year. Now ask: what did the engineer who implemented it bring to the work that *wasn't in the PRD*?

Some of the common additions:

- **Project history.** "We tried X in 2022 and it broke the data pipeline." "The last time we touched this surface, Legal made us add a disclosure." "There's a reason we don't key on email."
- **Stakeholder reads.** "If we show this to the enterprise account before the renewal, the CSM will push back. Let's gate it behind the segment flag." "Design will want this component to use the new tokens; the old ones are being removed next quarter."
- **Technical constraints.** "We can't do a blocking call here; the SLA is 200ms." "Postgres won't let us have two columns both called `type`; one of these needs renaming."
- **Taste.** "This copy is too chirpy for our enterprise audience." "This empty state needs a CTA, not just an illustration." "The error message should not blame the user."
- **Non-goals.** "We are *not* redesigning the whole flow — just this one screen." "This is a hack for Q4; we'll do it properly in Q1."

Every one of those is *context*. In the human-to-human workflow, it travelled by osmosis. In the human-to-model workflow, it travels only if the brief carries it. If the brief does not carry it, the model guesses — and guesses confidently, with convincing prose that reads like it understood something it didn't.

## The failure mode: the PRD that only works in the room

A legacy PRD that got read in a sprint-planning meeting could succeed with a problem statement, a user story, and three bullet points of acceptance criteria. The room filled in the rest. Pass the same PRD to an agent and you will see the gaps exposed: fields it invented, decisions it quietly resolved, non-goals it treated as goals, a tool it decided to call that you never approved, an escalation that silently went to the wrong recipient.

The failure is not that the model is bad at reading PRDs. It is that the PRD was never *actually* complete; it was running on context no written artefact was ever asked to hold.

An **agent-ready brief** is the same information with the room's unstated assumptions written down.

## What a brief now carries

A brief that an agent (or an AI-augmented engineer) can execute against is, at minimum:

- **The user's intent** stated unambiguously, in the first-person or imperative form the model can act on — not just "support dunning" but "when a subscription fails to renew, send a dunning email; after three failed attempts, downgrade the account and notify the owner."
- **Decision boundaries** — the calls the executor is authorised to make, and the calls that must escalate. "The agent may refund up to $500 autonomously; anything larger requires human review."
- **Tool access** — the specific tools the executor may call (Stripe refund API, HubSpot write, the internal `user_search` endpoint) and, as importantly, the ones it must not (the production database, the all-hands Slack channel).
- **Acceptance criteria** sharp enough that another team member reading the model's output can call pass/fail without needing to re-derive the brief in their head.
- **Escalation path** — who is on the other end when the agent hits something outside its scope, and what shape the hand-off takes (a Slack message, a Jira ticket, a paged response to an on-call PM).

[Chapter 2](02-the-five-slots-of-an-agent-ready-brief.md) is the full treatment of those five slots. The other chapters supply the craft moves that make each slot sharp enough to use.

## This is not "prompt engineering"

A note on framing: this module is not about writing prompts. A good brief is the artefact; a prompt is the *delivery vehicle* for the parts of the brief that reach the model in a given turn. The brief outlives any one prompt — it is the thing a second PM, the oncall engineer, or the next model generation can read and act on. Treat the brief as the durable product artefact that it is.

The hand-off to [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is for the inner-loop prompting fluency that sits underneath the brief; the hand-off to [applied-ai-engineer](../../../applied-ai-engineer-learning/README.md) is for the context-delivery plumbing (retrieval, MCP, tool schemas). Here, in mod-003, the object of study is the brief itself.

## What you will walk out of this module able to do

By the end of these eight chapters and the four exercises, you should be able to:

1. Take a legacy PRD written for a human engineer and rewrite it as a brief an agent can execute, in under an hour.
2. Recognise the five slots in any brief and spot which one is missing or weak before you hand the brief over.
3. Translate a one-line stakeholder ask into a scoped brief fast enough to keep up with the pace the role now runs at.
4. Author acceptance criteria that the model and a reviewer agree on without a meeting.
5. Operate the brief → prototype → brief loop as the replacement for "spec then build."
6. Capture the tribal-knowledge context that would otherwise live only in someone's head.
7. Place MCP correctly in your mental model and know where to hand off the implementation details.

## Summary

The briefing craft this module installs is the one that works when the executor is not a person who sat in the room. A human engineer brought silent context — history, taste, constraints, non-goals, stakeholder reads — to every PRD they implemented. A model does not. The brief now has to carry that context, in the five slots covered in the next chapter.

Next: [Chapter 2 — The Five Slots of an Agent-Ready Brief](02-the-five-slots-of-an-agent-ready-brief.md).
