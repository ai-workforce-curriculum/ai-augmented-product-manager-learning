# The Brief as a Living Document

> **Chapter 7 of 8 · Module 03: PRDs and Briefs as Agent Context**

[Chapter 4](04-brief-prototype-brief-the-new-loop.md) introduced the loop: the brief and the prototype co-evolve, and each prototype run surfaces slots that need tightening. This chapter is the operational discipline for the brief side of that loop — how you edit a brief in place without losing the trail of what you learned, how to version it so a reader can trust it, and when (rarely) it is right to fork.

## Motivation

The default PM-doc instinct is to **fork a new doc** when a spec changes: "pricing-redesign-v2.doc," then "pricing-redesign-final.doc," then "pricing-redesign-final-FINAL.doc." The joke makes itself. But the fork-habit is actively harmful when the brief is the artefact an agent (or an AI-augmented engineer) is executing from.

If the brief gets forked:

- The agent (or the sprint, or the oncall PM) runs against the wrong version silently. Nobody knows which fork is "real."
- The *reason* for the change lives somewhere between the old and the new doc — in a Slack thread, in someone's memory — and becomes unretrievable within a quarter.
- The brief's history (which slot was tightened, which criterion was added, which boundary was moved) stops being a signal; it becomes an archaeology problem.

The **living-document** discipline keeps one brief, edited in place, with a change log that is itself part of the brief. The current state is always on the first page; the history is always right there under it. If a new reader (or a new model generation) needs to run the brief, they don't have to find it; they have to open it.

## The structure of a living brief

A living brief has three parts, in this order, in the same file:

```
┌──────────────────────────────────────────┐
│ 1. The five slots (current state)        │
│    — this is what the executor reads     │
├──────────────────────────────────────────┤
│ 2. Change log                            │
│    — version, date, who, what changed    │
├──────────────────────────────────────────┤
│ 3. Appendix (optional)                   │
│    — long references, worked examples    │
│      that bloat the slot sections        │
└──────────────────────────────────────────┘
```

The executor reads part 1. The team reads parts 1 + 2 when revising. Part 3 is for things that would make part 1 unreadable if inlined (long schemas, extensive example galleries, external reference material).

The version at the top of part 1 (`Version: 2026-11-30 / v4`) is the single source of truth for "which brief is running." Anywhere else the brief is referenced — a Slack thread, a Jira ticket, an agent's system prompt — the version tag is the one piece of metadata that must travel with the reference.

## The change log entry

Every edit is one entry. The entry is three fields:

- **Version + date.** A simple incrementing version (`v3`, `v4`, ...) plus an ISO date. Keep it deterministic — the version is the handle the rest of the team uses when they talk about the brief. Date lets a reader sort changes without reading the whole log.
- **What slots changed.** Name them by number: "slot 2 (decision boundaries), slot 4 (acceptance criteria, criterion 3)." The reader skimming the log should be able to see which part of the brief moved without reading the diff.
- **Why.** The specific observation from the loop that produced the change — a one-line summary. The *why* is what makes the change log durable: a year from now, "why did we add this criterion?" has an answer.

A worked change log entry:

> **v3 — 2026-11-18**
>
> *Changed.* Slot 4 (acceptance criteria): rewrote criterion 2 to specify the exact format `ending in {four digits}` with a regex constraint on last4. Added a new criterion 7 for the masked-last4 escalation case.
>
> *Why.* Loop turn 1 prototype produced `ending in XXXX` for a non-US card where last4 was masked in CRM. The old criterion ("reference the last four digits") passed on paraphrase. Loop turn 2 surfaced the masked-last4 case that the first fix did not cover.

That entry is three sentences and preserves what matters. A reader who comes back in six months knows:
- Which slot and criterion number was touched.
- The behaviour the previous criterion allowed that the new one closes.
- Which loop turn produced the change (which is the audit trail into the prototype evidence).

## Editing in place, not forking

The default move for any brief revision is: **open the file, edit the slot, bump the version, add a change log entry.** The brief is not re-created; it is revised. One file, one filename, one URL.

A few operational points that make this work:

- **Use version control.** Git is the common choice; Notion's revision history is a usable substitute if your team is not on a shared repo. The point is that you can reconstruct any past version; the change log is the *human-readable* record, the version history is the *machine-readable* one.
- **Name the brief after its stable identifier, not its current state.** `dunning-reminder-brief.md`, not `dunning-reminder-v1.md` and then `dunning-reminder-v2.md`. The version lives inside the file.
- **Reference the brief by filename + version.** Agent system prompts, Jira tickets, and Slack discussions should quote both: *"the dunning-reminder brief, v4, criterion 3."* That tuple is unambiguous.
- **Keep the slots in one file.** Resist the urge to split "acceptance criteria.md" and "decision boundaries.md" into separate files. A single-file brief is what a reader (human or model) can scan in one pass; split files lose their coherence and the change log collapses.

## When is a fork actually right?

Forking a brief is sometimes the right move. Two cases where it is:

1. **Scope has changed enough that it is a different feature.** The original brief was "the agent drafts dunning emails." The new brief is "the agent drafts dunning emails *and* handles the customer's reply." The second is a strictly larger scope; forcing both into one brief inflates every slot and produces a document the executor cannot hold in context. Fork, cross-link, and keep both briefs living.
2. **Audience has changed.** The original was a brief for an agent; a stakeholder now wants a "customer-visible description of the capability." That is not a revision — it is a different document for a different reader. Fork, but *name the fork clearly* so the executor-brief is not confused with the marketing-doc.

In both cases, fork *and cross-link*. The new brief's part-1 should name the brief it split from, with the version at the time of the split. That preserves the chain for a reader coming back later.

**The failure mode to avoid.** Forking because "the old brief has too much history and I want a clean start." That is the bad fork; the history is *the signal*, not noise. A clean brief without its change log is a brief without the evidence for every design choice in it. Resist.

## The question the prototype answered

A useful frame for every brief edit: *what question did the prototype just answer that the brief should now reflect?*

Every change log entry should be reducible to a question of that form:

- "Does the agent refer to the card brand when last4 is known?" → No. (New do-not-do rule.)
- "What happens when last4 is masked?" → Escalate with reason `masked_last4`. (New edge case.)
- "Does the escalation message need to be human-readable?" → Yes, four-line summary. (Slot 5 rewritten.)
- "Can the agent send on the same day as a marketing email?" → No. (New criterion.)

If an edit does not reduce to a question the loop answered, it may not belong. The living-document discipline is *empirical*: the brief changes because evidence arrived, not because someone's taste shifted during a Friday afternoon review.

## What a reader of the brief should be able to do

A reader opening the brief for the first time — a new PM, a new engineer, a next-generation model, or you, six months from now — should be able to:

1. Read part 1 and execute the current state of the brief with no outside context.
2. Read part 2 and reconstruct the last three design decisions, including *why* each was made.
3. Find the version tag in part 1 and know, unambiguously, whether a given downstream reference (Slack message, Jira ticket, agent prompt) is on the current brief or a stale one.

If any of those three is awkward, the brief has drifted from the discipline. The common failures are: version tag missing (so nobody knows which is current), change log pruned ("cleaning it up") so reasons disappear, or slot content split across files so the reader can't hold the brief in one pass. Each one has a one-line fix.

## Summary

- A brief is a living document: one file, edited in place, versioned at the top, with a change log underneath.
- The change log entry has three fields: **version + date**, **what slots changed**, **why** (the loop observation that produced the edit).
- Default is to revise, not fork. Two valid fork cases: scope has genuinely split, or audience has changed. Cross-link in both.
- Every edit should reduce to a question the prototype answered. If it doesn't, it probably isn't an edit the brief needs.

Next: [Chapter 8 — MCP and the Context Interface](08-mcp-and-the-context-interface.md).
