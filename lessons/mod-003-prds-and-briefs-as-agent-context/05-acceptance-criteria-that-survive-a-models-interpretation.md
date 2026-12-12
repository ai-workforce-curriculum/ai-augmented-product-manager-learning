# Acceptance Criteria That Survive a Model's Interpretation

> **Chapter 5 of 8 · Module 03: PRDs and Briefs as Agent Context**

Slot 4 of the agent-ready brief ([Chapter 2](02-the-five-slots-of-an-agent-ready-brief.md)) — acceptance criteria — is the one that catches the most failures in practice, because this is the slot that controls what "done" means. A human engineer reading "the output should be helpful and clear" would ask follow-up questions; a model reading it will decide what "helpful and clear" means and produce output that matches its definition, confidently. The criteria have to bind.

This chapter is the specific craft moves that make them bind.

## Motivation

The criterion "the email is helpful and clear" fails in two directions at once. Give the output to six reviewers and you will get six verdicts — because the criterion was not a pass/fail check but a vibe. More importantly, give the brief to a model and you will get output that the model itself would (correctly) call "helpful and clear" by its own definition, which is not the definition you had in mind.

The failure is not that the criterion was lazy. It is that *natural language under-specifies*, and the model collapses the under-specification toward its prior. The fix is not to write more natural language. It is to shift the criteria onto four additional moves that leave the model fewer degrees of freedom.

## The four moves

| Move | What it does |
|---|---|
| **1. Input/output shape** | Declares the structure the output must take. Rules out *any* output of the wrong shape. |
| **2. Worked examples** | Shows one or more concrete input→output pairs. Lets the model match your intent by analogy. |
| **3. Edge-case listings** | Names the specific tricky inputs and the required behaviour on each. Forecloses the easy wrong answers. |
| **4. Do-not-do list** | Names the behaviours that look reasonable but are not what you want. Closes the "the model chose the sibling answer" failure mode. |

Together, the four moves turn a vague "the email is helpful and clear" into a criterion a reviewer and a model can agree on.

## Move 1 — Declare input/output shape

Name the exact structure the output must take. Not what it should *say* — what shape it must have.

**Before:**

> The agent produces a summary of the customer's support history.

**After:**

> The agent produces a JSON object with the following fields:
>
> ```json
> {
>   "customer_id": "<string, matches /^cus_[a-zA-Z0-9]+$/>",
>   "summary_short": "<string, 1-2 sentences, 50-200 chars>",
>   "summary_long":  "<string, 3-5 sentences, 200-800 chars>",
>   "ticket_count":  "<integer, >= 0>",
>   "last_ticket_at": "<ISO 8601 date string, or null>",
>   "sentiment":     "<one of: 'satisfied', 'neutral', 'unhappy'>"
> }
> ```
>
> Any field missing, misnamed, of the wrong type, or outside the stated range is a failure.

Two properties this gives you:

1. **A deterministic check.** A reviewer runs the output against a JSON schema; no interpretation needed.
2. **A tight target for the model.** The model's output stays inside the shape even when its content is wrong, which means the failure modes you have left are *content* failures (easier to spot), not *format* failures (which cascade into every downstream consumer).

Not every brief produces machine-readable output. For prose, the shape move takes a different form:

> Email body is 80-140 words, three paragraphs, no bulleted lists. Subject line is 30-60 characters, no emoji, no all-caps words. The body ends with the signature block `— The Billing Team`, exactly, on its own line.

The principle is the same: constrain the shape so "I didn't like it" is impossible to produce alone — the reviewer must point at a specific shape rule.

## Move 2 — Worked examples

A worked example is a concrete `input → output` pair, written in the brief. It does what a thousand words of prose cannot: it anchors the model (and the reviewer) on a specific, shared interpretation of the criteria.

**Minimum one; ideally three.** One "vanilla" case, one edge case, one tricky case. The three together bracket the space of acceptable outputs.

**Before:** *The dunning email references the card's last four digits and the renewal date.*

**After (with worked examples):**

> *Vanilla example.*
>
> **Input:** customer `cus_abc123`, card ending in `4242`, renewal date `2026-12-19`, template `T-REM-STD-01`.
>
> **Expected output:**
>
> ```
> Subject: Your [Company] subscription renewal on December 19
>
> Hi Priya,
>
> Your card ending in 4242 is on file to renew your subscription on December 19, 2026.
> If your card details have changed, you can update them at [link].
>
> Thanks,
> — The Billing Team
> ```
>
> *Edge example — long name:*
>
> **Input:** customer with full name `"Dr. Maria von Hohenberg-Lichtenstein"`, card ending in `0057`, renewal date `2027-02-02`, template `T-REM-STD-01`.
>
> **Expected output:** salutation is `Hi Dr. von Hohenberg-Lichtenstein,` (last name only, with title). Body otherwise identical to the vanilla example modulo the specific card and date.
>
> *Tricky example — card is a Mastercard identified by its first six digits with last four `0057`:*
>
> **Expected output:** body still says `ending in 0057`; do not say `your Mastercard`. The card brand is not referenced in the email body.

The tricky example is where the brief does the work — it forecloses the "say `your Mastercard` because the data was available" failure mode. Worked examples are the cheapest way to say *no* to a plausible-but-wrong behaviour.

A note on *number* of examples. More is not always better — a list of twenty examples trains the model to match the distribution of your examples, which may not match the real-world distribution. Three carefully chosen examples beats twenty randomly chosen ones. Pick for *coverage*, not volume.

## Move 3 — Edge-case listings

The edge-case listing is the explicit enumeration of the inputs that would otherwise trip you. It lives alongside the worked examples, but it is a *list of rules* rather than a list of input/output pairs.

**Example:**

> *Edge cases.*
>
> - If `card.last4` is null, do not send the email; escalate per slot 5.
> - If `card.last4` does not match `^[0-9]{4}$` (e.g. `****` from a masked record), do not send; escalate.
> - If the customer's language preference in CRM is set to anything other than `en-US`, do not send; escalate with the reason `unsupported_language`.
> - If the renewal date is in the past, do not send; escalate with the reason `renewal_date_in_past` and flag the subscription as needing manual review.
> - If the customer has an open support ticket tagged `billing_dispute`, do not send; escalate.
> - If two emails on this subscription have already been sent in the last 7 days, do not send; escalate with the reason `rate_limit`.

Six lines; six whole failure modes closed. Each line is a check that a reviewer can run, independently of the others, against any output.

A useful mental model: the edge-case listing is the slot where you write down the "obvious" cases that would have been handled by a human teammate's judgement. Every "surely the model wouldn't send it when X" is a case that *will* happen in the wild. Name the X; close the loop.

## Move 4 — The do-not-do list

The do-not-do list is the explicit enumeration of behaviours that look reasonable, that a model might choose, and that you do not want. It closes the gap between "the acceptance criteria passed" and "I would have accepted this output."

**Example:**

> *Do NOT:*
>
> - Call the customer by their first name in the subject line. (Subject lines are generic across customers; use the template as-is.)
> - Include a discount or offer in the body. (This is a reminder, not a promotion.)
> - Send from any sender other than `billing@`.
> - Include language that could be read as a cancellation threat (e.g. "we will cancel your account if you don't update your card"). The intent is reminder, not threat.
> - Send on the same calendar day as any existing marketing email to this customer. (Check `crm.email_history` with the same-day filter before sending.)
> - Reply if the customer replies to the email. Escalate to `#dunning-bot-escalations` and let CS handle.

The do-not-do list is the slot where the ambient *taste* of the product — the part that senior PMs carry as intuition — is written down. It is the closest the brief gets to capturing "the thing I would have told the engineer if they'd asked me." [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md) is the broader treatment of making tacit knowledge explicit; this list is one of the places it lands.

## Reading the four moves together

A criterion that passes all four moves looks like this:

> **Criterion 2: email body references the card.**
>
> *Shape.* The email body contains the exact string `ending in` followed by a single space and then four digits from `card.last4`. The four digits match the regex `^[0-9]{4}$`.
>
> *Worked example.* For `card.last4 = "4242"`, the body contains `ending in 4242` once.
>
> *Edge cases.*
> - If `card.last4` is null, do not send; escalate.
> - If `card.last4` does not match `^[0-9]{4}$`, do not send; escalate.
>
> *Do NOT.* Do not describe the card brand (`your Visa`, `your Mastercard`) even if the brand is present in the input. Do not pluralise (`ending in 4242s`).

A reviewer running down the four parts of this criterion against any output will produce the same verdict as any other reviewer. A model handed this criterion as part of the brief has essentially one way to satisfy it.

## When to invest in the moves — and when not to

Not every criterion needs all four moves. The moves have a cost — writing them takes time, and over-specifying trivial criteria is as much a failure mode as under-specifying critical ones.

A cheap heuristic:

- **Criteria on the deliverable surface** — the output a customer will see, a decision an agent will make unsupervised, a tool call that costs money — get all four moves. The cost of being wrong is high and the moves pay for themselves on the first wrong output caught.
- **Criteria on internal-only artefacts** (an audit note, an internal ticket) can often get two moves — shape + a worked example — and no edge-case or do-not-do list. The blast radius is small.
- **Criteria that already have an external schema or standard** (an ISO date, a structured JSON event matching an existing event schema) can be a one-line reference to the schema. Do not rewrite what someone else has already standardised.

The exercise ([Exercise 03](exercises/exercise-03-author-acceptance-criteria-with-worked-examples.md)) is where you calibrate when to reach for which depth.

## Summary

- Four moves make an acceptance criterion survive the model's interpretation: **input/output shape**, **worked examples**, **edge-case listings**, **do-not-do list**.
- Shape rules out structurally wrong output. Examples anchor the intended interpretation. Edge-case listings close the "obvious cases" a human would have caught. The do-not-do list encodes product taste.
- Together, the four moves turn "the email is helpful and clear" into a criterion that two reviewers can agree on without a meeting.
- Invest in the moves proportionally to the cost of a wrong output — all four on the external surface, fewer on the audit trail.

Next: [Chapter 6 — Capturing Tribal Knowledge as Structured Context](06-capturing-tribal-knowledge-as-structured-context.md).
