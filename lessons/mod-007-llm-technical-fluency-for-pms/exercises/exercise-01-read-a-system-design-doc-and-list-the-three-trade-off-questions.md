# Exercise 01: Read a System Design Doc and List the Three Trade-Off Questions

**Module:** [Module 07: LLM Technical Fluency for PMs](../README.md) · **Time:** ~2 hours · **Output:** an annotated design doc plus a one-page trade-off questions memo

## Problem statement

[Chapter 9](../09-the-three-trade-off-questions.md) named the three trade-off questions every AI-feature system-design doc has to answer: **latency vs. quality**, **cost per request vs. engagement**, **retrieval freshness vs. staleness**. Reading the chapter does not install the reflex. Running the questions against a real (or realistically simulated) design doc, finding the places each question has or has not been answered, and writing the follow-ups the design review should include — *that* is the reflex.

This exercise is the review you would have run on a design doc, written as a one-pager an architect can respond to. You are not rewriting the design. You are producing the questions a design review turns on.

## Prerequisites

- You have read Chapters [2](../02-the-llm-api-as-the-core-primitive.md), [3](../03-the-context-window-as-a-product-constraint.md), [5](../05-embeddings-and-vector-stores.md), [6](../06-the-retrieval-trilemma.md), [7](../07-tool-calling-agents-and-mcp.md), and [9](../09-the-three-trade-off-questions.md). In particular, the lists of "what's in play" and "red flags" in [Chapter 9](../09-the-three-trade-off-questions.md).
- You have access to one of the following:
  - **A real system-design doc for an AI feature** — one your team (or a public case study) has shipped or is shipping. Internal docs, published post-mortems, or detailed vendor case studies all work. If it's internal, redact what you must.
  - **A realistic simulated design doc** — write one yourself from a hypothetical feature brief (one of the briefs in `projects/` is a reasonable seed), or ask a model to generate a plausible one against a short feature description. The exercise works either way; the doc needs enough technical detail to argue with.
- You have a scratchpad (markdown, spreadsheet, or printout you can annotate).

## Steps

1. **Pick the doc.** It should be at least two pages and should describe at minimum: the feature's user intent, the model choice, the retrieval / context strategy, and the target traffic shape. If the doc is thinner than that, pick a different doc.
2. **Read it once cold.** Don't annotate on the first pass. Form a gut read of what the feature is, who uses it, and which components are in play.
3. **Annotate pass 1 — components present.** On a second read, mark every component from Chapters [2](../02-the-llm-api-as-the-core-primitive.md)–[8](../08-safety-relevant-capabilities.md) the doc explicitly names: model and version, context length, prompt structure, embedding model, vector store, retrieval strategy, tool calls, MCP servers, agent loop, safety-relevant capabilities. For each component, note *where in the doc* it shows up (page / section) and *in one sentence* what the doc says about it.
4. **Annotate pass 2 — trade-off answers.** For each of the three trade-off questions, mark the specific sentences in the doc that answer it. If the doc gives a specific number (latency budget, per-user cost, freshness SLO), underline that number. If a question is **unanswered**, write "not addressed" next to the heading you'd have expected it under.
5. **Write the memo.** One page, three sections — one per trade-off. In each section:
   - **The question as the doc answers it.** One sentence summarising what's in the doc.
   - **The gap.** One sentence naming what is missing, vague, or unmeasured. "The latency budget is not stated; the architect names three serial components but no end-to-end target."
   - **The one follow-up question you'd ask.** Phrased so the architect can answer it in the review, not post-hoc. "What is the p95 end-to-end latency target, and which component gates it at that p95?"
6. **Flag two red flags.** Read the "red flags" lists in [Chapter 9](../09-the-three-trade-off-questions.md) once more and name any that show up in this doc. If none do, say so — some docs are genuinely clean, and you want to be honest.
7. **Scope a migration trigger.** Pick the dominant trade-off in the design (the one the architect clearly optimised for) and write the one sentence describing under what condition the team should revisit the architecture.

## Starter guidance

- **The doc is the artefact; the memo is the output.** Don't rewrite the design doc. The point is to produce the three questions a review should turn on, in a form the architect takes seriously.
- **Think in specific numbers.** "The feature should be fast" is not an answer. "The feature's p95 end-to-end latency target is 2 seconds" is. Whether the answer is in the doc or not, the memo should state the numeric form you'd expect.
- **Don't try to resolve the trade-off.** You are not deciding whether the design is right. You are producing the question the review has to answer before it can decide.
- **Watch the hidden questions.** A design doc that only discusses latency and quality (and skips cost) or only cost and quality (and skips freshness) is a design whose weakest side you can name immediately by elimination.
- **If the doc has zero numbers**, that is the finding. A design doc with no specific numbers is a design that hasn't been pressure-tested. Say so in the memo.
- **One doc, not five.** The exercise is about the review reflex; one well-run analysis beats five shallow ones.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A specific doc, annotated.** You can show the annotated doc (your markup is visible; the sentences that answer each trade-off are marked; the unanswered ones are explicitly labelled).
- **A one-page memo with three sections.** Each section has (a) what the doc says, (b) the gap, (c) the single follow-up question.
- **Every follow-up question is specific and numeric where possible.** "What is the p95 end-to-end latency target, and which component gates it at that p95?" beats "what's the latency plan?"
- **Two red flags named (or honest 'none' with reasoning).** The red-flag list from [Chapter 9](../09-the-three-trade-off-questions.md) has been considered, not skipped.
- **A migration trigger stated.** One sentence identifying the dominant trade-off in the design and the condition under which the team should revisit the architecture.
- **Clean scope.** The memo does not try to redesign the feature. It produces the questions the review should answer.

## Stretch goals

- **Run the same pass on an agent-shaped feature.** If your primary doc is a single-turn generation feature, find a second doc for an agent-shaped feature (tool calls, multi-turn loop, MCP) and run the same three questions. Note which parts of the trade-off change shape.
- **Pre-mortem the design.** For each of the three unanswered or weakly-answered trade-offs, write one sentence of the production incident that would result. "The latency budget isn't stated, so three months in we discover the p95 is 12 seconds and the feature gets quietly disabled during peak traffic."
- **Trade memos with a peer.** If a colleague ran the exercise on the same doc, compare memos. Divergences in which trade-off you flagged as the weakest are the useful signal.
- **Walk the memo to the architect.** If the doc is from a live project, actually run the review. The acid test of the memo is whether the architect can answer each question in under two minutes; where they can't, those are the gaps worth closing in the design.

## Keep it

Save the annotated doc and the memo next to the exercise file. This becomes the first worked example in your personal AI-review reflex — a reference you return to when the next design doc lands.

The next exercise, [Exercise 02](exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md), moves from reviewing a single doc to running the retrieval trilemma across three feature shapes.
