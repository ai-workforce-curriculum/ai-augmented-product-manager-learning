# Translating Ambiguous Asks Into Scoped Work, Fast

> **Chapter 3 of 8 · Module 03: PRDs and Briefs as Agent Context**

The second property an AI-augmented PM is now hired for — alongside quality — is **speed of translation**. A stakeholder lands at your desk with "we need onboarding to feel smarter" or "can the agent handle refunds end-to-end"; the expectation is that you return within the day with a brief the engineering team (or the agent) can start on. "I'll write a PRD this week" is no longer the pace. The team is waiting on the brief to unblock *tonight's* prototype.

This chapter is the move from a one-line ambiguous ask to a scoped brief with the five slots filled in, in roughly twenty minutes. The move is structured enough that you can run it the first time without having to stare at a blank page.

## Motivation

The slow PRD is not slow because writing takes long. It is slow because the author is trying to answer three different questions at once — *what should this be*, *how should we build it*, and *what do stakeholders need to see* — and every time they resolve one, the other two drift.

The fast move separates the three. You extract the product decision first (20 minutes to a scoped brief with gaps named), run that brief against a prototype or a dry-run with engineering (hours, not days), and only *then* resolve the "how should we build it" and "what do stakeholders need to see" layers — against something concrete. The brief is the scoping artefact, not the final word.

This is the same loop [Chapter 4](04-brief-prototype-brief-the-new-loop.md) covers from the iteration side. Here the focus is the first twenty minutes.

## The twenty-minute move

A single pass through five questions, timeboxed. Roughly four minutes per question. Write to the five slots from Chapter 2 as you go; don't come back and structure it afterwards.

### 1. Who is the user, in one sentence?

Not "our users." The specific user state this brief is about: the tier, the tenure, the feature-flag cohort, the lifecycle moment. If you cannot name the user in one sentence, the ask is a wish, not a scope — stop and go back to the stakeholder.

**Good:** *"An existing paid customer whose card expires in the next 30 days and who has not yet updated it."*

**Thin:** *"Users who are at risk of churn."*

The thin version is a signal that "onboarding feels smarter" has not yet been translated. The stakeholder is describing a concern, not a user state.

### 2. What is the specific trigger and the specific outcome?

Both. The trigger is the event that starts the agent's work; the outcome is the observable change in the world when the agent is done. If the brief leaves either fuzzy, you are briefing a vibe.

**Good:**
- *Trigger:* a daily cron scans the subscriptions table and emits a `card_expiring_soon` event for each row where `exp_date` is within 30 days.
- *Outcome:* the customer receives one reminder email, an audit note is written, and the subscription record is tagged `dunning_notified_v1`.

**Thin:** *"Reminds users to update their card."*

Named trigger + named outcome is the shortest path to slot 1 (user intent) from Chapter 2.

### 3. What decisions is the agent allowed to make, and which are mine?

This is slot 2 (decision boundaries), compressed to the twenty-minute pass. You do not need an exhaustive list yet; you need one `MAY` and at least one `MUST ESCALATE` so the boundary exists at all.

**Good (first-pass):**
- *May:* choose one of the three templates in the pre-approved list; pick the send-time within business-hours for the customer's timezone.
- *Must escalate:* if the account is tagged VIP or legal-sensitive; if the card-on-file lookup returns null; if the customer replied to any previous dunning email with the string "cancel".

The point is to put a stake in the ground — the first-pass boundary will be wrong in a predictable direction, and you will learn which direction after one prototype run ([Chapter 4](04-brief-prototype-brief-the-new-loop.md)).

### 4. What tools does the agent need? What is it NOT allowed to touch?

Slot 3 (tool access). Name the specific endpoints or table reads, and *just as deliberately*, name one thing the agent must not call. The negative list is the one the model will not infer from context.

**Good (first-pass):**
- *Can call:* `crm.user_lookup`, `billing.subscription_get`, `email.send` (with the three template IDs listed below).
- *Cannot call:* the production Postgres directly; any Slack channel except `#dunning-bot-audit`; the `account.suspend` endpoint (that is a different agent's job).

### 5. What would a reviewer check to say "yes, this ran correctly"?

Slot 4 (acceptance criteria). The twenty-minute version is three to five checks, written tight enough that two reviewers would agree. [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md) covers what makes a criterion survive the model's interpretation; the goal here is to produce the first pass.

**Good (first-pass):**
1. Exactly one email sent per `card_expiring_soon` event.
2. Email body references the last four digits of the card on file.
3. Email body contains the link `/billing/update-card?subscription={sub_id}` and no other links.
4. Audit note created against `crm.note_create` with the template ID and subject line used.
5. If card-on-file lookup is null, no email is sent and the subscription is added to the escalation queue.

That is four minutes well-spent. You can write it before the second coffee.

## The three traps that slow the translation down

### Trap 1 — Treating ambiguity as a *writing* problem

The instinct, when the ask is fuzzy, is to write more. More motivation, more user backstory, more framing. Resist. The fuzziness is not a writing problem — it is a *scoping* problem, which is solved by making concrete choices. Write less, decide more. The five questions above are a decision structure, not a template.

### Trap 2 — Waiting for "complete" context before you start

The brief is explicitly a first pass. The five slots will all be wrong in some specific way after the first prototype run — that is the entire point of [Chapter 4](04-brief-prototype-brief-the-new-loop.md)'s loop. A PM who waits for the context that would make the brief "right the first time" is building the artefact against a counter-factual world.

The useful move is to write the brief in the shape of the five slots *now*, mark the gaps explicitly (see the note below), and go. The gaps are where the prototype will teach you the most.

### Trap 3 — Letting the stakeholder's words become the slot content

A stakeholder's one-liner is almost never the user-intent slot. "Make onboarding feel smarter" is a *motivation*; the user-intent slot has to be a specific user state, trigger, and outcome. If you copy the stakeholder's words into slot 1 and move on, you have scoped the brief to "whatever the model decides onboarding-smarter means."

The translation move, properly done, re-states the stakeholder's motivation in the user-state-and-trigger shape. You will often find, on the second re-read, that the stakeholder wanted a different user state than the one you first inferred — which is itself the useful finding.

## Mark your gaps, don't hide them

The twenty-minute move will leave gaps. Named decisions you haven't yet made, tools you haven't yet checked exist, tribal knowledge you suspect but haven't confirmed. **Write the gaps into the brief explicitly**, with a short comment or a tag that your team recognises (`<!-- open: ... -->` is one convention). An explicit gap is a question you can resolve in the next conversation; an implicit gap is a landmine the model will step on.

Contrast:

- **Explicit gap:** `<!-- open: confirm whether VIP accounts get a different template or get escalated outright. Spoke to CS Mon — they lean toward escalate. Confirming with CS lead by EOD. -->`
- **Implicit gap:** *(nothing in the brief; author remembers to ask someone later)*

The explicit version is *also* how [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md)'s tribal-knowledge move begins — the gap is the question that forces the senior colleague's answer onto the page.

## Why this matters at the hire bar

The speed-of-translation ability is now the hire signal, not a nice-to-have. A PM who can take a fuzzy stakeholder ask and return a model-executable brief within the day is the one who unblocks the sprint; a PM who takes two weeks to produce a "polished" PRD against which nothing has yet been prototyped is building a document that will be out of date the moment the first dry-run runs.

The twenty-minute move is *not* a shortcut around thoughtfulness. It is a different place to put the thoughtfulness — into the first iteration of a brief that will be revised two or three times against prototype evidence, rather than into a single shot at a document you then defend.

## Summary

- Five questions, four minutes each: **who is the user**, **what is the trigger and outcome**, **what decisions does the agent own**, **what tools can it touch**, **what would a reviewer check**.
- Write to the five slots from Chapter 2 as you go. The output is a first-pass brief, not a finished one.
- The three traps: treating ambiguity as a writing problem, waiting for "complete" context, and letting the stakeholder's words be the slot content.
- Mark your gaps with an explicit tag. Explicit gaps surface the next conversation; implicit gaps surface as model failures.

Next: [Chapter 4 — Brief → Prototype → Brief: The New Loop](04-brief-prototype-brief-the-new-loop.md).
