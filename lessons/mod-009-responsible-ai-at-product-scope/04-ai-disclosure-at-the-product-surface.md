# AI Disclosure at the Product Surface

> **Chapter 4 of 8 · Module 09: Responsible AI at Product Scope**

AI disclosure is the one responsible-AI surface that is almost entirely a PM decision. The engineer picks how; the governance partner picks whether it is obligated; the writer tunes the copy — but the specific words, the placement, and the behavior around the disclosure are the PM's artefact. Done badly it is either scary-vague ("this feature uses AI — be aware") or missing entirely. Done well it is specific, matched to the moment, and matched to the user's agency.

## Three questions every disclosure answers

A useful disclosure answers three questions, in the user's language and at the user's eye level, at the moment they are about to interact with the feature:

1. **Is AI involved?** Yes or no, clearly.
2. **What is it doing with my data?** Scoped: what inputs, what retention, what training use.
3. **What can I decide?** The affordances available — opt out, edit the output, review the decision, contact a human.

Any of the three being missing, vague, or mis-timed is a disclosure failure. Users are quite capable of understanding "an AI drafted this reply; a human did not review it"; they are less capable of understanding "AI-powered features" on a login screen.

## Four surfaces to disclose on

Disclosure is not one event — it is a pattern that shows up in several places. Four surfaces to decide for every AI feature:

### 1. Pre-interaction (the entry surface)

Before the user first uses the feature. The right altitude is brief and action-adjacent — a label near the "Compose with AI" button, a one-sentence tooltip, a short line near the input field. Not a wall of legalese.

- **Good.** *"Compose uses AI to draft an email based on your notes. Your notes and the draft are not used to train the model. Edit before sending."*
- **Bad.** *"This feature is powered by AI."* (Scary-vague.)
- **Bad.** *A paragraph of terms-and-conditions copy.* (Nobody reads it; you get a false consent.)

The entry surface sets the first expectation. It's the one surface most commonly rushed and hardest to fix after launch.

### 2. In-interaction (the active surface)

During use — the user is looking at AI-generated content and can act on it. The right altitude is a persistent, light-weight indicator plus a quick way to drill in.

- **Good.** A small "AI" badge on the generated text, with a hover or tap that shows what sources were used and offers the option to regenerate, edit, or switch to a human.
- **Bad.** Nothing. The user cannot tell AI output from human output.
- **Bad.** A giant warning banner that obscures the feature.

Match the weight of the indicator to the stakes. A one-click action that drafts a reply gets a light indicator; an AI-generated clinical note deserves a persistent, distinctive one.

### 3. Post-interaction (the record surface)

After an AI action has shipped — in the user's record, log, or history. This is often the forgotten surface and the one that matters most for trust after something goes wrong.

- **Good.** The sent-email record shows "composed with AI, edited by you" or "composed with AI, sent as drafted." The user can scroll their history and tell what was AI-shaped.
- **Bad.** The record shows nothing distinguishing AI-drafted messages from manually written ones. Months later, the user cannot audit their own behaviour.

### 4. Invisible-but-consequential

Sometimes the AI touches data before the user sees it — a classifier that routed the ticket, a model that re-ranked search results, a summary that was auto-indexed. The user never saw an "AI" badge because the AI never showed them a UI.

These cases still deserve disclosure, usually one level up — in a "how this product works" page, a privacy notice, or a security-center article. The test: *if a user asked, "is AI making any decisions that affect me here?" could we answer them with a document?*

## Disclosure anti-patterns

Four patterns to avoid, each because it defeats the purpose of disclosing at all:

### "AI-powered" as marketing

A splash on the landing page that says *"AI-powered"* is marketing, not disclosure. It does not tell the user whether AI is involved in a specific action, what data is used, or what they can decide. Treat landing-page "AI-powered" as a separate thing from product-surface disclosure.

### Disclosure in the Terms of Service only

Burying the AI disclosure in a long document the user signed when they joined the service is theatre. Legal cover is not product transparency. If the user cannot find the information at the moment of use, the disclosure has failed its purpose.

### Scary-vague

*"This feature uses AI. Results may be inaccurate."* The user does not know whether to trust any specific output, what to check, or what to do. The output is often vague because the PM did not want to specify limitations the model actually has. The right move is to be specific — *"The summary may miss the last two paragraphs of long documents. For legal or clinical content, verify against the source."*

### Confidence-washed

*"We use advanced AI techniques to ensure accuracy."* This is worse than scary-vague; it reassures the user and hides the actual failure modes. If your disclosure reads like a vendor pitch, rewrite it.

## The disclosure brief — a reusable PRD section

A short, reusable template. Fill this in before the first wireframe:

```
Feature: <name>

Is AI involved?
- <yes/no, which action(s)>

What data does the AI see / use?
- Input: <what the user supplies>
- Retention: <where it is logged, for how long, under what policy>
- Training use: <default, opt-out available, or none>

What can the user decide?
- Opt out of AI for this action: <yes/no, where>
- Regenerate / edit the output: <yes/no, where>
- Request human handoff: <yes/no, where — see Chapter 5>
- See the sources or reasoning: <yes/no, where>

Disclosure copy
- Pre-interaction surface: "<one-to-two-sentence line matched to the entry point>"
- In-interaction indicator: "<label or badge and hover content>"
- Post-interaction record: "<how the event is labelled in history>"
- Invisible-but-consequential: "<where documented, if applicable>"

Review
- Legal sign-off on copy: <date>
- Governance sign-off on substance: <date>
```

If one row is blank, the feature is not ready for disclosure review.

## Matching the disclosure to the stakes

A disclosure proportional to the stakes is credible; a disclosure the same regardless of stakes is theatre. Three rough bands, with examples:

- **Low stakes.** Inline label + opt-out to a non-AI alternative. (Example: an auto-generated meeting title.)
- **Medium stakes.** Pre-interaction explanation + in-interaction indicator + post-interaction record + opt-out. (Example: an AI-drafted customer email.)
- **High stakes — regulated.** All of medium, plus a plain-language explanation of the decision (per [Chapter 2](02-the-six-product-scope-primitives.md#6-explainability)), plus a contestable pathway (how the user contests the outcome). (Example: a credit-eligibility screen; an admissions screening feature.)

The stakes band is a product decision informed by the risk engineer and the governance partner. [Chapter 6](06-regulated-domain-defaults.md) covers the regulated-domain shifts explicitly.

## Common calibration failures

Two calibration failures worth watching:

- **Over-disclose and under-use.** The feature becomes unusable because every click is interrupted by a dialog. Users learn to dismiss the dialog without reading. Transparency falls to zero. Fix by **consolidating disclosure moments** — once per session, not once per click — and by **matching the disclosure density to the stakes** of the specific action.
- **Disclose at launch, drift silently.** The disclosure was correct on launch day. Six months later the model has been swapped, the retention policy has changed, and the copy has not been revisited. Fix by **owning the disclosure as a durable PRD artefact**, with a review cadence tied to model version changes and policy changes.

## Internationalization and localization

If your product operates in the EU, the disclosure is meeting an obligation under [Article 50](03-governance-frameworks-at-a-vocabulary-level.md#article-50--transparency-obligations-for-certain-ai-systems) of the EU AI Act, not just a norm. Article 50(5) requires disclosures to be made in a "clear and distinguishable manner" at the latest at first interaction or exposure, and to conform to applicable accessibility requirements — which in practice means the substance has to land for the user, not just the string. For products in multiple regulatory regimes, localize the disclosure substance, not just the translation.

## Putting it together with Chapter 2

Disclosure is the product-surface manifestation of **transparency** from [Chapter 2](02-the-six-product-scope-primitives.md#2-transparency). It is the most concrete of the six primitives — the one with specific copy, specific placement, specific user-visible behaviour. If you can produce a filled-in disclosure brief above for your feature, you can defend the transparency section of your Responsible AI PRD paragraph.

[Exercise 02](exercises/exercise-02-write-the-ai-disclosure-copy-for-one-user-surface.md) is the practice for this chapter — you will fill the brief for one specific user surface and have it reviewed.

## Summary

- Disclosure answers three questions: is AI involved, what is it doing with my data, what can I decide — at the user's eye level and at the right moment.
- Four surfaces: pre-interaction, in-interaction, post-interaction, invisible-but-consequential. All four are decisions, even if the answer is "none."
- Avoid four anti-patterns: "AI-powered" as marketing, disclosure-in-ToS, scary-vague, confidence-washed.
- A disclosure brief in the PRD — covering data, affordances, copy, and review — is the artefact that lets a specialist sign off on the disclosure without re-running the design.
- The disclosure is the operational face of transparency from Chapter 2; it is also, in some jurisdictions, the thing meeting an obligation under Article 50.

Next: [Chapter 5 — Opt-Out and Human Review as Responsible-AI Primitives](05-opt-out-and-human-review-as-responsible-ai-primitives.md).
