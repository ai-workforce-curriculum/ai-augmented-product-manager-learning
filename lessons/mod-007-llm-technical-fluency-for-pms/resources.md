# Resources for Module 07: LLM Technical Fluency for PMs

Curated external references for the topics in this module. Start with the three primary references — provider API documentation, the MCP specification, and the foundational long-context research. Reach for the rest when a chapter sends you.

## Primary references (read these)

### Provider API documentation

The authoritative reference for Chapters [2](02-the-llm-api-as-the-core-primitive.md), [3](03-the-context-window-as-a-product-constraint.md), [4](04-the-prompt-engineering-surface.md), and [7](07-tool-calling-agents-and-mcp.md). Read the one for the provider your team uses; the shape generalises.

- **Anthropic. *Messages API and Model Documentation.*** [docs.anthropic.com](https://docs.anthropic.com). Covers the request/response shape, tokens, streaming, tool use, prompt caching, extended thinking, and current model availability. The authoritative source for anything concerning Claude.<!-- needs-research: confirm the canonical top-level URL and the specific sub-paths for Messages, tool-use, prompt caching, and extended thinking -->
- **OpenAI. *Chat Completions / Responses API documentation.*** [platform.openai.com/docs](https://platform.openai.com/docs). Request/response, tool/function calling, structured outputs, streaming, batch API, reasoning models.<!-- needs-research: confirm whether the canonical API is now "Responses" or still "Chat Completions" and the current URL paths -->
- **Google. *Gemini API documentation.*** [ai.google.dev/docs](https://ai.google.dev/docs). Gemini request/response (`generateContent`), function calling, long context, code execution tool, grounding with Search.<!-- needs-research: confirm current canonical URL and documented capabilities -->

### Model Context Protocol (MCP)

The open standard underlying Chapter 7, [mod-003 Chapter 8](../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md), and [Exercise 04](exercises/exercise-04-write-the-pm-side-of-an-mcp-integration-brief.md).

- **The Model Context Protocol Specification.** [modelcontextprotocol.io](https://modelcontextprotocol.io). The authoritative spec for tools, resources, prompts, and transport. Read the "Concepts" pages before anything else; the full spec is engineering reading.<!-- needs-research: confirm the current spec version and the URL of the concepts introduction -->
- **The reference MCP servers.** The MCP project maintains a public repository of reference server implementations (filesystem, Git, Fetch, Postgres, SQLite, Puppeteer, etc.). Useful for [Exercise 04](exercises/exercise-04-write-the-pm-side-of-an-mcp-integration-brief.md) — a concrete tool surface to write slot 3 against.<!-- needs-research: confirm the canonical repo URL and the current list of reference servers -->
- **Anthropic. *Introducing the Model Context Protocol.*** The launch announcement from Anthropic, November 2024, is the clearest short introduction to the product motivation.<!-- needs-research: confirm the exact November 2024 blog-post URL and date -->

### Long-context behaviour and benchmarks

Primary research for Chapter 3.

- **Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang. *Lost in the Middle: How Language Models Use Long Contexts.*** TACL 2024. The foundational empirical paper on attention degradation across the middle of a long context. The paper's U-shaped curve is the specific finding the chapter references.<!-- needs-research: confirm exact publication venue (TACL volume/issue), arXiv number, and whether the title has been updated in a later revision -->
- **Cheng-Ping Hsieh, Simeng Sun, Samuel Kriman, Shantanu Acharya, Dima Rekesh, Fei Jia, Boris Ginsburg. *RULER: What's the Real Context Size of Your Long-Context Language Models?*** 2024. A multi-task benchmark that pressure-tests the gap between "needle in a haystack" retrieval and real multi-fact reasoning at long context. The empirical backdrop for the "NIAH ≠ reasoning" point in [Chapter 3](03-the-context-window-as-a-product-constraint.md#needle-in-a-haystack--reasoning-in-a-haystack).<!-- needs-research: confirm the current canonical arXiv / venue citation for RULER -->

## Supporting references (reach for when relevant)

### Retrieval-augmented generation — foundations

- **Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.*** NeurIPS 2020. The foundational paper on RAG. Dated in specifics but canonical for the pattern that Chapter 6's "RAG" option descends from.<!-- needs-research: confirm NeurIPS 2020 publication and whether the preferred citation has moved to the extended arXiv version -->
- **Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Haofen Wang, Meng Wang. *Retrieval-Augmented Generation for Large Language Models: A Survey.*** 2023–2024. A current survey of RAG patterns in production — useful for Chapters 5 and 6 when you want the state-of-the-art for hybrid search, re-ranking, and query reformulation.<!-- needs-research: confirm the canonical arXiv ID for the most-recent version of this survey; the paper has been updated several times -->

### Prompt engineering (product surface)

- **Anthropic. *Prompt engineering guide.*** [docs.anthropic.com](https://docs.anthropic.com). Provider-side guidance covering system prompts, chain-of-thought, few-shot, tool use, and model-specific tips. Read for the shape; the specific patterns are `prompt-engineer`'s craft, not the PM's.<!-- needs-research: confirm the canonical prompt-engineering guide URL -->
- **OpenAI. *Prompt engineering best practices.*** [platform.openai.com/docs](https://platform.openai.com/docs). The OpenAI equivalent. Same calibration: read for shape, not for specific phrasings to copy into briefs.<!-- needs-research: confirm the canonical URL for the current OpenAI prompt-engineering guide -->
- **Lilian Weng. *Prompt Engineering.*** [lilianweng.github.io](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/). A lucid overview of the prompt-engineering literature circa 2023 — zero-shot, few-shot, chain-of-thought, self-consistency, tree-of-thought, reflexion. Useful for a PM who wants to understand the vocabulary without becoming the practitioner.<!-- needs-research: confirm the post URL and whether a more recent, equivalent overview has since been published -->

### Tool calling and agents

- **Anthropic. *Building effective agents.*** Anthropic engineering blog. A practitioner-level treatment of when to use agentic patterns vs. deterministic workflows; the agent-vs-workflow heuristic referenced in [mod-006 Chapter 3](../mod-006-agent-design-autonomy-hitl-escalation/03-deterministic-workflows-vs-agentic-approaches.md) and relevant to [Chapter 7](07-tool-calling-agents-and-mcp.md) here.<!-- needs-research: confirm the canonical URL for the "Building effective agents" post on anthropic.com -->
- **Lilian Weng. *LLM-Powered Autonomous Agents.*** [lilianweng.github.io](https://lilianweng.github.io/posts/2023-06-23-agent/). Still the clearest overview of the agent-loop pattern, planning, memory, and tool use at a conceptual level.<!-- needs-research: confirm current URL -->
- **Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao. *ReAct: Synergizing Reasoning and Acting in Language Models.*** ICLR 2023. The paper that popularised the "reason + act" loop underlying most current agent frameworks.<!-- needs-research: confirm canonical ICLR 2023 publication -->

### Safety-relevant capabilities

- **Anthropic. *Computer use (research preview).*** [anthropic.com](https://www.anthropic.com). The original launch and model-card material on computer use, relevant to Chapter 8. Primary source for what the capability does and what Anthropic's deployment framing is.<!-- needs-research: confirm the canonical research-preview announcement URL and whether computer use is still a research-preview capability or has graduated -->
- **Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, Mario Fritz. *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection.*** AISec 2023 (CCS workshop). The foundational academic treatment of indirect prompt injection via tool outputs — the attack surface discussed in [Chapter 8](08-safety-relevant-capabilities.md#capability-1--tool-use).<!-- needs-research: confirm the exact venue and canonical citation -->
- **Simon Willison. *Prompt injection and related writing.*** [simonwillison.net](https://simonwillison.net). The practitioner-standard reference on prompt injection, tool-use risk, and MCP security considerations. A reading list of posts rather than a single canonical piece; search the tag "prompt injection."<!-- needs-research: identify two or three canonical posts that are the recommended entry points -->

### Embeddings and vector stores

- **The current major embedding model documentation.** OpenAI's `text-embedding-3` family, Voyage AI's `voyage-3` family, Cohere's `embed-v3` family, Google's `text-embedding-004` / Gemini embeddings. Read the one your team uses for dimensionality, token limits, and pricing.<!-- needs-research: confirm current embedding model families and their canonical documentation URLs -->
- **Massive Text Embedding Benchmark (MTEB) leaderboard.** [huggingface.co/spaces/mteb/leaderboard](https://huggingface.co/spaces/mteb/leaderboard). The current standard benchmark for embedding model comparison. Useful when the engineer is choosing; useful for a PM to know exists.<!-- needs-research: confirm this is still the dominant benchmark; MTEB has been extended and restructured in parts -->
- **pgvector documentation.** [github.com/pgvector/pgvector](https://github.com/pgvector/pgvector). The vector extension for Postgres. Worth knowing because for many teams it's the cheapest shipping path for the "vector store" row in Chapter 5's spec.

### Context window and long-context capability

- **Greg Kamradt. *Needle in a Haystack benchmark.*** Methodology popularised by Kamradt and widely reproduced; now a standard model-release claim. Useful for Chapter 3 as a concrete demonstration of what a NIAH score does and does not mean.<!-- needs-research: confirm the canonical source for the current NIAH methodology and available scripts -->
- **Provider long-context model cards.** Model cards for current frontier models (Claude Opus 4.x, GPT-5 family, Gemini 2.x) describe their published context windows and any documented degradation patterns. Primary source over practitioner summaries.<!-- needs-research: confirm the current model-card index URLs for each provider -->

### Working practitioner writing

- **Eugene Yan. *System design for LLM applications.*** [eugeneyan.com](https://eugeneyan.com). Working-practitioner writing on production patterns — pattern catalogs for RAG, agents, and evals. Useful calibration for the whole module.<!-- needs-research: identify two or three canonical essays (RAG patterns, agent patterns, prompt caching) that are the recommended entry points -->
- **Chip Huyen. *AI Engineering* and related writing.*** [huyenchip.com](https://huyenchip.com). Book and essays on production ML/AI systems; adjacent to this module's scope — read for depth on the engineering side of what [Chapter 6](06-the-retrieval-trilemma.md) and [Chapter 7](07-tool-calling-agents-and-mcp.md) describe.<!-- needs-research: confirm the specific *AI Engineering* book publication details and current essay entry points -->
- **Lenny's Newsletter — AI PM issues.** [lennysnewsletter.com](https://www.lennysnewsletter.com). Occasional practitioner interviews with AI PMs on specific trade-offs. Treat as data points, not doctrine.

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the per-task delegation reflex this module gives you the technical vocabulary for.
- **[Module 02: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — how you measure whether the stack behaves; evals land under every architectural choice this module covers.
- **[Module 03: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the five-slot brief; Chapter 8 of mod-003 is the briefing-side treatment of MCP.
- **[Module 05: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)** — the roadmap frame on top of the trilemma from [Chapter 6](06-the-retrieval-trilemma.md).
- **[Module 06: Agent Design — Autonomy, HITL, Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — the design artefacts on top of the stack this module covers.
- **[Module 09: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — the governance frame around the safety-relevant capabilities from [Chapter 8](08-safety-relevant-capabilities.md).
- **[Module 10: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — the partnership mechanics with `prompt-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `agentic-ai-engineer` that this module scopes the handoffs to.

## How to read this list

- **Primary references** are the three (provider docs, MCP spec, long-context research) you should read if you read nothing else. They are the authoritative sources the chapters depend on.
- **Supporting references** are organised by chapter area; reach for them when a specific chapter sends you.
- **Internal cross-references** are the track-level map — the thread each chapter explicitly scopes out picks back up in a named module.

If a reference is useful to you that is not in this list, the paired *-solutions* repo tracks community additions; this file stays focused on sources durable enough to recommend to a new reader.
