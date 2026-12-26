# Governance Frameworks at a Vocabulary Level

> **Chapter 3 of 8 · Module 09: Responsible AI at Product Scope**

Three framework families show up in nearly every enterprise AI deal review: **NIST AI RMF 1.0** and the **GenAI Profile**, the **EU AI Act**, and **ISO/IEC 42001**. This chapter gives you working vocabulary — enough to recognize the clauses, keep up in a procurement call, and route interpretation to the right partner. It is deliberately not a legal treatment. If anyone on your side of the table is expected to issue a binding interpretation, that person is not you.

## Why PMs meet these frameworks

Three places the frameworks will land on your desk:

- **Enterprise procurement questionnaires.** A security-and-compliance questionnaire for a B2B deal now routinely asks "do you align with the NIST AI RMF?" or "which EU AI Act obligations apply to this feature?" Answering well is a deal-cycle skill.
- **Internal governance reviews.** Your company's AI governance function (if mature) or its legal and privacy functions (if nascent) will frame their questions in this vocabulary. You will be more useful to them if you speak it.
- **Public commitments.** A product's one-pager, white paper, or trust-center page often says "aligned with NIST AI RMF." If that sentence is on your product, you should know what it is pointing at.

The vocabulary level aims for recognition, not production. You should be able to read the clause, say what it is about, and route the interpretation. That is enough.

## NIST AI RMF 1.0 (AI 100-1) — the four functions

The **NIST AI Risk Management Framework 1.0** (document ID [NIST AI 100-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)) was published on 26 January 2023 by the U.S. National Institute of Standards and Technology. It is voluntary, framework-level guidance for managing AI risk across the lifecycle. The organizing concept is four **functions** that span the lifecycle. Memorize the names and roughly what each covers:

### Govern

Policies, structures, accountability, and resourcing that let an organization take responsibility for AI outcomes. In practice: who owns AI risk, what policies apply, how training and documentation are handled, how stakeholder input is incorporated.

**PM touchpoint.** Where you escalate: "we don't have a policy on X yet; who owns it?" Also where company-wide documentation templates (model cards, impact assessments) live.

### Map

Framing the context — what the AI is supposed to do, who it affects, what the risks are, and under what assumptions. In practice: the intended use, the user populations, the deployment context, the identified risk categories.

**PM touchpoint.** This is where the bulk of a PM's responsible-AI PRD content lives. Intended use, user populations, cohorts, assumptions, named risks — all map here.

### Measure

The quantitative and qualitative assessment of the identified risks. In practice: evals, metrics, cohort tests, red-team exercises, bias audits, uncertainty quantification.

**PM touchpoint.** This is where [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) lives in the responsible-AI frame — the eval pipeline is the team-scale Measure function. You scope what gets measured; the risk engineer and the governance architect design the measurement.

### Manage

Prioritize risks, decide the treatment (accept, mitigate, transfer, avoid), monitor, respond to incidents, and improve over time. In practice: risk-treatment decisions at launch, monitoring in production, incident response.

**PM touchpoint.** Roadmap decisions ([Chapter 8](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md)), incident response ([Chapter 7](07-diagnosing-and-communicating-ai-reliability-incidents.md)), and the post-launch monitoring surface.

A rough product-PM-friendly way to remember the four: **Govern = who's accountable; Map = what you're building and for whom; Measure = how you know; Manage = what you do about it.** That compression is lossy but it keeps the four alive in a meeting.

## NIST GenAI Profile (AI 600-1)

NIST published the **Generative AI Profile** of the AI RMF (document ID [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)) on 26 July 2024. The profile layers GenAI-specific risks on top of the four functions. The risk categories are the part worth memorizing — they are the clauses that show up in deals:

- **Confabulation / hallucination** — the model generates plausible content that is false.
- **Dangerous or violent content** — the model produces content that could facilitate harm.
- **Data privacy** — risks around training data and inference-time exposure.
- **Harmful bias and homogenization** — outputs skewed against groups or narrowing the diversity of responses.
- **Human-AI configuration risks** — misuse arising from how humans are positioned around the model.
- **Information integrity** — the model's role in misinformation or in degrading trust in content.
- **Information security** — the model as attack surface (prompt injection, data exfiltration).
- **Intellectual property** — outputs that reproduce or derive too closely from training data.
- **Obscene, degrading, or abusive content** — a specific category distinct from the general "dangerous content."
- **Value chain and component integration** — risks introduced by third-party models, APIs, data.
- **CBRN (chemical / biological / radiological / nuclear)** — a flagged high-consequence category.

The published profile also includes **environmental impacts** as a named category. Names and framing can shift across revisions; the categories to be comfortable naming are **confabulation, bias, data privacy, information security, and value-chain / third-party-model risk** — those are the ones that recur in B2B AI product reviews. (Full list: [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf).)

**PM touchpoint.** When a procurement questionnaire says "describe your controls against confabulation," you are being asked to describe your evals, your disclosure, and your human-review surface. All three live in this module.

## EU AI Act — the Articles PMs meet

The **EU AI Act** ([Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689)) is a risk-based regulatory framework, published in the Official Journal on 12 July 2024 and in force since 1 August 2024, with staged application dates running from 2 February 2025 through 2 August 2027. Full interpretation is the job of legal and governance partners. The Articles PMs are most often asked about in review calls:

### Article 4 — AI literacy

Providers and deployers must take measures to ensure, to their best extent, a sufficient level of AI literacy for staff and other persons involved in the operation and use of their AI systems — accounting for technical knowledge, experience, and the context of use ([Article 4](https://artificialintelligenceact.eu/article/4/)).

**PM touchpoint.** Training requirements for internal staff using the AI system, and sometimes user-facing material for external users. "Do your staff receive AI literacy training?" is a question you may have to answer.

### Article 9 — Risk management system

Providers of high-risk AI systems must establish, implement, document, and maintain a risk management system — a continuous, iterative process planned and run throughout the entire lifecycle of the system, with systematic review and updating ([Article 9](https://artificialintelligenceact.eu/article/9/)).

**PM touchpoint.** The high-risk categorization is determined elsewhere in the Act (Annex III and related Articles) — know whether your feature is high-risk, and if yes, the risk management system is a binding obligation. Route the categorization question to legal; you brief with the product context.

### Article 10 — Data and data governance

Training, validation, and testing datasets used for high-risk systems must be subject to data governance and management practices appropriate to the intended purpose — including relevance, sufficient representativeness, being free of errors to the extent possible, and examination for biases likely to affect health, safety, or fundamental rights ([Article 10](https://artificialintelligenceact.eu/article/10/)).

**PM touchpoint.** When a procurement questionnaire asks about "training data provenance and quality controls," the questioner has probably read Article 10. You should be able to say where your data comes from, what governance applies, and (importantly) which parts you do not know.

### Article 14 — Human oversight

High-risk AI systems must be designed and developed, including with appropriate human-machine interface tools, so that they can be effectively overseen by natural persons during the period in which they are in use — with oversight measures commensurate with the risks, autonomy, and context of use ([Article 14](https://artificialintelligenceact.eu/article/14/)).

**PM touchpoint.** This Article is directly in your lane. Human oversight = human review surface = the HITL design from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) and [Chapter 5](05-opt-out-and-human-review-as-responsible-ai-primitives.md) of this module. When a reviewer asks "how is human oversight implemented?" you can answer directly.

### Article 15 — Accuracy, robustness, cybersecurity

High-risk AI systems must be designed and developed to achieve an appropriate level of accuracy, robustness, and cybersecurity, and to perform consistently in those respects throughout their lifecycle ([Article 15](https://artificialintelligenceact.eu/article/15/)).

**PM touchpoint.** Your eval strategy (from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) and your monitoring plan (from [mod-006, Chapter 8](../mod-006-agent-design-autonomy-hitl-escalation/08-agent-triggered-escalation-and-audit-trails.md)) are the evidence that this is being met. State both in the PRD at launch.

### Article 50 — Transparency obligations for certain AI systems

Specific transparency obligations for providers and deployers of AI systems that interact with natural persons, generate synthetic audio, image, video, or text content, perform emotion recognition or biometric categorization, or produce deep fakes — including that disclosures be made in a clear and distinguishable manner at the latest at the time of first interaction or exposure ([Article 50](https://artificialintelligenceact.eu/article/50/)).

**PM touchpoint.** This is the EU-law version of [Chapter 4](04-ai-disclosure-at-the-product-surface.md): when a user interacts with an AI system, that should be made known. For products in the EU, your disclosure copy may be meeting an obligation here, not just a norm.

### What this list is not

It is not the complete list of AI Act articles a PM might ever meet. It is the subset most often referenced in product review conversations. For categorization (high-risk / limited-risk / general-purpose), for conformity assessments, for the general-purpose AI model obligations, you are briefing legal, not reading the Act.

## ISO/IEC 42001 — the vocabulary

**ISO/IEC 42001:2023** — published 18 December 2023 — is the international management-system standard for AI. It defines requirements for establishing, implementing, maintaining, and continually improving an AI management system (AIMS) within an organization ([ISO catalogue](https://www.iso.org/standard/81230.html)).

For the PM, the relevant vocabulary points:

- **AIMS — AI management system.** The 42001 equivalent of an ISMS (information security management system) under 27001. A certifiable system, not a document.
- **Clause structure.** 42001 follows the standard Annex SL high-level structure — context, leadership, planning, support, operation, performance evaluation, improvement. If someone cites "42001 clause 6 — planning" in a review, they are talking about how AI objectives, risk assessment, risk treatment, and AI system impact assessments are planned.
- **Relationship to NIST AI RMF.** They are complementary, not duplicative. 42001 is "what the organization does to manage AI"; NIST AI RMF is "how specific risks are managed across the lifecycle." A mature organization can align to both.

**PM touchpoint.** You will not be writing the AIMS. You will be the product input to it, and you may be the person who files the evidence that your feature complies with specific clauses. Know the vocabulary; route the architecture to the `senior-ai-governance-architect`.

## Other names worth recognizing

- **OECD AI Principles.** Adopted 22 May 2019 and revised 3 May 2024 — the policy-level framing many national frameworks built on ([OECD](https://oecd.ai/en/ai-principles)).
- **U.S. Executive Order on AI.** The U.S. federal posture has been expressed through a sequence of executive orders, and the operative one has changed across administrations (e.g., EO 14110 in 2023 was revoked by EO 14179 in January 2025). The current operative EO at any given moment has recognition value; confirm the active order before citing one in writing.
- **UK AI regulatory principles.** A principles-based, regulator-led approach rather than a single statute, set out in the March 2023 white paper *A pro-innovation approach to AI regulation* (five cross-sectoral principles: safety, transparency, fairness, accountability, contestability — delegated to existing sector regulators).
- **GDPR.** Not AI-specific, but Article 21 (right to object to processing, including profiling) and Article 22 (right not to be subject to a decision based *solely* on automated processing — including profiling — that produces legal or similarly significant effects) frequently come up in AI product reviews.
- **State- and city-level U.S. AI laws.** The Colorado AI Act (SB 24-205, signed May 2024, in effect from February 2026) addresses high-risk AI systems and consumer protections against algorithmic discrimination. NYC Local Law 144 (in effect since 2023) requires bias audits and candidate notice for automated employment decision tools. Others are moving; recognize them by name when they appear.

The vocabulary bar for these is lower than for the three above: recognize them, know they exist, and route interpretation to legal.

## How to use this chapter in practice

When a procurement questionnaire or review document uses framework vocabulary, three moves:

1. **Recognize the family.** Is this NIST AI RMF, EU AI Act, ISO/IEC 42001, or something else? Which function or article or clause?
2. **State what you know.** What has the product done that is relevant to this clause? Be specific; do not oversell. ("We implement human oversight consistent with the intent of Article 14 via the review surface in feature X" is a better sentence than "We comply with the EU AI Act.")
3. **Route what you do not know.** For interpretation, for categorization, for binding assurances — route to the governance architect or to legal. Say, in the questionnaire response, that interpretation is subject to governance-partner confirmation.

A PM who does all three fluently is a different grade of partner in enterprise deals than one who freezes at an article number.

## Summary

- Three framework families recur: NIST AI RMF 1.0 + GenAI Profile (voluntary, risk-based, four functions), EU AI Act (regulation, article-based, risk-tiered), ISO/IEC 42001 (management-system standard).
- NIST AI RMF functions: Govern, Map, Measure, Manage — map Map and Manage to the bulk of your PM work; Govern and Measure are where you brief partners.
- EU AI Act articles PMs most often meet: 4 (AI literacy), 9 (risk management), 10 (data governance), 14 (human oversight — directly yours), 15 (accuracy/robustness/security), 50 (transparency including user-facing disclosures).
- ISO/IEC 42001 is the "AI management system" standard; recognize the AIMS vocabulary and clause structure.
- The PM's bar is recognition, not interpretation. Route the hard reading to the governance architect and to legal.

Next: [Chapter 4 — AI Disclosure at the Product Surface](04-ai-disclosure-at-the-product-surface.md).
