# Exercise 04: Ship the Brief → Prototype → Brief Iteration Twice

**Module:** [Module 03: PRDs and Briefs as Agent Context](../README.md) · **Time:** ~4 hours · **Output:** three versioned briefs (v1, v2, v3), two prototype-run observation notes, and a change log

## Problem statement

Chapter 4 named the new PM lifecycle: **brief → prototype → refine the brief → …**. You do not actually install the loop by reading about it. You install it by running it — through at least two full turns, each with the brief revised in place, each with a specific observation from a prototype run driving the revision.

This exercise is the loop, done deliberately, on one feature. At the end you have three versioned briefs (v1 → v2 → v3), two prototype-run observation notes, and a change log that explains every edit. The exit condition is **no new surprises** — if your second prototype run produces no surprises against your v2 brief, you are done. If it does produce surprises, you run a third turn.

You are not trying to produce a perfect brief. You are trying to see — in your own hands, on your own feature — how fast the brief can tighten when prototype evidence drives the edit, and where you personally drift when you start.

## Prerequisites

- You have read [Chapter 4](../04-brief-prototype-brief-the-new-loop.md) and [Chapter 7](../07-the-brief-as-a-living-document.md). Reading [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md) and [Chapter 6](../06-capturing-tribal-knowledge-as-structured-context.md) alongside the loop pays off.
- You have a v1 brief. The ideal input is the brief you produced in [Exercise 02](exercise-02-draft-the-five-slot-brief-for-one-feature.md); the brief from [Exercise 01](exercise-01-rewrite-a-legacy-prd-for-an-agent-executor.md) is a usable substitute. The brief must have all five slots filled; thin slots are *good* for this exercise, because they produce the most visible surprises.
- You have an AI tool capable of exercising the brief. Candidates: Claude or ChatGPT in the browser (paste brief + sample input, read output), an IDE-integrated agent (Cursor, Windsurf, Claude Code), or any code-generation tool that can run a short script. The tool matters less than the feedback loop — you need something that will turn the brief into a concrete output you can inspect.
- You have 3–5 representative input cases for the feature, ideally including at least one "vanilla" case and two edge cases. [Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) covers how to pick evaluation inputs well; for this exercise, hand-picking a diverse set is fine.
- You have ~90 minutes of uninterrupted time per loop turn and are willing to run at least two turns.

## Steps

### Loop turn 1

1. **Open the v1 brief.** Confirm the version header. Confirm the five slots are all present. If anything is thin, do NOT pre-tighten it — the point of the loop is that the prototype reveals what to tighten.

2. **Build or stage the prototype.** The lightest version of this: paste the brief into an AI tool as the system or user prompt, and separately paste the first representative input. For code-generating prototypes, ask the tool to produce the code that implements the brief and then run it against the input. For prose-generating prototypes, the output is the direct response. **Record what the brief looked like at the start of the run** (the version number is enough — the file is under version control, or you keep a saved copy).

3. **Run against each representative input.** For each of your 3–5 inputs, produce an output. Save all outputs. Do not grade them yet — collect them first, so you are not tempted to re-grade earlier ones with later evidence.

4. **Observe three things for each output**, as per [Chapter 4](../04-brief-prototype-brief-the-new-loop.md#2-observe-three-things):
   - Where did the model surprise you? (Any output — right or wrong — that wasn't what you expected is a surprise worth capturing.)
   - Where were the acceptance criteria ambiguous? (A reviewer verdict you flip-flop on is ambiguous.)
   - Where did you need context the brief doesn't carry to decide pass/fail? (Context in your head that the brief didn't name is a slot that needs tightening.)

5. **Write the loop-turn-1 observation note.** One page, with a labeled section per observation. Each observation names the slot it points to.

6. **Refine to v2.** Open the brief. For each observation:
   - Edit the slot(s) the observation points at.
   - If an acceptance criterion was ambiguous, apply the four moves from [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md).
   - If context was missing, add it to the slot it most naturally binds.
   - If a tool call surprised you, tighten slot 3 (tool access).

   Bump the version at the top of the brief (`Version: <date> / v2`). Append a change log entry per [Chapter 7](../07-the-brief-as-a-living-document.md): version + date, which slots changed, and *why* (the specific observation from step 4 that drove the edit).

### Loop turn 2

7. **Re-run the prototype against the same inputs, plus 1–2 new edge cases.** The old inputs re-test the slots you tightened; the new ones probe for surprises the first set did not reveal. Save all outputs.

8. **Observe and write note 2.** Same three observation questions. This note should be shorter — the loop is converging — but if it is not, that is itself a finding, and worth writing down.

9. **Decide: stop or run turn 3.**
   - If the second run produced **no new surprises, no ambiguous criteria, and no "I needed context the brief doesn't have" moments**, you are done. Bump the version to v3 only if there are edits (e.g., a minor tightening; a comment added for a stakeholder). If nothing changed, note this in the change log: "v2 clean on re-run; no edits."
   - If the second run produced **any** of the three observation types, run a third turn. Bump to v3 after, with a third change-log entry.

10. **Write the end-of-loop reflection.** Half a page, three questions:
    - Which slot took the most work across the two (or three) turns? Was it the one you expected?
    - What did the first prototype run find that you would have missed sitting at your desk?
    - Which of the four acceptance-criteria moves ([Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md)) did the loop teach you to reach for faster?

## Starter guidance

- **Save the brief at the start of every run.** It is tempting to edit the brief mid-run when you see something you want to change. Resist — the point of the loop is that edits come *between* runs, driven by the full picture of observations. Mid-run edits mix the signal.
- **The prototype doesn't have to be "built."** If a hand-driven dry-run (paste brief + input, read output) is the fastest way to exercise a slot, do that. The loop is about iteration speed; the prototype's implementation detail is a cost, not an asset.
- **Record the surprising-right outputs.** The bias is to note only where the model was wrong. [Chapter 4](../04-brief-prototype-brief-the-new-loop.md#2-observe-three-things) is explicit: a surprising-right output is a sign your brief was permissive enough to allow a behaviour you didn't specify. Tighten slot 2 or slot 4 so next time, the right behaviour is *required*, not lucky.
- **Keep the brief in one file.** [Chapter 7](../07-the-brief-as-a-living-document.md) is the discipline. Do not create `brief-v2.md`; edit `brief.md` and bump the version inside it. The exercise is partly about building the habit.
- **A clean run is not failure.** If your v2 brief produces zero surprises on turn 2, that is the exit condition, not a signal that you should contrive new surprises. The honest two-turn exit is more valuable than a three-turn loop that produces "surprises" for the sake of the exercise.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Three versioned briefs exist** (v1, v2, v3 — or v1, v2 with a note that v2 was clean on re-run). Each version has a version header at the top; the change log underneath has a dated entry for each version.
- **Two observation notes exist**, one per loop turn. Each note names at least one surprise, one ambiguity, or one "needed context not in the brief" moment. If turn 2 was clean, the note explicitly says so, with the inputs that were re-run listed.
- **Each change log entry names its driving observation.** Not "clarified slot 4" but "slot 4 criterion 2 rewritten to require `ending in NNNN` format after turn-1 output paraphrased as `ending in XXXX`." The change log is a trail for a future reader (or future-you).
- **Slots demonstrably tightened between v1 and v2.** A diff between the two shows specific edits — a new edge-case bullet, a shape rule, a do-not-do line, a sharpened decision boundary. If the diff is purely cosmetic, the loop produced no learning and the exercise is not done.
- **End-of-loop reflection is in the brief or an adjacent file** (half a page), with named slots and named moves from [Chapter 5](../05-acceptance-criteria-that-survive-a-models-interpretation.md).
- **The brief is still one file.** Three forks (`brief-v1.md`, `brief-v2.md`, `brief-v3.md`) does not meet the acceptance criterion. Edit in place, version at the top, change log underneath.

## Stretch goals

- **Run the loop three times.** Deliberately pick a feature large enough that v2 is unlikely to converge. You will observe the diminishing-returns curve: turn 1 is usually a large edit, turn 2 a medium one, turn 3 a small one. The curve shape tells you when you are ready to ship; a flat curve across three turns means the brief is scoping too much and should be split.
- **Share the final brief with an engineer or agent-runtime owner.** Ask them to point at the slot they would have asked you to tighten before implementation. If they name a slot you already tightened across the loop, the loop has done its job. If they name a slot you did not touch, that is a free third-turn signal.
- **Instrument the prototype.** Add a short structured log that records, per run, which acceptance criteria passed, which failed, and which were ambiguous. Over multiple turns, the structured log is a data set that tells you which criteria are stable and which keep moving. [Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md)'s evaluation framing extends this from a single PM's loop to a team-scale eval pipeline.

## Keep it

Save the final brief, the two (or three) observation notes, the change log, and the reflection. The loop is the habit this module is here to install; the artefacts are the evidence it ran. On the next feature you brief, the loop should start to feel like what it is — the actual way PMs now ship agent-executed work.

Next up: [mod-004: Prototyping with AI as a PM](../../mod-004-prototyping-with-ai-as-a-pm/README.md), which takes the prototype side of this loop and turns it into its own fluency.
