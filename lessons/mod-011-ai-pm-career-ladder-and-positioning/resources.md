# Resources for Module 11: AI PM Career Ladder and Positioning

Curated external references for the topics in this module. Start with the three primary references (generic PM canon, current postings market, industry signal); reach for the rest when a specific chapter sends you.

## Primary references (read these)

### The current postings market (ground truth for Chapter 4)

- **[JOB_REQUIREMENTS.md](../../JOB_REQUIREMENTS.md) — AI-Augmented Product Manager job requirements catalog (2026-Q4 refresh).** Internal to this repo. The 20 extracted postings and 15 discovery-level postings are the ground truth for seniority calibration and interview-surface language. The verbatim quotes used in [Chapter 4](04-seniority-calibration-from-the-current-market.md) live here with source links; the raw normalised data lives in [`.aicg/job-requirements.json`](../../.aicg/job-requirements.json). Re-read when the next refresh lands.
- **Key individual postings referenced across the chapters** (as of 2026-12-04; links decay):
  - [Linear — Product Manager](https://linear.app/careers/86abcce0-04b2-405c-9a8e-e0ca84813914) — post-17, generalist Senior invariant, 6+ years + "exceptional product and operational judgement."
  - [MrBeast / Beast Industries — Senior Product Manager (AI-first mindset)](https://job-boards.greenhouse.io/mrbeastyoutube/jobs/6123291004) — post-02, AI-Senior modal, 5-8 years + "AI-first mindset."
  - [Databricks — Staff Product Manager, Agentic AI Applications](https://www.databricks.com/company/careers/integration-data-engineering-and-applications/staff-product-manager-agentic-ai-applications-8560772002) — post-16, Staff with platform / DX qualifier, 8+ years + 3+ years on platforms / DX.
  - [Anthropic — Product Manager, Claude Science](https://www.anthropic.com/careers/jobs/5394887008) — post-14, engineering-adjacent at an AI provider.
  - [Cresta — Forward Deployed Product Manager, AI Agent](https://job-boards.greenhouse.io/cresta/jobs/4738837008) — post-13, forward-deployed shape.
  - [Fitch Group — Head of AI Product](https://careers.fitch.group/job/New-York-Head-of-AI-Product-NY-10001/1429718733/) — post-34, Head-of-AI-Product shape.

### The generic PM canon (prerequisite, assumed)

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The reference text for the product-discovery vs. product-delivery distinction and for what a PM owns that AI leverage does not move.
- **Marty Cagan, Chris Jones, Lea Hickman, Martina Lauchengco. *Empowered: Ordinary People, Extraordinary Products.*** Wiley, 2020. Treatment of what a product leader at Senior / Principal / Staff / Head actually owns — directly supports the ladder walk in [Chapter 2](02-the-pm-ladder-with-ai-leverage.md).
- **Teresa Torres. *Continuous Discovery Habits.*** Product Talk LLC, 2021. The discovery craft that stays with the PM regardless of AI leverage.
- **Melissa Perri. *Escaping the Build Trap.*** O'Reilly, 2019. The strategy-vs-delivery distinction that the Principal / Staff / Head rungs are measured on.
- **Lenny Rachitsky. *Lenny's Newsletter.*** [lennysnewsletter.com](https://www.lennysnewsletter.com). PM practice and tactics. See [Chapter 8](08-reading-industry-signal-without-becoming-it.md) on how to read it (market-watch + PM-practice signal, not career strategy).

## Industry signal (Chapter 8)

- **Latent Space** — [latent.space](https://www.latent.space). Builder-adjacent capability map, vocabulary update, and interviews with AI founders and researchers.
- **Lenny's Newsletter.** See primary references.
- **Anthropic engineering** — [anthropic.com/engineering](https://www.anthropic.com/engineering) and [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents). Authoritative source on what a current provider is shipping.
- **Anthropic developer documentation** — [docs.claude.com](https://docs.claude.com) (Claude Code, prompt engineering, tool use).
- **OpenAI cookbook** — [github.com/openai/openai-cookbook](https://github.com/openai/openai-cookbook). Working examples maintained by the provider.
- **Google DeepMind research** — [deepmind.google/discover](https://deepmind.google/discover). Research posts and project writeups.

## AI-PM-specific credentials (Chapter 6)

Read these as *options* to spend the credential budget on if, and only if, you intend to ship concurrently and the course closes a specific craft gap. None of them substitute for the shipped portfolio.

- **Reforge — AI PM track.** [reforge.com](https://www.reforge.com). Cohort-based PM-craft provider with an AI PM track in current rotation.<!-- needs-research: confirm the current URL of the AI PM track and the enrollment cadence as of the next refresh -->
- **Lenny's AI PM course.** [maven.com / Lenny's directly](https://www.lennysnewsletter.com). Cohort course on AI PM craft.<!-- needs-research: confirm the current platform (Maven vs. direct) and the course URL for the current cycle -->
- **The ones not in the reading list:** generic "AI certification" providers that do not have cohort / shipped-work structure. See [Chapter 6](06-credentials-useful-vs-theatrical.md) on credential theatre.

## Open-source projects worth contributing to (Chapter 6 / 7, engineering-adjacent track)

For PMs targeting AI-provider or platform-DX roles, a contribution to one of these projects reads as signal in the loop. Pick one, read its contribution guide, and start small.

- **[OpenAI Evals](https://github.com/openai/evals)** — eval framework with a public contribution process.
- **[LangSmith / LangChain evaluation](https://github.com/langchain-ai/langchain)** — widely used eval and agent framework.
- **[Braintrust](https://www.braintrust.dev/)** — eval platform with docs and examples open to community contribution.
- **[Model Context Protocol](https://modelcontextprotocol.io/)** — the MCP specification and reference implementations. MCP server contributions are a visible, time-stamped, AI-provider-readable signal.
- **[Humanloop](https://humanloop.com/)** — eval and prompt-management platform.
- **AI-provider cookbooks** — the OpenAI cookbook and the Anthropic cookbook / documentation examples repos accept community contributions.

## Governance-adjacent references (Chapter 2, the governance-shaped PM shape)

- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework).
- **NIST. *AI RMF Generative AI Profile.*** NIST AI 600-1, July 2024.
- **EU AI Act (Regulation 2024/1689).** [EU official journal link](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).
- **[`chief-ai-officer-learning`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning)** (L70, sibling org) — where enterprise AI strategy at CPO scope is actually taught. Named explicitly in [Chapter 9](09-common-mistakes-and-scope-boundaries.md).

## Empirical evidence worth citing (for Exercise 02 or 03 writing)

- **Fabrizio Dell'Acqua et al. *Navigating the Jagged Technological Frontier.*** Harvard Business School Working Paper 24-013, 2023. [hbs.edu](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700). The per-task AI effect; useful empirical anchor if you are writing on where AI actually moves PM outcomes.
- **Brynjolfsson, Li, Raymond. *Generative AI at Work.*** NBER Working Paper 31161. [nber.org/papers/w31161](https://www.nber.org/papers/w31161). Field evidence on AI-at-work productivity by experience level.
- **Noy & Zhang. Experimental evidence on ChatGPT and productivity.** Science (2023). [science.org](https://www.science.org/doi/10.1126/science.adh2586).
- **Peng et al. *The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.*** arXiv:2302.06590. [arxiv.org/abs/2302.06590](https://arxiv.org/abs/2302.06590).

## Internal cross-references (where the deferrals go)

- **[`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (L40)** — where people-manager craft lives. Deferred from [Chapter 3](03-lateral-moves-from-the-ai-pm-seat.md) and [Chapter 9](09-common-mistakes-and-scope-boundaries.md).
- **[`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (L45)** — in-house AI enablement craft. Deferred from [Chapter 3](03-lateral-moves-from-the-ai-pm-seat.md).
- **[`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (L30 peer)** — consulting engagement craft. Deferred from [Chapter 3](03-lateral-moves-from-the-ai-pm-seat.md).
- **[`chief-ai-officer-learning`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning) (L70)** — enterprise-AI strategy at CPO scope. Deferred from [Chapter 2](02-the-pm-ladder-with-ai-leverage.md) and [Chapter 9](09-common-mistakes-and-scope-boundaries.md).
- **[`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (L30 peers)** — builder-side craft at the engineering-adjacent lateral move. Deferred from [Chapter 3](03-lateral-moves-from-the-ai-pm-seat.md).

## Internal track cross-references (the modules this one is the map over)

- [mod-001 — The Delegation Decision](../mod-001-the-delegation-decision/README.md)
- [mod-002 — Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)
- [mod-003 — PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)
- [mod-004 — Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md)
- [mod-005 — AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)
- [mod-006 — Agent Design: Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)
- [mod-007 — LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md)
- [mod-008 — AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md)
- [mod-009 — Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)
- [mod-010 — Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)

## How to read this list

- **Primary references** are the three sources to read first: the postings catalog (market ground truth), the generic PM canon (the invariant craft), and the industry-signal sources (how to stay current).
- **Credentials** are optional and live inside the Chapter 6 budget. Read as options, not as recommendations.
- **Open-source projects** are the specific contribution surfaces for the engineering-adjacent lateral move.
- **Governance and empirical references** support the specific cross-track and evidence-citation needs in Exercises 02 and 03.
- **Internal cross-references** are the track map — they name where each lateral or step-up defers.

If a reference is useful to you that is not in this list, the paired *-solutions* repo has space to track what the community found; this file stays focused on sources durable enough to recommend to a new reader in the current cycle.
