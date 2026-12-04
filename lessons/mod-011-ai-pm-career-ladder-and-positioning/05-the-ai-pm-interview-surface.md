# The AI-PM Interview Surface

> **Chapter 5 of 9 · Module 11: AI PM Career Ladder and Positioning**

Across the 20 extracted postings in [JOB_REQUIREMENTS.md](../../JOB_REQUIREMENTS.md), four specific hire-bar checks appear repeatedly — not as alternates, but as a composite the loop increasingly expects a candidate to clear. This chapter names them, maps each to the modules that build the craft, and tells you what preparation actually looks like for each.

The chapter is not a general interview-prep guide — those exist and decay on a calendar. It is an audit against the craft bars the current cohort is testing, so you can tell which ones you have evidence for and which ones you do not.

## The four hire-bar checks

| # | Check | What the loop tests | Owning module |
|---|---|---|---|
| 1 | **Daily tool fluency** | Can you drive Cursor / Claude Code / v0 / Figma Make / Replit Agent as a working tool, not as a demo? | [mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md) |
| 2 | **Prototype demo** | Can you take a vague product ask to a clickable prototype in hours, in the room or on a take-home? | [mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md) |
| 3 | **PRD-for-agent exercise** | Can you write a PRD that reads as agent context, not only as human spec — all the slots an agent needs to execute on it filled? | [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md), [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) |
| 4 | **Eval design for an ambiguous AI feature** | Given a feature spec where quality is not binary, can you write the eval set that decides what "done" means? | [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) |

Classical PM-craft checks — product sense, prioritisation, stakeholder handling, metrics instinct, roadmapping, user empathy — still appear across every loop; they are the generalist invariant from [Chapter 4](04-seniority-calibration-from-the-current-market.md) and are prerequisites, not what this chapter is about.

## Check 1 — Daily tool fluency

**What it looks like in the loop.** A working-session or take-home where you are given a tool suite and a tasklet, and the interviewer watches you work. Common framings: "spend 20 minutes with Cursor on this prompt," "take this Figma Make URL and extend the flow," "ship a Replit Agent that does X by end of session."

**Why it is on the surface.** The hiring side has learned, painfully, that "comfortable with AI tools" from a résumé rarely translates into a PM who can actually drive the toolchain. The working-session is a cheap filter. [R1 in JOB_REQUIREMENTS.md](../../JOB_REQUIREMENTS.md) (14/20 postings) is the posting-side evidence.

**What a strong answer looks like.** Not virtuosic tool-use; **habitual tool-use**. Shortcuts internalised. Error recovery fast. Model prompting closer to the pattern language from [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) than to the generic "write a React component" style. A visible preference for "small change, run, verify" loops over "big prompt, read output."

**How to prepare.** Not by taking a course. By **using the tools for real work this month and next month**: route three PM artefacts a week through them until the shortcuts are muscle memory. If you can only drive one tool well, pick up a second before the interview — the loop will hand you a tool you have never seen and watch your learning curve.

**Trap specific to this check.** Over-preparing in a sandbox. The interviewer wants to see your real working style, not a rehearsed demo. A candidate who clearly uses a tool daily but stumbles on an unfamiliar flow is read more favourably than a candidate who smoothly executes a pre-rehearsed path.

## Check 2 — Prototype demo

**What it looks like in the loop.** Either a take-home (24-72 hours) with "turn this product brief into a clickable prototype" or an in-loop working session (60-90 minutes) where you build a prototype from a spec that the interviewer hands you cold. GreenSky, Faros AI, Human Interest, and Sekai explicitly name tools by brand in the postings cohort — the expectation is live tool-use, not Figma frames.

**Why it is on the surface.** [R3](../../JOB_REQUIREMENTS.md) (13/20 postings) spells it out: the hiring bar is "turn an ambiguous idea into a working artefact in hours." This is what the PM role is adding that didn't exist pre-AI — and it is the most direct demonstration of whether a candidate actually has the craft.

**What a strong answer looks like.** The prototype works. The flows that matter are hit. The scope is defended (which flows are in, which are deliberately out, and why). The version-after is specified (what you would do with another day). The brief is handled as a PM artefact — you asked clarifying questions, you named the user, you made a trade-off call about feature scope visibly.

**How to prepare.** Build and ship three to five realistic prototypes between now and the loop. Pick product briefs from real adjacent contexts (a tool you wish existed, a workflow in your firm, a side project), not the generic "to-do app." Publish at least two with a short writeup — the GitHub repo, the Loom walkthrough, and the one-page retrospective are the visible-evidence surface for [Chapter 6](06-credentials-useful-vs-theatrical.md) and feed the interview preparation.

**Trap specific to this check.** Shiny prototype, hollow brief. A beautiful clickable flow with no clear user, no scope boundary, and no next-steps call is a demo, not a PM artefact. The interviewers who actually run these sessions are watching for the PM craft visible *through* the tool-use, not the tool-use itself.

## Check 3 — PRD-for-agent exercise

**What it looks like in the loop.** You are given a feature brief or a one-line ask and asked to produce a PRD or a technical spec. The loop then evaluates two things: (a) is the PRD usable as a brief for a human engineer? (b) is it usable as context for an agent that might execute parts of the work autonomously? The evaluation is increasingly explicit: Wonderschool ([post-11](../../JOB_REQUIREMENTS.md)), Mitratech ([post-12](../../JOB_REQUIREMENTS.md)), Articul8 ([post-18](../../JOB_REQUIREMENTS.md)) all describe this shape in their postings' duty surfaces.

**Why it is on the surface.** [R5](../../JOB_REQUIREMENTS.md) (11/20 postings). The modern PRD has two readers (human engineer and agent); the five slots from [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) — intent, boundaries, tools, acceptance, escalation — are the shape the loop is checking.

**What a strong answer looks like.** The five slots are visibly filled. Non-goals are explicit (not left to inference). Tool access is scoped. Acceptance criteria are concrete and verifiable, not aspirational. The escalation path — "when the agent should stop and ask" — is written down. The PRD passes two tests: an engineer can read it and start, and an agent (if commissioned) can execute boundaries from it without asking for clarification on every tool call.

**How to prepare.** Write three PRDs in the mod-003 shape before the loop. One for a deterministic workflow, one for a partially agentic workflow, one for a fully agentic workflow with human review surfaces. Have an engineer friend or a model agent actually try to execute from the PRD and tell you where they got lost; rewrite those sections.

**Trap specific to this check.** Writing the PRD as if "agent-readiness" is a new section bolted on at the end. The PRD-for-agent craft is a reshape of the whole document, not an appendix. See [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) for the full treatment.

## Check 4 — Eval design for an ambiguous AI feature

**What it looks like in the loop.** You are given a feature spec where quality is not binary — "write a helpful summary," "classify the ticket," "respond to the customer" — and asked to design the eval set that gates the feature's release. The exercise often runs 45-60 minutes; strong candidates whiteboard the three slices (held-out typical, adversarial, long-tail), the pass rules per slice, the zero-tolerance list, and the LLM-as-judge rubric with its known failure modes.

**Why it is on the surface.** [R2](../../JOB_REQUIREMENTS.md) (13/20 postings). The eval-before-spec ordering from [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) is becoming the hire bar at Senior-and-above; a PM who cannot propose a usable eval surface for a feature is a PM who will ship un-defensible features.

**What a strong answer looks like.** The three slices are named and distinguished. The pass rules are slice-specific (not one threshold for everything). The zero-tolerance list is non-empty and specific. LLM-as-judge is proposed, but with the failure modes called out (self-preference, length bias, position bias, rubric drift, rubric sycophancy, scale compression — see [mod-002 Chapter 3](../mod-002-team-scale-evaluation-of-ai-features/03-commissioning-llm-as-judge.md)) and a human-review schedule proposed. A strong candidate also names what would *not* ship on evals alone — latency, cost, UX — and where in the organisation those gates live.

**How to prepare.** The exercise in [mod-002 Exercise 01](../mod-002-team-scale-evaluation-of-ai-features/exercises/exercise-01-write-the-eval-before-the-spec-for-one-feature.md) is literally this interview exercise, with the solution hidden. Run it three or four times on different feature types — a summarisation feature, a classification feature, an open-ended generation feature, a decision-routing feature. The spread matters.

**Trap specific to this check.** "A good answer for any AI feature" — treating eval design as a template. The exercise is specifically watching for whether you tailor the eval surface to the feature's shape; a canned three-slice answer reads as rote.

## The whole-loop composite

A current AI-PM loop at a serious hiring surface is often shaped like this:

1. **Recruiter screen** (30 min) — tenure, reason for move, salary, role fit.
2. **Hiring manager** (45 min) — product-sense + leadership behavioural, with 5-10 minutes specifically on AI-product work shipped.
3. **Technical fluency screen** (45-60 min) — tool fluency + light technical conversation.
4. **PRD-for-agent exercise** (take-home or 60-90 min in-loop).
5. **Prototype session** (60-90 min in-loop, or 24-72 hour take-home).
6. **Eval design exercise** (45-60 min in-loop).
7. **Cross-functional / partner panel** (45 min) — engineering, design, AI-builder-role partner from [mod-010](../mod-010-cross-functional-partnership-with-ai-builders/README.md).
8. **Leadership closer** (30-45 min) — judgment-call conversation.

Not every loop runs all eight. The specific shape varies; the four hire-bar checks almost always appear in some form, concentrated in rows 3-6.

## How to audit yourself

A short diagnostic — this is the core of exercise-01 at module end; you can also run it here as a self-check:

For each of the four checks, score yourself 1-5:

- **1** — I have never done this in a work context; I would struggle in a 60-minute loop.
- **2** — I have done it once or twice; I would need to bluff parts.
- **3** — I do it sometimes; I would clear the bar at a non-AI firm but might stumble at an AI-provider loop.
- **4** — I do it regularly; I would clear the bar at most loops.
- **5** — I could teach this to another PM; I would be the strongest signal in the loop on this axis.

Your two lowest scores are your next 90 days of deliberate practice ([Chapter 7](07-a-12-month-deliberate-practice-plan.md)). Your highest score is your interview anchor — the story you lead with, the evidence you volunteer unprompted, the one part of the loop you drive rather than survive.

## Summary

- Four hire-bar checks appear across the postings cohort: daily tool fluency, prototype demo, PRD-for-agent exercise, eval design for an ambiguous AI feature.
- Each one is owned by a specific module earlier in the track. The craft is the preparation; sandbox rehearsal is not.
- The loop composite is 6-8 rounds; the four checks concentrate in rounds 3-6.
- Score yourself on all four. The two lowest are the next 90-day deliberate-practice targets; the highest is the interview anchor.

Next: [Chapter 6 — Credentials — Useful vs. Theatrical](06-credentials-useful-vs-theatrical.md).
