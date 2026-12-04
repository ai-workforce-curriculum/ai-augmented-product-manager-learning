# Exercise 03: Walk One Feature Through the LLM Stack End-to-End

**Module:** [Module 07: LLM Technical Fluency for PMs](../README.md) · **Time:** ~3 hours · **Output:** a one-page diagram + per-hop annotation of one feature, with cost / latency / risk at each step

## Problem statement

The previous two exercises stayed at the review and roadmap level. This one is the end-to-end walk. Pick **one** AI feature — a feature you work on, a feature you want to build, or one of the three shapes from [Exercise 02](exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md) — and trace exactly what happens between a user's input and the response, naming every component the module covered and what each one costs in dollars, latency, and risk.

A feature walked end-to-end this way is a feature the PM can brief, review, and defend in retro. A feature that lives only as a paragraph in a PRD is a feature where the first production incident surfaces something the PM hadn't thought about.

## Prerequisites

- You have completed [Exercise 02](exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md) or have a feature of your own with enough detail to describe (user intent, model choice, retrieval / context strategy, any tools the agent calls).
- You have read Chapters [2](../02-the-llm-api-as-the-core-primitive.md)–[9](../09-the-three-trade-off-questions.md). This exercise is the synthesis — you will lean on every chapter.
- You have paper and a pen, or a diagramming tool. A whiteboard works. A spreadsheet works. Any format where you can draw boxes, arrows, and annotations is fine.

## Steps

1. **State the feature in one sentence.** Who uses it, what do they get, what triggers the AI call. "A support agent types a customer question into our console, and the assistant returns a draft response plus two source citations within 4 seconds."
2. **Draw the stack.** Draw the components, left to right, in the order they execute. For a typical RAG-shaped feature, that's roughly:
   - **User input** (the question / request).
   - **Pre-processing** (any prompt shaping the application does — rewriting the query, adding user context, retrieving user permissions).
   - **Retrieval** (embedding the query, vector search, optional re-ranker). *Omit this step if your feature doesn't use retrieval.*
   - **Prompt assembly** (system prompt + retrieved chunks + conversation history + user message, with any few-shot examples).
   - **LLM call** (model, context, max_tokens, temperature, tools available).
   - **Tool calls, if any** (the agent loop, one hop per tool call).
   - **Post-processing** (parsing structured output, running safety checks, formatting for display).
   - **Response delivery** (streamed or batched, with any citations or metadata).

   For an agent-shaped feature, the LLM call and tool call hops repeat until the agent finishes. Draw the loop explicitly.
3. **Annotate each hop with four fields.** For every box:
   - **What it is** (one phrase: *"embedding of the user's query via `text-embedding-3-large`"*).
   - **Input / output token estimate** or **data size** (as applicable).
   - **Latency contribution** at the median (ms).
   - **One risk at this hop** — what breaks here, and how is it detected.
4. **Compute the totals.** Sum the latency contributions to get a median end-to-end latency; sum the input and output tokens for the dollar cost of a typical call. Both numbers are rough. Write them under the diagram, with the per-request cost at your chosen model's current pricing.
5. **Mark the three trade-off dimensions.** Next to the diagram, annotate:
   - **Latency gate.** Which hop is the single biggest contributor to median latency? To p95?
   - **Cost gate.** Which hop is the single biggest contributor to per-request cost?
   - **Freshness gate.** Where in the stack is the newest point the system can "see"? (Usually the retrieval or tool-call step; sometimes the prompt itself.)
6. **Name the safety-relevant capabilities.** For each hop that involves tool use, code execution, computer use, or long-horizon planning, name the capability and the review question from [Chapter 8](../08-safety-relevant-capabilities.md) that applies.
7. **Write the two-paragraph walk.** Paragraph one: trace the happy path in plain prose, naming each hop. Paragraph two: name the single hop most likely to fail in production and the detection / recovery path if it does.

## Starter guidance

- **Draw it before you write.** The diagram's the artefact. The prose is the summary. Start on paper.
- **Keep the hops at the right granularity.** "The model generates the response" is one hop. You don't need to split it into "prefill" and "decode" unless you're specifically reasoning about prefill-vs-decode latency. Err on fewer, meaningful hops.
- **The agent loop is one hop drawn as a loop.** Don't draw 20 boxes for a 20-step agent; draw the loop with the typical step count annotated and mark the per-step cost. The budget check in [Chapter 7](../07-tool-calling-agents-and-mcp.md#the-three-agent-era-costs-to-name-in-reviews) is the question you're answering.
- **Name the specific model.** "The LLM call" is less useful than "`claude-opus-4-7`, 32k input, 1k output, temp 0.2." Specificity surfaces the cost and latency.
- **Rough numbers are fine.** You do not need real production telemetry. The exercise is about *having the structure and the magnitudes* in your head, not about measuring to three sig figs.
- **Stay at the PM level.** You are not writing a design doc. You are producing a one-page picture a PM can defend in a review.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A single-page diagram.** The feature's stack is drawn, with every hop labelled in the order of execution.
- **Every hop has four annotations.** (What, token/data size, latency contribution, risk).
- **End-to-end totals are visible.** Median latency and per-request cost are computed and stated, with the model and pricing assumption in a footnote.
- **The three trade-off dimensions have a named gate.** The single biggest latency contributor, the single biggest cost contributor, and the freshness horizon are each identified on the diagram.
- **Safety-relevant capabilities are named.** Any hop involving tool use, code execution, computer use, or long-horizon planning has the capability named and the review question from [Chapter 8](../08-safety-relevant-capabilities.md) attached.
- **A two-paragraph walk.** Plain prose. Happy path + the single most-likely-to-fail hop and its detection / recovery path.

## Stretch goals

- **Walk it with an engineer.** The acid test of the diagram is handing it to the implementing engineer and asking them to mark everything you got wrong. Where the engineer corrects you, that is the gap in your mental model worth closing.
- **Run it against three traffic levels.** How does the end-to-end latency change at p50, p95, and p99? Which hop's variance drives it? Streaming moves the perceived-latency curve for chat but not for structured outputs — which does your feature produce?
- **Layer on the eval / review surface from mod-002 and mod-006.** Where in the stack does the [eval harness](../../mod-002-team-scale-evaluation-of-ai-features/README.md) sample? Where does the [agent review surface](../../mod-006-agent-design-autonomy-hitl-escalation/07-the-human-review-surface-as-a-product.md) attach? Marking the observability boundaries makes the diagram usable for the next retro.
- **Do the adversarial pass.** For every hop, write one sentence of the attack a user (or an attacker) could run on it: "The retrieval step can be manipulated by a user who includes injection prompts in a document they uploaded to the knowledge base." You are not writing the mitigation; you are naming the surface. Carry it forward into [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md).

## Keep it

Save the diagram and the two-paragraph walk. This is the artefact you re-use — the next time a feature's design doc comes across your desk, you'll draw the same picture. The second draw takes half as long as the first; by the fifth feature, the walk is a ten-minute reflex.

The next exercise, [Exercise 04](exercise-04-write-the-pm-side-of-an-mcp-integration-brief.md), takes a specific slice of the stack — the tool-list / MCP interface — and produces a shipping-adjacent artefact against it.
