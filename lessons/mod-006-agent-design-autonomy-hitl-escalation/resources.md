# Resources for Module 06: Agent Design — Autonomy, HITL, and Escalation

Curated external references for the topics in this module. Start with the three primary references (an autonomy / HITL framing, an audit-trail standard, and a PM-craft reference for the role boundary); reach for the rest when a specific chapter sends you.

## Primary references (read these)

### Human-in-the-loop, autonomy, and oversight framing

- **European Union. *Regulation (EU) 2024/1689 (the EU AI Act).*** Published in the Official Journal of the European Union. Available via [eur-lex.europa.eu](https://eur-lex.europa.eu). Articles 12 (automatic recording of events) and 14 (effective human oversight) are the most directly on-topic for Chapters 7 and 8 — the review-surface and audit-trail work in this module is specifying the agent-level artefact that lives inside Article 14's "human oversight" expectation. For high-risk systems the Act also names record-keeping, transparency, and risk-management obligations.<!-- needs-research: confirm the article numbers and canonical eur-lex URL for Regulation (EU) 2024/1689 -->
- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. Available from [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). The Measure and Manage functions give a working team-scale vocabulary for the audit-trail design in Chapter 8. Deeper product-scope treatment is in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).
- **NIST. *AI RMF Generative AI Profile.*** NIST AI 600-1, July 2024. Same URL as above. The GenAI-specific profile names risks (confabulation, data integrity, information security) that the agent-triggered escalation rules in Chapter 8 are partially designed to catch upstream of human review.<!-- needs-research: confirm the exact publication date and document ID on the NIST site -->

### Agent architectures and runtime (literacy, not implementation)

- **Anthropic. *Claude product documentation.*** [docs.anthropic.com](https://docs.anthropic.com). Read the sections on tool use, batch processing, and agent patterns. Useful for Chapter 5 (tool access slot) and Chapter 6 (orchestration literacy). The Enterprise / Admin documentation covers logging and audit retention on the gateway side.<!-- needs-research: confirm the canonical URLs for Anthropic's tool-use and enterprise-admin documentation pages -->
- **OpenAI. *Platform and Assistants documentation.*** [platform.openai.com](https://platform.openai.com). Read the sections on function calling, the Agents SDK, and model and tool registries. Useful for Chapters 5 and 6.<!-- needs-research: confirm the canonical URLs for OpenAI's Agents SDK and function-calling documentation pages -->
- **AWS. *Amazon Bedrock Agents documentation.*** [docs.aws.amazon.com](https://docs.aws.amazon.com). Useful for Chapter 6 — AWS's framing of agent runtime components, model gateway, and tool invocation is one concrete instance of the three-component shape named in the chapter.<!-- needs-research: confirm the canonical URL for the Bedrock Agents documentation -->
- **Google Cloud. *Vertex AI Agent Builder documentation.*** [cloud.google.com](https://cloud.google.com). Google's parallel framing of the same three components. Useful for Chapter 6.<!-- needs-research: confirm the canonical URL for Vertex AI Agent Builder documentation -->
- **Microsoft. *Semantic Kernel and Azure AI Foundry documentation.*** [learn.microsoft.com](https://learn.microsoft.com). Microsoft's framing, useful for Chapter 6. Semantic Kernel in particular treats orchestration and tool invocation as separate first-class components in a way that matches Chapter 6's three-part frame cleanly.<!-- needs-research: confirm the canonical URLs for Semantic Kernel and Azure AI Foundry -->
- **Databricks. *Mosaic AI Agent Framework and Agent Evaluation documentation.*** [docs.databricks.com](https://docs.databricks.com). The primary-source vendor documentation for the three-component runtime framing used in Chapter 6.<!-- needs-research: confirm the canonical Databricks agent-framework documentation URLs for the current year -->
- **LangChain / LangGraph documentation.** [langchain.com](https://www.langchain.com). The OSS framework the PM is most likely to encounter when engineering proposes an implementation. Read enough to recognise the planner / tool-router / state-machine patterns the chapter names — not enough to build.<!-- needs-research: confirm the canonical LangGraph documentation URL -->

### PM craft on the specification / review role boundary

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The reference text for product-discovery vs. product-delivery that sits under the "PM specifies, engineer implements" boundary throughout this module. Reused from mod-001's resources list.
- **Marty Cagan, Chris Jones, Lea Hickman, Martina Lauchengco. *Empowered: Ordinary People, Extraordinary Products.*** Wiley, 2020. Useful treatment of what a product leader actually owns vs. delegates — calibration for the role boundary this module's Chapter 6 depends on.

## Supporting references (reach for when relevant)

### Regulated-industry audit-trail standards

- **Board of Governors of the Federal Reserve System. *SR 11-7: Guidance on Model Risk Management.*** April 2011. Available via [federalreserve.gov](https://www.federalreserve.gov). The canonical US model-risk-management standard. Section on ongoing monitoring and section on model inventory are the directly-on-topic parts for Chapter 8's audit-trail requirements in financial-services contexts.<!-- needs-research: confirm SR 11-7 remains the canonical guidance and the current page URL on federalreserve.gov -->
- **HHS. *HIPAA Security Rule — Audit Controls (45 CFR § 164.312(b)).*** Available via [hhs.gov](https://www.hhs.gov). Relevant to audit-trail requirements for agents touching protected health information.<!-- needs-research: confirm the canonical HHS URL for the HIPAA Security Rule audit-controls citation -->
- **PCI Security Standards Council. *PCI DSS.*** Current version available via [pcisecuritystandards.org](https://www.pcisecuritystandards.org). Requirement 10 (logging and monitoring) is a working reference for audit-trail shape in payment contexts. Relevant for agents that touch payment-card data.<!-- needs-research: confirm the current PCI DSS version and canonical URL -->

### Evaluation and review-surface research

- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo. *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.*** UIST 2024. Relevant to the review-surface design in Chapter 7 — particularly the reviewer-calibration and context-empty-review failure modes.<!-- needs-research: confirm venue, year, and canonical citation / URL -->
- **GitHub / Microsoft Research.** *Studies on Copilot's effects on developer productivity and code quality.* 2022–2024. Useful empirical backdrop on the review-cost side of the autonomy-tier trade-off from Chapter 2. Read as data points on the verification trap, not as recommendations.<!-- needs-research: identify the specific primary studies (not vendor blog posts) worth citing here -->

### Operations and incident craft

- **John Allspaw et al.** *Blameless post-mortems and learning from incidents*. [learningfromincidents.io](https://www.learningfromincidents.io) and related writing. The audit-trail-reads-like-an-incident-timeline framing in Chapter 8 draws on this operational-review tradition.<!-- needs-research: confirm the canonical learningfromincidents.io URL and the Allspaw-authored primary texts -->
- **Michael T. Nygard. *Release It!: Design and Deploy Production-Ready Software.*** 2nd edition, Pragmatic Bookshelf, 2018. Operational-surface patterns (bulkheads, circuit breakers, timeouts) that translate cleanly to the orchestration literacy in Chapter 6 and the review-surface overflow design in Chapter 7.

### Industry practitioner framings (named in chapters; verification needed)

The module's learning-objective doc attributes specific ideas to vendor and practitioner engineering writing. Each of these is a shorthand pointer from an upstream research pass; the canonical post, title, author, URL, and publication date need verification before publication.

- **Wisdom — four autonomy tiers framing** (Chapter 2). Referenced as "Wisdom post-05."<!-- needs-research: confirm the canonical Wisdom engineering-blog post for the autonomy-tier ladder -->
- **Wonderschool — five-slot agent spec and review-surface framing** (Chapters 5 and 7). Referenced as "Wonderschool post-11."<!-- needs-research: confirm the canonical Wonderschool engineering-blog post for the five-slot spec and review-surface treatment -->
- **TribalScale — deterministic-vs-agentic heuristic** (Chapter 3). Referenced as "TribalScale post-03."<!-- needs-research: confirm the canonical TribalScale engineering-blog post for the deterministic-vs-agentic distinction -->
- **Vercel — four-stage workflow model** (Chapter 4). Referenced as "Vercel post-15."<!-- needs-research: confirm the canonical Vercel engineering-blog post for the classification → analysis → implementation → review model -->
- **Databricks — three-component runtime framing** (Chapter 6). Referenced as "Databricks post-16." Likely overlaps with the Mosaic AI Agent Framework documentation above.<!-- needs-research: confirm the canonical Databricks blog post for the multi-step orchestration + model gateway + governed tool invocation framing -->

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — upstream of this module. The per-task delegation call becomes the agent's design artefact here.
- **[Module 02: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the eval pipeline the review surface's correction loop feeds.
- **[Module 03: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the brief/PRD craft that produces a usable five-slot spec.
- **[Module 05: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)** — the strategic layer deciding which agents are even worth building.
- **[Module 09: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — regulatory framing (NIST AI RMF, EU AI Act, disclosure norms) at a product scope. Audit-trail requirements for regulated contexts are one slice of this.
- **[Module 10: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — the hand-off from PM specification to engineering implementation of the runtime.

## How to read this list

- **Primary references** are the ones that pay back every hour you spend with them: the EU AI Act for the regulatory frame the module's audit-trail work sits inside, NIST AI RMF for the measurement vocabulary, and the vendor documentation for each of the runtime stacks engineering is likely to propose.
- **Supporting references** are good to reach for when a specific chapter sends you — SR 11-7 for financial-services audit requirements, HIPAA for healthcare, PCI DSS for payments; the UIST paper for review-surface design nuance; the operations texts for the incident-review heritage of audit-trail thinking.
- **Industry practitioner framings** are shorthand pointers that need verification. Where a chapter attributes an idea to one of these sources, treat the attribution as preliminary and the `needs-research` comment as blocking before final publication.
- **Internal cross-references** are the track-level map.

If a reference is useful to you that is not in this list, the paired `-solutions` repo has space to track what the community found; this file stays focused on sources durable enough to recommend to a new reader.
