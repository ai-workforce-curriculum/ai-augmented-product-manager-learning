# The LLM API as the Core Primitive

> **Chapter 2 of 10 · Module 07: LLM Technical Fluency for PMs**

Every feature in this module reduces, eventually, to one HTTP call: *"here is some text, give me some text back."* The call is boring. What's around the call — tokens, prompt roles, streaming, temperature — is where every product trade-off lives. This chapter installs the vocabulary for the call itself; later chapters build on it.

## Motivation

You will spend the rest of this module having conversations where someone says *"we're already blowing the latency budget on the first token"* or *"we can't afford the output tokens at that length."* If those sentences land as acronyms, the architect will either simplify for you (bad — you lose detail) or assume you got it (worse — the trade-off never gets surfaced). Thirty minutes on the API shape repays itself every system-design review for the rest of your career.

## The request / response in one picture

Every current-generation LLM API — Anthropic Messages, OpenAI Chat Completions, Google Gemini `generateContent`, the open-source servers that imitate them — has roughly this shape:

```
POST /v1/messages
{
  "model": "claude-opus-4-7",
  "system": "You are a drafting assistant for a product manager...",
  "messages": [
    {"role": "user", "content": "Turn this transcript into a one-page recap: ..."},
    {"role": "assistant", "content": "Here is a draft recap..."},
    {"role": "user", "content": "Tighten the second bullet."}
  ],
  "max_tokens": 1024,
  "temperature": 0.2,
  "stop_sequences": ["\n\nEND"]
}
```

And the response, roughly:

```
{
  "id": "msg_01…",
  "content": [{"type": "text", "text": "Here is the tightened second bullet…"}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 1842, "output_tokens": 217}
}
```

That is the whole primitive. Everything else in this module — embeddings, vector stores, RAG, tools, agents, MCP — is scaffolding around calls of this shape.

The exact fields differ by provider and change version-to-version; the primary documentation is the authoritative source — [Anthropic Messages](https://docs.anthropic.com/en/api/messages), [OpenAI Chat Completions](https://platform.openai.com/docs/api-reference/chat/create), [Google Gemini `generateContent`](https://ai.google.dev/api/generate-content).

## Tokens, not characters

The model does not see characters or words — it sees **tokens**, discrete units produced by a tokenizer. A token is roughly 3–4 characters of English text or about ¾ of a word on average, but the mapping is not linear: whitespace, punctuation, rare words, code, non-Latin scripts, and emoji all tokenize differently. Both Anthropic and OpenAI publish tokenizer references ([Anthropic glossary](https://docs.anthropic.com/en/docs/about-claude/glossary), [OpenAI tokenizer tool](https://platform.openai.com/tokenizer)); when you need an exact count for a specific model, use them.

Three practical implications:

1. **Tokens are the unit of billing.** Providers price per million input tokens and per million output tokens, almost always with output more expensive than input. "This feature costs $0.02 per request" reduces to "this feature uses N input tokens and M output tokens at the provider's current rate."
2. **Tokens are the unit of the context window** ([Chapter 3](03-the-context-window-as-a-product-constraint.md)). "128k context" means 128,000 tokens total, split between input and output.
3. **Tokens are the unit of latency.** Output latency is roughly linear in output tokens generated — a 500-token response takes about 5× the generation time of a 100-token response, holding the model and load constant. Speculative decoding and batch-size effects mean the effective tokens-per-second is no longer a single constant, but the per-request shape is still broadly linear.

A PM who thinks in characters instead of tokens will under-budget cost, misread the context window, and be surprised by streaming latency. Think in tokens.

## The three roles: system, user, assistant

Modern chat APIs separate the prompt into **roles**, each with a specific product meaning:

| Role | What it's for | Who controls it |
|---|---|---|
| **System** | Persistent instructions, persona, guardrails. Sent once at the start of the conversation; not shown to the end user. | Product team / engineering. |
| **User** | What the end user (or the surrounding application) actually said. | End user or the application. |
| **Assistant** | What the model said previously in the conversation. | The model, replayed back by the application. |

The important product distinction is **system** vs. **user**. The system prompt is the contract the model reads first — the persona, the guardrails, the output format. The user message is the per-turn input. When a feature behaves badly, the fix is usually in the system prompt, not in the user message. When a feature is unsafe (prompt-injectable, over-helpful on a disallowed task), the vulnerability is usually in the boundary between the two — the system says one thing and the user tells the model to ignore it. More on this in [Chapter 4](04-the-prompt-engineering-surface.md).

Some APIs collapse the roles into a single string — notably the legacy single-string completion endpoints on open-source serving stacks like [vLLM's `/v1/completions`](https://docs.vllm.ai/en/latest/), [llama.cpp's `/completion`](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), and [Ollama's `/api/generate`](https://docs.ollama.com/api/generate). Most current frontier APIs (Messages / Chat Completions / `generateContent`) keep the roles separate. The distinction is load-bearing.

## Max tokens, stop sequences, and streaming

Three dials on the call that a PM sees in roadmap conversations:

- **`max_tokens`.** A hard cap on how much the model can generate. Too low and the response gets truncated mid-sentence; too high and you pay for responses nobody reads. The engineering default is often 1024–4096; the right product default depends on what the feature produces (a one-line reply? a six-page spec?).
- **`stop_sequences`.** Strings that end the generation when matched. Used to pin the model to a specific output shape — e.g., stop after `</answer>` so the model does not keep rambling.
- **Streaming.** The response arrives token-by-token rather than in one blob. Enables the "typing effect" in chat UIs and lets the product show text while the model is still generating, which can dramatically reduce *perceived* latency without changing *actual* latency. Streaming is almost always a product-level win for chat; it is often not useful for structured outputs (JSON, tool calls) where the application needs the whole response before it acts.

## Temperature, sampling, and the "same prompt, different answer" problem

Two near-identical calls to the same model with the same prompt will often return **different outputs**. This is not a bug; it is how sampling works. The model outputs a probability distribution over the next token at each step, and parameters like **temperature** and **top-p** control how deterministically the next token is drawn.

- `temperature: 0.0` approaches deterministic sampling — same prompt usually returns the same output. Good for extraction, structured outputs, and anything you want to QA.
- `temperature: 1.0` introduces more variation — better for creative outputs, drafts, suggestion lists.
- Even at temperature 0, outputs are **not** guaranteed identical — floating-point non-determinism in inference infrastructure means two calls can diverge. OpenAI's Chat Completions exposes a best-effort [`seed` parameter](https://platform.openai.com/docs/api-reference/chat/create) and Google Gemini's `GenerationConfig` has a [`seed` field](https://ai.google.dev/api/generate-content); Anthropic's Messages API does not expose a seed and makes no reproducibility guarantee. Even with a seed, providers label the behaviour "best-effort," not guaranteed.

Product consequences:

1. **You cannot specify an AI feature as "input X → output Y."** The spec has to admit variation. See mod-002 ([writing evals before specs](../mod-002-team-scale-evaluation-of-ai-features/01-evals-before-specs.md)) for the discipline.
2. **"Reproduce this bug" is harder.** Users can't send you the exact output; you have to capture the full input (prompt, system, parameters, model version) and re-run.
3. **"Why is it different today?"** can be a temperature change, a prompt change, a model-version change (the provider silently upgraded the model behind the same name), or a retrieval change. The regression-detection work in [mod-002 Chapter 6](../mod-002-team-scale-evaluation-of-ai-features/06-silent-model-regressions.md) exists because of this.

## Model names, versions, and "the model is a moving target"

The model name you pass in the API call — `claude-opus-4-7`, `gpt-5`, `gemini-2.5-pro` — is a pointer, and what it points at can change. Providers run three patterns:

- **Pinned version.** A version-locked model ID that never changes. What you tested yesterday returns the same behaviour tomorrow. Usually recommended for production.
- **Latest alias.** A rolling pointer (`claude-opus-latest`, `gpt-4-turbo`) that the provider upgrades under you. Convenient; bites you when the upgrade changes behaviour you were depending on.
- **Deprecation windows.** Old pinned versions get a sunset date. If your feature is pinned to a version the provider is retiring, you have a migration window — often weeks to months.

The PM-relevant choice is **pinned version for anything with evals and a release gate, latest alias for exploratory features.** The "silent model regression" chapter in mod-002 is specifically about the pattern where a latest alias moved under you and your eval scores drifted. Each provider publishes a lifecycle policy worth knowing: [Anthropic model deprecations](https://docs.anthropic.com/en/docs/resources/model-deprecations), [OpenAI deprecations](https://platform.openai.com/docs/deprecations), [Google Vertex AI model versions](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions).

## What this chapter does not cover

- **Writing prompts well.** [Chapter 4](04-the-prompt-engineering-surface.md) covers the product surface; the `prompt-engineer` track covers the deep craft.
- **Fine-tuning / custom models.** [Chapter 6](06-the-retrieval-trilemma.md) covers the product decision; the training mechanics live in `applied-ai-engineer`.
- **Choosing a model.** Benchmarks, cost sheets, and vendor selection are their own exercise; the hard part for a PM is holding the trade-offs this module covers in your head while the engineer runs the comparison.
- **Serving architecture.** Where the model runs — hosted API, self-hosted server, on-device — is an engineering decision with product consequences (latency, data residency, cost); the implementation is deferred to `applied-ai-engineer`.

## Summary

- Every LLM feature reduces to one HTTP call: text in, text out, with roles (system / user / assistant), a max-tokens cap, optional stop sequences, and a temperature.
- **Tokens** are the unit of billing, context budget, and latency — not characters.
- **System vs. user** is the load-bearing product distinction; the system prompt is the contract, the user message is the input.
- **Sampling** makes the output non-deterministic — AI feature specs have to admit variation, which is why mod-002 writes evals first.
- **Model names are moving targets.** Pin versions for anything with a release gate.

Next: [Chapter 3 — The Context Window as a Product Constraint](03-the-context-window-as-a-product-constraint.md).
