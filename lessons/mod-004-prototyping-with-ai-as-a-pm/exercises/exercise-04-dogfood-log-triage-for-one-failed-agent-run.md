# Exercise 04: Dogfood Log Triage for One Failed Agent Run

**Module:** [Module 04: Prototyping with AI as a PM](../README.md) · **Time:** ~2 hours · **Output:** one failure write-up plus the brief revision (or the hand-off ticket) the diagnosis produced

## Problem statement

Faros AI's hire bar ([jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6](https://jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6)) expects the PM to diagnose agent failures from logs rather than hand them to engineering unread: *"You dogfood aggressively and dig into the logs to understand why an agent failed."* [Chapter 6](../06-dogfood-and-log-triage.md) names the PM-owned diagnostic loop: run → logs → isolate → write-up → hand-off. This exercise is the first instance of that loop, run on one real failure.

The failure can be your own prototype's (if you have one that misbehaved) or a captured sample (your team's shipped agent, or a public example). Either source is valid; what matters is that the failure is *real* — a synthetic failure does not exercise the diagnostic muscle in the same way. Real failures have context the synthetic kind lacks: the specific input that triggered it, the specific tool-call chain that went wrong, the specific expected-vs-actual delta that made someone notice.

The deliverable is the one-paragraph failure write-up from [Chapter 6](../06-dogfood-and-log-triage.md) — the format with Run ID, Input, Expected, Actual, Isolated to, Specifically, Recommended fix, Owner — and then the artefact the recommended fix actually requires (a brief revision, a filed ticket, or a model-capability escalation note).

## Prerequisites

- You have read [Chapter 6](../06-dogfood-and-log-triage.md) in full, especially the three-question check and the one-paragraph write-up format.
- You have a failed agent run to diagnose. Candidates, in order of preference:
  1. Your own prototype or shipped agent that misbehaved recently.
  2. A captured failure from your team's agent (the on-call engineer or the ML team usually has a few; ask).
  3. A publicly-documented agent failure from a vendor blog, incident write-up, or research paper. (Weaker — the context is thinner — but valid if the first two are unavailable.)
- You have access to the trace tooling the agent runs on (LangSmith, Langfuse, Arize, Datadog traces, the vendor's own console, or the raw logs). If you do not, a conversation with engineering or ML to get read access is the first step; this is itself a worthwhile outcome.
- You have the brief (or the system prompt, or the equivalent "instructions for the model") that the agent was running against. If you have the trace but not the brief, your diagnosis will be partial; find the brief or pick a different run.

## Steps

### 1. Pick the run and gather the artefacts (20 min)

Settle on one specific failed run. For that run, assemble:

- The Run ID or trace URL.
- The input that triggered it.
- The brief / system prompt the agent was running against.
- The acceptance criteria the brief named (what the agent was *supposed* to do).
- The actual output or action the agent produced.
- Any error, if the run errored rather than merely producing a wrong result.

If any of these is missing, either find it or pick a different run. The diagnosis in step 3 only works if all six are present.

### 2. Read the trace (30–40 min)

Walk through the six objects named in [Chapter 6](../06-dogfood-and-log-triage.md):

- The request.
- The model call(s): system + context + user turn + model output + tool call(s).
- Each tool call: tool name, arguments, result, errors.
- The tool-call chain: order and reasoning.
- The final output.
- The error, if any.

Write a running note as you read — three or four sentences per object, no more. The note is scratch work; it is the raw material for step 3.

Read the trace once end-to-end before you form hypotheses. The temptation is to jump to the cause at the first suspicious line; resist. Many diagnoses that look obvious at line 20 are wrong because they miss context from line 50.

### 3. Run the three-question check (20 min)

Apply [Chapter 6](../06-dogfood-and-log-triage.md)'s three questions in order:

**1. Did the agent see the right inputs?** Yes/no with specifics.

**2. Did the tool return the right thing?** Yes/no with specifics — or N/A if the agent did not call a tool.

**3. Did the model make the right decision given correct inputs and correct tool output?** Yes/no with specifics.

The first "no" is your isolation point. If all three are "yes," re-read the trace — the failure is almost certainly in step 1 or 2 and you missed something. If all three are legitimately "yes" and the output is still wrong, the failure is in the acceptance criterion itself: the brief said "this is acceptable" for something it should not have. That is a valid diagnosis and lands on the brief revision in step 5.

### 4. Write the one-paragraph write-up (20 min)

The format from [Chapter 6](../06-dogfood-and-log-triage.md):

> **Run ID:** `<trace URL or ID>`
> **Input:** `<one sentence>`
> **Expected:** `<one sentence tied to the brief's acceptance criteria>`
> **Actual:** `<one sentence>`
> **Isolated to:** `<step 1: inputs | step 2: tool | step 3: model decision>`
> **Specifically:** `<one or two sentences naming the exact object that is wrong>`
> **Recommended fix:** `<one sentence — brief revision, tool fix, model-capability escalation, or agent-design change>`
> **Owner:** `<PM | engineer-on-tool | engineer-on-agent-design>`

Short. Opinionated. Verifiable. The person reading this should be able to agree or disagree with the diagnosis in 5 minutes by replaying the trace.

### 5. Produce the fix artefact (20–30 min)

Depending on your "Recommended fix" line:

- **Brief revision (PM-owned).** Edit the brief in place. Bump the version per [mod-003 Chapter 7](../../mod-003-prds-and-briefs-as-agent-context/07-the-brief-as-a-living-document.md). Append a change-log entry naming the specific observation that drove the edit.
- **Tool fix (engineer-owned).** Open a ticket. The ticket description is substantially your write-up, with a specific request ("tool `crm.read_replies` returns `content: \"****\"` when the content is empty rather than null; please make it return null so the agent can detect the masking case").
- **Agent-design change (engineer-owned).** Open a brief or a design doc. The design question lives in [mod-006](../../mod-006-agent-design-autonomy-hitl-escalation/README.md)'s territory; your write-up names the trigger, the design proposes the shape.
- **Model-capability escalation (ML team or vendor-owned).** Open the conversation with the right owner and include the trace. The scope here is not yours; naming it correctly is.

### 6. Hand-off conversation (if relevant) (10–20 min)

If the fix is engineering-owned, send the write-up ahead of a conversation. The conversation itself follows [Chapter 6](../06-dogfood-and-log-triage.md)'s moves: open with the three-question outcome, separate diagnosis from fix, confirm the owner, agree the regression-check inputs for after the fix lands.

If you are not yet comfortable holding this conversation live, practice: write the opening sentence down and read it to yourself. The social script matters; stumbling through "so, uh, I looked at the logs and I think, maybe…" undermines the write-up.

### 7. Reflection (15 min)

In `log-triage-reflection.md`, answer:

- Did the three-question check land on an answer, or did you have to go back and re-read?
- Which step was your attention most tempted to skip? (Step 1 is usually the tempted skip — "I know what the inputs were.")
- Did the recommended fix match the Owner line? (A PM-owned fix is often cheaper than an engineering-owned one; if your diagnosis keeps pointing at engineering, re-check whether the brief is really blameless.)
- What would you change about the write-up format for your organisation's specific context?

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **The six artefacts from step 1 are collected and referenced.** Trace URL, input, brief, acceptance criteria, actual output, error (if any).
- **The three-question check is answered explicitly** — each question has a yes/no with a specific observation, not a vibe.
- **The one-paragraph write-up uses the eight fields** in the Chapter 6 format, and each field is one sentence (two for "Specifically" is fine).
- **The write-up names a step-isolation that you can defend.** "Isolated to: step 3 — model decision" with "Specifically: the model saw correct inputs and correct tool output; it chose to call `escalate` instead of `respond` because the brief's decision boundary said 'escalate on cancel-intent,' which this reply matched by case-insensitive substring but should not have by intent."
- **The fix artefact exists.** A brief revision (with version bump and change-log entry), a filed ticket, a design proposal, or a documented escalation note. One of them, not a vague "need to fix."
- **If the fix is engineering-owned, the hand-off conversation happened** (or is scheduled, or sent as a message that explicitly asks for the engineer's reply). An unfiled diagnosis is not a diagnosis.
- **The reflection names the step you were tempted to skip** and the specific thing you learned about the diagnostic process. (Not just about the feature.)

## Starter guidance

- **The first read of the trace is for shape, not cause.** The temptation to form a hypothesis at line 20 is strong; resist it. The second read, once you have the shape, is where hypotheses land.
- **Do not blame the model as the default.** The three-question check exists specifically to push back on that default. Most agent failures are in the brief or the tool, not in the model's decision. If your write-up blames the model and the Owner line is "ML team," double-check — you are probably missing a step-1 or step-2 observation.
- **A PM-owned fix is a good outcome.** If the diagnosis lands on "brief revision," that is a *specific thing you can do today* rather than an open-ended wait on engineering. The brief-revision outcome is often the fastest path from failure to resolution.
- **Specificity in "Specifically" is the whole craft.** The difference between a useful write-up and a useless one is almost entirely in that field. "The model picked the wrong template" is useless; "the model picked template 2 because the decision rule in the brief ranked templates by reply-sentiment, and the reply contained the word 'thanks' which the brief's heuristic treated as positive but the content was a sarcastic 'thanks, this is now the third time'" is useful.
- **Use the tooling the engineers use.** If your org uses LangSmith, learn LangSmith; if Langfuse, Langfuse; if raw logs, learn the log format. A write-up produced from the same tool the engineers see is trusted faster than a write-up produced from screenshots.

## Stretch goals

- **Repeat the exercise on three different failures over a month.** The muscle compounds — the first three-question check takes 20 minutes, the fifth takes 5.
- **Catch the failure yourself in dogfood before engineering catches it.** The aggressive-dogfood habit from [Chapter 6](../06-dogfood-and-log-triage.md) is what moves you from "diagnoses failures reactively" to "spots failures proactively." A write-up from a failure *you found in dogfood* is a stronger signal than one from a failure a user escalated.
- **Share the write-up template with your team.** If your organisation does not have a standard failure-write-up format, propose the Chapter 6 format. The tooling-independent shape means it works across whatever trace system your team settles on; the specificity means engineers will not have to re-derive the diagnosis.
- **Pair with an engineer for a diagnosis session.** Ask an engineer who handles agent failures to sit with you for one triage session. Their heuristics ("I always check X first before reading the trace") compress months of calibration into an hour.

## Keep it

Save the trace reference, the six artefacts, the three-question check notes, the one-paragraph write-up, the fix artefact, and the reflection in the same folder (`log-triage-01/`). Over time, the collection becomes a *failure taxonomy* for your specific agent — the shapes of brief gaps, tool bugs, and model misreads that your system produces most. That taxonomy is what mod-002's eval set is eventually built from.

That completes the four exercises. The module is installed when you have run each at least once, and genuinely installed when you have run Exercise 02 (the loop) and Exercise 04 (the triage) on real work several times. Return to the [module README](../README.md) for the hand-off to mod-005.
