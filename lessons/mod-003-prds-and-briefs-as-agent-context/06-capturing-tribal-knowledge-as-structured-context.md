# Capturing Tribal Knowledge as Structured Context

> **Chapter 6 of 8 · Module 03: PRDs and Briefs as Agent Context**

A ten-year veteran on your team carries context no document will contain: that the data pipeline silently drops rows with a null `user_id`, that the 2023 refund-abuse incident is why the current decision boundary is so tight, that the CS lead reads escalation messages at 7am and 3pm and will not see anything posted between. A new engineer finds this context by working alongside the veteran for six months. A model has no equivalent runway.

If you want the model (or the agent) to operate at the level of a senior teammate, the tribal knowledge has to end up in the brief. This chapter is about how to get it there — the moves for extracting it from the people who carry it, and the slot shapes it lives in once written down.

## Motivation

"Tribal knowledge" is a mild pejorative for *context that only exists in people's heads*. It is not an organisational failure; it is the natural state of any team older than a quarter. The problem is not that it exists — it is that **every AI-executed workflow depends on it**, and no one wrote it down because no one needed to while the executor was also a teammate.

The AI-augmented PM's new job is to be the person who writes it down — not into a wiki page that will go stale, but into the five slots of a specific, running brief. The brief pulls it into the loop; the loop uses it; the next revision edits it.

## Three kinds of tribal knowledge

Not all tacit knowledge is the same, and recognising the type tells you which slot it belongs in.

### Type A — Rules the team knows but has never written down

Examples:
- "We never send marketing and transactional email on the same calendar day."
- "The data team hates joins on `user_id` because of the 2022 incident; use `account_id` instead."
- "Refunds over $500 go through the finance channel, not the agent."
- "We only use `account.suspend` when CS has already tried to reach the customer twice."

These are **rules**, and they belong in slots 2 (decision boundaries), 3 (tool access — specifically the do-not-call list), or 5 (escalation path). They are usually one sentence each, and the hardest part is getting them onto the page in the first place.

### Type B — Patterns the team has learnt the hard way

Examples:
- "If a customer's reply contains the word `cancel` with no negation, we always escalate; we learnt this from the 2023 churn-detection miss."
- "We don't trust the CRM's `sentiment` field on accounts younger than 30 days — it's noisy until there's enough support history."
- "When Stripe webhooks arrive out of order, the renewal event can land before the payment event; the agent must handle both arrival orders."
- "VIP accounts get a different template because the enterprise CS lead rewrote it after a complaint we can't afford again."

These are **patterns with history**, and they belong in a comment above the slot they affect — the *why* matters because the rule will seem arbitrary to a future reader without it. A good brief slot reads: "escalate on reply-contains-cancel (reason: 2023 churn miss, see Appendix C)."

### Type C — Taste that the veteran applies without consciously choosing

Examples:
- "Our support emails never say `unfortunately`; it reads like we're making the customer do work."
- "In enterprise copy, we don't use contractions. In SMB copy, we do."
- "The empty state for a brand-new workspace is always a CTA, never just an illustration."
- "We don't make dunning emails feel urgent — we save urgency for genuine deadlines."

These are **taste**, and they belong primarily in the **do-not-do list** (slot 4 — see [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md)). They are the hardest to extract because the veteran applies them unconsciously; the extraction move is a specific interview, below.

## The extraction move

The move to get tribal knowledge out of someone's head and into the brief is not a meeting invite with the subject "Please tell me everything you know." It is a structured, short ask built around a specific artefact.

### 1. Bring a draft, not a blank page

The single move that changes the yield of a knowledge-extraction conversation is starting from a *draft brief with specific slot values*, not a blank page. The senior colleague's brain does not reliably produce "everything I know" when asked abstractly. It reliably produces "that is wrong because X" when shown a specific claim.

A draft with `<!-- open: confirm whether VIP accounts get a different template -->` or a decision boundary that says *"refunds up to $500 may be issued autonomously"* will produce the response "no, it's $200, and Finance won't let us touch anything over 90 days — we tried in 2022 and compliance rejected it." That is three rules captured in one sentence.

### 2. Ask the three "when have you" questions

When you sit down with a veteran (an engineer, CS lead, data owner, legal counsel), the three questions that reliably surface Type A and Type B knowledge are:

- "When have you seen this go wrong in the past?"
- "What would you not do here, even though it looks reasonable?"
- "If I only had time to check one thing before shipping, what would you check?"

Each question is a wedge against a different kind of silent knowledge. The first surfaces history (Type B). The second surfaces constraints (Type A rules and Type C taste). The third surfaces the critical path — the veteran's answer tells you where they instinctively look for the failure mode, which is itself a pattern worth preserving.

### 3. Capture the *why*, then the rule

When a veteran gives you a rule, your first instinct will be to write down the rule and move on. Write down the *why* first, in a comment. A rule without its reason will be read as arbitrary by the next PM (or the next model prompt-edit), and arbitrary rules get removed during cleanup.

- *Rule only:* "Escalate any refund older than 90 days."
- *Rule with why:* "Escalate any refund older than 90 days. (Reason: compliance policy set in 2022 after a batch-refund incident; the agent is not an authorised party for the compliance log. Finance has to issue these manually.)"

The commented version survives a brief rewrite. The uncommented version gets shortened to "Escalate large refunds" in the next edit and the specific-90-day cliff disappears.

### 4. Round-trip the capture

The last step: show the veteran the slot you wrote and ask whether it matches what they meant. The round-trip catches a specific failure mode — the PM captures the rule accurately but *at the wrong altitude*. The veteran said "we don't use contractions in enterprise copy"; the PM wrote "the output uses formal English"; the veteran reads this and says "no, SMB uses contractions. Keep the rule tight to the segment." That round-trip is five minutes and produces a sharper slot than another half-hour of PM revision.

## Where the knowledge lands in the brief

A compact map of which slot receives which kind:

| Type | Example | Lands in slot |
|---|---|---|
| Rule (Type A) | "Refunds over $500 require Finance review." | 2 (decision boundaries) and 5 (escalation path) |
| Rule, tool-scoped | "Never call `account.suspend` from this agent." | 3 (tool access) |
| Rule, with history (Type B) | "Escalate on reply-contains-cancel (reason: 2023 miss)." | 2 (decision boundaries) + comment |
| Pattern on inputs (Type B) | "Don't trust the sentiment field on accounts <30 days old." | 4 (acceptance criteria — the edge-case listing) |
| Taste (Type C) | "Never say `unfortunately` in our support emails." | 4 (acceptance criteria — the do-not-do list) |
| Operational (Type A) | "Escalation posts to #dunning-bot-escalations, not #general." | 5 (escalation path) |

A useful habit: when you capture a piece of tribal knowledge, write down *both* the slot it goes in and the piece of history or reasoning that produced it. The slot keeps it in the loop; the history keeps it from being deleted by a future editor who doesn't know why.

## The anti-pattern: the "general context" preamble

A tempting failure mode is to capture tribal knowledge in a long "background and context" section at the top of the brief, outside the five slots. The model (or a hurried reader) will skim this section and promptly ignore it. If the context doesn't bind a specific decision, it won't change the output.

Rule of thumb: every piece of tribal knowledge in the brief should be attached to a slot it changes. If you can't name the slot, the knowledge is background reading, not brief content. Put the background in an appendix the reader can ignore safely; put the slot-binding content in the slot.

## When extraction is expensive

Not every piece of tribal knowledge is worth capturing. Extraction has a cost — thirty minutes of a veteran's time is non-trivial, and some knowledge is so situational that its shelf life in the brief is shorter than the time it took to write.

Two heuristics for deciding what to extract:

1. **Will the agent hit this case in the next two weeks?** If the answer is yes, extract. If "maybe in six months," defer — the knowledge may be stale by then, and the brief should encode what matters now.
2. **Is the veteran the only person who knows this?** If yes, extraction is urgent regardless of the specific brief — this is an organisational fragility, and the brief is the vehicle you have to address it with. If three people know it, the pressure is lower.

The deliberate choice is: capture the Type A/B/C knowledge that will bind decisions in the current loop; defer or route to a wiki the knowledge that is encyclopedic but not decision-binding. The brief is not a textbook; it is the thing an executor reads *this week*.

## Summary

- Tribal knowledge is context that only exists in people's heads. It falls into three types: **rules (Type A)**, **patterns with history (Type B)**, **taste (Type C)**.
- Each type lands in a specific slot of the brief; each should carry its *why* as a comment.
- The extraction move is: **bring a draft**, **ask the three questions**, **capture why then rule**, **round-trip with the veteran**.
- Anti-pattern: putting tribal knowledge in a preamble outside the five slots. Context that doesn't bind a slot doesn't change the output.
- Capture what the current loop will exercise; defer encyclopedic context.

Next: [Chapter 7 — The Brief as a Living Document](07-the-brief-as-a-living-document.md).
