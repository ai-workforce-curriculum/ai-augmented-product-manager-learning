# Resources for Module 01: The Delegation Decision

Curated external references for the topics in this module. Start with the first three (capability baseline, team-scale analogue, and PM craft on non-delegable judgment); reach for the rest when a specific chapter sends you.

## Primary references (read these)

### Model capabilities and limitations

- **Anthropic. *Introduction to Claude.*** Anthropic documentation, [docs.anthropic.com](https://docs.anthropic.com). Read the sections on capabilities and limitations rather than the prompt-engineering tips — this module is about *when* to use the model, not *how* to prompt it.<!-- needs-research: confirm the canonical introduction URL on docs.anthropic.com -->
- **Anthropic. Model cards for the current Claude family.** Published alongside each release on [anthropic.com](https://www.anthropic.com). Model cards are the most honest primary source on what a specific model version will and will not do well; they are the input to the verifiability score in [Chapter 3](03-the-four-variables.md).<!-- needs-research: confirm the canonical model-card index URL -->

### Team-scale analogue to the personal verification habit

- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. Available from [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). The **Measure** function is the serious, team-scale version of the verification habit this module introduces. Picked up in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md); [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) covers the product-scope read.
- **NIST. *AI RMF Generative AI Profile.*** NIST AI 600-1, July 2024. Available via the same NIST AI RMF page. The GenAI-specific profile names risks (confabulation, data integrity, information security) the verification budget in [Chapter 5](05-the-cost-of-verification.md) is designed to catch at a single PM's scale.<!-- needs-research: confirm the exact publication date and document ID on the NIST site -->

### PM craft on the "judgment load" axis

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The reference text for the product-discovery vs. product-delivery distinction that sits under the judgment-load variable — the discovery decisions this module calls "non-delegable."
- **Marty Cagan, Chris Jones, Lea Hickman, Martina Lauchengco. *Empowered: Ordinary People, Extraordinary Products.*** Wiley, 2020. Treatment of what a product leader actually owns — useful calibration for the "what stays with me" side of the rubric.

## Supporting references (reach for when relevant)

### Evidence on AI-augmented knowledge work

- **Fabrizio Dell'Acqua, Edward McFowland III, Ethan Mogelof, Hila Lifshitz-Assaf, Katherine Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani. *Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality.*** Harvard Business School Working Paper 24-013, 2023. Available via [hbs.edu](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700). The "jagged frontier" metaphor — the model is strong on some tasks and weak on others with no obvious boundary — is the empirical case for why a per-task triage beats a blanket policy.<!-- needs-research: confirm working-paper number and canonical URL -->
- **Microsoft Research / GitHub. Studies on Copilot's effects on developer productivity.** Multiple publications, 2022–2024. Useful empirical backdrop on both the productivity gain *and* the quality-check cost that shows up when the verification budget is honestly counted. Read these as data points on the verification trap, not as recommendations.<!-- needs-research: identify the specific primary studies (not vendor blog posts) worth citing here -->

### Workflow and practice references

- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo. *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.*** UIST 2024. The academic treatment of why "checking fluent output" is harder than it looks — relevant to the three verification traps in [Chapter 5](05-the-cost-of-verification.md). Deeper material lives in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md).<!-- needs-research: confirm venue, year, and canonical citation -->
- **Lenny Rachitsky. *Lenny's Newsletter.*** [lennysnewsletter.com](https://www.lennysnewsletter.com). General PM craft reference. Treat as market-watch and practitioner tactics, not career strategy — [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md) covers the AI-PM positioning thread deliberately.

## Internal cross-references

- **[Module 00: Your Relationship to the Model](../00-your-relationship-to-the-model/README.md)** — where this role sits relative to the model and the other five AI-career orgs. Prerequisite framing.
- **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — scales the personal verification habit in [Chapter 5](05-the-cost-of-verification.md) to a team eval pipeline.
- **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the briefing craft this module's "delegate the draft" move assumes.
- **[mod-004: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md)** — hands-on tool fluency downstream of a clean delegation call.
- **[mod-005: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)** — the strategic layer above weekly delegation.
- **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — when delegation becomes an agent's design artefact.
- **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — product-level NIST AI RMF / EU AI Act / disclosure framing.

## How to read this list

- **Primary references** are the three sources you should read if you read nothing else: a capability baseline, a team-scale analogue, and the PM-craft reference for the judgment side.
- **Supporting references** are good to reach for when you want empirical backing or want to go deeper on a specific chapter.
- **Internal cross-references** are the track-level map — they tell you where each thread this module explicitly scopes out picks back up.

If a reference is useful to you that is not in this list, the paired *-solutions* repo has space to track what the community found; this file stays focused on sources durable enough to recommend to a new reader.
