# Resources for Module 03: PRDs and Briefs as Agent Context

Curated external references for the eight chapters and the four exercises. The three primary references are the ones to read if you read nothing else: the MCP specification (for Chapter 8's context interface), a durable PRD reference for the shape of a product brief as humans have written it, and one agent-design reference that makes the "give the agent a decision boundary and a tool list" mental model concrete.

## Primary references (read these)

### The context interface — MCP

- **Anthropic / the MCP community. *Model Context Protocol — Specification and Documentation.*** Primary site: [modelcontextprotocol.io](https://modelcontextprotocol.io). The authoritative reference for the standard surfaced in [Chapter 8](08-mcp-and-the-context-interface.md). Read the **Introduction** and **Core Concepts** (tools, resources, prompts, servers, clients) pages at a minimum. Skim the transport and authentication sections to get a sense of the engineering surface that the brief sits above.<!-- needs-research: confirm the canonical URLs for Introduction and Core Concepts; the site structure has changed during the protocol's first year -->
- **Anthropic. *Introducing the Model Context Protocol.*** Announcement post, November 25, 2024. Available at [anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol). The original motivation and framing. Short, still the clearest one-page explainer of *why* MCP exists and what problem it addresses.<!-- needs-research: confirm the canonical URL and date against anthropic.com's current site structure -->

### Agent design — the decision-boundary / tool-access framing

- **Anthropic. *Building Effective Agents.*** Engineering blog post, Anthropic, December 2024. Available via [anthropic.com/research](https://www.anthropic.com/research). Treat as the complement to [Chapter 2](02-the-five-slots-of-an-agent-ready-brief.md)'s five slots. The post names the core trade-offs between prompt-engineered workflows and autonomous agents; the five-slot brief is the artefact that makes those trade-offs explicit.<!-- needs-research: confirm the canonical URL and the exact publication date -->
- **Anthropic. *Claude Documentation — Tool Use and Agents.*** [docs.anthropic.com](https://docs.anthropic.com). The engineering reference for how tool access actually binds at runtime. Useful background for slot 3 ([Chapter 2](02-the-five-slots-of-an-agent-ready-brief.md#slot-3--tool-access)); the deep implementation is [`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md).<!-- needs-research: confirm the canonical URL for the tool-use documentation page -->

### PRD and brief craft (human-executor baseline)

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The reference text for product-discovery vs. product-delivery. The five-slot brief is the artefact of the delivery side; [Chapter 1](01-why-briefs-change-when-the-executor-is-a-model.md)'s "silent context" discussion is implicitly in dialogue with Cagan's treatment of what a PM carries from discovery into delivery.
- **Lenny Rachitsky. *Lenny's Newsletter: How to write a PRD.*** [lennysnewsletter.com](https://www.lennysnewsletter.com). Several widely-read posts on PRD structure as the PM community has calibrated it for human engineers. Treat as the baseline this module is diverging from — useful calibration for what the briefing craft is *replacing* when the executor shifts from human to agent.<!-- needs-research: identify specific Lenny posts on PRDs worth citing by title and date -->

## Supporting references (reach for when relevant)

### On acceptance criteria and specification rigor

- **Mike Cohn. *User Stories Applied: For Agile Software Development.*** Addison-Wesley, 2004. The reference for acceptance criteria in the human-engineer era — the "given / when / then" pattern and the discipline of writing criteria the team agrees on. [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md)'s four moves are the AI-era extension; Cohn is the baseline.
- **Behavior-Driven Development community. *Given-When-Then and Executable Specifications.*** General reading on BDD practice (Dan North's original articles are the primary source; several books extend them). Useful conceptual bridge: a BDD scenario is a worked example in the sense of [Chapter 5 — Move 2](05-acceptance-criteria-that-survive-a-models-interpretation.md#move-2--worked-examples).<!-- needs-research: identify the canonical Dan North article URL on BDD origins -->

### On AI-assisted knowledge work and the briefing shift

- **Fabrizio Dell'Acqua, Edward McFowland III, Ethan Mogelof, Hila Lifshitz-Assaf, Katherine Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani. *Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality.*** Harvard Business School Working Paper 24-013, 2023. Available via [hbs.edu](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700). The empirical case for why task-boundary definition (the briefing move) is the lever — the paper finds large gains when tasks sit inside the frontier and quality losses when they sit just outside. The briefing craft is the way a PM keeps the task inside the frontier.<!-- needs-research: confirm working-paper number and canonical URL -->
- **Shreya Shankar, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, Ian Arawjo. *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.*** UIST 2024. Relevant to [Chapter 5](05-acceptance-criteria-that-survive-a-models-interpretation.md) — the academic treatment of why "checking fluent output" is harder than it looks, and why the four moves exist.<!-- needs-research: confirm venue, year, and canonical citation -->

### On prompt-as-specification

- **Anthropic. *Prompt Engineering Overview.*** [docs.anthropic.com](https://docs.anthropic.com). The practice-level reference for the delivery-vehicle layer under the brief ([Chapter 1](01-why-briefs-change-when-the-executor-is-a-model.md) is explicit that this module is *not* about prompt engineering; the prompt is downstream of the brief). Useful when the brief's runtime surface is a prompt and the PM needs to understand the vehicle.<!-- needs-research: confirm the canonical URL for the prompt engineering overview -->
- **OpenAI. *GPT best practices / Prompt engineering guide.*** [platform.openai.com/docs](https://platform.openai.com/docs). Alternative-vendor reference for the same material. Useful cross-check; the craft patterns are more similar than different across vendors.<!-- needs-research: confirm the canonical URL for OpenAI's prompt engineering docs -->

### On tribal-knowledge extraction

- **Alistair Cockburn. *Agile Software Development: The Cooperative Game.*** Addison-Wesley, 2006. The classic treatment of "the information game" — how tacit knowledge moves (or doesn't) between people on a team. [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md)'s extraction move is the AI-era application of a very old problem; Cockburn is the depth reference.
- **Kathy Sierra. *Badass: Making Users Awesome.*** O'Reilly, 2015. Useful for the taste-and-naming side of tribal knowledge — Sierra's treatment of what good product intuition looks like from the inside is directly relevant to the "Type C" knowledge of [Chapter 6](06-capturing-tribal-knowledge-as-structured-context.md#three-kinds-of-tribal-knowledge).

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the upstream module. The brief is the artefact of "the answer was delegate"; mod-001 is where that call is made.
- **[Module 02: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the scaled version of [Exercise 03](exercises/exercise-03-author-acceptance-criteria-with-worked-examples.md)'s single-PM reviewer-agreement check. The acceptance-criteria craft from this module is the atomic unit; mod-002 builds the eval pipeline on top.
- **[Module 04: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md)** — the prototype side of the [Chapter 4](04-brief-prototype-brief-the-new-loop.md) loop. The brief exercises the prototype; the prototype exercises the brief; mod-004 is the fluency for the second direction.
- **[Module 06: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — where slots 2 (decision boundaries) and 5 (escalation path) are treated at the agent-runtime level.
- **[Module 07: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md)** — the inner-loop prompting and model-behaviour fluency the brief rides on top of.
- **[Module 09: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — the product-level framing of risks ([Chapter 8](08-mcp-and-the-context-interface.md)'s note on prompt-injection and tool-abuse risk management points here).
- **[applied-ai-engineer track](../../../applied-ai-engineer-learning/README.md)** — the engineering hand-off for MCP server implementation, tool schema authoring, retrieval plumbing, and the runtime enforcement of the brief's deny-lists.

## How to read this list

- **Primary references** are the small set to read before the first exercise: the MCP spec, Anthropic's agents post, and one durable PRD reference.
- **Supporting references** are the depth material — reach for them when a specific chapter sends you.
- **Internal cross-references** are the track map — they tell you where each thread this module explicitly scopes out picks back up.

The paired *-solutions* repo has space to track community-contributed reading. This file stays focused on sources durable enough to recommend to a new reader a year from now.
