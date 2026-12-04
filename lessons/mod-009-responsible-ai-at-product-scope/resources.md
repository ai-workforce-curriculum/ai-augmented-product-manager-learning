# Resources for Module 09: Responsible AI at Product Scope

Curated external references for the topics in this module. Start with the three framework documents under *Primary references* — they are the vocabulary the rest of the chapters assume. Reach for the supporting references when a specific chapter sends you.

## Primary references (read these)

### The three framework families from Chapter 3

- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. Available from [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). The reference text for the four-function (Govern, Map, Measure, Manage) framing used throughout the module.<!-- needs-research: confirm the current canonical URL and publication date for NIST AI 100-1 -->
- **NIST. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile.*** NIST AI 600-1, July 2024. The GenAI-specific layer on top of the AI RMF. Named risk categories (confabulation, bias, data privacy, information security, value-chain, CBRN) are the vocabulary that shows up in enterprise diligence.<!-- needs-research: confirm NIST AI 600-1 publication date and the current canonical URL -->
- **European Parliament and Council of the European Union. *Regulation (EU) 2024/1689 — Artificial Intelligence Act.*** Published in the Official Journal of the European Union, 12 July 2024; entry into force 1 August 2024, with staged application. Available via [eur-lex.europa.eu](https://eur-lex.europa.eu). Articles 4, 9, 10, 14, 15, 50 are the ones PMs most often meet.<!-- needs-research: confirm regulation number, OJ publication date, and staged application dates against the Official Journal text -->
- **International Organization for Standardization. *ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system.*** ISO, 2023. Available via the ISO standards catalog at [iso.org](https://www.iso.org). The management-system standard for AI; the AIMS vocabulary and the Annex SL clause structure come from here.<!-- needs-research: confirm ISO/IEC 42001:2023 publication year and clause structure -->

### Model documentation canon

- **Margaret Mitchell, Simone Wu, Andrew Zaldivar, Parker Barnes, Lucy Vasserman, Ben Hutchinson, Elena Spitzer, Inioluwa Deborah Raji, Timnit Gebru. *Model Cards for Model Reporting.*** Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT*), 2019. The original "model card" paper, cited in [Chapter 8](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md) as the specialist deferral for model-card authorship.<!-- needs-research: confirm the venue was FAT* 2019 (now ACM FAccT) and the canonical citation -->
- **Alexandra Chouldechova. *Fair prediction with disparate impact: A study of bias in recidivism prediction instruments.*** Big Data, 2017. One of the clearest statements of the fundamental trade-offs between fairness definitions — the reason [Chapter 2's §1](02-the-six-product-scope-primitives.md#1-fairness) sends the metric choice to specialists.<!-- needs-research: confirm the 2017 Big Data journal citation for Chouldechova's recidivism paper -->

## Supporting references (reach for when relevant)

### Framework commentary and crosswalks

- **NIST. *AI RMF Playbook.*** Available via the NIST AI RMF resource page. Practical worked examples of applying the four functions; useful when running [Exercise 01](exercises/exercise-01-map-one-product-feature-to-nist-ai-rmf-functions.md).<!-- needs-research: confirm the current status and URL of the NIST AI RMF Playbook, which has been updated in iterations -->
- **European Commission. *AI Act — official guidance and FAQ.*** Available via [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu). Supplementary interpretive material on the Act's scope and staged application.<!-- needs-research: confirm the specific EC guidance documents and their canonical URLs -->
- **Center for Democracy and Technology, Future of Privacy Forum, and others.** Multiple civil-society organizations publish AI Act analyses and NIST AI RMF implementation notes. Useful for a non-vendor read on obligations.<!-- needs-research: identify specific, durable civil-society analyses worth citing rather than vendor blog posts -->

### Fairness, bias, and explainability

- **Solon Barocas, Moritz Hardt, Arvind Narayanan. *Fairness and Machine Learning: Limitations and Opportunities.*** MIT Press, 2023. The reference textbook for formal fairness definitions and their trade-offs.<!-- needs-research: confirm publication year and publisher; this reference draws on the fairmlbook.org open edition -->
- **Christoph Molnar. *Interpretable Machine Learning.*** Open-access book, [christophm.github.io/interpretable-ml-book](https://christophm.github.io/interpretable-ml-book). The practical reference on explainability methods — useful when briefing the risk engineer or governance architect on what the product needs explanations to look like.<!-- needs-research: confirm the current edition of Molnar's open-access book -->
- **Inioluwa Deborah Raji, Joy Buolamwini. *Actionable Auditing: Investigating the Impact of Publicly Naming Biased Performance Results of Commercial AI Products.*** AAAI/ACM Conference on AI, Ethics, and Society (AIES), 2019. Named-audit methodology; useful background on what a bias audit actually looks like.<!-- needs-research: confirm the AIES 2019 citation for Raji and Buolamwini -->

### Regulated-domain references (Chapter 6)

- **Consumer Financial Protection Bureau. *Consumer Financial Protection Circular 2023-03 on adverse action notices and AI.*** Available via [consumerfinance.gov](https://www.consumerfinance.gov). CFPB's position on AI-based credit decisions and adverse-action notice obligations.<!-- needs-research: confirm circular number and that its guidance remains current -->
- **New York City. *Local Law 144 of 2021 — Automated Employment Decision Tools.*** The AEDT law requiring bias audits and candidate notices. Enforcement began in 2023.<!-- needs-research: confirm Local Law 144 effective date, audit requirements, and candidate-notice obligations -->
- **U.S. Department of Education, Office of Educational Technology. *Artificial Intelligence and the Future of Teaching and Learning.*** 2023. The Department of Education's foundational AI guidance for the sector.<!-- needs-research: confirm the specific 2023 Department of Education AI guidance document and its canonical URL -->
- **U.S. Food and Drug Administration. *Marketing Submission Recommendations for a Predetermined Change Control Plan for AI/ML-Enabled Device Software Functions.*** Guidance on the SaMD pathway for AI/ML medical devices. Available via [fda.gov](https://www.fda.gov).<!-- needs-research: confirm the current FDA AI/ML SaMD guidance document and canonical URL -->

### Incident response and communication

- **Anthropic. *Responsible scaling policy.*** Available via [anthropic.com](https://www.anthropic.com). A frontier-lab public commitment on incident response and risk thresholds — useful calibration for what a mature incident posture reads like.<!-- needs-research: confirm current RSP version and URL -->
- **Partnership on AI. *AI Incident Database.*** [incidentdatabase.ai](https://incidentdatabase.ai). A public catalogue of AI incidents with structured metadata. Useful as a source of realistic incident shapes for [Exercise 04](exercises/exercise-04-incident-diagnosis-to-customer-communication-walkthrough.md).<!-- needs-research: confirm the Partnership on AI stewardship of the AI Incident Database and its current URL -->

### Primary PM craft references cross-referenced from mod-002 and mod-006

- **NIST. *AI RMF — Measure function.*** Scales the personal verification habit from [mod-001](../mod-001-the-delegation-decision/README.md) to the team-eval pipeline from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md). The Measure function is where [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) lives in the responsible-AI framing.
- **Wonderschool engineering writing on the human-review surface as a product.** Cited in [mod-006, Chapter 7](../mod-006-agent-design-autonomy-hitl-escalation/07-the-human-review-surface-as-a-product.md). The review surface is the operational HITL primitive this module's [Chapter 5](05-opt-out-and-human-review-as-responsible-ai-primitives.md) adds the responsible-AI framing to.<!-- needs-research: confirm the specific Wonderschool blog post(s), title, author, and URL -->

### Vendor and open-source tooling (recognition, not endorsement)

- **IBM. *AI Fairness 360* and *AI Explainability 360.*** Open-source toolkits for bias and explainability. Useful to be able to recognize by name in conversations with ML engineering teams.<!-- needs-research: confirm current status and URLs for AI Fairness 360 and AI Explainability 360 -->
- **Microsoft. *Fairlearn* and *Responsible AI Toolbox.*** Comparable OSS tooling from Microsoft Research.<!-- needs-research: confirm current status and URLs for Fairlearn and the Responsible AI Toolbox -->
- **Anthropic / OpenAI / Google published model cards.** Each major lab publishes model cards for its released models; reading two or three gives a sense of the evaluation-reporting norm.<!-- needs-research: link to current model-card publication pages for Anthropic, OpenAI, and Google at authorship time -->

## Internal cross-references

- **[mod-001: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the upstream module; the personal verification habit scales into the measurement obligations in [Chapter 2](02-the-six-product-scope-primitives.md#4-bias-detection).
- **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the team-scale Measure function in NIST AI RMF terms.
- **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — the HITL and escalation mechanics; this module's [Chapter 5](05-opt-out-and-human-review-as-responsible-ai-primitives.md) adds the responsible-AI framing.
- **[mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — picks up the "working with the risk engineer and the governance partner" thread as a general partnership skill.

## How to read this list

- **Primary references** are the three framework documents plus the model-card and fairness canon. If you read nothing else, read the NIST AI RMF 1.0, the EU AI Act Articles named in [Chapter 3](03-governance-frameworks-at-a-vocabulary-level.md#eu-ai-act--the-articles-pms-meet), and the ISO/IEC 42001 abstract. That is the vocabulary bar.
- **Supporting references** are good to reach for when a specific chapter sends you — Chapter 6 for the regulated-domain references, Chapter 7 for the incident-response references.
- **Internal cross-references** are the track-level map; they tell you where each adjacent thread lives.

Most of the citations in this file carry `needs-research` markers. That is deliberate: in responsible-AI material, outdated or mis-attributed citations are exactly the kind of error that undermines the vocabulary we are trying to install. Treat the list as a starting map; verify each citation against the primary source before relying on it in a deal conversation or a regulator-facing document.
