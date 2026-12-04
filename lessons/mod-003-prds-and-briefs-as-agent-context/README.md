# Module 03: PRDs and Briefs as Agent Context

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 01](../mod-001-the-delegation-decision/README.md), [Module 02](../mod-002-team-scale-evaluation-of-ai-features/README.md)

[Mod-001](../mod-001-the-delegation-decision/README.md) taught you to decide *which* work the model does. This module teaches you to write the brief that lands when the answer is "the model." The craft is not the same as writing a PRD for a human engineer — a model will not stop to ask you a clarifying question, will not borrow context from a hallway chat, will cheerfully invent a plausible answer where a human would push back. The brief has to carry the context that a human colleague would have supplied.

The goal of this module is a working briefing craft: five first-class slots the brief must fill, a fast translation move from an ambiguous ask to scoped work, acceptance criteria that survive the model's interpretation, the iteration pattern that beats "spec-then-build," and a light touch on the Model Context Protocol surface as the standard for how briefs actually reach tool-using agents.

**Estimated effort:** 14 hours

## Learning objectives

By the end of this module you will be able to:

1. Write a PRD or feature brief that an AI agent (or an AI-augmented engineer) can execute from directly — structured around the five slots of **user intent, decision boundaries, tool access, acceptance criteria, escalation path**.
2. Translate an ambiguous ask ("make onboarding smarter") into scoped work the model can act on, in the minutes-not-days range the hire bar now expects.
3. Author acceptance criteria that constrain the model's interpretation: unambiguous input/output shapes, worked examples, edge-case listings, and explicit **do-not-do** lists.
4. Operate the **brief → prototype → refine the brief** loop deliberately, as the replacement for the "spec then build" pattern that assumed the author could predict the executor's questions.
5. Capture the tribal knowledge that lives in senior colleagues' heads (naming conventions, "we tried that in 2022," escalation paths) as structured brief context, not Slack folklore.
6. Operate the brief as a **living document**: version it when the prototype teaches you something; don't fork a new one.
7. Place the Model Context Protocol (MCP) correctly in your mental model — the standard that controls how context flows to tool-using agents — and know the hand-off to [applied-ai-engineer](../../../applied-ai-engineer-learning/README.md) for the implementation layer.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Why Briefs Change When the Executor Is a Model](01-why-briefs-change-when-the-executor-is-a-model.md) | What a human teammate silently supplied that a model will not; why the briefing craft is the next PM muscle after triage. |
| 2 | [The Five Slots of an Agent-Ready Brief](02-the-five-slots-of-an-agent-ready-brief.md) | User intent, decision boundaries, tool access, acceptance criteria, escalation path — the minimum structure the brief must fill. |
| 3 | [Translating Ambiguous Asks Into Scoped Work, Fast](03-translating-ambiguous-asks-into-scoped-work-fast.md) | The 20-minute move from a one-line stakeholder ask to a brief a model can start on, and the three traps that slow it down. |
| 4 | [Brief → Prototype → Brief: The New Loop](04-brief-prototype-brief-the-new-loop.md) | Why "spec then build" assumed a human executor, and how to operate the brief as the artefact the prototype updates. |
| 5 | [Acceptance Criteria That Survive a Model's Interpretation](05-acceptance-criteria-that-survive-a-models-interpretation.md) | Input/output shape, worked examples, edge-case listings, and the **do-not-do** list — the four moves that keep a model's output inside your bounds. |
| 6 | [Capturing Tribal Knowledge as Structured Context](06-capturing-tribal-knowledge-as-structured-context.md) | Turning "we tried that in 2022" and "the data team hates joins on user_id" from Slack folklore into brief slots a model can use. |
| 7 | [The Brief as a Living Document](07-the-brief-as-a-living-document.md) | Versioning, not forking; the change-log habit; the question the prototype answered that the brief should now reflect. |
| 8 | [MCP and the Context Interface](08-mcp-and-the-context-interface.md) | The Model Context Protocol surface — what it is, why a PM should know its shape, and the hand-off to `applied-ai-engineer`. |

## Exercises

- **[Exercise 01: Rewrite a Legacy PRD for an Agent Executor](exercises/exercise-01-rewrite-a-legacy-prd-for-an-agent-executor.md)** — take a real PRD written for humans and rewrite it for a model-executed workflow. *3 hours.*
- **[Exercise 02: Draft the Five-Slot Brief for One Feature](exercises/exercise-02-draft-the-five-slot-brief-for-one-feature.md)** — pick a scoped feature on your plate and write every slot from Chapter 2. *2 hours.*
- **[Exercise 03: Author Acceptance Criteria With Worked Examples](exercises/exercise-03-author-acceptance-criteria-with-worked-examples.md)** — turn three fuzzy acceptance criteria into model-proof criteria with input/output shape, examples, and do-not-do lists. *2 hours.*
- **[Exercise 04: Ship the Brief → Prototype → Brief Iteration Twice](exercises/exercise-04-ship-the-brief-prototype-brief-iteration-twice.md)** — go around the loop in Chapter 4 twice on one feature, with change-logged brief versions at each turn. *4 hours.*

## Resources

See **[resources.md](resources.md)** for primary sources — the MCP specification, PRD writing references, prototype-first PM practice, and the small body of academic work on prompt specification that is durable enough to recommend.

## Before you move on

The briefing craft is only installed after you write one from scratch, watch an agent (or an engineer) execute against it, and edit the brief with what you learned. Do at least Exercise 02 and Exercise 04 before starting [mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md); the prototyping module assumes the brief that drives the prototype already exists in a shape the model can run on.
