# Exercise 02: Intent to Prototype in Under Two Hours

**Module:** [Module 04: Prototyping with AI as a PM](../README.md) · **Time:** ~3 hours · **Output:** one completed five-step loop, with intent, kill criterion, prototype URL, dogfood notes, and learning log

## Problem statement

[Chapter 3](../03-intent-to-prototype-loop.md) names the central motion of the module: a five-step loop (intent → kill criterion → build → dogfood → log) in under two hours, run on a real customer intent. You do not install the muscle by reading the chapter. You install it by running the loop under the actual budget, with the pre-written kill criterion as the commitment device, on a feature you *care* about — not a toy.

This exercise is the loop, run once, deliberately, on your actual work. The entire output fits on three pages: the intent paragraph, the kill criterion, the prototype URL, the dogfood notes, the learning. The point is not the prototype. The point is the practice, with every structural property of the loop (budget, pre-committed criterion, dogfood, logged learning) honoured rather than skipped.

The failure mode this exercise exists to pre-empt is running the loop without the budget, without the criterion, or without the log — the shape that becomes the anti-pattern in [Chapter 7](../07-infinite-loop-slot-machine.md). You install the muscle by running the *full* loop at least once; subsequent loops reuse the structure.

## Prerequisites

- You have read [Chapter 3](../03-intent-to-prototype-loop.md) in full, and skimmed [Chapter 4](../04-prototype-first-vs-spec-first.md) enough to run the four-axis diagnostic on the feature you pick.
- You have a daily-stack tool picked per [Chapter 2](../02-the-modern-prototyping-stack.md) — specifically, one tool from category 2 (from-brief fullstack). If you have not picked one, pick one now (Lovable, Replit Agent, or Bolt — each will work for this exercise).
- You have **one real intent** from your current work — a customer need, a stakeholder ask, a support ticket pattern, a product gap you've observed. Not a toy. Not a demo idea. Something you'd be glad to spend two hours on even if the prototype is killed.
- The intent scores prototype-first on at least 3 of 4 axes from [Chapter 4](../04-prototype-first-vs-spec-first.md). If any single axis is spec-first, pick a different intent — this exercise is not the place to practice the harder spec-first judgement.
- You have **two consecutive hours** on the calendar, with your phone face-down and your Slack set to Do Not Disturb. The budget is non-negotiable; fragmenting the two hours is the first anti-pattern.

## Steps

### 1. Capture the intent (10–20 min)

Per [Chapter 3](../03-intent-to-prototype-loop.md) step 1. One paragraph, in prose:

- **Who.** A specific user segment, named.
- **What they are trying to do.** The verb matters.
- **Why it matters now.** Name the surface — ticket, call, Slack thread — that justifies today's time.
- **What "better" looks like.** A heuristic, not a solution.

Save the paragraph in a file called `loop-01-intent.md`. Timestamp it. Do not revise this paragraph later in the exercise; if the intent needs revising, that is a step-4 learning, not a step-1 edit.

### 2. Write the kill criterion (5 min)

Per [Chapter 3](../03-intent-to-prototype-loop.md) step 2. One sentence.

- Observable in dogfood in under 2 minutes.
- Sharper than "it should feel right."
- Pre-written — before any prototyping starts.

If you cannot write this sentence, your intent is not sharp enough. Return to step 1, sharpen, then try step 2 again. Budget this iteration at 10 minutes maximum; past that, the intent is not ready today and you should restart the exercise next week with a different (or clarified) intent.

### 3. Build the first prototype (60–90 min)

Open your category-2 tool. Paste a prompt that is prose, specifies the data shape, and names the non-goals explicitly ("do NOT add auth, payment, analytics").

Timer on. Build the first version. Hit the kill criterion OR run out of budget, whichever comes first.

**Failures you'll hit and the right responses** (from [Chapter 3](../03-intent-to-prototype-loop.md), step 3):

- Data shape wrong → one re-prompt, 5 minutes.
- One component wrong → pop to v0, iterate, paste back, 15 minutes.
- Nothing runs → one error-paste round; if three rounds fail, abort and try a different tool.
- Scope creep → re-prompt with non-goals in bold.

Past three rounds of these: abort. Document the abort in your log. The time is lost; the learning (this tool or this intent is in the wrong shape) is not.

### 4. Dogfood, grade honestly (15–30 min)

Open the URL. Follow the user path from step 1. Run five inputs; one vanilla, two edges, two cases you specifically expect to break. Grade against the kill criterion verbatim — not "mostly meets."

Record in `loop-01-dogfood.md`:

- For each of five inputs: the input, the output, pass/fail.
- The specific thing that surprised you (surprising-right is as valuable as surprising-wrong).
- The specific thing that is ambiguous — where you could not grade pass/fail because the criterion was not sharp enough.
- Keep or kill.

### 5. Log the learning (10 min)

Per [Chapter 3](../03-intent-to-prototype-loop.md) step 5. The five-bullet format:

- **Intent.** One sentence, copied from step 1.
- **Kill criterion.** One sentence, copied from step 2.
- **Keep or kill.** One word.
- **What I now know that I did not know two hours ago.** The actual learning.
- **Next move.** One sentence.

This file (`loop-01-learning.md`) is the artefact that survives the exercise. Everything else is supporting evidence.

### 6. The post-exercise reflection (15 min)

In `loop-01-reflection.md`, answer three questions:

- Did I hit the two-hour budget? If not, which step bled? (Common bleeders: step 3 iteration rounds, step 4 edge-case rabbit holes.)
- Did the pre-written kill criterion do its job? Did I rationalise it mid-exercise or hold the line?
- If I were running this loop tomorrow on a different feature, what one specific thing would I do differently?

The reflection is the compounding mechanism — the thing that makes loop #2 cheaper than loop #1.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **All five artefacts exist** and are timestamped: `loop-01-intent.md`, `loop-01-criterion.md` (or the criterion as a section inside the intent file), `loop-01-prototype.{url|screenshot|repo}`, `loop-01-dogfood.md`, `loop-01-learning.md`, `loop-01-reflection.md`.
- **The kill criterion was pre-written** (the timestamp or git history proves it). If you cannot demonstrate this, the exercise is not complete; rerun.
- **The dogfood grade is literal** — not "mostly met" — against the pre-written criterion. The dogfood notes name a specific pass or fail per input.
- **The verdict is one word.** Keep or kill. Ambiguous verdicts ("maybe," "ship it but with changes") mean the loop did not converge; that is a learning, but it needs to be named as such in the reflection.
- **Total elapsed time is ≤ 2 hours**, or if longer, the reflection names the specific step that bled and the plan to avoid it next time.
- **The learning in step 5 names a specific thing you did not know before.** Not "the tool was fast" or "it was useful to try" — a concrete fact about the feature, the user, or the brief ("the triage view is the wrong unit — the flow is a queue across customers, not a page per customer").
- **A killed prototype is a valid outcome.** If your verdict is "kill," you still meet all criteria above. The best learnings often come from kills.

## Starter guidance

- **Resist step-2 skipping.** The pre-written criterion is 5 minutes and it changes the exercise's shape fundamentally. Almost every failure of this exercise — in my experience and in the guidance that produced [Chapter 7](../07-infinite-loop-slot-machine.md) — traces to a missing or vague step 2.
- **Use the fake data you generate first.** A category-2 tool will generate mock data for your prototype. Resist the urge to wire real data in the first loop; that is a different, slower exercise. Mock data is the right fidelity for a two-hour loop.
- **Do not polish the prototype.** Polish is the tell for an upcoming scope creep. If the prototype is ugly and meets the criterion, it is done; polishing it signals you have time to burn — which is the slot-machine lever in waiting.
- **Keep the stopwatch running.** Visible timer. When it hits 2 hours, stop writing — whatever you have is step 4. Honest incompletion is fine; dishonest overrun is not.
- **Picking too easy an intent.** The exercise is a muscle-builder. If your kill criterion was obviously going to pass, you did not learn much. On the next loop, pick an intent where you are not sure the prototype will meet the criterion — the uncertainty is where the learning lives.
- **Picking too hard an intent.** Equally common: an intent that needs a 10-hour prototype. If your step-1 paragraph requires four systems and two integrations, cut scope. The exercise is one feature, one surface, one user.

## Stretch goals

- **Run the loop twice in the same week on two different intents.** The second loop is where the muscle starts to feel real. The reflection file from loop 1 feeds loop 2's step 1.
- **Share the learning log with the stakeholder who originated the intent.** They are the ultimate judge of "did you learn the right thing." A two-sentence Slack message with the keep/kill verdict and the specific learning will get a faster and sharper response than a polished write-up.
- **Instrument the two-hour timer.** Note the timestamp at the end of each step. Over several loops, the shape of your bleed becomes visible — most PMs bleed the same step (usually step 3) in the same way. Knowing your personal failure mode is leverage.
- **Redo the exercise with a killed previous intent.** Take a loop-01 that ended in a kill and come back a week later with a reshaped intent. The compounding from loop to loop is what the module is building toward; this stretch surfaces it explicitly.

## Keep it

Save all six artefacts in the same folder (`loop-01/`). This is the first entry in your running prototyping log. Next loops go into `loop-02/`, `loop-03/`, etc. Over a quarter, the log is the evidence of the practice — useful to yourself, useful to your manager in a performance review, useful to an interviewer who asks about your weekly cadence.

Next up: [Exercise 03 — Ship a PM-Authored PR Responsibly](exercise-03-ship-a-pm-authored-pr-responsibly.md).
