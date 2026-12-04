# Shadowing: What AI Cannot Accelerate

> **Chapter 7 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

Everything in the preceding chapters is about using AI to accelerate the *synthesis* of fieldwork. This chapter is about the fieldwork itself — specifically, the shift of sitting beside a real user or operator and watching them do their job.

The point of the chapter is simple: **AI does not accelerate the shift. It accelerates the write-up.** Confusing those two is the failure mode that produces the "we talked to users" claim that turns out to mean "we processed some transcripts."

## Motivation

The 2026 hiring surface for this role is explicit about this. The Wisdom quote in [CURRICULUM.md](../../CURRICULUM.md) — *"Shadow revenue specialists, billers, and dental office managers to understand workflows end-to-end"* — is naming a specific thing that doesn't delegate: *being there while the work happens*.

Why it doesn't delegate:

- **A transcript captures what was said, not what was done.** Shadowing a biller for a day surfaces the four tabs they have open at once, the muscle memory of alt-tabbing between the same two screens eighty times, the ritual of checking the printer because the last three faxes failed. None of that would appear in a recorded interview — the biller wouldn't think to mention it.
- **Context collapses in retelling.** Ask any professional "how do you do your job?" and the answer compresses the real shape beyond use. The gap between the described workflow and the observed workflow is where the product opportunities often live.
- **Latent workarounds are invisible from inside them.** The thing someone has been doing for five years isn't a workaround to them; it's the job. It only looks like a workaround when someone else watches it.

The same hiring surface explicitly rewards this kind of ground truth over AI-mediated retelling. It is the countervailing weight on the "AI-native speed" bar from [Chapter 1](01-discovery-at-ai-native-speed.md). Both are true, in different places of the loop.

## What a shadow surfaces that transcripts do not

Five things, roughly in increasing order of importance:

1. **Tool-stack surface.** The actual number of browser tabs, native apps, paper artifacts, and side-channel communications the person uses to complete one task. A recorded interview captures maybe 60% of these; a shadow captures all of them because you watch them get used.
2. **Rhythm.** Where the operator moves fast, where they slow down, where they hesitate, where they go get coffee because a system is loading. The pacing map tells you where the real cost is — which is rarely where the operator says it is when asked.
3. **The unspoken workaround.** Someone has been keeping a spreadsheet on the side because the system doesn't support the report they need. They don't think of it as a product problem because they solved it. You find it by watching the spreadsheet come out.
4. **Cross-functional seams.** When the biller emails the clinician, when the clinician calls the front desk, when the front desk writes something on a sticky note. The seams between roles are where the handoff workflows live, and they are also where you learn whether your product spans a role or dies at a boundary.
5. **What they don't ask about.** When a shadow is running, the operator rarely says "I wish this product did X" — they just work around what it doesn't do. Those silent workarounds are the thing the interview-only method misses, because people don't volunteer features they haven't imagined.

A good shadow produces two to three of these for every hour. A good interview produces maybe one, maybe none — and only on the dimensions the participant knew to talk about.

## The protocol

A working shadow is a planned activity, not a drop-in. The rough shape:

### Before

- **Consent and NDA, in writing.** The operator is agreeing to be observed working. This is non-trivial — they may be working on confidential customer data (revenue cycle, PHI, PII, financials). The consent artifact names what you'll record and what you won't ([Chapter 8](08-interview-ethics-and-consent.md) covers this in detail; shadowing is one of the cases where the ethics surface is most load-bearing).
- **Workflow scoping.** Decide what part of their day you're shadowing. "The full day" is often less useful than "one claim from intake to adjudication" — a complete arc of one representative unit of work. Ask the operator what their most representative hour looks like; shadow that.
- **Note-taking shape ready.** A short template: timestamp, action, verbatim-if-quoted, observation, open question. Carry a notebook or a laptop with a fast-entry form. **Do not** record audio without explicit written consent, and even then, only with the vendor data-handling check from Chapter 5. In regulated contexts (healthcare, financial services), the default should be *no recording at all* — rely on written observation.
- **Role clear.** You are there to watch, not to help, not to interview. The operator will ask questions; keep answers short and redirect to observation.

### During

- **The thinking-out-loud ask, once, at the start.** "Could you tell me what you're doing as you do it, when it's natural? I'll stay quiet otherwise." This is a standard usability-research move ([Nielsen Norman Group's think-aloud protocol](resources.md#discovery-and-user-research-craft)), extended to workflow shadowing. The operator's running commentary is a second signal layer on top of your observations.
- **Note the artifacts, not the narrative.** Tabs. Windows. Paper. Sticky notes. Messages sent. Tool switches. If you only capture what the operator said, you captured a worse interview, not a shadow.
- **Mark the silences.** Every time the operator paused to think or to reload a system, write it down with a duration. Pauses are cost; costs are opportunities.
- **Note questions you'll ask later, not now.** The temptation is to interrupt and ask why they did the thing you just saw. Don't, mostly. Save the questions; ask them at the debrief.

### The debrief

- **At the end of the shift (or the arc).** 15-30 minutes.
- **Open-ended first:** "What was a normal hour today? What was unusual? What's the thing you wish you could skip?"
- **Then your specific questions from the day's notes.** "When you opened [tool X] and closed it ninety seconds later without doing anything, what were you checking? What were you hoping to see?"
- **Record the debrief if the consent covers it.** The debrief is a short interview; apply the Chapter 4 synthesis pipeline to it after the fact.

### After

- **Write the shadow note within 24 hours.** The write-up is the artifact; the memory of the day degrades fast. This is where AI accelerates — summarising your raw notes into the shadow-note artifact is a 20-minute pass, not a two-hour one.

## The shadow-note artifact

Treat the shadow note as a per-source artifact in the same family as the per-interview summary from [Chapter 2](02-the-three-artifacts.md). Template:

```markdown
# Shadow — [Operator role] — [YYYY-MM-DD]

**Operator.** [Handle only — not name.]
**Role and context.** [One line — org, team, workflow observed.]
**Arc shadowed.** [What unit of work; from X to Y.]
**Duration.** [Hours.]
**Consent surface.** [What was captured and what was not; reference the consent artifact.]
**Notes file.** [Path to raw observation notes.]

## Tool stack in use
- [Tool / artifact] — used for [task] — approximately [N times per hour].
- [...]

## Observed workflow (annotated timeline)
- [T:00:00] [Action] — observation.
- [T:00:05] [Tool switch to X] — reason inferred: [...]; confirmed in debrief: yes/no.
- [T:00:10] [Pause — ~90s] — operator later said in debrief: "quote".
- [...]

## Workarounds observed
- [Workaround] — observation at [timestamp]; operator confirmed as "normal practice" in debrief.
- [...]

## Seams across roles
- [Seam] — where it appeared; what crossed it.
- [...]

## What the operator did NOT mention unprompted
- [Thing you expected to come up that didn't.]

## Debrief verbatims
- [Quote with debrief timestamp.]

## Open questions for next session
- [...]
```

Two features to keep load-bearing:

- **The "did not mention" section.** Same discipline as the counter-evidence section in a per-interview summary. The shadow's distinctive value is in the silences; if you don't write them down, the write-up collapses into an interview-shaped artifact and loses its edge.
- **Debrief quotes are quoted; observations are observed.** Keep the two kinds of content visually distinct in the artifact. The debrief quotes are first-person and should be in quotes with a timestamp. The observations are third-person and should be written as what you saw, not what the operator intended.

## Where AI genuinely helps around the shadow

Three places:

- **The consent artifact.** A model can draft a consent script and a written consent note against the parameters you provide (recording or not, retention policy, data-handling, right to withdraw). You review and sign off; the model saves you the 20 minutes of drafting. [Chapter 8](08-interview-ethics-and-consent.md) is the specific material.
- **The write-up.** Feeding your raw observation notes into the model with the shadow-note template, asking it to produce the artifact, is the acceleration this module is built on. Verify with the discipline from [Chapter 3](03-provenance-per-finding.md); your observations in your own notes are the provenance.
- **Follow-up question generation.** Before the debrief, you can ask the model "given these raw notes from the morning, what are the ten questions I should ask in the debrief that I probably haven't thought of?" Useful as a candidate list; your judgment picks.

## Where AI does not help around the shadow

- **Being in the room.** This is not delegable.
- **Noticing the sticky note on the monitor.** The model is not there.
- **Recognising the operator's tone when they open the system they dread.** The model is not there.
- **Building the relationship that gets you invited back in six weeks.** The model is not there.

The pattern is coherent with [mod-001](../mod-001-the-delegation-decision/README.md): tasks that depend on being present for the thing happening are low on context-availability for the model and high on judgment-load for the human. The delegation rubric would score them near the floor, and correctly.

## When you can't shadow

Not every PM role has shadow access. Some mitigations:

- **Assisted sessions.** Have the operator share their screen for the arc of one representative task. Record with consent. Less than a shadow, more than an interview.
- **Operator diary studies.** Ask the operator to keep a structured diary for a week — short entries at key moments during their shift. Trades real-time observation for longitudinal view.
- **Video of representative sessions.** Some B2B products have recorded customer sessions available for product review. Watch with the shadow-note shape in mind, not the interview-summary shape.
- **Explicit limitation in the artifact.** When you did not shadow, the problem statement says so, and the counter-evidence section names what a shadow might have surfaced that your interview-only sample missed.

The point is honesty about the signal. An interview-only discovery that *pretends* to be a workflow study is worse than one that transparently says "we did not observe the workflow; here is the limitation."

## Deferral to adjacent crafts

- **IC analytics replay of real session data** (Heap, FullStory, LogRocket) defers to [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20). Commission a session-replay study; consume its summary with the same provenance expectations.
- **Deep ethnographic work** — multi-day embedded field research, systematic coding with inter-rater reliability — defers sideways to [`ai-augmented-consultant`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning). A shadow for the module is a few hours to a day; a proper ethnography is weeks.

## Summary

- Shadowing surfaces what interviews and transcripts miss — tool stack, rhythm, silent workarounds, cross-role seams, and the things the operator doesn't know to ask about.
- AI accelerates the write-up (shadow note from raw observation notes) and the preparation (consent artifact, question candidates). It does not accelerate the shift.
- The shadow-note artifact has the same per-source shape as the per-interview summary, with observation timelines and a "did not mention" section specifically to catch the signal shadowing is distinctive for.
- When you can't shadow, say so in the problem statement — don't pretend an interview-only sample is a workflow study.
- Deep ethnographic depth defers sideways to [`ai-augmented-consultant`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning); IC analytics replay defers down to [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning).

Next: [Chapter 8 — Interview Ethics and Consent for AI-Assisted Capture](08-interview-ethics-and-consent.md).
