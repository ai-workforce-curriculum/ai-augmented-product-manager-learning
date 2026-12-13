# Resources for Module 04: Prototyping with AI as a PM

Curated external references for the eight chapters and the four exercises. The primary references are small and durable: the official docs for the tools the module names in [Chapter 2](02-the-modern-prototyping-stack.md)'s daily stack, the small body of durable PM writing that justifies the "prototype is the PRD" move, and the observability references for [Chapter 6](06-dogfood-and-log-triage.md)'s diagnostic loop.

## Primary references (read these first)

### Tool documentation — the daily stack

The honest reading for [Chapter 2](02-the-modern-prototyping-stack.md). Read the "getting started" and "concepts" sections of each; skim the rest. Vendor doc URLs drift; the anchors below are canonical as of the current content cycle.

- **Anthropic. *Claude Code — Documentation.*** Primary site: [code.claude.com/docs](https://code.claude.com/docs) (older `docs.anthropic.com` and `docs.claude.com/en/docs/claude-code` paths now redirect here). The IDE- and terminal-resident coding agent used across the repo-aware category in [Chapter 2](02-the-modern-prototyping-stack.md) and the pattern references in [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md). Start with "Quickstart" and "Common workflows."
- **Cursor. *Documentation.*** Primary site: [cursor.com/docs](https://cursor.com/docs) (redirects to [docs.grok.com/build](https://docs.grok.com/build) as of the current content cycle). The main alternative to Claude Code in the repo-aware category. The "Get started" and "Agent" sections are the relevant reading.
- **Lovable. *Documentation.*** Primary site: [docs.lovable.dev](https://docs.lovable.dev). The canonical from-brief fullstack tool for [Chapter 3](03-intent-to-prototype-loop.md)'s loop. Read "Quick start" and the "Prompting basics" guide.
- **Replit. *Replit Agent — Documentation.*** [docs.replit.com/chat/agent-modes](https://docs.replit.com/chat/agent-modes). The main alternative to Lovable in the from-brief fullstack category. Agent functionality lives under the `/chat/*` namespace (Agent Modes, Agent Skills, Prompting); the broader "Build with Agent" hub is at [docs.replit.com/learn/build-with-agent](https://docs.replit.com/learn/build-with-agent).
- **Vercel. *v0 — Documentation.*** [v0.app/docs](https://v0.app/docs) (the older `v0.dev` host now redirects to `v0.app`). The canonical single-component generator. "Getting started" and "Prompting" are enough; the deeper sections are for engineering.
- **Figma. *Figma Make.*** Help documentation at [help.figma.com/hc/en-us/categories/31304285531543-Figma-Make](https://help.figma.com/hc/en-us/categories/31304285531543-Figma-Make); product page at [figma.com/make](https://www.figma.com/make). The design-first alternative to v0 when the output needs to re-import to Figma. Note: Figma Make is a distinct product from the broader "Figma AI" umbrella of design-assist features.
- **OpenAI. *Codex.*** [openai.com/codex](https://openai.com/codex) (product page) with linked developer docs. The third option in the repo-aware coding agent category; as of the current content cycle Codex is still the product name for OpenAI's repo-aware coding agent (accessed via ChatGPT and at `chatgpt.com/codex`).

### Observability — reading agent traces

For [Chapter 6](06-dogfood-and-log-triage.md)'s log-triage loop. The six objects (request, model call, tool call, tool-call chain, final output, error) are vendor-neutral; the tooling below is the most-used surfacing.

- **LangChain. *LangSmith — Documentation.*** [docs.langchain.com/langsmith](https://docs.langchain.com/langsmith) (the former `docs.smith.langchain.com` host now redirects here). The most-used agent-trace tool as of the current cycle. Read "Tracing" and the "Investigate and monitor" section.
- **Langfuse. *Documentation.*** [langfuse.com/docs](https://langfuse.com/docs). Open-source alternative to LangSmith; same vocabulary and similar UI. Reading one of the two gives you reading fluency for both.<!-- needs-research: confirm canonical URL -->
- **Arize AI. *Phoenix — Documentation.*** [docs.arize.com/phoenix](https://docs.arize.com/phoenix). Observability framework for LLM applications. Useful cross-reference for the trace vocabulary.<!-- needs-research: confirm canonical URL and current Phoenix section organisation -->
- **Datadog. *LLM Observability.*** [docs.datadoghq.com](https://docs.datadoghq.com) — search "LLM Observability." The option your team is most likely already paying for if you have a Datadog contract.<!-- needs-research: confirm canonical URL for Datadog's LLM Observability docs -->

### PM writing on prototyping and AI-augmented product work

The small durable body of writing that justifies the "prototype is the PRD" move and the AI-augmented PM role shape.

- **Marty Cagan. *Inspired: How to Create Tech Products Customers Love.*** 2nd edition, Wiley, 2017. The reference text for product discovery vs. delivery. [Chapter 4](04-prototype-first-vs-spec-first.md)'s "prototype-first for narrow, concrete features" is the AI-era extension of Cagan's treatment of discovery-vs-delivery artefacts; Cagan is the baseline.
- **Marty Cagan. *Discovery Prototypes.*** Short article on [svpg.com](https://www.svpg.com). The pre-AI treatment of discovery prototyping is the direct ancestor of [Chapter 3](03-intent-to-prototype-loop.md)'s loop. The techniques have changed; the purpose has not.<!-- needs-research: confirm canonical URL for Cagan's "Discovery Prototypes" article; it has been referenced by multiple titles -->
- **Lenny Rachitsky. *Lenny's Newsletter.*** [lennysnewsletter.com](https://www.lennysnewsletter.com). Several widely-read posts on AI-augmented PM practice; the most useful are the ones on specific AI tools in daily PM use, published across 2024–26. Treat as working commentary rather than canonical reference.<!-- needs-research: identify specific Lenny posts on AI tools / prototyping worth citing by title and date; the body is large and quality varies -->

## Supporting references (reach for when relevant)

### On the discovery-vs-delivery question

- **Teresa Torres. *Continuous Discovery Habits.*** Product Talk, 2021. The shape of weekly discovery practice. The "opportunity solution tree" framing is upstream of [Chapter 4](04-prototype-first-vs-spec-first.md)'s decision matrix — Torres names the discovery habit; mod-004 names the prototyping move that compresses discovery-to-delivery time when the axes support it.
- **Eric Ries. *The Lean Startup.*** Crown Business, 2011. The "build-measure-learn" loop is the ancestor of [Chapter 3](03-intent-to-prototype-loop.md)'s five-step loop. The loop's shape is older than AI prototyping; AI changed the cost of the build step, not the loop's existence.

### On AI-assisted knowledge work and productivity

- **Fabrizio Dell'Acqua, Edward McFowland III, Ethan Mogelof, Hila Lifshitz-Assaf, Katherine Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani. *Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality.*** Harvard Business School Working Paper 24-013, 2023. Available via [hbs.edu](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700). The empirical case that task-boundary definition (the briefing move) is the lever. [Chapter 4](04-prototype-first-vs-spec-first.md)'s decision matrix is essentially a task-boundary definition: *is this task inside the prototype-first frontier?*<!-- needs-research: confirm working-paper number and canonical URL -->
- **Peter Cappelli, Prasanna Tambe, Valery Yakubovich. *Artificial Intelligence in Human Resources Management: Challenges and a Path Forward.*** California Management Review, 61(4), 2019. Useful background on the shift in the hiring bar for AI-augmented roles — the empirical treatment of what organisations are now selecting for.<!-- needs-research: confirm citation details; this is one of several HR-and-AI papers worth referencing -->

### On behavioural reinforcement and the slot-machine metaphor

- **B.F. Skinner. *Schedules of Reinforcement.*** 1957. The original formal treatment of variable-ratio reinforcement, referenced in [Chapter 7](07-infinite-loop-slot-machine.md). Historical, dense; read a modern summary instead unless you want the primary source.<!-- needs-research: confirm Ferster & Skinner as co-authors; "Schedules of Reinforcement" was a joint publication -->
- **Natasha Dow Schüll. *Addiction by Design: Machine Gambling in Las Vegas.*** Princeton University Press, 2012. The modern, readable treatment of how variable-ratio reinforcement engineers compulsive engagement — directly relevant to [Chapter 7](07-infinite-loop-slot-machine.md)'s diagnosis. The parallels between slot machine design and modern AI-tool interaction loops are not metaphorical; they are structural.
- **Nir Eyal. *Hooked: How to Build Habit-Forming Products.*** Portfolio, 2014. The product-side treatment of the same mechanism. Relevant both as background to [Chapter 7](07-infinite-loop-slot-machine.md) and as a caution for PMs building AI features that risk creating the same engagement trap in their users — handled at depth in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).

### On PM-authored code and the responsibility checklist

The practice in [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) is new enough that the durable literature is thin. Current reading:

- **Wisdom (formerly Convrs.ai). *AI-PM role posting.*** The source of the quoted phrase "shipping PRs when it's faster than writing them up." The posting itself is ephemeral; the phrase is now a widely-referenced hiring signal.<!-- needs-research: find a more durable citation than the role posting; blog post, conference talk, or author-attributed source if one exists -->
- **GitHub. *GitHub Flow / Pull Request Review — Documentation.*** [docs.github.com](https://docs.github.com). The baseline conventions on PR etiquette that [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) builds on. Read the "About pull requests" and "Reviewing changes in pull requests" pages for the review-etiquette baseline.<!-- needs-research: confirm canonical URLs for the specific pages referenced -->

## Internal cross-references

- **[Module 01: The Delegation Decision](../mod-001-the-delegation-decision/README.md)** — the upstream module. [Chapter 7](07-infinite-loop-slot-machine.md)'s anti-pattern is the prototyping-specific shape of mod-001's under-delegation failure mode.
- **[Module 02: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md)** — the eval-set discipline that [Chapter 4](04-prototype-first-vs-spec-first.md) names as a prerequisite for spec-first features and that [Chapter 6](06-dogfood-and-log-triage.md)'s failure taxonomy eventually feeds.
- **[Module 03: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md)** — the briefing craft that mod-004's prototypes exercise. The brief → prototype → brief loop from [mod-003 Chapter 4](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md) is the twin to this module's intent-to-prototype loop.
- **[Module 05: AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md)** — where the prototyping craft becomes a strategic discovery move, not just a delivery one.
- **[Module 06: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)** — where the agent-design side of [Chapter 6](06-dogfood-and-log-triage.md)'s diagnosis loop lives.
- **[Module 07: LLM Technical Fluency for PMs](../mod-007-llm-technical-fluency-for-pms/README.md)** — the depth source for the model-call object in [Chapter 6](06-dogfood-and-log-triage.md) and for the inner-loop prompting that sits under this module's prototyping.
- **[Module 09: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)** — the regulatory and reversibility axes from [Chapter 4](04-prototype-first-vs-spec-first.md) at depth.
- **[Module 10: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md)** — the engineering-PM relationship that [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md)'s PR practice sits inside.
- **`ai-assisted-software-engineer` track** — the IC-level AI-assisted engineering depth that [Chapter 8](08-common-mistakes-and-whats-next.md) explicitly hands off to.

## How to read this list

- **Primary references** are small and durable: tool docs for the daily stack, observability docs for one trace tool, one or two PM-writing sources. Read these before the first exercise.
- **Supporting references** are the depth material — reach for them when a specific chapter sends you.
- **Internal cross-references** are the track map — they tell you where each thread this module explicitly scopes out picks back up.

The paired *-solutions* repo has space to track community-contributed reading on prototyping craft. This file stays focused on sources durable enough to recommend to a new reader a year from now — which, given the field's pace, means vendor docs for *categories* of tool, PM writing on principles rather than tool-specific advice, and the observability and behavioural-science foundations the module's harder claims sit on.
