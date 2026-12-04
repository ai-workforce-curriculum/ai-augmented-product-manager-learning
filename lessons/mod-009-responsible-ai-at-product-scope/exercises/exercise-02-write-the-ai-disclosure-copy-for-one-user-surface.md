# Exercise 02: Write the AI Disclosure Copy for One User Surface

**Module:** [Module 09: Responsible AI at Product Scope](../README.md) · **Time:** 45–60 minutes · **Output:** a filled disclosure brief for one feature, including copy for all four surfaces, plus a review pass

## Problem statement

[Chapter 4](../04-ai-disclosure-at-the-product-surface.md) lays out the three questions, the four surfaces, the four anti-patterns, and the disclosure brief template. The exercise is to fill the brief for one specific feature and stress-test the copy against the anti-patterns. Reading the chapter is not the exercise; shipping-quality copy that answers *is AI involved, what is it doing with my data, what can I decide* at the user's eye level is.

The goal is specificity. A disclosure that someone could lift from this exercise into a PRD, get through legal review, and ship — not placeholder "this feature uses AI" prose.

## Prerequisites

- You have read [Chapter 2](../02-the-six-product-scope-primitives.md) (for the transparency primitive), [Chapter 4](../04-ai-disclosure-at-the-product-surface.md) (the main source), and ideally [Chapter 5](../05-opt-out-and-human-review-as-responsible-ai-primitives.md) (because the "what can I decide" section calls into the opt-out and human-review surfaces).
- You have a specific feature to write copy for. Use the same feature from Exercise 01 if you have done it, or pick a new one. A good exercise feature:
  - Has at least one visible AI output to the user.
  - Processes some user input (not just a pre-computed output).
  - Has decisions about retention, training-use, or human review that are not yet documented.
- Access to your org's existing disclosures or policy page, if any, so you can match tone and inherit baseline claims.
- One partner (another PM, a writer, a designer) who will do the review pass in Step 6. The exercise does not complete without the review.

## Steps

1. **Define the feature's disclosure substance first, not the copy.** Before writing any user-facing sentences, answer these questions in note form (not final prose):
   - What is the AI doing in this feature, concretely?
   - What inputs does it receive? From the user directly, from stored data, from the product's context?
   - Where is each input retained, for how long, under what policy?
   - Is the user's data used to train or improve a model? Default or opt-in?
   - What is the AI explicitly not doing (what might a user reasonably assume is AI's output here that is actually human)?

   If you cannot answer any of these, pause and route the question — this is Exercise 01's route-sheet move. Do not write copy around substance you do not have.

2. **Pick the four surfaces for this feature.** From [Chapter 4](../04-ai-disclosure-at-the-product-surface.md):
   - **Pre-interaction.** Where does the user first encounter the feature? Name the specific screen or UI element.
   - **In-interaction.** What persistent indicator appears while the user is using the feature? Where is it placed?
   - **Post-interaction.** How is the AI event labelled in the user's record / history / audit view?
   - **Invisible-but-consequential.** Does the AI touch data the user does not see a UI for? If yes, where is that documented?

   For each surface, if the answer is "no disclosure is needed here," say so and state why. An empty surface is a decision, not an omission.

3. **Draft the copy for each surface.** Write actual sentences. Do not use placeholders. For each surface:
   - State what AI is involved.
   - State what data it is using.
   - State what the user can decide (edit, regenerate, opt out, request human handoff, see sources).
   - Keep each surface's copy at the right length for the moment — the pre-interaction surface is one or two sentences; the post-interaction record is often just a label; the invisible-but-consequential surface is a paragraph in a help-center article.

4. **Stress-test against the four anti-patterns.** Read your copy against each of [Chapter 4's four anti-patterns](../04-ai-disclosure-at-the-product-surface.md#disclosure-anti-patterns). For each:
   - **"AI-powered" as marketing.** Does your copy tell the user anything beyond "there is AI here"? If not, rewrite.
   - **Disclosure in the Terms of Service only.** Is the information the user needs at the moment of use available in the product, not just in a legal document?
   - **Scary-vague.** Is "results may be inaccurate" the strongest claim you make? If so, specify the known limitations (the specific class of content it struggles with, the cases where the user should double-check).
   - **Confidence-washed.** Does your copy read like a vendor pitch? If words like "advanced," "powerful," "cutting-edge" appear, strike them. The user does not need to be reassured; they need to be informed.

5. **Match the disclosure to the stakes.** From [Chapter 4](../04-ai-disclosure-at-the-product-surface.md#matching-the-disclosure-to-the-stakes):
   - Which stakes band — low, medium, high / regulated — is this feature in?
   - Does the disclosure substance match the band? A high-stakes feature with low-stakes disclosure is a finding. A low-stakes feature with high-stakes disclosure dilutes user attention for the next thing.
   - For regulated-domain features (see [Chapter 6](../06-regulated-domain-defaults.md)), is the disclosure meeting an obligation (EU AI Act Article 50, ECOA reason-codes, FERPA consent, etc.)? If yes, name the obligation in the brief so legal review can validate.

6. **Do the review pass.** Hand the filled brief and copy to your review partner. Specific asks:
   - Read the pre-interaction copy. In under 30 seconds, can they tell what the AI is going to do and what the user can decide?
   - Read the in-interaction copy. Can they tell at a glance whether a given output is AI-shaped?
   - Read the post-interaction label. If they come back in six months and read the record, can they still tell whether AI was involved?
   - Does the invisible-but-consequential documentation answer the test from [Chapter 4](../04-ai-disclosure-at-the-product-surface.md#4-invisible-but-consequential): *"if a user asked, is AI making any decisions that affect me here, could we answer them with a document?"*
   
   Capture one concrete change from the review.

## Starter guidance

- **Write the copy the way a user would read it.** Not the way legal would review it. The legal review is a separate step after the user-readability test passes.
- **"At the user's eye level" is a literal test.** Open the screen you're disclosing on. Is your disclosure where the user's eye lands when they take the action? If not, either the UI changes or the copy moves.
- **Specific examples beat abstract warnings.** "The summary may miss figures in tables and footnotes; verify against the original for financial documents" is better than "may be inaccurate." The specific version earns trust; the vague one erodes it.
- **Treat "what can I decide" as the most important of the three questions.** A user who knows they can edit, regenerate, opt out, or hand off is a user with agency. A user who knows only "there is AI here" is a user who can only consent or leave.
- **If the feature is in the EU or operating on EU users, check Article 50 specifically.** Your disclosure may be meeting a legal obligation, not just a norm, and legal review is non-negotiable. See [Chapter 3](../03-governance-frameworks-at-a-vocabulary-level.md#article-50--transparency-obligations-for-certain-ai-systems) and [Chapter 6](../06-regulated-domain-defaults.md).
- **Save your bad drafts.** The first draft is often "this feature is powered by AI." The second is less generic. The third is usable. Keep the draft history — you will teach a future PM (or yourself) something from the trajectory.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Substance before copy.** The pre-copy answers from Step 1 are in the brief and are specific; the copy follows from them, not the other way around.
- **Four surfaces specified.** Each surface has either a decision ("no disclosure needed here because…") or a copy draft. No surface is unaddressed.
- **Copy passes the four anti-pattern tests.** None of the surfaces is "AI-powered"-as-marketing, ToS-only, scary-vague, or confidence-washed. If a tempting phrase crept in, it was struck in Step 4.
- **Stakes band named explicitly.** The feature is categorized low, medium, or high / regulated, with a sentence on why.
- **One concrete change from the review.** The review pass surfaced something and it was changed. If it did not, the review was performative — do it again with a sharper partner.
- **The brief is usable as a PRD section.** Someone picking up this document should be able to paste it into a PRD, hand it to legal for review, and get a response. Not a placeholder; a working artefact.

## Stretch goals

- **Write the regulated-domain variant.** Take the same feature and imagine it in a regulated domain from [Chapter 6](../06-regulated-domain-defaults.md). What changes in each of the four surfaces? Write the deltas. The exercise is to feel the shift from UX-nice-to-have to operational-obligation.
- **Draft the incident-era disclosure.** In an incident (see [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md)), the disclosure may need to change temporarily — users may need to know "this feature produced inaccurate outputs between X and Y; verify your actions from that window." Write the user-facing post-incident update. Does it stay faithful to your baseline disclosure?
- **Localize.** For a product operating in multiple locales, take your copy and produce a draft for one other locale — not just translation but localization of substance where the regulatory regime differs (see [Chapter 4](../04-ai-disclosure-at-the-product-surface.md#internationalization-and-localization)).

## Keep it

Save the filled brief. It becomes a reusable template for the next feature. More importantly, save the review feedback and the trajectory of your drafts — the pattern of what you were tempted to write first (the marketing instinct, the legal-cover instinct, the reassurance instinct) is personal calibration data. Knowing your own pull is half of writing good disclosure next time.
