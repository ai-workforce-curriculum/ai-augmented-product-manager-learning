# Exercise 01: Run the Delegation Rubric on This Week's Work

**Module:** [Module 01: The Delegation Decision](../README.md) · **Time:** 45–60 minutes · **Output:** a filled rubric for 10–15 tasks and a one-page reflection

## Problem statement

The four-variable rubric from [Chapter 4](../04-a-working-rubric.md) is only useful once you have run it against *your* tasks and discovered where your calibration is off. Reading the chapter is not the exercise. Running the rubric on real work this week — tasks you already did, tasks on your plate, including the ones that don't feel "AI-relevant" — is the exercise.

You are not trying to be right on the first pass. You are trying to surface:

- Where your gut mostly agrees with the rubric (good; your defaults are already close).
- Where it reliably disagrees, and whether your gut or the rubric is closer to right on your specific workflow.
- Which of the four variables you consistently misjudge.

Those three outputs are the point.

## Prerequisites

- You have read Chapters [1](../01-why-the-delegation-call-comes-first.md)–[7](../07-common-mistakes-and-whats-next.md). In particular, the rubric in [Chapter 4](../04-a-working-rubric.md), the verification budget in [Chapter 5](../05-the-cost-of-verification.md), and the per-task-type defaults in [Chapter 6](../06-per-task-type-defaults-for-a-pm-week.md).
- You have access to your own week's work — calendar, to-do list, Slack/email, meeting transcripts. If you are learning this role without a live PM role, use the most recent two weeks of a realistic simulated workload (one of the project briefs in `projects/` can seed this, or a public case study you can read in detail).
- You have a scratchpad for the filled rubric. A spreadsheet works; a markdown table works; a paper napkin works. Pick a format you will keep for the week-later check.

## Steps

1. **List tasks.** Open your calendar, your to-do list, and the last five days of messages and meetings. Write down every PM task you did or are about to do that took (or will take) more than fifteen minutes. **Aim for 10–15 tasks. Include the boring ones; especially include the boring ones** — transcript recaps, status updates, evidence extraction. The boring tasks are where the biggest under-delegation wins hide.
2. **Score each task.** For each task, score the four variables — verifiability (V), context availability (C), reversibility (R), judgment load (J) — from 1 to 3. Compute `V + C + R − J`. Use the score-to-move table in [Chapter 4](../04-a-working-rubric.md) to pick a move. For familiar task types, cross-reference the defaults in [Chapter 6](../06-per-task-type-defaults-for-a-pm-week.md) and note where your instance deviates.
3. **Compare to what you actually did.** For each *past* task in the list, note whether you delegated it to a model, partly delegated, or kept it entirely. Where does the rubric's recommendation disagree with what you did? Mark the deltas.
4. **Find one over-delegation and one under-delegation.** Pick the clearest example of each from your week — the two tasks where the rubric and your actual behaviour disagreed the most sharply, in opposite directions. Write two sentences on each: what went wrong (or would have gone wrong if nobody had caught it), and what the rubric would have had you do instead. The symptoms in [Chapter 2](../02-the-two-failure-modes.md) will help you recognise them.
5. **Pick three upcoming tasks.** Choose three tasks on your plate for the coming week, score them now, and commit to the move the rubric recommends. Put a note in your calendar one week out to check how each went. At least one of the three should score ≤ 1 — if all three score 5+, your sample is biased toward easy wins and you will not learn anything from the week-later check.
6. **Write the one-pager.** In one page, answer three questions: (a) *Where does my gut mostly agree with the rubric?* (b) *Where does it reliably disagree, and is my gut or the rubric closer to right?* (c) *Which of the four variables do I consistently misjudge?*

## Starter guidance

- **Format for the filled rubric.** A six-column table is enough: `task | V | C | R | J | V+C+R−J | move | actual (for past tasks)`. Don't over-engineer the artefact; the exercise is the scoring, not the spreadsheet.
- **Score from the gut.** If step 2 takes more than thirty seconds per task, you are over-thinking it. The rubric is supposed to be *cheap*. The one-pager is where you reflect; the scoring is where you react.
- **Watch for the three states of context.** For every task that scored low on C, ask: is the context in a doc I could paste in, in my head but worth writing down, or in my head and genuinely not worth writing down? ([Chapter 3](../03-the-four-variables.md#context-availability)). The second state is the one where the brief-writing itself is the valuable artefact.
- **Decompose compound tasks.** If a task is a PRD or a stakeholder update, score at the section level (see [Chapter 6](../06-per-task-type-defaults-for-a-pm-week.md#the-decomposition-move)) — the whole-artefact score is almost always a blur that hides where the delegation call should actually land.
- **Expect to feel sheepish about at least two scores.** The exercise is useful precisely at the tasks where you quietly realise, mid-score, that you've been doing it the wrong way. That is the signal, not the failure.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Coverage.** Your filled rubric has 10–15 tasks and includes at least one task you would normally not think of as "AI-relevant" (a 1:1 prep, an estimate, a meeting you were about to run). The rubric still has an answer for it.
- **Actual-vs-recommended marked.** Every *past* task in the list has both a recommended move (from the rubric) and the actual move (from what you did), with the deltas explicit.
- **Two specific cases in step 4.** Your over-delegation and under-delegation examples are specific enough to tell a colleague about in under a minute, with the actual output or decision attached — not a general feeling.
- **Three committed upcoming tasks.** You have three tasks scored and committed to for the coming week, with the week-later check on your calendar. At least one scores ≤ 1.
- **One-pager with evidence.** The one-pager names at least one calibration error with evidence, not a general feeling. *"I under-delegate transcripts because I keep thinking I'll read them live"* beats *"I under-delegate sometimes."* It also names which of the four variables you most often misjudge, with an example.
- **Week-later check scheduled.** A calendar event or note exists, one week from today, titled something like "re-score the three committed tasks."

## Stretch goals

- **Track the verification deltas.** On every delegation you make this week, log two numbers: the time the model saved you and the time you spent verifying. At the end of the week, compute the net. The point is not the number; the point is the honest count — see [Chapter 5](../05-the-cost-of-verification.md).
- **Run the rubric on paragraphs inside one artefact.** Pick one PRD, strategy memo, or stakeholder update you are writing this week. Score each paragraph or section separately. Observe how a single artefact spans multiple delegability bands. This is the decomposition habit from [Chapter 6](../06-per-task-type-defaults-for-a-pm-week.md#the-decomposition-move) made explicit.
- **Compare with a peer.** Trade one-pagers with another PM who did the exercise. Where did your calibrations diverge? Divergences across PMs on the *same* task type are a signal about the rubric; divergences on *different* task types are a signal about each PM's drift direction.

## Keep it

Save the filled rubric and the one-pager. In one week, re-score the three upcoming tasks you committed to and compare: did the rubric's recommendation hold up? Where it didn't, which variable was misjudged? The goal of the exercise is not to lock in a rubric; it is to give you a loop for tuning your own judgment.

You will reuse this triage habit in every subsequent module. [Mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md) builds the briefing craft on top of "delegate the draft." [Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) scales the verification habit from a personal check to a team pipeline. Both assume you have run the triage enough times to feel it — which is what this exercise, done once properly and revisited a week later, buys you.
