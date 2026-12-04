# Module 07: LLM Technical Fluency for PMs

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 01](../mod-001-the-delegation-decision/README.md), [Module 03](../mod-003-prds-and-briefs-as-agent-context/README.md), [Module 06](../mod-006-agent-design-autonomy-hitl-escalation/README.md) (recommended)

An AI-PM is expected to walk into a system-design review, read the diagram, and ask the three right trade-off questions without the architect having to simplify for them. That expectation shows up as a hire bar in postings like *"deep familiarity with the current AI landscape — LLMs, AI agents, embedding models, RAGs, MCPs"* (Oxylabs, post-07) and *"strong technical foundations in software systems, APIs, SDKs, and familiarity with agents, tool-calling, LLM applications, and RAG systems"* (Articul8, post-18). This module is where you clear it.

The target is **product-level working fluency**, not an engineering course — you want to be able to name every box on the architect's diagram, predict what each one costs, decide between RAG / fine-tune / long context at the whiteboard, and voice the latency / cost / freshness trade-offs in the review. Deep prompt-pattern authoring, MCP server implementation, embedding model selection, and serving architecture are explicitly deferred to `prompt-engineer`, `applied-ai-engineer`, and `ai-assisted-software-engineer`.

**Estimated effort:** 12 hours.

## Learning objectives

By the end of this module you will be able to:

1. **Hold a product-level working vocabulary** for the modern LLM stack — LLM APIs, tokens, context window, embeddings, vector stores, retrieval-augmented generation, tool calling, agent frameworks, Model Context Protocol (MCP) — enough to trade off with engineers without being one.
2. **Read a system-design doc for an AI feature** and ask the three right trade-off questions: latency vs. quality, cost per request vs. engagement, retrieval freshness vs. staleness.
3. **Reason about the context window as a product constraint** — what it costs, what it enables (long-document reasoning, tool-call chains), and what degrades inside it (lost-in-the-middle, instruction forgetting).
4. **Work the prompt-engineering surface at a product level** — system prompt vs. user prompt, few-shot examples as spec, output format as contract — and know what to hand to the `prompt-engineer` peer at L30.
5. **Pick RAG vs. fine-tuning vs. long context** for a roadmap item, with the cost model behind each, and name the migration trigger from one to the next.
6. **Hold a product-level view of safety-relevant capabilities** — tool use, code execution, computer use, long-horizon planning — and know the one question each capability calls for in a review.
7. **Scope the engineering handoff cleanly** — which questions go to `prompt-engineer`, which to `applied-ai-engineer` and `ai-assisted-software-engineer`, which stay with you.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Why PMs Need LLM Technical Fluency](01-why-pms-need-llm-technical-fluency.md) | The hire bar, the fluency boundary (name / predict / ask), and where this module sits in the track. |
| 2 | [The LLM API as the Core Primitive](02-the-llm-api-as-the-core-primitive.md) | The one HTTP call every feature reduces to; tokens, roles, max_tokens, stop sequences, streaming, sampling, model versions. |
| 3 | [The Context Window as a Product Constraint](03-the-context-window-as-a-product-constraint.md) | What the window costs (dollars, latency, attention), what it enables, and what degrades inside it (lost-in-the-middle, instruction forgetting). |
| 4 | [The Prompt-Engineering Surface at a Product Level](04-the-prompt-engineering-surface.md) | The four product-owned rows of the prompt (persona, refusal set, few-shot examples, output format); the hand-off to `prompt-engineer`. |
| 5 | [Embeddings and Vector Stores](05-embeddings-and-vector-stores.md) | What an embedding is at the product level, what similarity search is good and bad at, the one-page spec for retrieval infra. |
| 6 | [The Retrieval Trilemma: RAG vs. Fine-Tune vs. Long Context](06-the-retrieval-trilemma.md) | The three paths, their cost models, where each fails, and the common long-context → RAG → fine-tune-for-behaviour sequence. |
| 7 | [Tool Calling, Agents, and MCP](07-tool-calling-agents-and-mcp.md) | The three layers of the agent stack; what growth-per-step means for cost and latency; MCP as the capability-contract interface. |
| 8 | [Safety-Relevant Capabilities](08-safety-relevant-capabilities.md) | Tool use, code execution, computer use, long-horizon planning — what each enables, what each exposes, the review question for each. |
| 9 | [The Three Trade-Off Questions for Any AI System-Design Doc](09-the-three-trade-off-questions.md) | Latency vs. quality, cost vs. engagement, freshness vs. staleness — the synthesis chapter; how to use the three in a review. |
| 10 | [Common Mistakes and What Mod-007 Does Not Cover](10-common-mistakes-and-whats-next.md) | Nine anti-patterns and the explicit hand-offs to `prompt-engineer`, `applied-ai-engineer`, `ai-assisted-software-engineer`, mod-002, mod-006, mod-009, mod-010. |

## Exercises

- **[Exercise 01: Read a System Design Doc and List the Three Trade-Off Questions](exercises/exercise-01-read-a-system-design-doc-and-list-the-three-trade-off-questions.md)** — apply [Chapter 9](09-the-three-trade-off-questions.md) to a real or realistic AI-feature design doc, write the three annotated trade-off questions, and the one follow-up question each should trigger. *~2 hours.*
- **[Exercise 02: Pick RAG vs. Fine-Tune vs. Long Context for Three Features](exercises/exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md)** — run the trilemma from [Chapter 6](06-the-retrieval-trilemma.md) on three concrete feature shapes; produce a one-paragraph justification and a migration trigger for each. *~3 hours.*
- **[Exercise 03: Walk One Feature Through the LLM Stack End-to-End](exercises/exercise-03-walk-one-feature-through-the-llm-stack-end-to-end.md)** — trace one real feature from user input to model response through every component the module covered, naming the cost and risk at each hop. *~3 hours.*
- **[Exercise 04: Write the PM Side of an MCP Integration Brief](exercises/exercise-04-write-the-pm-side-of-an-mcp-integration-brief.md)** — pick a real MCP server's tool surface and write slot 3 of a five-slot brief: tool list, deny-list, failure path. *~2 hours.*

The four exercises build on each other: exercise 01 teaches the review reflex, 02 teaches the roadmap reflex, 03 forces an end-to-end picture, and 04 produces a shipping-adjacent artefact that an engineer could act on.

## Resources

See **[resources.md](resources.md)** for citable references used across the chapters — provider API docs, the MCP specification, primary research on long-context degradation and LLM-as-judge biases, and the practitioner essays that cover the RAG / fine-tune / long-context trade-off.

## Before you move on

The vocabulary is installed by Chapter 2; the fluency is installed by doing all four exercises on a real or realistic AI-feature design. Later modules assume the fluency is live:

- [mod-008 (AI-Assisted Discovery and Research Synthesis)](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md) uses RAG and long-context patterns as the research substrate.
- [mod-009 (Responsible AI at Product Scope)](../mod-009-responsible-ai-at-product-scope/README.md) picks up the safety-relevant capabilities from [Chapter 8](08-safety-relevant-capabilities.md).
- [mod-010 (Cross-Functional Partnership with AI Builders)](../mod-010-cross-functional-partnership-with-ai-builders/README.md) is where the clean handoffs to `prompt-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, and `agentic-ai-engineer` get operational.

If you find yourself still asking "what is a vector store, again?" in a later module, come back and redo the exercises. The reflex is cheap once installed and expensive to fake.
