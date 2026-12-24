# Embeddings and Vector Stores

> **Chapter 5 of 10 · Module 07: LLM Technical Fluency for PMs**

Embeddings and vector stores are the two components you have to understand before retrieval-augmented generation makes any sense. They are also the two components most PMs quietly avoid, because the word "vector" summons mental maths that do not, in practice, matter at a product level. This chapter stays at the product level: *what are these things, what do they cost, and when do they do something no other primitive can do?*

## Motivation

The engineer draws a box labelled "embedding model," an arrow into a box labelled "vector store," and a loop back labelled "similarity search." You nod. Then she says *"we should evaluate `text-embedding-3-large` against `voyage-code-3` on our corpus"* and you realise you don't know what she's asking you to budget — nor whether this is a day of work or a quarter of it. Thirty minutes on the primitive puts the budgeting conversation on solid ground.

## What an embedding is, at the product level

An **embedding** is a numerical representation of a piece of content — a sentence, a paragraph, a document, an image, a user action — produced by an **embedding model**. The output is a list of numbers (a **vector**) of fixed length, typically 256 to 3072 numbers depending on the model (e.g., [OpenAI `text-embedding-3-small` 1536 / `-3-large` 3072](https://platform.openai.com/docs/guides/embeddings), Voyage `voyage-3-large` 1024, Cohere `embed-v4` 1536, Google `gemini-embedding-2` 3072 default). Several current models expose a Matryoshka option that lets you truncate the vector to a smaller size if your store needs it.

Three product-level facts:

1. **Similar meaning → similar vector.** Two sentences that mean approximately the same thing produce vectors that are close together (by cosine similarity or dot product). "How do I reset my password?" and "I forgot my password, what now?" embed near each other even though they share only a few words. "How do I reset my password?" and "What's the weather today?" embed far apart.
2. **Embeddings are static and deterministic.** For a given embedding model, the same input always produces the same vector. Unlike generation ([Chapter 2](02-the-llm-api-as-the-core-primitive.md)), there's no sampling — embeddings behave like a hash function.
3. **Embeddings are cheap.** Per-token pricing for embedding models is typically one to two orders of magnitude cheaper than generation on the same provider — current rates are roughly $0.02/1M input tokens for [OpenAI `text-embedding-3-small`](https://platform.openai.com/docs/guides/embeddings), $0.13/1M for `-3-large`, $0.06–0.18/1M for Voyage models, $0.12/1M for Cohere `embed-v4`, and $0.20/1M for Google `gemini-embedding-2`.

The PM-relevant question is: *when do I need a representation that says "similar meaning" rather than "same words"?* Everything else about embeddings is implementation.

## What a vector store is

A **vector store** (also called a **vector database** or **vector index**) is a database specialised for one operation: *given a query vector, find the N closest vectors in the index.* That operation is **similarity search** (or **nearest-neighbour search**).

Examples: FAISS (library), pgvector (PostgreSQL extension), Pinecone, Weaviate, Qdrant, Chroma, Elastic/OpenSearch with vector support, Milvus. All of these remain active as of late 2026; the broader market trend is that general-purpose databases (Postgres via pgvector, MongoDB, SQL Server, Snowflake) have added native vector search, pushing the pure-play vendors to compete on hybrid search, scale, and cost.

At the product level the only things that matter are:

- **Scale.** How many items are in the index? From "a few thousand" (an in-memory FAISS fits fine) to "hundreds of millions" (a dedicated vector DB and some ops work are needed). Scale changes vendor choice and cost.
- **Latency.** Similarity search at modest scale is typically fast enough that it is not the bottleneck in a RAG pipeline. At larger scale or with heavy metadata filtering, latency climbs and the engineer's vendor and index choice start to matter — ask them to benchmark on your corpus rather than trusting marketing numbers.
- **Freshness.** When new content arrives, how long before it's searchable? This can be seconds (streaming ingestion) to hours (batch re-indexing). This is the **retrieval freshness vs. staleness** trade-off that shows up as the third question in [Chapter 9](09-the-three-trade-off-questions.md).
- **Metadata filtering.** Can you filter by "only documents from the last 30 days" or "only documents the user has permission to see"? Critical for multi-tenant and access-controlled RAG. Some stores handle this well; others fall over.

Picking the specific vector store is **engineering's call**. The PM's job is to spec the four properties above for the feature.

## What similarity search is good at

Similarity search is strong at the product shape *"find things like this."* Concrete uses:

- **Semantic document search.** User types a question; return documents whose *meaning* matches, not just documents that contain the user's exact words. Powers the search layer under most RAG features ([Chapter 6](06-the-retrieval-trilemma.md)).
- **Recommendation and matching.** "People like this user," "jobs like this one," "tickets like this ticket."
- **Deduplication and clustering.** Group near-duplicate items (support tickets, candidate names, product listings).
- **Routing and classification.** Instead of running a generation call on every incoming item to classify it, embed the item and look up the nearest canonical example. Cheaper and faster than generation, usually good enough for high-level routing.

## What similarity search is bad at

Three failure modes a PM should know:

### Keyword-exact retrieval

If the user's query is "what does error 403 mean," they often want the specific document with the string "403" in it — not the document about authentication best practices. Pure vector search can miss the exact-keyword match. Production systems usually combine vector search with keyword search — the dominant pattern as of late 2026 is **hybrid search** (BM25 + dense vectors, fused via reciprocal rank fusion) followed by a neural re-ranker. "Vector search is better than keyword search" is a product myth; the right answer is *both*.

### Multi-step reasoning

Similarity search returns documents. It does not reason. "Find the PRs that were merged last week by engineers who joined in Q3" is not a similarity-search problem — it's a structured-data problem. The engineer who is quietly trying to make vector search do SQL's job is a common anti-pattern. Watch for it.

### "Why these results?"

Similarity is a number. It is not an explanation. A PM who promises "the system will explain why it picked those documents" has committed to work that the vector store does not do for free. Explanations need either citation-style highlighting (do-able but extra engineering) or a re-ranking / summarisation layer on top of the raw retrieval.

## The chunking decision

One product-level decision on the ingestion side matters: **how do you break the source content into pieces to embed?** Options:

- **Per-document.** One embedding per document. Works if documents are small and self-contained.
- **Per-section / per-paragraph.** One embedding per section or paragraph. Standard default for RAG over longer documents.
- **Per-fixed-token-window** (e.g., 512 tokens with 50-token overlap). Common; preserves context across boundaries but may split mid-thought.
- **Per-semantic-chunk** (clustering-based or rule-based). More effort; often better for QA.

The chunking choice directly shapes the quality of retrieval. A support-article RAG that chunks per-page retrieves whole pages; a RAG that chunks per-paragraph returns the specific paragraph that answered the question. The PM owns the question *"what is the useful unit of answer?"*; the engineer picks the chunking strategy. For the primary literature on how granularity affects retrieval quality, see [Chen et al., *"Dense X Retrieval: What Retrieval Granularity Should We Use?"*, EMNLP 2024](https://arxiv.org/abs/2312.06648) and [Sarthi et al., *"RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval"*, ICLR 2024](https://arxiv.org/abs/2401.18059).

## What you commission vs. what the engineer builds

The PM-side specification for this component typically fits on one page:

- What corpus is indexed? (Help-centre articles, internal wiki, Slack history, product catalog.)
- What is the useful unit of retrieval? (Paragraph, section, product listing.)
- How fresh does the index need to be? (Seconds, hours, days.)
- What metadata is needed for filtering? (Team, document type, created date, user permissions.)
- What scale, approximately? (10k, 1M, 100M items.)
- What is the retrieval latency budget? (The end-to-end latency budget of the feature, minus everything else.)

Engineering decides the embedding model, the vector store vendor, the chunking strategy, the re-ranker, the hybrid-search tuning. The `applied-ai-engineer` or an infrastructure engineer owns this stack; the PM owns the six-row spec above.

## Summary

- An **embedding** is a numerical representation of content such that similar-meaning items produce similar vectors. Cheap, deterministic, dense.
- A **vector store** is a database specialised for *"find the N closest vectors to this one."* The PM-level properties are scale, latency, freshness, and metadata filtering.
- **Similarity search** is strong at "find things like this" — semantic search, recommendation, deduplication, routing. It is bad at keyword-exact retrieval, multi-step reasoning, and explanation. Production systems typically use hybrid (vector + keyword + re-ranker).
- **Chunking** is a PM-adjacent decision — the "useful unit of answer" is a product question; the implementation is engineering's.
- The PM spec is a one-pager (corpus, retrieval unit, freshness, metadata, scale, latency); the engineering decisions (embedding model, vendor, chunking, re-ranker) are deferred to `applied-ai-engineer`.

Next: [Chapter 6 — The Retrieval Trilemma: RAG vs. Fine-Tune vs. Long Context](06-the-retrieval-trilemma.md).
