# The Cost of Verification

> **Chapter 5 of 7 · Module 01: The Delegation Decision**

Every delegated task incurs a **second** task: checking the output. If you budget only the first and not the second, you will over-delegate — because the spreadsheet looks great right up until the postmortem.

Verification is the cost most PMs forget. This chapter installs the budget.

## Motivation: where the hidden time goes

When a PM says "the model drafted that in two minutes," the implied claim is that the task took two minutes. It did not. It took two minutes *plus* however long it takes to know whether to trust the output. The "plus" is almost always under-counted.

The failure pattern is predictable:

1. PM delegates a task that saves them 30 minutes of drafting.
2. PM skims the output in two minutes. It reads fluent.
3. PM ships.
4. Someone with the context notices, three days later, that one paragraph was subtly wrong.
5. PM spends 60 minutes on the follow-up — repair call with the customer, patch note to the team, revised memo.

Net: PM saved 28 minutes on the draft and spent 60 minutes cleaning up. The spreadsheet of "AI-saved time" counts step 1 and forgets step 5.

## The budgeting rule

Budget verification time **equal to what the model saved you, at least initially**. Reduce it only once you have data on where the model is reliable in *your specific workflow*, at the current model version, for *your typical prompts*.

Concretely: if a model drafts a competitive analysis in two minutes that would have taken you thirty, the net saving is only real if your check takes less than twenty-eight minutes. Set a timer; if you're still verifying at twenty-eight minutes, the task was not actually delegable at the fidelity the output needed.

The rule does three things at once:

- **It makes delegation decisions honest.** A lot of apparent AI productivity evaporates when verification is counted. That is the point — the decisions you make after counting are better than the ones made before.
- **It forces the verification step to actually happen.** If you have twenty-eight minutes in the calendar earmarked for checking, you check. If you have "a quick look" earmarked, you don't.
- **It starves bad delegation targets.** A task where verification eats the whole saving is a task the rubric would have flagged as low-verifiability. The budget is a second filter.

## The three verification traps

Three patterns make verification cheaper than it really is. Name them so you can see them in your own habits.

### Trap 1: Skimming for fluency

Model output reads fluent whether or not it is true. Reading a draft in a flow that notices "this sounds right" instead of "does this match the source" is the main way false claims ship.

**Practical fix.** When verifying, read with a specific question in mind: "Does paragraph N match line X of the source?" Not "does paragraph N sound ok?" The second question will return *yes* on text the model fabricated.

### Trap 2: Verifying the easy parts

The first paragraph of a draft is usually fine — summaries, framings, obvious context. The errors live in:

- Specific numbers, citations, and dates.
- Named entities (products, people, vendors) and claims about their behaviour.
- Edge-case treatments late in a long piece.
- "Confident" assertions where the source material was ambiguous.

**Verification cost is end-weighted; reading time is front-weighted.** Deliberately flip it: start verification at the last section, or the specific-fact section, before reading the intro.

### Trap 3: Stopping verification once a model has been right a few times

Reliability on your past prompts is not reliability on your next prompt. The error distribution is lumpy; the sample you have is small. "This model is reliable at competitive analysis" after three correct outputs is a prediction based on three data points. The fourth can be off, and the fourth is the one you forwarded unchecked.

Model behaviour also shifts under you when a vendor updates the backing model, adjusts default temperature, or changes the system prompt on a tool you call. A model that was reliable last month on your workflow may not be reliable this month. Keep verifying until you have *data*, not *impressions*, to drop the budget — and re-verify after any model version change.

This trap is the twin of mod-002's "silent model regression" problem, scaled to the individual. (See [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) for the team-scale version.)

## Low verifiability is worse than it looks

The rubric in [Chapter 4](04-a-working-rubric.md) scores verifiability 1–3. The verification budget explains why a 1 is so disqualifying.

- At **V=3**, the check is cheap. Net savings are real. Delegate.
- At **V=2**, the check is non-trivial but bounded. Delegation is often worth it; count the check time against the win.
- At **V=1**, delegating moves the task from "not done" to **"don't know if done."** That's the state where fluent-but-wrong output ships. Two outcomes: either you spend more on verification than you saved on drafting, or you don't — and then you are shipping untrusted output on a task where the stakes don't allow that.

"Don't know if done" is worse than "not done," because "not done" is visible and "don't know if done" is not. The whole point of the verification budget is to refuse to be in the second state.

## What a budgeted verification actually looks like

A rough checklist for the first thirty days of running the rubric, before you have calibration data on your own workflow:

1. **Set the budget before you prompt.** "I'll give this ten minutes of checking." Not after; the after-number is motivated reasoning.
2. **Decide the three specific things you will check.** "I will spot-check the three cited numbers against the source, read the acceptance criteria against the brief, and read the closing paragraph for tone." A verification plan is three concrete items, not "I'll read it over."
3. **Run the check end-first.** Start with specific claims and acceptance criteria, then edge cases, then the intro. The intro is unlikely to fail; the specific claims might.
4. **Log the delta.** When you find an error, write one line about what kind of error it was (fabricated fact, wrong framing, missed context, off tone). Over a month, the log tells you where the model is actually unreliable *for you*. That's how the verification budget shrinks with evidence.
5. **If verification would take longer than the saving, abandon the delegation.** The task was not delegable. That is not a failure — that is the rubric working.

## Summary

- Every delegated task carries a verification cost; budget it before you prompt.
- Starting rule: verification time ≈ time the model saved you, until you have evidence to shrink it.
- Three traps: **skim-for-fluency**, **verify-the-easy-parts**, **stop-after-a-few-wins**.
- Low verifiability moves the task from "not done" to "don't know if done." That is strictly worse.
- Log your errors. The budget shrinks with evidence, not with confidence.

Next: [Chapter 6 — Per-Task-Type Defaults for a PM's Week](06-per-task-type-defaults-for-a-pm-week.md).
