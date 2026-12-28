# The Retrieval Trilemma: RAG vs. Fine-Tune vs. Long Context

> **Chapter 6 of 10 · Module 07: LLM Technical Fluency for PMs**

Every AI feature that depends on content the base model does not know — your company's docs, your product's catalog, the customer's history — faces the same three-way product decision: **retrieval-augmented generation**, **fine-tuning**, or **just paste it in a long-context prompt**. Each has a different cost model, a different failure mode, and a different maintenance burden. Getting the pick right or wrong changes the roadmap.

This chapter installs the decision framework. The specifics of implementing each path live in `applied-ai-engineer`.

## Motivation

You are the PM on a feature that answers questions about your help-centre articles. The engineer proposes RAG. A second engineer says "fine-tune a small model on the articles." A third says "just paste all 300 articles into a 1M-token prompt." All three options can produce a working demo in a week. Only one is correct for your actual roadmap, which depends on: *how often the articles change, how much it costs per answer at scale, how accurate it needs to be, and how fast the first result has to show up.* A PM who can't reason about those four variables ends up agreeing with whichever engineer talks last.

## The three paths

### Path A — RAG (retrieval-augmented generation)

At each request: embed the user's query, retrieve the most relevant chunks from a vector store ([Chapter 5](05-embeddings-and-vector-stores.md)), paste those chunks into the prompt as context, generate an answer.

**Ship cost.** A content pipeline (ingestion, chunking, embedding), a vector store, a retrieval endpoint, a generation call with the retrieved context, and typically a re-ranker or hybrid-search layer to improve quality. Not trivial, but a standard pattern; most engineering orgs have built it before.

**Run cost.** Per request: one embedding call (cheap) + one generation call on a medium prompt (the retrieved chunks, not the whole corpus). Linear in traffic.

**Maintenance.** When the corpus changes, re-embed and re-index. When the chunking or embedding model changes, re-embed the whole corpus. When retrieval quality drifts, update the re-ranker or the chunks.

**Where it fails.** When the user's question is multi-document (needs synthesis across many chunks), when retrieval misses the right chunk, when the corpus has important structure that chunking destroys.

**Best when.** The corpus is large, updates often, and the typical answer is "found in a few specific chunks." The canonical example is help-centre Q&A.

### Path B — Fine-tuning

Train a model (or an adapter such as LoRA) on examples of your task. The resulting model has the content and / or style baked in; you call it without the extra context.

**Ship cost.** Curate training data (often the slowest step), run the training job, build an eval set to verify the fine-tune didn't make things worse elsewhere, deploy the custom model. Depending on the base model, this is anywhere from a provider-hosted API call ([OpenAI's fine-tuning API](https://platform.openai.com/docs/guides/fine-tuning) covers the GPT-4.1 family and selected o-series reasoning models; [Google's Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/models/tune-models) covers Gemini Flash variants and Gemini 2.5 Pro) to running GPUs yourself. Anthropic does not currently offer first-party fine-tuning on the Claude API, so Claude-family fine-tuning has to go through a different base model or a self-hosted route.

**Run cost.** Per request: a single generation call on a smaller prompt (no retrieved context pasted in). Often cheaper per call than RAG. Potentially also faster, because the prompt is shorter.

**Maintenance.** When the training data changes (corpus updates), re-train. This is slow (hours to days), not instant. The deployed model sees the world through whatever training-data snapshot you last ran. Fine-tuned models are also harder to pair with new base-model upgrades — you re-run the fine-tune against the new base.

**Where it fails.** When the content changes faster than you can re-train. When "the model should just know it" is an illusion and you discover the model answers confidently with stale data.

**Best when.** The task shape is stable and you want to teach the model a **behaviour** (a tone, a format, a specific classification scheme) more than a **fact set**. Fine-tuning for *behaviour* is a well-understood pattern; fine-tuning for *knowledge* works but tends to be the more expensive, higher-maintenance way to solve "the model should know these facts."

A widely-repeated practitioner heuristic is **"fine-tune for behaviour, RAG for knowledge."** It tracks the split OpenAI's own fine-tuning documentation draws — that fine-tuning is for style, format, and reliability on a narrow task, while retrieval is the better lever for giving the model current or proprietary facts ([OpenAI fine-tuning guide](https://platform.openai.com/docs/guides/fine-tuning)). It is a rough rule, not a law, but it is the rough rule most AI teams operate on.

### Path C — Long context (just paste it in)

Put the whole corpus, or a per-request slice of it, into the prompt. Rely on the model's context window ([Chapter 3](03-the-context-window-as-a-product-constraint.md)) to handle the rest.

**Ship cost.** The lowest of the three. No index, no retraining, no vector store. Write the prompt, paste the content, call the model.

**Run cost.** Per request: a **long** generation call. Expensive input tokens — potentially the whole corpus — on every call. The cost model is often one to two orders of magnitude higher than the RAG per-call cost at scale, offset significantly by prompt caching on stable prefixes (cached reads are discounted ≥90% at the major providers at the time of writing).

**Maintenance.** Minimal. Change the content, re-paste. No index to rebuild.

**Where it fails.** When the corpus is too big to fit in context. When the answer requires precise retrieval buried in a long input ([lost-in-the-middle](03-the-context-window-as-a-product-constraint.md#lost-in-the-middle)). When per-call cost is prohibitive at scale.

**Best when.** The corpus is small (fits in <50% of the context window), changes often, and traffic is low enough that per-call cost is tolerable. This is often the right first move — ship the long-context version, measure, migrate to RAG when the cost math demands it.

## The cost model, side by side

A rough product-level comparison, assuming a 100-document knowledge base and 10,000 queries per month:

| Property | RAG | Fine-tune | Long context |
|---|---|---|---|
| Ship time | Weeks | Weeks to months | Days |
| Setup cost | Pipeline + vector store + re-ranker | Training data + training run + eval | Prompt + content |
| Per-request $ | Low | Low | High (unless cached) |
| Per-request latency | Medium (one retrieval + one generation) | Low (one generation) | Medium-high (long input prefill) |
| Corpus update | Re-embed, re-index (minutes) | Re-train (hours to days) | Re-paste (instant) |
| Scales to 100k+ docs | **Yes** | Depends | **No** |
| Scales to high QPS | Yes | Yes | Expensive |
| "Why this answer?" (citations) | Easy | Hard | Medium |

This is the table most engineers will have in their heads. A PM who can reason from a version of this table — without the specific numbers — is a PM the architect takes seriously.

## When each is the right call

Three rough product shapes:

**"The model should know our docs."** Content, grows over time, used for Q&A, citations matter, corpus is large. **RAG**, almost always.

**"The model should answer in our voice / in our structured format."** Behavioural / stylistic consistency across many outputs. **Fine-tune**, maybe combined with RAG for the content side.

**"We have 50 pages of contract and need to pull three facts out of them."** Small, per-request content, high value per answer. **Long context**, almost always. RAG here is over-engineering.

Two patterns to watch:

- **"We'll fine-tune later."** A common roadmap entry that almost always gets deprioritised. Fine-tuning when you could have RAG'd is often a six-month optimisation for a problem that evolves faster than the fine-tune cycle.
- **"We'll just use the 1M-token context."** A common prototype decision that doesn't survive the first cost review at production traffic. Prototype in long context; migrate to RAG when the cost crosses the threshold.

## The roadmap read

A clean way to sequence this on a roadmap:

1. **Ship long-context version.** Fastest to validate the product shape. Expensive per call, but you're low-traffic.
2. **Migrate to RAG when cost / scale / freshness demand it.** Usually when the corpus exceeds the context window, or when traffic × per-request cost exceeds a few thousand dollars a month.
3. **Fine-tune for behaviour** if you need stylistic consistency the prompt can't give you. Keep RAG for the content side.

This sequence is the common pattern; the correct answer for a given feature depends on evals ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) and the product's traffic and freshness profile.

## What you commission vs. what the engineer builds

The PM's spec contains:

- Which of the three paths, with a short justification (one paragraph, informed by the cost table above).
- The corpus shape (size, growth rate, freshness requirement).
- The evaluation set that will decide if the pick holds up.
- The migration trigger (*"we move from long-context to RAG when corpus > X or traffic > Y"*), if one exists.

The engineer owns:

- The embedding model, chunking, vector store, re-ranker (if RAG).
- The training data pipeline and fine-tune job (if fine-tune).
- The prompt construction and prompt caching (if long context).
- Serving architecture, cost monitoring, latency budget.

## Summary

- Three paths for a feature that depends on content the base model doesn't know: **RAG** (retrieve + generate), **fine-tune** (bake it into the model), **long context** (paste it in).
- RAG is the right default when the corpus is large, updates often, and the answer is in a few chunks.
- Fine-tuning is usually for **behaviour** (voice, format, classification), not **knowledge** (facts); fine-tune for knowledge works but tends to be the more expensive, higher-maintenance path.
- Long-context is the right default when the corpus is small, changes often, and traffic is low. Often the right first shipping move.
- A common pattern is **long-context → RAG → fine-tune-for-behaviour** as the feature scales. The PM's job is to decide which stage you are in and when to migrate.
- The PM owns the path pick, the corpus shape, the evaluation, and the migration trigger. The engineer owns the implementation.

Next: [Chapter 7 — Tool Calling, Agents, and MCP](07-tool-calling-agents-and-mcp.md).
