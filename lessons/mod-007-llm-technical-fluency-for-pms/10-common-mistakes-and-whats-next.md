# Common Mistakes and What Mod-007 Does Not Cover

> **Chapter 10 of 10 · Module 07: LLM Technical Fluency for PMs**

The module has walked from the single API call ([Chapter 2](02-the-llm-api-as-the-core-primitive.md)) up through the stack to the three trade-off questions ([Chapter 9](09-the-three-trade-off-questions.md)). This closing chapter does two jobs: name the anti-patterns PMs fall into even after learning the vocabulary, and draw a sharp line around what the module did *not* teach — so the handoffs to peer tracks and later modules are explicit.

## Nine anti-patterns

These show up even in PMs who could pass a vocabulary quiz. Learning the terms is not the same as installing the reflex.

### 1. Thinking in characters, not tokens

Budgeting prompt length, context, or cost in "words" or "pages" when every system in play speaks tokens. The resulting estimates are off by 20–50% and the surprise lands when you're over a cost ceiling you didn't know you had.

**Fix.** Learn your rough token-per-page ratio for the kind of content you work with. Paste anything you plan to put in a prompt into a tokenizer — OpenAI publishes an interactive one at [platform.openai.com/tokenizer](https://platform.openai.com/tokenizer); Anthropic, Google, and others expose token counts via their SDK / API, with third-party widgets in between — and look at the count.

### 2. "We'll just use the big context window"

Assuming a 1M-token context eliminates the need for RAG. It doesn't — attention degradation ([Chapter 3](03-the-context-window-as-a-product-constraint.md#what-degrades-inside-the-window)) still applies, cost grows linearly with input length, and latency grows too. Big context is a prototyping accelerant, not a production default.

**Fix.** Start in long context, measure, migrate to RAG when the cost/scale/freshness math demands it ([Chapter 6](06-the-retrieval-trilemma.md)).

### 3. Fine-tuning as the default knob

Reflexively proposing fine-tuning when the right answer is "RAG, or a better prompt, or both." Fine-tuning is comparatively slow (data curation, training, eval), harder to maintain (every corpus change means a retrain), and usually the wrong move for *knowledge*. The practitioner default, echoed by the major providers' own guidance, remains: fine-tune for *behaviour* (voice, format, classification), retrieve for *knowledge*.

**Fix.** Sequence: long-context → RAG → fine-tune-for-behaviour. Only skip earlier stages when there is a specific reason.

### 4. Pasting a specific prompt into the brief

Shipping a PRD that contains a prompt the PM wrote verbatim — often a prompt the PM found on Twitter — as if it were a required mechanism. The engineer either has to honour the prompt (which may not work with the model actually being used) or quietly rewrite it, at which point the brief is misleading.

**Fix.** Specify the *outcome* the model has to produce — the five-row product-prompt checklist in [Chapter 4](04-the-prompt-engineering-surface.md#the-product-prompt-checklist) — and let the engineer or `prompt-engineer` author the phrasing.

### 5. Not naming the deny-list for tool calling or MCP

Writing *"the agent can use CRM tools"* without naming which tools specifically and which the agent must not call. Combined with MCP's low-cost tool exposure, this means the agent sees the entire `crm-mcp` server's surface, which may include destructive tools the PM didn't mean to authorise.

**Fix.** The brief's slot 3 names tools in and tools out, by MCP name. Enforcement is the engineering layer's job ([Chapter 7](07-tool-calling-agents-and-mcp.md), [mod-003 Chapter 8](../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md), [mod-006 Chapter 5](../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md)).

### 6. Treating streaming as a latency fix

Confusing *perceived* latency (the user sees text appear quickly) with *actual* latency (the response takes just as long to finish). Streaming is a UX win for chat, but it is not a cost or latency reduction for structured outputs (JSON, tool calls) where the application has to wait for the whole response anyway.

**Fix.** When the feature does an action (tool call, JSON for downstream use), streaming gives no user-visible benefit. Budget to actual latency.

### 7. Agents when a workflow would do

Wrapping deterministic control flow in an agent because "agents are modern." The pattern is: a flowchart the team could have coded is implemented as a model-driven loop that is slower, more expensive, less predictable, and harder to evaluate. [Mod-006 Chapter 3](../mod-006-agent-design-autonomy-hitl-escalation/03-deterministic-workflows-vs-agentic-approaches.md) covers this at length.

**Fix.** If the control flow is knowable, write the control flow in code and call the model at each step. Use an agent when the sequence of steps is itself a decision the model has to make.

### 8. No freshness SLO

Specifying a RAG feature without naming how fast new content becomes retrievable. The design ships; a user asks about something published three days ago; the model confidently contradicts current reality. The PRD never said how fresh "fresh" was.

**Fix.** Add a freshness SLO to the spec. Include a freshness dimension on the AI product metric panel ([mod-002 Chapter 4](../mod-002-team-scale-evaluation-of-ai-features/04-ai-product-metrics.md)).

### 9. No migration trigger

Picking long-context / RAG / fine-tune without naming the condition under which the pick gets revisited. The architecture gets frozen into the roadmap; six months later, the feature's unit economics or freshness profile has drifted and nobody has a trigger for the conversation.

**Fix.** Every architecture pick has a migration trigger. Write it next to the pick, not in a separate document.

## What mod-007 does *not* cover

The whole-track scope boundary. In each case the thread is explicit so you know where to pick it up.

### Deep prompt-pattern authoring

Chain-of-thought, self-consistency, reflexion, tree-of-thought, injection defences, model-specific tuning. Belongs to the **`prompt-engineer`** peer role at L30. The product-level surface is [Chapter 4](04-the-prompt-engineering-surface.md); the craft is elsewhere.

### Writing MCP servers and tool schemas

Transport (stdio, HTTP, SSE), auth (OAuth, API keys), schema design in JSON Schema, lifecycle, rate limits, failure modes. Belongs to **[`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md)**. Mod-007 covers the PM-visible surface of MCP; the server-side implementation is engineering.

### Choosing and operating embedding models and vector stores

Benchmarking `text-embedding-3-large` vs. `voyage-3` vs. `cohere-embed-v3`; choosing between pgvector and Pinecone and Qdrant; sizing the index; tuning the re-ranker; operating the ingestion pipeline. All engineering. The PM's role is the one-page spec in [Chapter 5](05-embeddings-and-vector-stores.md#what-you-commission-vs-what-the-engineer-builds).

### Fine-tuning mechanics

Training-data curation at scale, LoRA vs. full fine-tune, hyperparameter choice, eval-driven iteration on the fine-tune. Mostly **[`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md)** and sometimes an ML engineering function. The PM picks "fine-tune for behaviour" at the trilemma level ([Chapter 6](06-the-retrieval-trilemma.md)); the training work is deferred.

### Serving architecture

Where the model runs (hosted API, self-hosted, on-device), how latency is budgeted across the stack, GPU vs. TPU, batching, quantisation, inference optimisation. **[`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md)**. The PM-side observable is the latency and cost question from [Chapter 9](09-the-three-trade-off-questions.md); the implementation isn't.

### Code / tool for AI-assisted engineering workflows

How a software engineer uses AI in their own workflow — IDE copilots, code-generation, agentic coding, verification loops — is the **[`ai-assisted-software-engineer`](../../../ai-assisted-software-engineer-learning/README.md)** peer track, scoped to "shipping software with coding agents as part of the team: decomposing work, writing specs and repository context, reviewing and testing AI-written code, and knowing when to take the keyboard back." The PM doesn't need the implementation but should know the role exists.

### Multi-agent orchestration and agent-framework selection

Picking between LangChain / LangGraph, CrewAI, the Microsoft Agent Framework (successor to AutoGen), Vercel AI SDK, OpenAI Agents SDK, Anthropic's SDK agent primitives. Running agents that spawn sub-agents. All engineering; the [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) track in the sibling AI Engineering curriculum is the peer role.

### The evaluation discipline

Writing evals before specs, offline eval sets, LLM-as-judge, AI product metrics, A/B testing probabilistic outputs, catching silent model regressions. **[Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)** covers this end to end. Mod-007 gives the vocabulary; mod-002 gives the discipline.

### The agent-design artefacts

Autonomy tiers, escalation, review surface, audit trails, the five-slot agent spec. **[Mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)**. Mod-007 gives the vocabulary for the components (tool call, agent loop, MCP) that the spec sits on top of.

### The safety and compliance frame

Product-scope responsible AI, NIST AI RMF, EU AI Act, disclosure obligations. **[Mod-009](../mod-009-responsible-ai-at-product-scope/README.md)**. Mod-007 names the safety-relevant capabilities ([Chapter 8](08-safety-relevant-capabilities.md)); mod-009 installs the governance frame.

### The partnership mechanics

How a PM runs working sessions with `prompt-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `agentic-ai-engineer`. **[Mod-010](../mod-010-cross-functional-partnership-with-ai-builders/README.md)**. The vocabulary from mod-007 is the input to those sessions.

## Before you move on

You have the vocabulary. The four exercises for this module are where the vocabulary becomes usable in a review:

- **[Exercise 01: Read a System Design Doc and List the Three Trade-Off Questions](exercises/exercise-01-read-a-system-design-doc-and-list-the-three-trade-off-questions.md)** — apply [Chapter 9](09-the-three-trade-off-questions.md) to a real or realistic design doc. *2 hours.*
- **[Exercise 02: Pick RAG vs. Fine-Tune vs. Long Context for Three Features](exercises/exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md)** — run the trilemma from [Chapter 6](06-the-retrieval-trilemma.md) on three concrete feature shapes. *3 hours.*
- **[Exercise 03: Walk One Feature Through the LLM Stack End-to-End](exercises/exercise-03-walk-one-feature-through-the-llm-stack-end-to-end.md)** — trace one feature from user request to model response across every component covered in the module. *3 hours.*
- **[Exercise 04: Write the PM Side of an MCP Integration Brief](exercises/exercise-04-write-the-pm-side-of-an-mcp-integration-brief.md)** — write slot 3 of a five-slot brief against a real MCP server's tool surface. *2 hours.*

Do all four. The vocabulary is installed by Chapter 2; the fluency is installed by exercises 01–04 run against real design docs and real briefs.

Next: **[mod-008 — AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md).**
