# Exercise 01: Synthesize Five Interviews With Provenance Preserved

**Module:** [Module 08: AI-Assisted Discovery and Research Synthesis](../README.md) · **Time:** 3 hours · **Output:** five per-interview summaries, one cross-interview matrix, one problem-statement artifact — with a working provenance chain throughout

## Problem statement

You have five user-interview transcripts for one product surface. By the end of this exercise you have produced the three artifacts from [Chapter 2](../02-the-three-artifacts.md) — per-interview summaries, cross-interview matrix, problem-statement artifact — in a shape the next PM on the pipeline could pick up and act on.

The exercise is not "produce the three artifacts." It is "produce them with the chain intact." Any PM with a model can get a fluent-looking draft of each; the pass bar is whether a reader can pick a sentence in the problem statement, follow it to the matrix, follow that to a summary line, and land at a specific stretch of a specific transcript. If the trail breaks anywhere, the artifact is not pass-ready, regardless of how it reads.

## Prerequisites

- You have read Chapters [1](../01-discovery-at-ai-native-speed.md) through [4](../04-synthesizing-interviews.md). In particular, the artifact shapes in [Chapter 2](../02-the-three-artifacts.md), the provenance discipline in [Chapter 3](../03-provenance-per-finding.md), and the workflow order in [Chapter 4](../04-synthesizing-interviews.md).
- You have the verification habit from [mod-001 Chapter 5](../../mod-001-the-delegation-decision/05-the-cost-of-verification.md) running as a reflex.
- You have access to five interview transcripts. If you have real transcripts from your work, use them. If you don't:
  - Use the five seed transcripts in your paired *-solutions* repo if provided.
  - Or generate five realistic simulated transcripts from a public case study (pick a real B2B SaaS product, write five simulated interviews across three segments). Note the simulation explicitly in the problem-statement artifact's scope section — this exercise is about the pipeline, so simulated inputs are fine as long as you don't pretend otherwise.
- You have a model with a context window large enough to see one full transcript at a time (and ideally all five summaries at once). Any modern frontier model will do.
- You have a scratch workspace — a directory on disk, a project in a research-synthesis tool, or a markdown workspace. Keep the raw transcripts, the summaries, the matrix, and the problem statement co-located.

## Steps

### 1. Prepare the inputs (15 minutes)

- Save each transcript as `P1-YYYY-MM-DD.txt` through `P5-YYYY-MM-DD.txt`.
- Fix speaker labels — the transcript must say `Interviewer:` and `P{n}:` consistently throughout. Models lose track when speaker labels change mid-transcript.
- Preserve or add word-level timestamps where possible. If only per-utterance timestamps exist, note it.
- Write a one-page **context sheet** that the model will see with every call: the segment you're studying, the hypothesis you entered discovery with, the recruiting criteria for how each participant came in, and a short glossary of terms (what *your* team calls the thing the participants may call something else).

### 2. Produce the five per-interview summaries (90 minutes total)

For each transcript, run the Chapter 4 workflow:

- Give the model the full transcript, the context sheet, and the Chapter 2 per-interview-summary template.
- Insist on all sections populated, including empty ones (counter-evidence, things-not-mentioned).
- Insist on `(P{n}, T:MM:SS, "verbatim quote")` on every bullet.
- Run the verification pass from [Chapter 4](../04-synthesizing-interviews.md#the-verification-pass-10-15-minutes): shape check, citation shape, random spot-check of 3-5 quotes against the transcript, "did the summary flatten the arc?" check.
- Add what the model missed from your own attendance of the session.

Expected per-interview cost: 1-2 minutes of model time, 10-15 minutes of your verification time. Five interviews × ~18 minutes ≈ 90 minutes total.

### 3. Produce the cross-interview matrix (30 minutes)

- Feed all five summaries to the model with the Chapter 2 matrix template.
- Ask the model to *propose* themes rather than confirm themes you supply.
- Demand prevalence and strength as separate columns, every cell cited back to a summary line or explicit `—`.
- Run the matrix verification pass from Chapter 4 — shape check, prevalence math, the "five themes from memory" check (list five themes from your own memory and confirm they appear in the matrix), over-merging and over-splitting checks.

### 4. Draft the problem statement (45 minutes)

- Feed the matrix + context sheet to the model with the Chapter 2 problem-statement template.
- Ask for the counter-evidence section populated **first**.
- Ask for the "what would change this" section explicitly.
- Edit heavily. The model gives you a starting point; you own the scope exclusions ("Not for"), the sharpening ("new paid users on mobile Android abandon at email verification" not "users want faster onboarding"), and the honest "I was wrong about X" paragraph if the hypothesis didn't survive.
- Run the three-chain verification pass: pick three claims in the problem statement, follow each one through matrix → summary → transcript. If any chain breaks, fix the artifact.

### 5. Write a short reflection (15 minutes)

In half a page, answer:

- Which of the five common provenance failures from [Chapter 3](../03-provenance-per-finding.md#common-provenance-failures-in-ai-assisted-synthesis) did you actually hit on this run? Name the specific instance.
- Where did your hypothesis change between step 1 and step 4? What did the evidence actually say that your entering hypothesis did not?
- How long did each stage actually take vs. the chapter's estimate? If much faster, which verification pass did you shortcut?

## Starter guidance

- **Keep the artifacts in one directory** so the links between them are literal file paths, not conceptual pointers. The chain `problem_statement.md → matrix.md → summaries/P3.md → transcripts/P3-2026-11-14.txt#T:14:22` should be clickable.
- **Prompts are briefs.** The prompt shapes in [Chapter 4](../04-synthesizing-interviews.md#prompts-to-borrow) are shapes — adapt them. If you're only getting one-line citations when you asked for verbatim quotes, your prompt is thin; make it specific.
- **If the model returns an empty counter-evidence section, re-prompt.** An empty counter-evidence section is not evidence of absence; it is a signal the model smoothed out dissent. Re-run with explicit "re-read the transcript / summaries and find at least one specific counter-example, with citation."
- **Treat the matrix as a draft the whole time.** You will reshuffle rows twice between step 3 and step 4. That is normal; the matrix is a working document, not a reference artifact.
- **Keep a running list of provenance failures caught.** Each time you hit an invented quote, a hallucinated timestamp, or a dropped counter-evidence, write down the specific case. This is the raw material for the reflection and the thing you will actually retain from the exercise.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Five per-interview summaries exist**, each in the Chapter 2 template with every section populated. Every bullet has a `(P{n}, T:MM:SS, "verbatim quote")` triple.
- **Spot-check holds.** Pick five random quotes from across the five summaries. Open the transcripts at the cited timestamps. All five quotes are literal substrings of the transcripts. (If any one fails, re-run the summary for that transcript with a stricter prompt before claiming completion.)
- **A cross-interview matrix exists.** Every non-empty cell is a citation back to a summary line, not a paraphrase. Prevalence and strength are separate columns. At least one row is flagged as a potential segmentation signal (fires with some, explicitly absent with others).
- **A one-page problem-statement artifact exists.** The one-sentence problem statement is specific (user segment + what they can't do + the capability they need). The "Not for" section lists at least two adjacent segments with reasons. The "Counter-evidence we considered" section is non-empty. The "What would change this" section names a specific observation that would invalidate the statement.
- **The three-chain verification pass passes.** Pick three claims in the problem statement. Each one is traceable through the matrix to a specific summary line to a specific stretch of a specific transcript. No chain breaks.
- **The reflection names at least one specific provenance failure you caught and fixed.** General statements ("the model is good at prose") do not pass; a specific instance ("the model attributed a quote to P2 that was actually P4 at T:19:40") does.

## Stretch goals

- **Automate the provenance check.** Write a 30-line script that reads the problem statement, extracts `(P{n}, T:MM:SS, "quote")` tuples where they appear, and verifies each against the corresponding transcript. If your team runs discovery at pace, this is the habit that scales — pay the cost once, catch Failure 1 and Failure 3 structurally thereafter.
- **Run the pipeline twice with different models.** Same transcripts, same prompts, two different providers or two different model tiers. Compare the two problem statements. Where they disagree is where the signal is weakest; where they converge is where the signal is robust. Note the differences in the reflection.
- **Add a ticket-cluster row to the matrix.** If you have access to a batch of support tickets for the same surface, run the [Chapter 5](../05-mining-tickets-and-threads.md) workflow and add the cluster themes as a parallel source column. Observe which themes triangulate across interview and ticket signal and which only fire in one source.
- **Share the problem statement with a peer for a 10-minute challenge.** Give them the one-pager and the matrix. Can they, cold, follow any claim down the chain and verify it? Where they stumble is where the chain is weakest.

## Keep it

Save the full artifact set — transcripts, summaries, matrix, problem statement, reflection — in a project folder. [Exercise 03](exercise-03-support-ticket-mining-to-problem-statement.md) will ask you to layer a ticket mine on top; [Exercise 02](exercise-02-ai-accelerated-competitive-sweep-with-triangulation.md) will ask you to layer a competitive sweep. The three compose into a full pre-brief pack that feeds [mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md).

The reflection is where the calibration lives — the specific provenance failure you caught this run is the thing you will catch faster next run. Keep it accessible; re-read before the next discovery pass.
