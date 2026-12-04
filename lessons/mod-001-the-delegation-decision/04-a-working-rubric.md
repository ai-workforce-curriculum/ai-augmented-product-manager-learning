# A Working Rubric

> **Chapter 4 of 7 · Module 01: The Delegation Decision**

The four variables from [Chapter 3](03-the-four-variables.md) need to combine into a decision. Here is a rubric compact enough to run from memory while you stand in a hallway or stare at a calendar invite. Score each variable 1–3, combine, read off the move. The number is advisory; the point is to have looked.

## The formula

```
Delegability = Verifiability + Context + Reversibility − Judgment load
```

Range: **−2 to +8**. The first three variables push toward delegating; judgment load pushes away. The subtraction is deliberate — a high-judgment task overrides even perfect verifiability and context.

## The score-to-move table

| Score | Move |
|---|---|
| **5+** | **Delegate confidently.** Brief well, check the output, move on. |
| **2–4** | **Delegate the draft or a subtask.** Keep the final shape yours. |
| **0–1** | **Keep the task.** The model may still be useful as a devil's advocate or completeness checker — never as the author. |
| **≤ −1** | **Don't delegate.** Using the model here is a misuse of the tool. |

The thresholds are not sacred — your own calibration after Exercise 01 may shift them by a point. What matters is that a four-variable look produces a recommendation, every time, in under a minute.

## The one-minute discipline

Scoring from memory on a per-task basis is the whole point. The habit is:

1. Name the task in one sentence.
2. Score V, C, R, J on a 1–3 scale from your gut.
3. Compute. If the recommendation surprises you, that is the signal — ask why.
4. Either delegate (and log the verification you owe) or don't (and get on with it).

If step 2 takes you more than thirty seconds, you are over-thinking it. The rubric is supposed to be *cheap*. It's not a committee; it's a reflex you are installing.

## Worked example 1 — delegate confidently

**Task.** Write the problem-statement section of a PRD for the pricing-page redesign the growth team just briefed me on.

| Variable | Score | Why |
|---|---|---|
| Verifiability | **3** | I'll read every sentence; I can diff against the brief. |
| Context availability | **3** | I can paste the brief, the current pricing page, and the three complaints from support. |
| Reversibility | **3** | It's a draft nobody acts on without review. |
| Judgment load | **1** | Some framing choices are mine, but most of the section is synthesis of pasted context. |

**Total: 3 + 3 + 3 − 1 = 8. Delegate confidently.**

Verification budget: ~10 minutes to read the section against the pasted context. If the model would have taken you an hour, your net is ~50 minutes of focus returned. Use them on the trade-off section of the same PRD — which, as the next example shows, you should not delegate.

## Worked example 2 — keep the task

**Task.** Decide whether to cut the self-serve onboarding flow from v1 to hit the deadline.

| Variable | Score | Why |
|---|---|---|
| Verifiability | **1** | There is no clear "right answer" to check against. |
| Context availability | **1** | Depends on things I know but haven't written down (CEO's tone on launch, sales commitments, eng morale). |
| Reversibility | **1** | The call sets the launch narrative. |
| Judgment load | **3** | This is the kind of trade-off the role exists for. |

**Total: 1 + 1 + 1 − 3 = 0. Keep it.**

The model still has a role — *after* you have written a draft memo announcing the call, ask it to pressure-test the memo: what does the memo assume, who does it talk past, what counter-argument does it not engage? That is a delegation of the completeness check, not of the decision.

## Worked example 3 — the easy win

**Task.** Pull the five customer quotes from last week's interview notes that mention onboarding friction.

| Variable | Score | Why |
|---|---|---|
| Verifiability | **3** | I can diff the output against the notes. |
| Context availability | **3** | I can paste the notes. |
| Reversibility | **3** | I'm using the quotes in a draft. |
| Judgment load | **1** | Selection taste is mine, but the mechanical search is not. |

**Total: 3 + 3 + 3 − 1 = 8. Delegate every time.**

If you are reading through transcripts yourself to find the quotes you already know are there, you are under-delegating. This is the unglamorous task that produces the biggest week-over-week focus gain, because PMs keep absorbing this kind of work out of a sense of diligence.

## When scores sit on the boundary

Two moves for when the number is right on a threshold:

- **Split the task.** A score of 3 on a whole PRD often decomposes into a 7 on the problem-statement paragraph and a −1 on the open-trade-offs paragraph. Score at the smallest unit where your answer would change. Don't delegate the PRD; delegate the sections that score well.
- **Lower the stakes.** If the score is marginal because reversibility is low, can you insert a review step and raise it? A draft nobody will send without your eyes is high-reversibility. Making the delivery path safer changes the rubric.

## Why the rubric is a number, not a flowchart

A flowchart would ask "is verifiability high?" and branch. A number lets a very high score on one variable compensate for a medium score on another — which is how real tasks actually behave. A task with V:3 C:3 R:3 J:3 still totals 6; you delegate the draft and keep the decision. A flowchart that short-circuited on "J=3? Don't delegate" would throw away the useful 90% of the task.

The rubric is deliberately permissive in that way. It is designed to produce the right default even when one variable is pulling hard against the others.

## Summary

- `Delegability = V + C + R − J` on a 1–3 scale per variable.
- Four buckets: **5+** delegate confidently; **2–4** delegate the draft; **0–1** keep but use the model as a checker; **≤ −1** don't involve the model.
- Score at the smallest unit where the answer would change — often a paragraph, not an artefact.
- The point is to have looked. The number is a reflex, not a verdict.

Next: [Chapter 5 — The Cost of Verification](05-the-cost-of-verification.md).
