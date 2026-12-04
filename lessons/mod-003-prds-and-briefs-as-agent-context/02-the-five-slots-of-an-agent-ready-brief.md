# The Five Slots of an Agent-Ready Brief

> **Chapter 2 of 8 · Module 03: PRDs and Briefs as Agent Context**

A brief an agent can execute against needs to carry five things that a human reader would otherwise supply from context. If any of the five is missing, the model guesses — and guesses in a direction you did not pick. Treat the five as *slots*: they are the required fields of the artefact, in the same way that a function signature's parameters are required. Different briefs look different, but every brief fills every slot.

## Overview

| # | Slot | Question it answers | Failure if missing |
|---|---|---|---|
| 1 | **User intent** | What does the user (or calling system) want to happen? | Model solves a different problem confidently. |
| 2 | **Decision boundaries** | Which calls may the executor make? Which must it escalate? | Model makes decisions you would not have made. |
| 3 | **Tool access** | Which tools / APIs / data sources is the executor allowed to use? | Model uses a tool you didn't authorise, or misses a tool you expected. |
| 4 | **Acceptance criteria** | How will we know the output is right? | Nobody on the team agrees whether the output passes. |
| 5 | **Escalation path** | When the executor hits a wall, where does it go? | The agent stalls, loops, or quietly succeeds-with-wrong-answer. |

This chapter walks each slot: what it is, what "well-written" looks like, and the common failure mode when it is thin. [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md) returns to slot 4 in depth; [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md) covers how to fill slots 1–3 from the knowledge that lives in senior colleagues' heads rather than in docs.

## Slot 1 — User intent

**What it is.** A plain-language statement of what the user or calling system wants. In the imperative or first-person voice, scoped to what the executor is being asked to do on this turn — not the product's year-long vision.

**Good shape.**

> *User intent:* The user has an expiring credit card on file and we want to prompt them to update it before the next renewal date. The agent drafts an email that (a) references the specific card's last four digits, (b) names the renewal date, (c) links to the hosted update form, and (d) keeps the sender's voice on-brand.

**Thin shape to watch for.**

> *User intent:* Improve dunning.

The first version names a specific user state, a specific trigger, and the four things the output must do. The second version is a wish; a model will invent a specific intent that matches, and so will two different engineers, and all three will differ.

**One craft move.** Write user intent so a second PM, reading only that paragraph, could tell whether a given output is on-intent or off-intent. If they cannot, the slot is thin and the rest of the brief is building on sand.

## Slot 2 — Decision boundaries

**What it is.** The explicit list of calls the executor is authorised to make on its own, and the complementary list of calls that must be escalated. This is the slot that tells the agent *you*, not it, are the one with the authority on the hard ones.

**Good shape.** State the boundaries as an allow-list and a deny-list, with the numeric threshold or condition baked in:

> *Decision boundaries.*
>
> The agent MAY, without approval:
> - Refund up to $100 on a current-period charge where the user has a ticket open and the stated reason is in the pre-approved list (service outage, double charge, cancellation received in-window).
> - Mark a ticket as resolved after sending a reply that quotes the customer's original ask.
>
> The agent MUST escalate:
> - Any refund over $100, or any refund older than 90 days.
> - Any refund where the reason is not in the pre-approved list.
> - Any account that was flagged as "VIP" or "legal-sensitive" in CRM.
> - Any request to change the billing email (that is identity-affecting; send to CS lead).

**Thin shape to watch for.** "Use judgement." A model does not have the kind of judgement a four-year-tenured CS lead has, and even if it did, the point of the boundary is that the human's call carries the accountability. If the model is the one choosing where the boundary sits, it is a boundary you cannot answer for.

**One craft move.** Write decision boundaries so that at least one plausible-looking scenario is explicitly on the deny-list. The brief should encode the `no` cases as deliberately as the `yes` cases. That is what prevents the model from drifting toward "say yes to everything that looks reasonable."

## Slot 3 — Tool access

**What it is.** The set of tools, APIs, data sources, or external systems the executor may call, each named and scoped. This is a brief-level equivalent of IAM: the agent can do what you list and only what you list.

**Good shape.**

> *Tool access.*
>
> Read-only:
> - `crm.user_lookup(email)` — returns the `Customer` record.
> - `billing.subscription_get(subscription_id)` — returns the active subscription.
>
> Write:
> - `email.send(to, template_id, params)` — sends from the `billing@` address using the templates in Appendix B. The agent chooses the template; the template IDs are the only writable surface for email.
> - `crm.note_create(customer_id, body)` — appends an audit note to the customer timeline.
>
> Out of scope (do not call):
> - The production Postgres database directly.
> - Any HubSpot workflow trigger.
> - The `#general` Slack channel (use `#dunning-bot-audit` for notifications).

**Thin shape to watch for.** "The agent has access to our internal tools." Which ones? A model that sees "internal tools" will choose some, often with a plausibility bias toward the most powerful one in scope. In a tool-using agent context, this is the slot that controls blast radius; take it seriously.

**One craft move.** Treat the tool list as the *public surface area* of the brief. If a tool is not listed, it is implicitly disallowed. When you add a tool, name why it is needed; when you remove a tool, note the alternative.

The implementation of how the tool list actually binds to the executor's runtime — via MCP, function-calling, or a bespoke tool registry — is covered lightly in [Chapter 8](08-mcp-and-the-context-interface.md). The brief-authoring job is to be *explicit* about which tools are in; the plumbing of making the agent honour the list is a `applied-ai-engineer` concern.

## Slot 4 — Acceptance criteria

**What it is.** The set of pass/fail checks a reviewer applies to the executor's output to decide whether the work is done. For an agent, the key property is that the criteria must be **interpretable without re-deriving the brief** — a reviewer who only reads the criteria should produce the same pass/fail verdict as a reviewer who read the whole brief.

**Good shape.**

> *Acceptance criteria.*
>
> 1. The email body references the specific last four digits of the card on file.
> 2. The email body names the renewal date in `MMMM D, YYYY` format.
> 3. The email body contains exactly one call-to-action link, and that link points to `/billing/update-card?subscription={subscription_id}`.
> 4. The email subject is one of the three pre-approved subjects in Appendix A.
> 5. The agent writes an audit note to `crm.note_create(customer_id, body)` with the subject line and template ID used.
> 6. If the card last-four lookup returns null, the agent escalates (slot 5) and does NOT send the email.

**Thin shape to watch for.** "The email is helpful and clear." Six reviewers will produce six verdicts.

The depth treatment of this slot — input/output shape, worked examples, edge-case listings, do-not-do lists — is [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md). At the slot level, the point is: each criterion is a check a reviewer can apply without talking to you.

## Slot 5 — Escalation path

**What it is.** The specific hand-off the executor takes when it hits something outside the boundaries in slot 2, outside the tools in slot 3, or outside the acceptance criteria in slot 4. "Specific" means named — a person, a channel, a queue — and shape-defined — what the hand-off message looks like.

**Good shape.**

> *Escalation path.*
>
> When the agent must escalate (any case in slot 2's MUST ESCALATE list, or a tool error that is not in the retry list):
>
> 1. Post a message in `#dunning-bot-escalations` with the following fields: customer ID, subscription ID, the specific boundary tripped, the agent's recommended next action (if any), and a link to the audit note.
> 2. Create a Jira ticket in the `CSOPS` project tagged `agent-escalation` and linked to the customer timeline.
> 3. Do NOT retry the action. The oncall CS lead (currently: [name], rotation link: ...) will handle.
>
> Escalations are expected. The target rate is 5–10% of attempted runs. An escalation rate below 1% suggests the boundaries are too loose, not that the agent is doing well.

**Thin shape to watch for.** "If something goes wrong, notify a human." Which human? In what shape? Through what channel? An agent handed the thin version will pick an answer; the answer you get is the one you did not vet.

**One craft move.** The target escalation rate is itself a design choice, and worth naming in the brief. Agents that never escalate are either over-permissioned or quietly failing; agents that escalate everything are an expensive wrapper around a human. Both are fixable; both are invisible unless you measured for them.

## Reading the five slots together

A brief is a contract with the executor. The five slots are the contract's required fields: what the user wants (intent), what you're authorising (boundaries), what the executor is given (tools), how the output will be judged (criteria), and what happens when any of the first four is violated (escalation).

A useful discipline when reviewing your own brief: for each slot, ask *what will happen if this slot is wrong?* The failure column in the overview table is a starting list. If you can describe the failure crisply, the slot is sharp; if you can't, it is thin.

## Summary

- Five slots: **user intent**, **decision boundaries**, **tool access**, **acceptance criteria**, **escalation path**.
- Each slot has a distinct failure mode when thin. Writing is the act of making each slot specific enough that the failure cannot occur silently.
- Treat the brief as a contract. The slots are the required fields.
- The slots scale from a one-page feature brief to a multi-page agent spec; the number of slots stays at five.

Next: [Chapter 3 — Translating Ambiguous Asks Into Scoped Work, Fast](03-translating-ambiguous-asks-into-scoped-work-fast.md).
