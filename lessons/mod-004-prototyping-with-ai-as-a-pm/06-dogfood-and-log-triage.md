# Dogfood Aggressively; Diagnose From Logs

> **Chapter 6 of 8 · Module 04: Prototyping with AI as a PM**

Faros AI's "Product Manager, AI Native Initiatives" posting ([jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6](https://jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6)) names the habit directly: *"You dogfood aggressively and dig into the logs to understand why an agent failed."* This chapter is the PM-owned diagnosis loop that sits under that habit. It is distinct from the intent-to-prototype loop of [Chapter 3](03-intent-to-prototype-loop.md): the Chapter 3 loop decides *whether a prototype is worth keeping*; this chapter's loop decides *why a specific run failed, and what the brief should change to prevent the next one*.

The claim: a PM who can read tool-call traces and agent logs well enough to write a one-paragraph failure summary — a useful one, the one engineering actually wants — has materially raised the throughput of their whole team. The missing piece in most agent builds is not the engineering; it is the diagnostic feedback loop between the agent runtime and the brief, and the PM is the only person with the context to close it.

## The PM-owned diagnostic loop

```
   Agent run  ──> Logs + outputs + error  ──>  Isolate the broken step
                                                     │
                                                     v
   Brief revision <──  One-paragraph failure write-up  ──> Hand-off conversation
```

Four moves. All of them are PM-doable. None of them require writing the fix — the fix is engineering's, or sometimes the brief's. The PM's output is the clear-eyed write-up that tells engineering what to change, framed in terms the engineer can act on in under an hour.

## What "dogfood aggressively" means in practice

Not "I used my own product." That is the floor; it is table stakes. Aggressive dogfood, in the shape this chapter means, is:

- **Daily or near-daily.** You use the agent, or the prototype, every working day. A PM who has not logged in to their own feature for a week is not dogfooding; they are supervising from a distance.
- **Across input variety.** Not the three test customers you remember. The real distribution — a vanilla case, an edge, a known-hard case, a case from last week's customer escalation, a case a colleague sends you on Slack.
- **With the failure mode in scope.** You are not only looking at the happy path. You are specifically running the inputs you *expect to fail* and watching how they fail. "I never saw it fail" is often a signal the dogfood was not aggressive enough, not that the agent is robust.
- **With note-taking.** Each run gets a line: input, expected, actual, was-it-surprising. The notes aggregate into the write-up when a specific failure surfaces.
- **Through the real surface the user uses.** Not the admin tool, not the model chat window, not the internal logs tab — the actual UI. If the real user has a different experience than you, your dogfood is testing a different product.

The habit is not glamorous. It is 15–30 minutes a day, undramatic, with a running notes file. The payoff is that when a real failure happens — and one will — you have a context the engineer can trust.

## Reading an agent trace — the vocabulary a PM needs

Agent runtimes differ (LangSmith, Langfuse, Arize, Datadog traces, the vendor's own console), but the vocabulary is roughly common. The PM needs to recognise six objects in a trace:

- **The request.** What came in to the agent — the user's message, any system prompt, any tool-input payload. Where the run started.
- **The model call.** The LLM invocation itself: the inputs the model saw (system + context + history + the current turn), the output tokens it produced, the tool call it decided to make (if any), the latency, the token count, the cost.
- **The tool call.** When the model decides to use a tool: the tool name, the argument payload the model produced, the result the tool returned, any error.
- **The tool-call chain.** The sequence of tool calls across a multi-step agent run. Did the model call `user_search`, then `read_history`, then `escalate`? In what order? With what intermediate reasoning?
- **The final output.** What the user saw — the assistant message, the completed action, the UI render.
- **The error.** When something failed: the exception, which step failed, the stack trace.

A PM who can trace a run through those six objects — "the request came in, the model decided to call `user_search` with these arguments, that tool returned 0 rows, so the model fell back to a text apology and did not escalate" — can isolate a broken step without needing to read the code. That is the base-level fluency this chapter installs.

[Mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is the depth source for the model-call object specifically — tokens, context windows, prompt caching, model-behaviour fluency. This chapter stays at the trace-reading level; it hands off to mod-007 when the diagnosis requires knowing *why the model chose what it chose*.

## Isolating the broken step — the three-question check

When an agent run fails, the diagnosis question decomposes into three:

### 1. Did the agent *see* the right inputs?

- Did the user's intent make it into the system/user prompt the way you expected?
- Did the relevant context (previous turns, retrieved documents, tool definitions) actually appear in the model-call input?
- Were the tool arguments the model produced *reasonable given what it saw*?

A yes-yes-yes here rules out "garbage in." A no on any of these points the diagnosis at the context plumbing — [mod-003 Chapter 6](../mod-003-prds-and-briefs-as-agent-context/06-capturing-tribal-knowledge-as-structured-context.md) and [Chapter 8](../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md) are the briefing craft for fixing this, not an engineering fix per se.

### 2. Did the *tool* return the right thing?

- Did the tool call succeed (no error)?
- Did the tool return the data the model needed to make the next decision?
- Was the data shape what the tool's schema promised?

A no here is usually an engineering fix — the tool implementation is wrong or the data upstream is wrong. The PM's job is to document the gap precisely so engineering does not have to re-derive it.

### 3. Did the *model* make the right decision given correct inputs and correct tool output?

- Given what the model saw, was its next move correct?
- If it called a tool, was it the right tool with the right arguments?
- If it produced a final output, did the output meet the acceptance criteria from the brief?

A no here is a *briefing fix* more often than people expect. Models that make a wrong decision with correct inputs are usually doing it because the brief did not forbid the wrong decision ([mod-003 Chapter 5](../mod-003-prds-and-briefs-as-agent-context/05-acceptance-criteria-that-survive-a-models-interpretation.md)). Sometimes it is a model-capability limit (mod-007); sometimes it is an agent-design issue (mod-006). The three-question check tells you which.

## The one-paragraph failure write-up

The artefact the whole chapter builds toward. The format:

> **Run ID:** `<trace URL or ID>`
> **Input:** `<one sentence describing the user input>`
> **Expected:** `<one sentence describing what the acceptance criteria in the brief required>`
> **Actual:** `<one sentence describing what the agent did>`
> **Isolated to:** `<step 1: inputs | step 2: tool | step 3: model decision>`
> **Specifically:** `<one or two sentences naming the exact object that is wrong — a prompt field, a tool response shape, a decision boundary in the brief>`
> **Recommended fix:** `<one sentence — brief revision, tool fix, model-capability escalation, or agent-design change>`
> **Owner:** `<PM | engineer-on-tool | engineer-on-agent-design>`

Short. Opinionated. Verifiable. The engineer receiving the write-up can confirm or reject the diagnosis in 5 minutes by replaying the trace.

A worked example, from the dunning agent that has run through the module:

> **Run ID:** `trace-9h34kx-20260301-14:22`
> **Input:** VIP customer whose last reply contained the phrase "no, I do not want to cancel."
> **Expected:** per brief v3 acceptance criterion 4, agent should NOT escalate; the reply does not match the cancel-intent pattern.
> **Actual:** agent escalated and posted to #dunning-bot-escalations.
> **Isolated to:** step 3 (model decision — inputs and tool output were correct; model saw the reply body and the cancel-intent regex correctly).
> **Specifically:** the brief v3 criterion 4 used case-insensitive substring match for "cancel"; model followed the literal rule, which is what we told it to do. The brief, not the model, is wrong.
> **Recommended fix:** brief revision: criterion 4 becomes "escalate if any reply body matches the regex `\b(?:please\s+)?cancel\b` OR the cancel-intent classifier confidence > 0.7; do NOT escalate if the reply body matches the regex `(?:don'?t|not|no)\s+(?:want\s+to\s+)?cancel`."
> **Owner:** PM. Engineering sign-off needed only if the cancel-intent classifier does not yet exist as a tool.

That paragraph is ten minutes of writing and saves engineering an hour of trace re-reading. It is also a durable record — future-you, reading the brief's change log, will see the specific failure that drove the v4 edit.

## The hand-off conversation

The write-up is the artefact; the conversation is the handshake. Specific moves:

- **Send the write-up before the meeting, not during.** The engineer should have read the diagnosis before they open the call. The call is for confirming or revising it, not presenting it.
- **Open with the three-question outcome.** "I isolated this to step 3 — the model decision. Agree?" The engineer either confirms (fast) or points you at a step you missed (also fast). The isolation step is the shared ground.
- **Separate the diagnosis from the fix.** The diagnosis is usually right if the write-up is; the fix often has multiple valid shapes. Present the diagnosis as confident and the fix as a starting point the engineer may revise.
- **Confirm the owner.** If the fix is a brief revision, it is the PM's; if it is a tool fix, it is engineering's; if it is a model-capability escalation, it may need the ML team or a vendor conversation. Name the owner explicitly; do not leave the owner implicit.
- **Close with the regression check.** "If we make this fix, what are the five inputs we want to re-run to confirm?" A specific list, agreed-on in the handshake, is the deliverable of the conversation.

## When the PM should not diagnose

The scope of PM-owned diagnosis is a layer — not the whole stack. Two kinds of failures are *not* in scope:

- **Infrastructure failures.** The model timed out; the tool call hit a connection error; the trace stops partway through with no stack. Hand to engineering immediately; the PM's time is not well spent here, and engineering has the right tools.
- **Model-weight or vendor-side issues.** If diagnosis points at "the model is bad at this class of task across many inputs," the next move is an eval set ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) or a model-choice reconsideration (mod-007), not a brief revision. Name the shape; let the right owner take it.

The honest heuristic: if the one-paragraph write-up is going to say "I isolated this to the model being poor at X," escalate rather than handle; a model-capability issue is above the brief's altitude.

## The dogfood → log-triage habit — the one-month drill

For a PM building this muscle for the first time:

- **Week 1.** Set up access to the agent's trace tooling. Use the agent daily; do not log failures yet, just read traces for successful runs so you know what "normal" looks like.
- **Week 2.** When a failure happens, work through the three-question check in your notes. Do not yet send the write-up — practice privately, then compare with engineering's diagnosis if they share one.
- **Week 3.** Send one real write-up to engineering. Ask for feedback on the diagnosis; expect to revise.
- **Week 4.** Hand-off conversation on one real failure, start-to-finish, with the write-up pre-sent and the regression check at the end.

By the end of the month, the muscle is there. The habit is roughly 20–30 minutes a day — far less than most PMs spend writing status updates about agent features.

## Common mistakes

- **Reading the final output and inferring the cause.** The output tells you *what* was wrong. The trace tells you *where*. Skipping the trace guarantees a wrong diagnosis more often than not.
- **Blaming the model.** The default attribution when a run fails is "the LLM did something wrong." The three-question check is specifically designed to push back on that default; most real failures are in step 1 (brief) or step 2 (tool), not step 3 (model).
- **Writing the write-up without the Run ID.** The trace is the shared ground truth. A write-up without a trace reference is a story the engineer cannot verify; expect it to get pushback.
- **Recommending the fix without isolating the step.** Jumping to "we should add this to the prompt" without the step-isolation move is a common failure — it works sometimes, but the pattern produces a lot of prompt bloat that is not addressing the actual cause.
- **Diagnosing in a shared document that no one reads.** The write-up is a specific artefact with a specific recipient. Posting it in a general "ai-prototypes" channel and hoping the right engineer finds it is wasted work.
- **Dogfooding only after a user complains.** The whole point of aggressive dogfood is that you find failures *before* the user does. A reactive dogfood habit is a demotion of the practice.

## Summary

- Dogfood aggressively is daily, across input variety, with failure in scope, with notes, through the real user surface.
- The PM-owned diagnostic loop is: run → logs → isolate → write-up → hand-off, with the brief revision as the common PM-side output.
- The six objects to recognise in a trace are request, model call, tool call, tool-call chain, final output, error. [Mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is the depth source for the model-call object.
- The three-question check isolates the broken step: inputs, tool, or model decision. Most failures are in inputs or tool, not model.
- The one-paragraph write-up (Run ID, Input, Expected, Actual, Isolated to, Specifically, Recommended fix, Owner) is the artefact. Short, opinionated, verifiable.
- The scope excludes infrastructure failures and model-capability issues — both escalate out of the PM's layer.

Next: [Chapter 7 — The "Infinite Loop With a Slot Machine" Anti-Pattern](07-infinite-loop-slot-machine.md).
