# Resources for Module 02: Team-Scale Evaluation of AI Features

Curated external references for the topics in this module. Start with the first three — the team-scale risk framework, the foundational LLM-as-judge paper, and the online experimentation reference. Reach for the rest when a chapter sends you.

## Primary references (read these)

### Team-scale measurement and risk

- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. Available from [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). The **Measure** function is the authoritative, framework-level treatment of the discipline this module installs — the "measure, manage, govern" structure under the scoring, dashboarding, and release-gate work in Chapters [2](02-the-offline-eval-set.md) and [4](04-ai-product-metrics.md).
- **NIST. *AI RMF Generative AI Profile.*** NIST AI 600-1, July 2024. Available via the same NIST AI RMF page. The GenAI profile names the risk categories — confabulation, information integrity, information security — that a team-scale eval set's adversarial slice has to cover ([Chapter 2](02-the-offline-eval-set.md)).<!-- needs-research: confirm exact publication month and document ID on the NIST site -->

### LLM-as-judge: the foundational research

- **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.*** NeurIPS 2023 (Datasets and Benchmarks Track). The foundational empirical paper on LLM-as-judge: establishes the method, documents the known biases (self-preference, position, verbosity), and quantifies agreement with human raters. Essential reading for [Chapter 3](03-commissioning-llm-as-judge.md).<!-- needs-research: confirm the arXiv/NeurIPS canonical URL and the exact publication venue track -->
- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo. *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.*** UIST 2024. Treats the gap between LLM judges and human raters as a first-class design problem; grounds the human-review schedule in [Chapter 3](03-commissioning-llm-as-judge.md).<!-- needs-research: confirm canonical venue proceedings URL -->

### Online experimentation (classical)

- **Ron Kohavi, Diane Tang, Ya Xu. *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing.*** Cambridge University Press, 2020. The reference text on experiment design, variance reduction, sample sizing, and the failure modes of A/B tests. The arguments in [Chapter 5](05-ab-testing-probabilistic-outputs.md) about why the deterministic assumptions break on AI features are built on this book's framework — you want to know the classical setup you are departing from.

## Supporting references (reach for when relevant)

### Practitioner guides on evals

- **Hamel Husain and colleagues. *Writing on LLM evals and eval-driven development.*** Published across [hamel.dev](https://hamel.dev) and related practitioner sites, 2023–2025. A working-practitioner treatment of "write evals first" that makes the ordering argument from [Chapter 1](01-evals-before-specs.md) without the hire-bar framing. Treat as practice-level depth on the same reflex.<!-- needs-research: confirm specific canonical essays, including "Your AI Product Needs Evals" if that exact piece is still the best entry point -->
- **Eugene Yan. *Evaluation & Observability for LLM Applications.*** Essays and talks at [eugeneyan.com](https://eugeneyan.com), 2023–2025. Working-practitioner treatment of production monitoring, judge drift, and the dashboard discipline — supports [Chapter 4](04-ai-product-metrics.md) and [Chapter 6](06-silent-model-regressions.md).<!-- needs-research: confirm specific canonical essays to link -->

### Model-provider documentation

- **Anthropic. *Evaluation and testing documentation.*** Available at [docs.anthropic.com](https://docs.anthropic.com). Provider-side guidance on evals, including the eval tools in the Anthropic Console. Useful when the provider is Anthropic; the shape of the guidance generalises.<!-- needs-research: confirm the canonical evaluation documentation URL on docs.anthropic.com -->
- **OpenAI. *Evals framework.*** The open-source `openai/evals` repository on [github.com](https://github.com/openai/evals). An opinionated starter for the harness side of the work [Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md) defers to the `ai-eval-engineer`. Worth reading to calibrate what you are and are not commissioning.
- **Anthropic. Model cards for the current Claude family.** Published alongside each release on [anthropic.com](https://www.anthropic.com). Model cards describe the specific version-to-version behavioural changes a frontier upgrade will introduce; relevant when running the Chapter 6 frontier-upgrade runbook.<!-- needs-research: confirm the canonical model-card index URL -->

### Known failure modes of LLM-as-judge (secondary references)

- **Tom Zheng, Peiyang Song et al. *Papers on judge bias and robustness.*** Multiple post-2023 publications have measured and extended the biases introduced in the MT-Bench work. A reading list is maintained on the Papers With Code LLM-as-judge collection.<!-- needs-research: identify two or three specific follow-up papers (e.g., on self-preference and length bias) that have become the canonical secondary citations -->

### Open-source eval tooling (practitioner backdrop)

- **LangChain / LangSmith.** [langchain.com](https://www.langchain.com). An eval and observability stack widely used in production LLM apps.
- **Braintrust.** [braintrustdata.com](https://www.braintrustdata.com). Commercial eval platform aimed at the exact PM/engineer split in [Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md).
- **Promptfoo.** [promptfoo.dev](https://www.promptfoo.dev). Open-source CLI-first eval harness.

Use these to calibrate what commissioned eval infrastructure looks like in the wild. They are not endorsed — the goal is to be able to recognise the shape of the deliverable when an eval engineer brings it back.

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the personal-verification habit this module scales. Chapter 5 of mod-001 is the single-PM version of the Chapter 2–4 eval discipline.
- **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the brief and spec that sit downstream of the eval. The ordering ([Chapter 1](01-evals-before-specs.md)) is where the handoff happens.
- **[mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)** — the strategic use of the cost-per-task metric from [Chapter 4](04-ai-product-metrics.md) in build-vs-buy decisions.
- **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — the design side of the escalation metric from [Chapter 4](04-ai-product-metrics.md).
- **[mod-007: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md)** — the technical literacy that makes [Chapter 3](03-commissioning-llm-as-judge.md)'s judge-bias work readable at depth.
- **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — the policy framing that decides which categories go on the zero-tolerance list from [Chapter 2](02-the-offline-eval-set.md).
- **[mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — the broader cross-functional treatment of the PM / `ai-eval-engineer` handoff from [Chapter 7](07-what-you-commission-vs-what-the-engineer-builds.md).

## How to read this list

- **Primary references** are the three you should read if you read nothing else from this list: NIST AI RMF for the framework, Zheng et al. for the LLM-as-judge foundation, and Kohavi/Tang/Xu for the experimentation baseline that [Chapter 5](05-ab-testing-probabilistic-outputs.md) departs from.
- **Supporting references** are practitioner-level and tool-level references; reach for them when the primary ones have covered the frame and you want to see how a team actually ships this.
- **Internal cross-references** are the track map — they tell you where each thread that this module explicitly scopes out picks back up.

If a reference is useful to you that is not in this list, the paired *-solutions* repo has space to track what the community found; this file stays focused on sources durable enough to recommend to a new reader.
