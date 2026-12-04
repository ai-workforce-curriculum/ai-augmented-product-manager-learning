# Exercise 01: Self-Assess Against the Interview Surface from 20 Postings

**Module:** [Module 11: AI PM Career Ladder and Positioning](../README.md) · **Time:** 2 hours · **Output:** a filled interview-surface scorecard and a two-axis 90-day practice target

## Problem statement

[Chapter 5](../05-the-ai-pm-interview-surface.md) names four hire-bar checks the current postings cohort is testing against: daily tool fluency, prototype demo, PRD-for-agent exercise, and eval design for an ambiguous AI feature. Reading the chapter does not tell you where you stand against those bars. Running an honest self-assessment, with the 20 extracted postings as the ground truth, does.

Your output is twofold:

- A filled scorecard, one row per hire-bar check, with a 1-5 score and the specific evidence that produced the score.
- A **two-axis 90-day practice target** — the two lowest-scored axes, with one concrete deliberate-practice commitment per axis.

You are not optimising for a flattering scorecard. You are optimising for the sharpest possible read on where the market would catch you in a loop.

## Prerequisites

- You have read Chapters [1](../01-why-positioning-comes-last.md)–[9](../09-common-mistakes-and-scope-boundaries.md). [Chapter 5](../05-the-ai-pm-interview-surface.md) is the primary; Chapter 7 is where your two-axis target gets reused.
- You have the 20 extracted postings available. The [JOB_REQUIREMENTS.md](../../../JOB_REQUIREMENTS.md) file names them with links; the full catalog lives at [`.aicg/job-requirements.json`](../../../.aicg/job-requirements.json). Open at least six of the postings and read the duty surface of each in full before scoring.
- You have your last four quarters of shipped AI work available — the artefacts (PRDs, prototypes, eval sheets, launch writeups, regression notes) — not just a summary of them. If you cannot easily find the artefacts, that itself is a Track C (writing) gap worth surfacing.

## Steps

1. **Read six postings in full.** Pick at least six of the 20 extracted postings (posts 01-20). Include at minimum: one Senior AI-PM posting (e.g., post-02 MrBeast, post-12 Mitratech), one Staff or Principal posting (e.g., post-05 Wisdom, post-16 Databricks), one forward-deployed or AI-provider posting (e.g., post-13 Cresta, post-14 Anthropic), and one AI-platform/DX posting (e.g., post-18 Articul8, post-06 GreenSky). Note the duty surface each posting foregrounds; the evidence is in the posting language, not in the title.

2. **Score yourself on each of the four hire-bar checks.** Use the 1-5 scale from [Chapter 5](../05-the-ai-pm-interview-surface.md):
   - **1** — I have never done this in a work context; I would struggle in a 60-minute loop.
   - **2** — I have done it once or twice; I would need to bluff parts.
   - **3** — I do it sometimes; I would clear the bar at a non-AI firm but might stumble at an AI-provider loop.
   - **4** — I do it regularly; I would clear the bar at most loops.
   - **5** — I could teach this to another PM; I would be the strongest signal in the loop on this axis.

   For each score, attach **two to three specific pieces of evidence** — a shipped feature, a prototype URL, a PRD in a shared drive, a specific session with an engineer. "I use AI tools daily" is not evidence; "I shipped feature X with Cursor-generated backend scaffolding on dates Y-Z, with Loom at URL" is evidence. Scores without evidence collapse to 1.

3. **Cross-check against a posting.** Pick one of the six postings you read and ask: if I walked into this loop today, would my evidence survive the technical-fluency screen, the PRD exercise, and the eval exercise described in the duty surface? Write one honest paragraph per check. The question is not "could I pass?" — it is "what specifically would I struggle on?"

4. **Name your two weakest axes.** From your scores, pick the two lowest. If three axes tie at the bottom, pick the two that most directly map to the rung you want next — see [Chapter 2](../02-the-pm-ladder-with-ai-leverage.md) and [Chapter 3](../03-lateral-moves-from-the-ai-pm-seat.md).

5. **Commit to one 90-day practice action per weak axis.** The action must be specific and finishable in 90 days — "ship one summarisation feature with public eval evidence" rather than "get better at evals." Attach a success metric and a date. These two actions feed into Exercise 03's Track A commitments.

6. **Optionally — stress-test with a peer.** If you have a peer who has run the same exercise, trade scorecards and challenge each other's evidence. A score your peer disagrees with on evidence grounds is the one most worth re-scoring.

## Starter guidance

- **The scorecard is one page.** Four rows, columns for check, score, evidence (bulleted), gap, 90-day action. Over-engineering the artefact is a signal you are avoiding the scoring.
- **Score against the AI-provider bar, not the non-AI bar.** A score of 4 "would clear at most loops" is calibrated against the modal AI-PM loop, not against an easier generalist loop. If you are only clearing the easier loop, score 3. The point of the exercise is to catch the gaps the current cohort would catch.
- **Expect to feel sheepish on one or two scores.** The useful outputs are the scores you are tempted to inflate. The inflation urge is the signal, not the failure.
- **Evidence beats narrative.** Whenever your justification reaches for a general claim ("I'm good at prototyping"), replace it with a specific artefact ("I shipped prototypes A, B, C with writeups at links X, Y, Z"). If the specifics do not exist, the score cannot be above 2.
- **Disaggregate tool fluency.** "Daily tool fluency" (check 1) is really tool-plural: Cursor vs. Claude Code vs. v0 vs. Figma Make vs. Replit Agent. You may be a 4 on Cursor and a 2 on v0. Score the weakest; the loop will test on an unfamiliar tool.
- **Re-read the chapter traps.** [Chapter 5](../05-the-ai-pm-interview-surface.md)'s "trap specific to this check" sections name the specific anti-patterns per check. If the trap describes you, your score is probably one lower than you first wrote.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Six postings read in full.** The six are from across Senior / Staff / forward-deployed / platform-DX shapes, and you can name one duty from each from memory.
- **Four scores with evidence.** Every score has at least two pieces of specific evidence attached; no score above 2 is backed only by narrative.
- **The cross-check paragraph against one posting is written.** One posting named; one paragraph per hire-bar check honestly addressing what you would struggle on.
- **Two weakest axes named with 90-day actions.** Each action has a specific output, a success metric, and a date. Both actions are also written into your Exercise 03 plan.
- **Peer challenge (if peer available).** At least one score was challenged and re-scored (either held or lowered). A score that went up during peer review without new evidence is a signal the peer was too gentle.

## Stretch goals

- **Compare across rungs.** Score yourself twice: once as you are today, once as the Senior AI-PM you want to be in 12 months. The gap between the two columns is your 12-month plan.
- **Run a mock against each hire-bar check.** With a peer or alone, run a 30-minute mock on each check — tool-fluency session, prototype exercise, PRD-for-agent exercise, eval design exercise. Re-score after; the mocks often re-rank the weakest axes.
- **Trace one check to the catalog.** Pick your weakest check and trace the exact postings in the catalog ([`.aicg/job-requirements.json`](../../../.aicg/job-requirements.json)) that test it heavily. Note the common verbatim language; that language is the preparation surface.

## Keep it

Save the scorecard, the cross-check paragraphs, and the two 90-day actions in the same folder as Exercises 02 and 03. At the 90-day mark, re-score the two target axes with the new evidence attached. The delta is the measure of whether the deliberate-practice plan is working.
