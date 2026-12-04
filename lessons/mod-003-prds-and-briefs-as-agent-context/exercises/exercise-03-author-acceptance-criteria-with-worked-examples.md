# Exercise 03: Author Acceptance Criteria With Worked Examples

**Module:** [Module 03: PRDs and Briefs as Agent Context](../README.md) · **Time:** ~2 hours · **Output:** three rewritten acceptance criteria and a reviewer-agreement check

## Problem statement

Slot 4 of the agent-ready brief — acceptance criteria — is where most briefs silently fail. "The output is helpful and clear" passes any reviewer's lenient read and fails none; two engineers with the same output will produce different verdicts; a model handed the criterion will output something that *the model itself* calls helpful and clear, which is not the same as what you meant.

This exercise is the deliberate practice of the four craft moves from [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md). You will pick three fuzzy acceptance criteria — from your own PRDs, from [Exercise 01](exercise-01-rewrite-a-legacy-prd-for-an-agent-executor.md)'s rewritten brief, or from a public PRD example — and rewrite each one with **input/output shape**, **worked examples**, **edge-case listings**, and a **do-not-do list**. Then you will validate the rewrites by handing them to a second reviewer and checking whether their pass/fail verdict on five sample outputs matches yours.

The second-reviewer agreement test is the real acceptance criterion for this exercise: your rewritten criteria are good if two reviewers agree without discussion.

## Prerequisites

- You have read [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md) and, ideally, the acceptance-criteria portion of [Chapter 2](../02-the-five-slots-of-an-agent-ready-brief.md#slot-4--acceptance-criteria).
- You have three fuzzy criteria to work with. Sources: the acceptance-criteria section of a PRD on your plate; slot 4 from the brief you drafted in [Exercise 02](exercise-02-draft-the-five-slot-brief-for-one-feature.md); a published PRD. The criteria should be *actually ambiguous* ("the output is high-quality," "errors are handled gracefully," "the agent uses sensible defaults") — not already tight.
- You have a second reviewer available for 30 minutes. A teammate, a peer learner, or a mentor. If you are working alone, the fallback is to write out *two independent* pass/fail verdicts yourself, 24 hours apart, which is a weaker signal but still useful.
- You have (or can produce) 3–5 sample outputs for each criterion — at least one that passes, at least one that fails, and at least one that is ambiguous. Generate them from a model, hand-craft them, or pull them from real artefacts.

## Steps

1. **Pick three criteria.** Write them at the top of a working file, verbatim, in their original fuzzy form. Give each one a short label: `C1`, `C2`, `C3`. The output of the exercise will be three rewrites plus a validation check, so this is the index.

2. **For each criterion, apply the four moves from [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md):**

   - **Shape.** Declare the structure the output must take. If the output is structured data, write the schema. If prose, name the length, format, and any mandatory substrings or forbidden substrings.
   - **Worked examples.** Produce three input→output pairs. One vanilla, one edge, one tricky. The tricky one is where you encode a plausible-but-wrong behaviour you want ruled out.
   - **Edge-case listings.** Enumerate at least four tricky inputs and the required behaviour on each. Null, empty, oversized, mis-typed, out-of-range — pick the ones that are most likely in your actual data.
   - **Do-not-do list.** Enumerate at least three behaviours the model might choose that you do not want. Taste rules, scope-creep rules, dangerous-but-reasonable-looking choices.

   Not every criterion needs all four moves at maximum depth. Use the triage from [Chapter 5's closing section](../05-acceptance-criteria-that-survive-a-models-interpretation.md#when-to-invest-in-the-moves--and-when-not-to): the most important criterion in the set gets all four moves fully; a lighter one may get shape + one worked example and a one-line edge case list. Document which triage you applied and why.

3. **Produce the five sample outputs per criterion.** Mix:
   - At least one output that you believe clearly passes.
   - At least one that you believe clearly fails.
   - At least one that is deliberately ambiguous — right on the boundary of the criterion.
   - The remaining two are your choice. A good choice is "an output that passes the original fuzzy criterion but fails the rewritten one" — this is evidence the rewrite is doing work.

4. **Record your own verdicts.** For each of the fifteen sample outputs (3 criteria × 5 outputs), write pass / fail / ambiguous. Keep this list; do not share it with the second reviewer yet.

5. **Hand the rewritten criteria + sample outputs to your second reviewer.** Do not hand them the original fuzzy criteria or your verdicts. Ask them to produce pass / fail / ambiguous on each of the fifteen outputs using only the rewritten criteria.

6. **Compare.** For each criterion, compute:
   - *Agreement rate.* How many of the five outputs did you and the reviewer agree on?
   - *Ambiguity rate.* How many outputs did either of you call ambiguous? (A rewritten criterion with high ambiguity flags its own weakness.)
   - *Specific divergences.* On outputs where you disagreed, write two sentences: one on what each of you was weighing, one on which of the four moves was weakest.

7. **Write the validation note.** One page. For each criterion:
   - Did the rewrite achieve reviewer agreement (target: 4 of 5 outputs agreed, at most 1 ambiguous)?
   - Which of the four moves did the most work?
   - If agreement was below target, what specific edit would push it over?

## Starter guidance

- **Pick a criterion with a concrete output surface.** "The agent uses sensible defaults" is fuzzy but the sensible-defaults question is rarely a *single* criterion — it is a diffuse concern that lands across several. For this exercise, pick criteria tied to a specific output artefact (an email, a JSON payload, a rendered form, an API call). The concrete surface makes the four moves land.
- **Write shape before examples.** The moves are ordered in [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md) for a reason: a worked example written before shape is declared tends to be generic, and a generic example does not constrain. Shape first, examples next.
- **The tricky example is the one that matters.** Picking a tricky input that would have slipped past the original criterion is where the exercise's reward sits. If your tricky example is just a slight variation of the vanilla one, look again — the tricky input is often *obvious in hindsight* once you have one. ("What if the customer's name is blank?" "What if the order has no line items?")
- **Treat the do-not-do list as the taste slot.** [Chapter 6](../06-capturing-tribal-knowledge-as-structured-context.md) covers tribal knowledge; the do-not-do list is often where product taste lands. "Don't sound urgent." "Don't blame the user." "Don't reference the card brand." These are easy to write if you ask yourself *"what have I seen the team reject in review?"*
- **Agree with the reviewer first, then diagnose.** If you and the reviewer diverge on two of five outputs for a given criterion, you do not need more criteria — you need to tighten the four moves on the one at hand. Return to step 2, iterate, re-share with the reviewer. One tight criterion beats three fuzzy ones.
- **Watch for over-specification.** The failure mode on the other side of fuzziness is a criterion so tight it rules out outputs you would have accepted. If the reviewer rejected an output you would have accepted, your rewrite has over-reached. Loosen the shape or move one edge-case entry out.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Three rewritten criteria exist**, each with all four moves applied at the depth you triaged. The depth-triage reasoning is documented in a short note next to each criterion.
- **Fifteen sample outputs** (five per criterion) are included, labeled with your own pass/fail/ambiguous verdicts.
- **A second reviewer's verdicts are recorded** on the same fifteen outputs, produced without access to your verdicts or the original fuzzy criteria. If you worked alone, two independent self-verdicts 24 hours apart count as a weaker substitute, and the agreement target is correspondingly looser.
- **Agreement rate is at or above 4-of-5 on at least two of the three criteria.** If the agreement rate is below target on all three, the exercise is not done — return to step 2 and tighten. The target is the exercise, not a nice-to-have.
- **A one-page validation note** summarises the agreement rate, the most-load-bearing move for each criterion, and the specific edit that would raise the lowest-scoring criterion's agreement rate above target.

## Stretch goals

- **Run the rewritten criteria against a model.** Give a model the rewritten criteria (not the originals) and ask it to produce three outputs. Grade those outputs against your criteria. Where the model's outputs surprise you, the surprise is a signal that either (a) the criterion is still under-specified, or (b) your prior about model behaviour is off. Both findings are useful.
- **Expand to the whole brief's slot 4.** If you drafted a brief in [Exercise 02](exercise-02-draft-the-five-slot-brief-for-one-feature.md), take that brief's slot 4 — all 3–5 criteria — and apply the full four-move treatment. Re-run the reviewer-agreement test. This is the most-realistic version of the exercise and the one that produces a brief that is actually ready for the loop in [Exercise 04](exercise-04-ship-the-brief-prototype-brief-iteration-twice.md).
- **Build a reviewer rubric card.** Distil the four moves into a single-page checklist a future reviewer could use on *any* acceptance criteria you write. The card is a durable artefact; you (or a teammate) can reach for it on every brief without re-reading [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md).

## Keep it

Save the rewrites and the validation note. The rewritten criteria are drop-in replacements for slot 4 of any brief you work on this quarter. The reviewer-agreement number is the metric that tells you when your calibration on the four moves is good — a PM who can reliably hit 5-of-5 agreement on first draft has installed the slot-4 craft.
