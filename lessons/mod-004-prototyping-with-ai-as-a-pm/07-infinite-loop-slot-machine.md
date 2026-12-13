# The "Infinite Loop With a Slot Machine" Anti-Pattern

> **Chapter 7 of 8 · Module 04: Prototyping with AI as a PM**

Every fluency has a failure mode where the fluency itself becomes the work. For PM prototyping, that failure mode is the **infinite loop with a slot machine** — a session where the PM prompts, regenerates, prompts again, feels the small reward of the shinier output, and drifts for three hours without ever hitting the keep-or-kill decision the loop exists to produce. The outputs look like progress. The log of learnings — the only real artefact from [Chapter 3](03-intent-to-prototype-loop.md) — is empty.

This chapter is the symptom set, the honest diagnosis, and the exit move. The connection to [Mod-001's](../mod-001-the-delegation-decision/README.md) under-delegation failure mode is not incidental: this is what under-delegation looks like when the executor is a model and the PM is in the driver's seat. The PM is doing work the model should finish, then re-rolling, because the re-roll feels more decisive than the hard thinking.

## Why the metaphor

A slot machine's reward schedule is *variable ratio* — a small, unpredictable payoff that keeps the player engaged much longer than a fixed schedule would. A model generating variations of a prototype is the same shape. Most outputs are close to the last one; occasionally one is visibly better; the occasional "better" keeps you pulling the lever. The behavioural literature on variable-ratio reinforcement is clear: it is the most addictive schedule known.<!-- needs-research: cite Ferster & Skinner (1957) or a more modern reference on variable-ratio schedules; current version paraphrases from behavioural-psychology commonplace --> That is not a judgement — it is the mechanism. The fluency of the tools makes the lever cheap to pull; the variable reward keeps your hand on it.

The "infinite loop" half of the metaphor is the other half: the loop has no exit condition because the two things that produce one — the pre-written kill criterion ([Chapter 3](03-intent-to-prototype-loop.md), step 2) and the dogfood check ([Chapter 3](03-intent-to-prototype-loop.md), step 4) — have been quietly dropped. Without those, the loop is open-ended by construction.

## The symptom set

You are in the anti-pattern if any three of the following are true at once:

- **Two or more hours in a prototyping tool with no keep-or-kill decision logged.** The Chapter 3 budget is being stretched; nothing committed either direction.
- **No pre-written kill criterion.** You cannot point at a sentence you wrote before the first build that says what "fail" looks like.
- **More than ten prompts into the same prototype.** The first five-ish prompts are productive; past that, you are mostly regenerating variations of the same basic output.
- **The tool is choosing the UI, not you.** You are reacting to what it produces rather than driving toward a target. "Oh, I like that color" / "huh, let me see the other layout" are the tells.
- **Slack-shaped excitement, write-up-shaped silence.** You have posted three screenshots to a channel; you have not written the one-paragraph learning that justifies the time.
- **The feature belongs on the spec-first side.** [Chapter 4](04-prototype-first-vs-spec-first.md)'s axes score the feature spec-first, but you are prototyping anyway because the prototype feels productive.
- **You are tired and still iterating.** The slot-machine physics specifically keep you going past the point where you would have stopped on any other task.

Three or more of these together — stop. The exit move is below; do not try to "finish" the session.

## The honest diagnosis

Three questions, in order, when the symptom set triggers:

### 1. Did I write the kill criterion before I started?

If no — this session was never going to produce a decision. Not because you lack discipline, but because the structure was missing. The exit move is to *write the kill criterion now* against the last prototype and grade honestly. Usually, the honest grade is "kill." Log the learning and stop.

### 2. Is this feature actually prototype-first?

If the axes from [Chapter 4](04-prototype-first-vs-spec-first.md) score the feature spec-first, no amount of prototyping produces the artefact the feature needs. The hours are not recoverable; the next hour will not change that. The exit move is to close the tool and write the spec.

### 3. Am I avoiding harder work?

The slot machine is often a flight from a different, harder task on the desk. The intent-captures that are still vague. The stakeholder conversation that will be uncomfortable. The eval set you owe mod-002 for the model-behaviour feature next door. The written spec you keep putting off. The prototype is low-friction; the harder work is high-friction; the gradient leads where it always leads.

Naming this to yourself is uncomfortable and almost always correct when you have been iterating past the budget without a decision. The exit move is to pick the hard thing and start it.

## The tie-back to mod-001

[Mod-001](../mod-001-the-delegation-decision/README.md) treats the delegation decision as the daily move of an AI-augmented PM: *which part of this work goes to the model, and which part does not.* The under-delegation failure mode it names — the PM doing work a model could finish, because the PM mistrusts the model or wants to stay in the loop — has a prototyping-specific version.

Here, the under-delegation is not refusing to use the model. The model is being used heavily. The under-delegation is **refusing to let the output be decisive** — regenerating instead of deciding, iterating instead of committing, prompting instead of writing the spec that would end the session. The PM has kept themselves at the centre of an inner loop that should have exited an hour ago. That is the same under-delegation, in a different clothes. The exit requires the same move: trust an output, write down what you learned, and stop.

## The exit move, concretely

Five minutes, in this order:

1. **Save the current state of the prototype.** The URL, or a screenshot, or the brief that drove it. You do not have to use it again; you need the evidence that the session happened.
2. **Write the kill criterion that *should* have been written at the start.** One sentence. No more. The best signal you are in the anti-pattern is that this sentence is surprisingly hard to write — you have been iterating for hours without knowing what success looks like.
3. **Grade against it honestly.** Walk through the prototype's actual behaviour vs. the criterion. If you cannot grade it in the dogfood sense ([Chapter 3](03-intent-to-prototype-loop.md), step 4), the grade is "kill."
4. **Log the learning.** Even for a killed session. "Spent two hours in Lovable on the dunning dashboard. No pre-written criterion; the hour was mostly regenerating. The actual learning: the ambiguity is in the triage flow, not the dashboard — need to redo the intent." That log is the artefact; the hour is not wasted if the log exists.
5. **Close the tool.** Physically. Shut the tab. If the next hour is a slot-machine temptation, the friction of re-opening the tab is a useful speed bump. (Do not switch to a different prototyping tool — that is the same anti-pattern with a different reward schedule.)

The exit is almost never graceful. You will feel like you are stopping mid-stride, like one more prompt would have produced a breakthrough. The slot-machine physics make that feeling exactly what the behavioural mechanism predicts. The hour-long version of "one more prompt" is what the anti-pattern consists of.

## Before the next session — the pre-commitment moves

Several small pre-commitment moves prevent re-entry to the anti-pattern on the next prototyping session:

- **Set the two-hour timer at the start of the session.** Literal clock. When it fires, grade. Do not extend.
- **Write the kill criterion first.** Chapter 3's step 2 is a pre-commitment device that *specifically* targets slot-machine physics.
- **Keep a running "prototyping sessions log."** A one-line entry per session: intent, criterion, keep/kill, learning. The log makes a pattern of empty-learning sessions visible; three in a row is a signal to reconsider whether the current project is prototype-first at all.
- **Partner with a colleague on a 10-minute dogfood check.** Schedule the dogfood for a specific time with another person in the calendar. The social commitment makes the check happen; the external observer makes the grade honest.
- **Starve the reward schedule.** The specific move: when you feel the "one more prompt" urge, stop *before* you look at the next output. The urge to see the output is the lever. Not pulling is the discipline.

## When the behaviour is socially sanctioned

The anti-pattern becomes especially dangerous when the organisation rewards it. Three environmental signals that your team is sanctioning the slot machine:

- **Screenshots are the status update.** If your Slack #ai-prototypes channel is full of shiny mocks and empty of "kill" write-ups, the culture is selecting for the anti-pattern.
- **Leadership celebrates the "look what the AI made" moment without asking for the learning log.** Variable-ratio reward from above adds to the variable-ratio reward from the tool.
- **No one has asked about a kept-vs-killed ratio.** If every prototype in the repo is kept, nothing is being killed; if nothing is being killed, no real decisions are happening.

The fix for the environmental case is upstream of this chapter — a conversation with your leadership or a change in the ritual of how prototypes are shared. The small move inside the chapter's scope: when you post a screenshot in a shared channel, post the kill criterion and the verdict with it. The culture changes faster than you expect when the artefact is modelled.

## Common mistakes

- **Treating the exit as failure.** The exit is the correct move. The hour is spent; shortening the slot-machine tail is the win. A PM who exits gracefully today spends tomorrow's two hours on a loop that actually produces a decision.
- **"I was almost there."** The slot machine is specifically designed to produce that feeling at every moment. "Almost there" is not evidence of imminent success — it is evidence that the reward schedule is working as designed.
- **Switching tools instead of exiting.** "Lovable isn't working; let me try Replit Agent" is the anti-pattern with a context-switch tax on top. Different tool, same loop.
- **Blaming the model.** The model is doing what you asked. The loop exists because the exit conditions are missing. Fixing the model will not fix the loop.
- **Avoiding the anti-pattern by not prototyping.** The failure mode of over-caution is giving up the two-hour loop entirely and reverting to spec-first on every feature. The craft is the loop *with* the kill criterion and the budget; retreating to never-prototype is a different, slower failure mode.

## Summary

- The anti-pattern: open-ended prototyping with variable-ratio rewards from the model, no pre-written kill criterion, no dogfood, no learning logged.
- Three-of-seven symptom check; when it fires, the exit is five minutes: save, write the criterion, grade, log, close.
- The honest diagnosis is one of three: no kill criterion written, feature is spec-first, or you are avoiding harder work.
- The connection to [mod-001](../mod-001-the-delegation-decision/README.md)'s under-delegation is the same move: trust an output, write down what you learned, stop iterating.
- Pre-commitment (two-hour timer, kill criterion, session log, partnered dogfood) prevents re-entry. Environmental fixes (criterion-and-verdict posts, kept-vs-killed ratio visibility) prevent the organisation from rewarding the anti-pattern.
- The exit is not failure; it is the shape of the discipline this module is installing.

Next: [Chapter 8 — Common Mistakes and What Mod-004 Does Not Cover](08-common-mistakes-and-whats-next.md).
