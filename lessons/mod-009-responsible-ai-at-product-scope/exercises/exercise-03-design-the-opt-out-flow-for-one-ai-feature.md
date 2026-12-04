# Exercise 03: Design the Opt-Out Flow for One AI Feature

**Module:** [Module 09: Responsible AI at Product Scope](../README.md) · **Time:** 45–60 minutes · **Output:** a specified opt-out path, a non-degradation proof, a persistence test, and a short review

## Problem statement

[Chapter 5](../05-opt-out-and-human-review-as-responsible-ai-primitives.md) argues that an opt-out that is available-but-unusable is theatre, not a responsible-AI primitive. The exercise is to design and stress-test one opt-out flow: pick an AI feature, specify where the opt-out lives, prove the non-AI path is not a degraded experience, run the persistence test, and name the regulated-domain variant.

The output is the kind of artefact a governance partner or legal reviewer should be able to read in five minutes and say, "yes, this is a real opt-out." If they would read it and ask "but can the user actually find this?", you have not finished.

## Prerequisites

- You have read [Chapter 4](../04-ai-disclosure-at-the-product-surface.md) (disclosure is the twin surface — opt-out references what disclosure promised) and [Chapter 5](../05-opt-out-and-human-review-as-responsible-ai-primitives.md).
- You have a specific feature to work on. The same one from Exercise 01 or 02 is fine; so is a new one. The feature must have at least one AI action a user could reasonably want to decline for a specific action.
- You have access to the feature's current UI (wireframes, staging, production) — the exercise asks you to find the user's eye-level moment, which you cannot do from a spec document alone.
- One partner (a designer, another PM, a user-researcher if available) for the five-click test in Step 5.

## Steps

1. **Define what "opt out" means for this feature.** Three sub-questions:
   - **Scope.** What specifically is the user declining? The whole feature? One action? The training-use of their input?
   - **Scale.** One-shot (this action) or standing (this feature, this user, until further notice)?
   - **Reversibility.** How does a user who opted out opt back in? Does the system nag them to opt back in? (It should not.)
   
   Write one paragraph per sub-question. Ambiguity here produces a muddled surface later.

2. **Specify the opt-out path, surface by surface.** For each surface the user interacts with the feature on, state the opt-out affordance:
   - **Pre-interaction.** At the moment the user is about to trigger the AI, what's the alternative affordance? ("Compose with AI" and next to it "Compose myself.")
   - **In-interaction.** If the user realizes mid-interaction they didn't want AI, how do they back out? Can they discard the AI output and keep the input they typed?
   - **Post-interaction.** Having used the AI, can they remove it from the record ("this was AI-drafted → mark as human-rewritten")? Separately, can they delete the inputs that went to the AI?
   - **Settings / standing.** Is there a settings page where the user can turn AI off for this feature across all future uses? Where?

3. **Non-degradation proof.** This is the most load-bearing step. For the "compose yourself" (or whatever the opt-out alternative is) path, prove it is not an inferior experience:
   - **Feature parity.** List the capabilities available on the AI path and the non-AI path side by side. Any feature only on the AI path is a degradation.
   - **Latency.** Does the non-AI path load as fast? Is it the same number of clicks? If the AI path is one click and the non-AI path is three, the user is being nudged back to AI even against a stated preference.
   - **Quality floor.** The non-AI path still owes the user a good experience. If it is the same button with a worse text box, that is not opt-out — that is punishment.
   - **Consistency over time.** If the AI path gets product investment and the non-AI path atrophies quarter over quarter, you are opting the user in by neglect. Name the review cadence for the non-AI path.
   
   Write a specific sentence per sub-point, with evidence (screenshots, click counts, feature lists — not vibes).

4. **Persistence test.** Pick three realistic conditions and verify the standing opt-out survives each:
   - **App update.** The user opted out two months ago. A new version ships. Do they have to opt out again?
   - **Model swap.** The AI provider changed, or the internal model was swapped. Does the opt-out carry over? (This is a common silent regression.)
   - **New sub-feature.** A new AI capability is added to the same surface. Does the opt-out apply to the new capability, or is the user silently opted in?
   
   For each, state the expected behaviour (the opt-out survives) and the test (how you would verify it). If you cannot verify, flag the gap.

5. **The five-click test with your review partner.** Hand your partner the current product. Ask them to opt out of the feature. Time it. Count clicks. Note moments of hesitation or wrong-turn clicks. Capture:
   - How many clicks did it take?
   - Did they find the standing opt-out without help?
   - Did they re-encounter AI involvement after opting out? (If yes, where — that is a leak.)
   - Did the non-AI path feel like the AI path minus AI, or did it feel like a punishment?
   
   The test is not "did they succeed." The test is what the trajectory tells you about the surface.

6. **Regulated-domain variant.** From [Chapter 6](../06-regulated-domain-defaults.md): if this feature were in a regulated domain (fintech credit decision, higher-ed admissions scoring, healthcare clinical support), what changes in the opt-out design?
   - Is opt-out even the right primitive, or is the right framing "human-only path by default with AI as optional assistance"?
   - Does opt-out become a legal obligation (GDPR Article 22, EU AI Act Article 14) rather than a UX choice?
   - What record of the opt-out does the audit trail capture, and how long is it retained?
   
   Write the deltas as a short section at the end.

7. **Route the open questions.** As with Exercises 01 and 02, name what you are deferring:
   - To the risk engineer: often the implementation details (does the opt-out actually prevent training-use, verifiably?).
   - To the governance architect: whether this surface is meeting a regulatory obligation.
   - To legal: for regulated-domain features, whether the design stands up to the applicable statute.

## Starter guidance

- **Open the actual product while you work.** This exercise is visual-UI heavy; a spec document is not a substitute. If the product is pre-launch, a wireframe or a prototype works — the test is "can the user find and use this," which needs a concrete artefact.
- **Count clicks, honestly.** A "settings → account → AI preferences → feature X → disable" path is a five-click opt-out. If the AI opt-in was one click, you have built a one-way door.
- **Watch for the "we'll offer a 1-800 number" trap.** If the design asks a user to call support, email support, or submit a form to opt out of AI, that is not a real opt-out. It is a filter designed to lose people.
- **Non-degradation is the single most common failure.** The AI path gets design love; the manual path gets a leftover text box. This is where the exercise is most useful — you will often find your product has a theatrical opt-out and not know it.
- **Separate the three opt-out types.** Opt out of AI involvement for this task, opt out of training-use of my inputs, opt out of the AI feature altogether. These are three different user decisions and deserve three different surfaces. Collapsing them is confusing to the user and legally risky.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Scope, scale, and reversibility defined.** The three paragraphs in Step 1 are specific.
- **All four surfaces specified.** Pre-interaction, in-interaction, post-interaction, settings — each has an opt-out affordance (or a documented decision that one is not needed).
- **Non-degradation proof written.** Feature parity, latency, quality floor, review cadence — each with a specific statement backed by evidence, not assertions.
- **Three persistence tests written.** App update, model swap, new sub-feature — each with expected behaviour and a test method. Gaps named where verification is not possible yet.
- **Five-click test run and documented.** Click count, hesitation points, leaks, non-AI-path quality — recorded with specifics.
- **Regulated-domain variant written.** At least three specific deltas for the domain of your choice.
- **Open questions routed.** Each question has a named partner.

## Stretch goals

- **Run the test again with a non-PM participant.** A user-researcher, a support person, an actual customer. The number of clicks does not change but the hesitation points often do — because non-PMs do not know where to look.
- **Audit the opt-out across all AI features in your product.** The five-click test on one feature is instructive; running it across the product surfaces the pattern. A product with consistent opt-outs is a different product from one with per-feature idiosyncrasy.
- **Design the standing-opt-out dashboard.** Imagine a user who has opted out of three AI features in your product. Design the admin / settings view that shows them, in one place, what they have opted out of, when, and how to change it. This is the responsible-AI equivalent of a privacy dashboard and is often the artefact that persuades a skeptical user to re-engage.

## Keep it

Save the filled design, the non-degradation proof, the persistence tests, and the five-click test transcript. The transcript is the most teachable artefact — reviewing it a quarter later will tell you whether the surface drifted. The regulated-domain variant becomes the input to the next conversation with legal on whether your product is positioned for enterprise expansion into that domain.
