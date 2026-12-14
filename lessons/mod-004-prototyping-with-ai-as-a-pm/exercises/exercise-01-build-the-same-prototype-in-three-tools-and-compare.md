# Exercise 01: Build the Same Prototype in Three Tools and Compare

**Module:** [Module 04: Prototyping with AI as a PM](../README.md) · **Time:** ~4 hours · **Output:** three built prototypes, one comparison note

## Problem statement

Faros AI's "Product Manager, AI Native Initiatives" posting ([jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6](https://jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6)) names the artefact the hire bar actually wants: *"You have seriously experimented with modern AI-native tools (Cursor, Claude Code, Codex, Devin, v0, Replit Agent, or equivalents) and have opinions on where each of them wins and loses."* You cannot produce that opinion from marketing pages, from a vendor demo, or from one short session with one tool. You produce it by building **the same prototype** in multiple tools on the same afternoon and writing down where each one surprised you — pleasantly, unpleasantly, or both.

This exercise is that lab. You pick one concrete feature from your current work, build a prototype of it in **three** tools drawn from [Chapter 2](../02-the-modern-prototyping-stack.md)'s categories, and write a comparison note that an interviewer would read and trust. The note is the deliverable. The prototypes are the evidence.

You are not trying to pick a winner. Tools win on some tasks and lose on others; the comparison that matters is *which tool wins where, and why*. You are building the opinion that lets you reach for the right tool without thinking next week.

## Prerequisites

- You have read [Chapter 2](../02-the-modern-prototyping-stack.md) in full. Skimming is not enough; the category framing is what makes the comparison coherent.
- You have accounts and working access to three tools, drawn from at least **two different categories**. A reasonable default:
  - One from category 2 (from-brief fullstack): Lovable, Replit Agent, or Bolt.
  - One from category 1 (repo-aware coding agent): Claude Code, Cursor, or Codex (used against a sandbox repo, not your production one).
  - One from category 3 (single-component generator): v0 or Figma Make.
- Three in the *same* category is a different exercise (a bake-off); valid but weaker for producing a category-level opinion. Mix categories.
- You have one concrete, narrow, prototype-first-ish feature from your current work (see [Chapter 4](../04-prototype-first-vs-spec-first.md) for the "prototype-first" axes). Good candidates: a dashboard, a form flow, a settings page, an empty-state iteration, a small admin tool. Bad candidates: a cross-surface roadmap bet, anything regulated, anything with model-behaviour evaluation as its core.
- You have ~4 hours in a single sitting (ideally) or a split 2+2 session the same week.

## Steps

### 1. Write the brief once (20 min)

The same brief drives all three builds. If each build gets a different prompt, you are not comparing the tools — you are comparing your prompts.

Write a one-page brief that names: who the user is, what they're trying to do, one sentence about the UI shape, the data that needs to be on the screen, and three explicit non-goals ("do NOT add auth, payment, analytics"). Save the brief in a file; you will paste the same text into all three tools.

### 2. Pre-write the kill criterion (5 min)

Per [Chapter 3](../03-intent-to-prototype-loop.md) step 2 — the same kill criterion applies to all three prototypes. It's the shared yardstick that makes the comparison meaningful. Aim for a sentence sharp enough to grade in dogfood in 2 minutes.

### 3. Build in tool 1 — the from-brief fullstack (60–75 min)

Paste the brief into Lovable (or Replit Agent / Bolt). Note the time you started. Build until you hit the kill criterion OR until 75 minutes elapse, whichever comes first. Record:

- First-prompt time to a running UI.
- Number of iteration rounds to the kill-criterion check.
- The first thing that surprised you (pleasantly or unpleasantly).
- The first thing that failed, and how the tool surfaced the failure.
- What the output looks like (URL, screenshot).

### 4. Build in tool 2 — the repo-aware coding agent (60–75 min)

Start a fresh sandbox repo (or a sandbox branch on a safe repo). Point Claude Code or Cursor at it; paste the brief. Build the same prototype. Record the same five observations.

Note: the repo-aware tool will almost certainly feel slower here if the repo starts empty. That is the exercise. The point is *not* that it's slower; the point is understanding where the slowness comes from — scaffolding cost, context-pinning, convention-lookup — and where that cost is worth paying on a real codebase.

### 5. Build the main component in tool 3 — the single-component generator (30–45 min)

Pick the *one component* in your brief that has the most design weight (the dashboard's main widget, the form's primary fields, the empty-state card). Build just that component in v0 or Figma Make. Record the same five observations plus a sixth: how cleanly the output could paste back into tool 1 or tool 2's codebase.

### 6. Dogfood each prototype against the kill criterion (20 min)

Run through each in the dogfood sense ([Chapter 3](../03-intent-to-prototype-loop.md), step 4): follow the user path, hit the edges, grade literally against the pre-written criterion. For each: keep or kill.

### 7. Write the comparison note (30–40 min)

One page. Structured as:

- **The feature.** One paragraph.
- **The kill criterion.** One sentence (copied from step 2).
- **Three tools, three verdicts.** For each tool: keep or kill, time elapsed, the specific thing that drove the verdict.
- **Where each tool won.** One paragraph per tool, concrete, surface-level (not "it was good" — "it produced a working auth-free prototype in 7 minutes from a 150-word brief").
- **Where each tool lost.** One paragraph per tool, equally concrete.
- **The daily-stack implication.** Based on this comparison, which of these three is in your daily stack going forward, and what would you reach for the others on? (Per [Chapter 2](../02-the-modern-prototyping-stack.md)'s daily-stack framing.)
- **The opinion.** One paragraph you could say out loud to an interviewer: "I use X for Y, Z for W, and avoid V in context U, because…"

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Three prototypes exist**, each built from the same brief in a different tool from a different category. Each has either a URL, a running codebase, or a shareable artefact (depending on tool type).
- **The brief and the kill criterion are a single pre-written artefact** — not revised mid-exercise, not customised per tool.
- **Each tool's observation log is concrete**, not summarised — the "first surprise" names a specific moment ("v0 generated three variants of the dashboard header in one turn; Lovable built the full page but with a header I did not ask for").
- **The comparison note's "where each tool wins/loses" is surface-level and specific.** Not "v0 is good for components" — "v0 produced three valid-React empty-state variants in under 90 seconds that pasted into my Next.js app with one import tweak."
- **The daily-stack choice is explicit** — one tool from this comparison is named for ongoing weekly use. The others are named as reach-for-when tools.
- **The one-paragraph opinion is defensible out loud.** If an interviewer asked "why that tool for this task?" you can answer in two sentences without hedging.

## Starter guidance

- **The brief doing most of the work is the right outcome.** If the three prototypes look wildly different despite the same brief, your brief probably had the gap — not the tools. [Mod-003 Chapter 5](../../mod-003-prds-and-briefs-as-agent-context/05-acceptance-criteria-that-survive-a-models-interpretation.md)'s acceptance-criteria moves make the brief tighter; the exercise is a legitimate reason to apply them.
- **Feel free to kill a tool mid-exercise.** If after 30 minutes the tool is clearly in the wrong category for this feature, record "killed at 30 minutes because <specific reason>" and move to the next. The comparison note benefits from an honest "this tool was wrong for this shape of feature" observation.
- **Use the same inputs in the dogfood step.** Five customers / entities / rows, same five for each tool's output. Different inputs produce different edges; you want the comparison to be about the tool, not about the sample.
- **Do not polish.** Each prototype stops at the kill-criterion check. Spending an extra hour on tool 1 makes it look better than tool 2; the comparison becomes about your attention budget, not the tool.
- **Avoid tool-category evangelism.** The weakest comparison notes are the ones that pick a category winner ("fullstack tools are the future"). The strongest name where each category wins and where each loses in the same honest paragraph.

## Stretch goals

- **Add a fourth tool from the same category as one of your three, and re-run just that build.** Produces a within-category comparison that complements the across-category one.
- **Share the comparison note with a peer who also prototyped the same feature.** Compare opinions. Where you agree, the opinions are more likely to be correct; where you disagree, one of you probably built the brief differently — the source of disagreement is itself a learning.
- **Keep a running log of these comparison sessions.** One per month, same template. The opinion that comes out of six sessions over six months is stronger than the opinion from one; this is also how the muscle gets to interview-ready shape.
- **Interview rehearsal.** Describe your opinion out loud to a willing peer, under a two-minute cap, as if answering a hire-bar question. Where your two minutes drift into hedge or vagueness, the opinion needs a tighter observation underneath.

## Keep it

Save the brief, the kill criterion, the three prototype artefacts (URLs or repo branches or screenshots), the per-tool observation logs, and the comparison note. On the next feature-sized change you prototype in the wild, the comparison note is the shortcut that tells you which tool to reach for first. On the next interview, it is the opinion the panel will test against.

Next up: [Exercise 02 — Intent to Prototype in Under Two Hours](exercise-02-intent-to-prototype-in-under-two-hours.md).
