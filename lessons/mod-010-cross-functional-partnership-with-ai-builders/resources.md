# Resources for Module 10: Cross-Functional Partnership with AI Builders

Curated external references for the topics in this module. Generic PM cross-functional craft is prerequisite — if any of the Cagan or Rachitsky material in Section 1 is new, read it first; the chapters assume it. Reach for the rest as a specific chapter sends you.

## Primary references (read these)

### Generic PM cross-functional craft (prerequisite — the module takes this as given)

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The canonical reference for PM craft at the IC-plus level this module writes against. The discovery-vs-delivery distinction and the "product manager as owner, not conduit" framing are the bones under every chapter.
- **Marty Cagan, Chris Jones, Lea Hickman, Martina Lauchengco. *Empowered: Ordinary People, Extraordinary Products.*** Wiley, 2020. The book-length argument for product leaders carrying outcome accountability — directly load-bearing for [Chapter 7](07-the-forward-deployed-pm-shape.md)'s forward-deployed shape.
- **Lenny Rachitsky. *Lenny's Newsletter.*** [lennysnewsletter.com](https://www.lennysnewsletter.com). The living practitioner version of the Cagan references. Treat as PM-craft baseline; the AI-PM positioning thread picks up in [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md).

### Model capabilities and limitations (vocabulary the two-way translation assumes)

- **Anthropic. *Introduction to Claude.*** Anthropic documentation, [docs.anthropic.com](https://docs.anthropic.com). The capabilities/limitations sections, not the prompt-engineering tips — this module is about *working with* builders, not about prompt authoring.<!-- needs-research: confirm the canonical introduction URL -->
- **Anthropic. Model cards for the current Claude family.** Published alongside each release on [anthropic.com](https://www.anthropic.com). Model cards are the primary source on what a specific model version will and will not do well — the input to the model-identity statement in [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md) and the sensitivity read in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md).<!-- needs-research: confirm the canonical model-card index URL -->

### Model Context Protocol (the emerging context-flow standard the "context given to agents" norm points at)

- **Anthropic. *Introducing the Model Context Protocol (MCP).*** November 25, 2024. [anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol). The specification that sets the shape of how context is supplied to AI agents. Deep MCP implementation defers to [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning); product-level literacy is enough for the role-map conversations in [Chapter 2](02-the-ai-builder-role-map.md).<!-- needs-research: confirm canonical URL for the announcement/spec -->
- **MCP specification.** [modelcontextprotocol.io](https://modelcontextprotocol.io). The spec site. Skim; reach for when a builder references MCP in a design review.<!-- needs-research: confirm canonical URL and the current version to cite -->

### The jagged-frontier evidence (behind the two-way translation and the autonomy-tier tuning)

- **Fabrizio Dell'Acqua, Edward McFowland III, Ethan Mogelof, Hila Lifshitz-Assaf, Katherine Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani. *Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality.*** Harvard Business School Working Paper 24-013, 2023. The empirical case for why task-by-task triage beats blanket policy — the same argument that drove [mod-001](../mod-001-the-delegation-decision/README.md) is live here at the pod level.<!-- needs-research: confirm working-paper number and canonical URL -->

### Responsible AI (the governance-handoff vocabulary)

- **NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).*** NIST AI 100-1, January 2023. [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). Core framework the governance handoff in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md#to-ai-governance) references at the vocabulary level. Deep coverage lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).
- **NIST. *AI RMF Generative AI Profile.*** NIST AI 600-1, July 2024. Via the same NIST AI RMF page. GenAI-specific risks (confabulation, data integrity, information security) the eval and disclosure norms in Chapters [3](03-two-way-translation-between-business-asks-and-technical-specs.md), [6](06-engineer-agent-collaboration-norms.md), and [8](08-the-90-day-model-upgrade-cross-org-walk.md) point at.<!-- needs-research: confirm the exact publication date and document ID -->

## Supporting references (reach for when relevant)

### Agent runtime shape at product level (the deterministic-vs-agentic conversation)

- **Databricks. *Mosaic AI Agent Framework.*** [docs.databricks.com](https://docs.databricks.com). Product documentation on multi-step orchestration, model gateways, and governed tool invocation — the vocabulary the applied / agentic AI engineer uses in design review. The depth is engineering-side; a PM reads to know the shape.<!-- needs-research: confirm the canonical URL for the current Mosaic AI Agent Framework docs -->
- **Vercel AI SDK.** [sdk.vercel.ai](https://sdk.vercel.ai). Another agent-runtime vocabulary common in product-layer code. Useful when a pod builds on Vercel's stack.<!-- needs-research: confirm canonical URL and that this is still a current reference the industry cites -->

### Eval literacy (the paired-eval norm, the slice-regression constraint, the LLM-as-judge habits)

- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo. *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.*** UIST 2024. Treatment of why "checking fluent output" is harder than it looks — relevant to the evidence-of-correctness slot in [Chapter 6](06-engineer-agent-collaboration-norms.md). Deeper material in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md).<!-- needs-research: confirm venue, year, and canonical citation -->

### Forward-deployed engineering and PM shape

- **Palantir Technologies. *Forward-deployed engineering.*** [palantir.com/careers](https://www.palantir.com/careers) and Palantir engineering blog posts. The job description is not a citation, but the shape of the role — engineer embedded with a named customer deployment — is where the modern "forward-deployed PM" lineage comes from.<!-- needs-research: confirm a stable primary source on the forward-deployed role shape (Palantir blog, Alex Karp writing, or similar) -->
- **Anthropic and OpenAI job postings for forward-deployed product and engineering roles.** 2024–2026. The current frontier-lab articulation of the FDE PM shape; worth reading the responsibility sections of a current posting from either firm for the live version. (Postings rotate; search current openings rather than citing a snapshot.)

### Engineer-agent collaboration (the state of coding agents the norms doc writes against)

- **Anthropic. *Claude Code.*** [docs.claude.com/en/docs/claude-code](https://docs.claude.com/en/docs/claude-code). Product documentation. Useful for understanding the agent context your engineers are actually feeding and what "context" looks like in practice when writing the context norm in [Chapter 6](06-engineer-agent-collaboration-norms.md).<!-- needs-research: confirm canonical URL -->
- **Cursor documentation.** [docs.cursor.com](https://docs.cursor.com). Same purpose, different agent surface. Pick the agent surface your pod actually uses when running [Exercise 03](exercises/exercise-03-author-engineer-agent-collaboration-norms-for-your-pod.md).<!-- needs-research: confirm canonical URL -->

### Cross-functional partnership at AI builder shops

- **Databricks engineering blog.** [databricks.com/blog/category/engineering](https://www.databricks.com/blog/category/engineering). Multi-step orchestration and model-gateway posts are useful product-level reads. Treat as practitioner reading, not architecture canon.<!-- needs-research: confirm canonical URL -->

## Internal cross-references

- **[Module 00: Your Relationship to the Model](../00-your-relationship-to-the-model/README.md)** — the six-org model-upgrade scenario [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md) runs; the nearest-counterpart map the role-map chapter aligns against.
- **[mod-001: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the personal delegation habit the engineer-agent norms in [Chapter 6](06-engineer-agent-collaboration-norms.md) scale up to pod level.
- **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the eval discipline the paired-eval norm, the sprint standup's "where did the eval move" question, and the governance handoff all rest on.
- **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the five-slot brief that sits inside the ten-slot AI-feature spec in [Chapter 3](03-two-way-translation-between-business-asks-and-technical-specs.md).
- **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — the autonomy-tier framework [Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md) defends in-flight.
- **[mod-008: AI-Assisted Discovery and Research Synthesis](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md)** — the research-partnership slot in the role map in [Chapter 2](02-the-ai-builder-role-map.md).
- **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — the governance-handoff vocabulary and the AI-disclosure framework the norms doc's disclosure slot points at.
- **[mod-011: AI Product Manager Career Ladder and Positioning](../mod-011-ai-pm-career-ladder-and-positioning/README.md)** — where the step up from this role (the programme-shape multi-team version of what this module teaches) lives.

### Peer tracks across the sibling curricula

- **[`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning)** (L40) — the step up for multi-pod coordination and people-manager scope.
- **[`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)** (peer L30, AI Engineering) — the builders you partner with; read if you want the depth behind the role-map chapter.
- **[`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)** (peer L30, AI Engineering) — the eval-side builder; the counterpart for the paired-eval norm.
- **[`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning)** (peer L30) — deep prompt authoring; the specialisation adjacent to the "context given to agents" norm.

## How to read this list

- **Primary references** are the sections to read first. Generic PM craft (Section 1) is mandatory; the rest are the vocabulary the chapters already use.
- **Supporting references** are good to reach for when a specific chapter sends you, when a builder in your pod uses a term you want to sharpen on, or when the roles in your pod surface a reference you want to go deeper on.
- **Internal cross-references** are the track-level map — they tell you which module picks up each thread this module explicitly scopes out.

If a reference is useful to you that is not here, the paired *-solutions* repo tracks community additions; this file stays focused on sources durable enough to recommend to a new reader.
