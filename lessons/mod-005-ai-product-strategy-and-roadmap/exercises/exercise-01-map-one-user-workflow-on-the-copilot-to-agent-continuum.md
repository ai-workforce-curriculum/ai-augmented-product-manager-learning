# Exercise 01: Map One User Workflow on the Copilot → Agent Continuum

**Module:** [Module 05: AI Product Strategy and Roadmap](../README.md) · **Time:** 3 hours · **Output:** a one-page workflow map plus a ranked list of step-level bets

## Problem statement

The continuum from [Chapter 3](../03-the-copilot-to-agent-continuum.md) is only useful once you have run it against a *real* workflow and discovered where your gut tier assignments disagree with the three-question check. Reading the chapter is not the exercise. Mapping a specific, concrete workflow step-by-step — one you ship to real users or one you operate internally — is the exercise.

You are not trying to be right on the first pass. You are trying to produce three artefacts:

- A step-level map of the workflow with current tier, 12-month target tier, and the reasoning.
- A ranked short-list of the most valuable step moves — the ones that would land on the roadmap.
- A short "so what" for the roadmap: this quarter, this year, and explicitly what you will *not* do.

If the map ends with every step at tier 3, you have sloganed instead of mapped. The exercise is to resist that drift.

## Prerequisites

- You have read [Chapter 3 — The Copilot → Agent Continuum](../03-the-copilot-to-agent-continuum.md). In particular, the three questions (verifiability, bounded, blast radius), the four tiers, and the worked support-workflow example.
- You have read [Chapter 2 — AI-First vs. AI-Theatre](../02-ai-first-vs-ai-theatre.md). The five tests from chapter 2 will help you catch any step-move that is theatre.
- You have at least some exposure to [Chapter 7 — Every Bet Needs an Eval](../07-every-bet-needs-an-eval.md). Each step move on your ranked list will name an eval shape; you need to know what that means.
- You have access to a real or realistic workflow. If you have a live product, pick a user-facing workflow you know well. If you are learning the role without a live product, pick a public case-study workflow you can read in detail, or one of the project briefs in `projects/`.

## Steps

1. **Pick one workflow.** One. Resist the urge to "map our product." The exercise is per workflow because a product has many of them. Name the user, the trigger that starts the workflow, and the end-state that counts as done. If you cannot write a two-sentence description, you have not picked a workflow — you have picked a surface.
2. **Decompose into ordered steps.** Five to twelve steps is the right range. Fewer than five and you have skipped substeps that matter; more than twelve and you have over-decomposed. Each step should have an input, an output, and a definition of done.
3. **Score each step on the three continuum questions.** For each step, rate on 1-3: verifiable right answer per run (Q1), bounded or open-ended (Q2), blast radius if wrong (Q3). Use the rubric at the end of Chapter 3's worked example as the template.
4. **Assign current tier and 12-month target tier.** Current tier is what the step looks like today (often tier 0 for most steps, even in an "AI product"). Target tier is where it should be in 12 months given the scores and the sequencing constraints from [Chapter 4](../04-sequencing-bets-across-the-continuum.md). *Default to one tier lower than the ceiling the three questions allow.*
5. **Identify at least one step that stays at tier 0.** Not because you forgot to AI-ify it — because it should. Write the one-sentence reason. "Forms are good at being forms" is a legitimate reason; "we didn't try" is not.
6. **Rank the valuable moves.** Pick the three step moves that would make the largest difference to the user outcome. For each, note: which step, from which tier to which tier, rough cost band (S/M/L in each of dev / infra / risk from [Chapter 4](../04-sequencing-bets-across-the-continuum.md)), dependency on other step moves, and an eval shape in one sentence (not a full eval contract — chapter 7 is where that lives, and exercise 02 is where you build it).
7. **Write the three-sentence "so what for the roadmap."** Exactly three sentences: what we will do this quarter, what we will do this year, what we will *not* do. The "not do" sentence is the hardest and the most informative.

## Starter guidance

- **A six-column table is enough.** `step | Q1 | Q2 | Q3 | current tier | target tier | reasoning`. Do not over-engineer the artefact; the scoring is the exercise, not the spreadsheet.
- **Score at the step level, not the workflow level.** A workflow with one average tier across all steps will not survive the first design review. The point of the exercise is to produce *differentiated* tier assignments.
- **Retrieval steps are usually higher-leverage than drafting steps.** When the downstream draft step depends on a retrieval step, moving the retrieval step one tier usually moves the draft quality two tiers. Look for that pattern.
- **Check each proposed move against the chapter-2 five tests.** A step move that fails the "remove the model" or "10x or nothing" tests is theatre — mark it and move on, or justify why it is a scaffolding bet (chapter 4).
- **Watch for the "all tier-3" drift.** If every step's target is tier 3, re-read Chapter 3. The three-question check will usually push at least one or two steps back down.
- **Pick the surface where you have real data.** Mapping a workflow you don't operate turns the scoring into guesses. If you must use a case study, keep it tight and name which scores are inferred.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Workflow is real and concrete.** User, surface, trigger, 5-12 ordered steps, end-state — all named in one page.
- **Every step has three scores, a current tier, a 12-month target tier, and one-sentence reasoning.** No blanks. "Don't know" is a legitimate score (1 on Q1 in particular), but the sentence has to say so.
- **At least one step stays at tier 0 with a real reason.** If every step moves, mark the exercise incomplete and re-score — the exercise is partly to catch the move-everything drift.
- **Ranked list of three moves.** Each named: step, tier transition, S/M/L costs in dev/infra/risk, dependency on other steps, one-sentence eval shape.
- **Three-sentence "so what" for the roadmap.** This-quarter, this-year, won't-do. The won't-do sentence is non-negotiable.
- **Theatre check has been applied.** Any proposed move that would fail chapter 2's five tests is either flagged as scaffolding or dropped.

## Stretch goals

- **Adversarial perspective.** Pick the tier-2 step move with the highest leverage. Write two paragraphs on what happens the Monday after a frontier model update degrades that step's quality. What does the team do? What does the user see? If the answer is "scramble," the bet needs an escalation design — see [mod-006](../../mod-006-agent-design-autonomy-hitl-escalation/README.md).
- **Compare with a peer.** Trade maps with another PM who mapped the same workflow (or a similar one). Where did your tier assignments diverge? Divergences on blast-radius scores are especially informative; they often reveal a risk assumption nobody wrote down.
- **Cross-check data dependencies.** For each step move, write one line on which proprietary data the move depends on. Any dependencies that your team *does not yet collect* are prerequisite bets — fold them into the sequencing from exercise 02.

## Keep it

Save the map and the ranked list. They are the input to [Exercise 02](exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md), which turns the ranked moves into sequenced bets with eval contracts. In six months, re-score the workflow: did the step moves you planned still look right? Where they did not, which of the three questions did you misjudge?

Mapping the workflow once is not the deliverable. The deliverable is the triage reflex — the habit of asking "which step, which tier, which dependency" before the roadmap conversation starts. That reflex compounds across every workflow your team touches next year.
