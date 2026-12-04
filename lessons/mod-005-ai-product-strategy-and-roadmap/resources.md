# Resources for Module 05: AI Product Strategy and Roadmap

Curated external references for the topics in this module. Start with the first four (continuum vocabulary, eval discipline, risk-management framing, and PM craft on roadmap-level trade-offs); reach for the rest when a specific chapter sends you.

## Primary references (read these)

### Model capability baseline and industry-watch

- **Anthropic.** *Introduction to Claude* and model cards for the current Claude family. Anthropic documentation, [docs.anthropic.com](https://docs.anthropic.com). Model cards are the primary source for honest capability reads — the input to the axis-1 score in [Chapter 5](05-build-vs-buy-for-ai-capabilities.md) and the quarterly brief in [Chapter 6](06-industry-watch-as-a-strategy-input.md).<!-- needs-research: confirm the canonical introduction and model-card index URLs on docs.anthropic.com -->
- **OpenAI.** *Model documentation and pricing* at [platform.openai.com](https://platform.openai.com/docs). The same genre of primary source for OpenAI's family — specifically the pricing page and the per-model capability notes.<!-- needs-research: confirm the canonical URLs for OpenAI's model and pricing pages -->
- **Google.** *Vertex AI model documentation* at [cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai). Model cards and pricing for Google's Gemini family and other hosted models.<!-- needs-research: confirm canonical Vertex AI model/pricing URLs -->

### Risk-management framing adjacent to the eval contract

- **NIST.** *Artificial Intelligence Risk Management Framework (AI RMF 1.0).* NIST AI 100-1, January 2023. Available from [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). The **Map**, **Measure**, **Manage**, and **Govern** functions provide the vocabulary for the eval contract in [Chapter 7](07-every-bet-needs-an-eval.md); the full engineering of the pipeline lives in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md).
- **NIST.** *AI RMF Generative AI Profile.* NIST AI 600-1, July 2024. Available via the same NIST AI RMF page. The GenAI-specific profile names risks (confabulation, data integrity, information security, provenance) the eval contract and the industry-watch brief are designed to address at roadmap scope.<!-- needs-research: confirm the exact publication date and document ID on the NIST site -->
- **European Union.** *Regulation (EU) 2024/1689 (AI Act).* Available via [eur-lex.europa.eu](https://eur-lex.europa.eu). The regulatory signal to track in [Chapter 6](06-industry-watch-as-a-strategy-input.md); product-scope compliance detail lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).<!-- needs-research: confirm the official Official Journal of the European Union URL and publication date for the AI Act -->

### PM craft on roadmap-level trade-offs

- **Marty Cagan.** *Inspired: How to Create Tech Products Customers Love.* 2nd edition, Wiley, 2017. The reference text for the product-discovery vs. product-delivery distinction. The AI-first lens in [Chapter 2](02-ai-first-vs-ai-theatre.md) is a product-discovery move applied specifically to AI features.
- **Marty Cagan, Chris Jones, Lea Hickman, Martina Lauchengco.** *Empowered: Ordinary People, Extraordinary Products.* Wiley, 2020. Treatment of what a product leader actually owns — useful for calibrating "what stays with me at this level" against the scope defer-ups in [Chapter 1](01-why-strategy-sits-above-the-week.md).

## Supporting references (reach for when relevant)

### Evidence on AI-augmented work (chapter 1, chapter 4 priors)

- **Fabrizio Dell'Acqua, Edward McFowland III, Ethan Mogelof, Hila Lifshitz-Assaf, Katherine Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani.** *Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality.* Harvard Business School Working Paper 24-013, 2023. Available via [hbs.edu](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700). The "jagged frontier" metaphor supports the AI-first-vs-theatre lens in chapter 2 — capability is uneven across tasks, and roadmaps that assume uniform capability drift.<!-- needs-research: confirm working-paper number and canonical URL -->

### Workflow mapping and discovery (chapter 3 priors)

- **Teresa Torres.** *Continuous Discovery Habits: Discover Products That Create Customer Value and Business Value.* Product Talk LLC, 2021. The opportunity-solution tree and the discovery-habits framing help ground the step-level mapping exercise before applying the continuum. The step moves in [Chapter 3](03-the-copilot-to-agent-continuum.md) are solutions on top of opportunities Torres' tree would surface.<!-- needs-research: confirm edition/publisher details -->
- **Jeff Patton with Peter Economy.** *User Story Mapping: Discover the Whole Story, Build the Right Product.* O'Reilly, 2014. The user-story mapping technique is a close relative of the step-level decomposition in Chapter 3; mapping the backbone of a workflow first is a common move both share.<!-- needs-research: confirm the O'Reilly first-edition citation -->

### Build-vs-buy and platform strategy (chapter 5 priors)

- **Clayton M. Christensen.** *The Innovator's Dilemma.* Harvard Business Review Press, 1997. The frame for differentiating sustaining from disruptive capability investments; relevant to axis 3 (differentiation) in the build-vs-buy rubric.<!-- needs-research: confirm edition and canonical citation -->
- **Michael Cusumano, Annabelle Gawer, David B. Yoffie.** *The Business of Platforms: Strategy in the Age of Digital Competition, Innovation, and Power.* HarperBusiness, 2019. Platform-dependency framing — useful for thinking about the lock-in column of each build-vs-buy bucket.<!-- needs-research: confirm edition and canonical citation -->

### Evals and verification (chapter 7 priors; depth lives in mod-002)

- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo.** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* UIST 2024. On why "checking fluent output" is harder than it looks; relevant to the vibes-based success-criteria mistake in Chapter 7.<!-- needs-research: confirm venue, year, and canonical citation -->
- **Microsoft Research / GitHub.** Studies on Copilot's effects on developer productivity, 2022-2024. Empirical backdrop on the productivity gain *and* the quality-check cost that shows up when evaluation is honestly counted. Read as data points on roadmap sequencing, not as recommendations.<!-- needs-research: identify the specific primary studies (not vendor blog posts) worth citing here -->

### Practitioner commentary and market-watch (chapter 6 adjunct)

- **Lenny Rachitsky.** *Lenny's Newsletter.* [lennysnewsletter.com](https://www.lennysnewsletter.com). General PM craft and AI-product deep-dives. Treat as practitioner tactics and market-watch — not primary source for capability claims, which should come from model cards and pricing pages.
- **Ethan Mollick.** *One Useful Thing* (Substack) and *Co-Intelligence: Living and Working with AI*, Portfolio, 2024. A thoughtful read on AI-at-work patterns; useful for the chapter-2 lens though not a primary technical source.<!-- needs-research: confirm 2024 publication details for Co-Intelligence -->

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the weekly delegation reflex the roadmap governs.
- **[Module 02: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the eval contract named here becomes the eval pipeline there.
- **[Module 03: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the briefing craft for features the roadmap names.
- **[Module 04: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md)** — fluency for testing bets before committing them to the roadmap.
- **[Module 06: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — where tier-3 bets named here become design artefacts.
- **[Module 07: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md)** — the technical reading required for the industry-watch loop in Chapter 6.
- **[Module 08: AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md)** — the discovery practice that feeds candidate bets into the roadmap.
- **[Module 09: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — product-scope regulatory, fairness, and disclosure framing adjacent to the governance axis in Chapter 5 and the regulatory category in Chapter 6.
- **[Module 10: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — the delivery partnership for the bets this module sequences.
- **[Module 11: AI PM Career Ladder and Positioning](../mod-011-ai-pm-career-ladder-and-positioning/README.md)** — career-level positioning of the strategy craft this module teaches.

## How to read this list

- **Primary references** are what you should read if you read nothing else: a capability baseline from the frontier providers, the NIST risk-management vocabulary for the eval contract, the EU AI Act as the regulatory signal to track, and Cagan's *Inspired*/*Empowered* for the PM-craft grounding.
- **Supporting references** are what to reach for when a specific chapter sends you — workflow-mapping priors for chapter 3, platform-strategy framing for chapter 5, eval priors for chapter 7, and market-watch adjuncts for chapter 6.
- **Internal cross-references** are the track-level map — they tell you where each thread this module explicitly scopes out picks back up.

If a reference is useful to you that is not in this list, the paired *-solutions* repo has space to track what the community found; this file stays focused on sources durable enough to recommend to a new reader.
