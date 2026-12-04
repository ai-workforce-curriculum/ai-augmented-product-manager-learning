# Prerequisites — AI-Augmented Product Manager track

**Role level:** 30 (IC-plus product leader — AI Workforce family)
**Track:** `ai-augmented-product-manager-learning`

This is a product-leader track that assumes a solid foundation in classical product-management craft and some IC-level AI-augmented work. Fundamentals from either side are **not** re-taught here — the modules step directly onto the AI-augmented product-manager surface: the delegation decision, team-scale evaluation of AI features, PRDs and briefs as agent context, prototyping with AI as a PM, AI product strategy and roadmap, agent design (autonomy / HITL / escalation), LLM technical fluency for PMs, AI-assisted discovery and research synthesis, responsible AI at product scope, cross-functional partnership with AI builders, and AI PM career-ladder positioning.

## Assumed lower-level curriculum

Complete or be practically fluent in the equivalent of these lower-level tracks before starting:

- **[`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) — level 20** (AI Workforce family) — IC analytical craft: SQL, notebook agents, funnel analysis, A/B test mechanics, number verification, honest uncertainty communication. The PM commissions and reviews analyst work; the IC craft is not re-taught. AI-specific product metrics (quality, latency, cost per task, hallucination rate) are covered inside [`mod-002`](lessons/mod-002-team-scale-evaluation-of-ai-features) but presume baseline data literacy.
- **[`ai-assisted-software-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) — level 20** (AI Engineering family) — IC-level AI-assisted coding (Cursor, Claude Code, Copilot) for the scope where a PM ships a PR directly (per Wisdom: "shipping PRs when it's faster than writing them up"). mod-004 names the responsible scope; deep IC engineering craft defers down.
- **[`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) — level 20** (AI Workforce family) — low-code workflow orchestration platforms the PM may commission (n8n, Zapier with AI steps, Make, custom agent runtimes). The PM specifies the workflow; depth defers down.

## Assumed working knowledge

Even without holding the equivalent role formally, you should be practically fluent in:

- **Core PM canon** — Marty Cagan (*Inspired*, *Empowered*), Teresa Torres (*Continuous Discovery Habits*), Melissa Perri (*Escaping the Build Trap*), Lenny Rachitsky's newsletter and course. This track does NOT re-teach product-management fundamentals — mod-005 and mod-010 specialise them for AI-augmented contexts; the generic craft (discovery, roadmap, prioritisation, stakeholder management, written communication) is a prerequisite 100% of the 20 extracted postings require. See [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) R14.
- **PM operating system** — user research, prioritisation frameworks (RICE / ICE / Kano), roadmap authoring, OKR / goal-setting, release planning, stakeholder communication, written-doc culture. Not re-taught; mod-003 and mod-005 layer AI leverage on top.
- **Executive communication** — one-page memos, exec updates, stakeholder decks, board-ready materials. Not re-taught; mod-003, mod-005, mod-011 specialise for AI-augmented contexts.
- **Data literacy** — reading funnels, defining activation / retention / conversion metrics, interpreting A/B tests, basic SQL at the analyst-partner level. Not re-taught; AI-specific metrics covered inside mod-002.
- **Working AI user fluency** — comfortable using Claude / ChatGPT / Gemini at a daily-user level; comfortable reading a prompt, a model output, a RAG-assisted answer. mod-004 moves this from user-level to prototyping-fluency; the PM cannot credibly commission work the holder cannot evaluate.
- **Basic AI / ML literacy** — distinguishing a foundation model from a fine-tune, an LLM from a classifier, a retrieval system from a trained model; familiar with Anthropic / OpenAI / Google / Microsoft as vendors; familiar with OWASP Top 10 for LLM Applications and the NIST AI RMF at the vocabulary level. mod-007 lifts this to product-level technical fluency; mod-009 lifts the governance vocabulary to product-level literacy.
- **Cross-functional collaboration** — comfortable running standups, grooming sessions, roadmap reviews, retrospectives with engineers / designers / data scientists; comfortable translating between business and technical stakeholders. Required by 17 / 20 postings. The AI-builder-specific specialisation (ML engineers, FDEs, agent builders) is covered in mod-010.

## Not assumed, taught here

You do **not** need prior experience with:

- The task-by-task delegation decision framework, the two failure modes (over/under-delegate), or the four-variable rubric (verifiability / context / reversibility / judgment load). mod-001 covers them. *(Already written.)*
- Writing evals BEFORE specs, LLM-as-judge scoring with known-failure-mode awareness, production quality gates, AI-specific product-metric dashboards, or detection of silent model regressions. mod-002 covers them.
- Structuring PRDs around five first-class slots (intent, decision boundaries, tool access, acceptance criteria, escalation path), translating ambiguous asks fast, or writing acceptance criteria that survive a model's interpretation. mod-003 covers them.
- Daily hands-on fluency with Claude Code, Cursor, v0, Figma Make, Replit Agent (or equivalents) at a level that passes an interview demo. The intent-to-prototype loop in under two hours. The 'ship a PR when faster' scope. mod-004 covers them.
- AI product strategy and roadmap across the copilot → agent continuum, the industry-watch brief your team can act on, or the build-vs-buy call for AI capabilities with cost / lock-in analysis. mod-005 covers them.
- The four autonomy tiers (AI decides / AI suggests / AI acts-with-audit / AI skipped), five-slot agent specifications, the human review surface as a product, or agent-triggered escalation rules. mod-006 covers them.
- The product-level working vocabulary for LLM APIs, embeddings, vector stores, RAG, tool calling, MCP, and context-window trade-offs — enough to make trade-offs with engineers without being one. mod-007 covers them.
- AI-accelerated discovery (interview synthesis, competitive sweeps, support-ticket mining) with raw-quote provenance preserved per finding. mod-008 covers them.
- Product-level responsible-AI literacy — NIST AI RMF, EU AI Act, OWASP LLM Top 10 — applied to the PM's own decisions: AI-disclosure copy, opt-out flows, HITL for cases the agent cannot complete alone, and incident-to-user-communication. mod-009 covers them.
- The AI-builder-specific layer of cross-functional work: ML engineer / data-scientist partnership, forward-deployed PM shape, engineer-agent collaboration norms, and the 90-day frontier-model deprecation cross-org walk. mod-010 covers them.
- AI PM ladder positioning (PM → senior → principal → staff / group → head of product → CPO), lateral paths (team manager / enablement lead / forward-deployed PM / independent), interview-surface audit across the 20 extracted postings. mod-011 covers them.

## Recommended reading before starting

- [Marty Cagan — *Inspired*](https://www.svpg.com/books/inspired/) and [*Empowered*](https://www.svpg.com/books/empowered/) — once, for the product-discovery and empowered-team vocabulary that mod-005 and mod-010 specialise.
- [Teresa Torres — *Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) — for the opportunity-solution-tree and interview-cadence framing mod-008 specialises for AI-assisted synthesis.
- [Lenny Rachitsky's newsletter](https://www.lennysnewsletter.com/) — ongoing market-watch; distinguishable from career strategy per mod-011.
- [Dell'Acqua et al. — *Navigating the Jagged Technological Frontier* (HBS WP 24-013)](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700) — the landmark BCG-consultant GPT-4 productivity study. Essential empirical foundation for mod-005, mod-011, and project-003. Read in full.
- [Anthropic — *Building effective agents*](https://www.anthropic.com/research/building-effective-agents) — framework for mod-006's autonomy tiers and agent design patterns.
- [Anthropic Claude Code docs](https://docs.claude.com/en/docs/claude-code), [Cursor docs](https://docs.cursor.com/), and one of [v0](https://v0.app) / [Figma Make](https://www.figma.com/make/) / [Replit Agent](https://docs.replit.com/replitai/agent) — pick one or two before mod-004 and spend an hour prototyping something.
- [NIST AI Risk Management Framework 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) and [GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) — once, for the GOVERN / MAP / MEASURE / MANAGE vocabulary mod-009 translates into product-level literacy.
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — vocabulary for the risks product-level disclosure and HITL design must name.
- [Model Context Protocol specification](https://modelcontextprotocol.io/) — mod-003 and mod-007 cite it; a 30-minute read is enough.
- A current public model card (Claude, GPT, or Gemini family) — read as a PM would, tracing what you can and cannot promise a user.

## Not required, useful to have

- **Prior IC experience** on an AI-engineering ladder ([`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), [`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning)) — makes mod-006 and mod-007 land faster.
- **Prior PM experience** shipping consumer / B2B / platform products. Core PM craft transfers; the AI-augmented specifics are the delta this track teaches. Market seniority references in mod-011: Linear 6+ years, MrBeast 5-8 years, Databricks 8+ years with 3+ in internal platforms / DX.
- **Reforge AI PM track / Lenny's AI PM course / Mind the Product AI tracks** — useful structured prep; distinguishable from credential theatre per mod-011.
- **Domain fluency in a specific sector** (fintech, healthcare, legal, education, creator economy) — makes regulated-domain work in mod-009 land faster. Market examples: GreenSky (fintech), Harvard (higher ed), Wisdom (healthcare — "where being wrong has massive consequences"), Anthropic (enterprise).
- **MBA or equivalent** — useful signal for staff/group/CPO track consideration; this track does not require it.
- **[IAPP AIGP](https://iapp.org/certify/aigp/)** — AI Governance Professional certification; useful signal for PMs working the governance-interface slice (mod-009).

## Not in scope for this track (linked out)

- **IC analytical craft** — SQL, notebook agents, funnel analysis, A/B test mechanics, number verification — owned by [`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20). This track assumes it.
- **IC AI-assisted engineering** — Cursor / Claude Code / Copilot IC-level craft — owned by [`ai-assisted-software-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) (level 20).
- **Low-code workflow orchestration** at the implementer level — owned by [`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) (level 20).
- **Deep prompt-pattern authoring** (prompt libraries, versioning, cross-provider portability) — owned by [`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning) (peer, level 30).
- **Engagement-shaped external-advisory work** (per-engagement decks, memos, workshops for client leadership) — owned by [`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (peer, level 30).
- **Application-layer AI engineering build** — RAG, agents, fine-tune, serving infrastructure — owned by [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning), [`fine-tuning-engineer-learning`](https://github.com/ai-engineering-curriculum/fine-tuning-engineer-learning) (peers, level 30).
- **Builder-side eval pipeline design** (dataset curation, scoring harness, CI integration) — owned by [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30). mod-002 covers the PM-side commissioning and review.
- **Engineered risk, red-team, adversarial-ML, guardrail code depth** — owned by [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25).
- **People-manager scope** — owned by [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 40).
- **Org-wide AI enablement, CoE design, multi-year in-house transformation** — owned by [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (level 45).
- **Engineering-team delivery management** — owned by [`ai-engineering-manager-learning`](https://github.com/ai-engineering-curriculum/ai-engineering-manager-learning) (level 45).
- **Deep AI governance architecture, control-library design** — owned by [`senior-ai-governance-architect-learning`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50).
- **AI governance program leadership, board-level reporting, regulator engagement** — owned by [`head-of-ai-governance-learning`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60).
- **Enterprise AI strategy, portfolio P&L, M&A, external executive positioning** — owned by [`chief-ai-officer-learning`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning) (level 70).
- **Legal opinion** — routed to in-house or outside counsel.
- **Contract execution, procurement, finance ops** — routed to procurement / finance partners.
- **HR / employment-relations formal actions** — routed to HR partners.
- **SSO / IAM implementation** — routed to IT identity.
- **SOC-side incident handling** — out of scope; the PM feeds signal to SecOps when an incident touches a product surface.
