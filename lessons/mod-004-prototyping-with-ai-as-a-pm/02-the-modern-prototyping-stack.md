# The Modern Prototyping Stack and What Each Tool Is Actually Good At

> **Chapter 2 of 8 · Module 04: Prototyping with AI as a PM**

A PM who knows every tool is a PM who reaches for the wrong one under time pressure. The goal of this chapter is a **small daily stack** — two or three tools you use so often that the choice happens before you think about it — plus the honest shape of the rest of the field, so you know which tool to pick up on the day a specific feature demands it.

Faros AI's hire bar names the artefact directly: *"you have seriously experimented with modern AI-native tools... and have opinions on where each of them wins and loses."*<!-- needs-research: confirm Faros AI posting URL and exact quote --> The opinion is produced by a lab, not by a marketing page. [Exercise 01](exercises/exercise-01-build-the-same-prototype-in-three-tools-and-compare.md) is the lab; this chapter is the pre-reading.

## The field, honestly

The tools worth learning right now break into four rough categories by what they actually produce. The names drift and new ones arrive — the categories are more durable than the vendors.

### 1. Repo-aware coding agents (Claude Code, Cursor, Codex, Aider)

- **What they are.** IDE- or terminal-resident agents that read your codebase, edit multiple files, run tests, and open PRs against a real repository.
- **Sweet spot.** Changes to a codebase you already own and ship from. Multi-file edits, refactors, test-writing, bug-hunts across a large repo. The output goes through your normal review and CI.
- **Failure mode.** Starting from zero. Asking Claude Code to "build me a scheduling app" is a worse experience than asking Lovable or v0 for the same thing — the agent assumes a repo, a stack, and conventions you have not given it. Also: a weak brief here produces plausible-but-wrong edits across many files, which is harder to recover from than a weak brief in a single-file tool.
- **What a PM uses it for.** Small, scoped changes against an existing repo (Chapter 5's responsible-PR scope). Not for greenfield prototypes.
- **Primary docs.** [docs.claude.com/en/docs/claude-code](https://docs.claude.com/en/docs/claude-code) · [cursor.com/docs](https://cursor.com/docs) · [openai.com/codex](https://openai.com/codex)<!-- needs-research: confirm all three URLs resolve to current canonical docs pages as of the current content cycle -->

### 2. From-brief fullstack prototype tools (Lovable, Replit Agent, Bolt)

- **What they are.** You paste a natural-language brief and get a deployed, URL-shareable, full-stack app with a database, auth, and APIs wired up in minutes.
- **Sweet spot.** Turning a one-paragraph intent into a thing you can click and share. The first prototype in Chapter 3's intent-to-prototype loop almost always lives here.
- **Failure mode.** Attempting to evolve into production. These tools are optimised for speed-to-first-prototype; the code they produce is rarely the shape your engineering team wants to maintain. The second failure mode is scope creep — the "add dark mode, add OAuth, add Stripe" trap that silently drags the prototype past its purpose.
- **What a PM uses it for.** Chapter 3's loop. Also: "what does this intent look like in a working UI?" the same afternoon a stakeholder asks.
- **Primary docs.** [docs.lovable.dev](https://docs.lovable.dev) · [docs.replit.com](https://docs.replit.com) · [bolt.new](https://bolt.new)<!-- needs-research: confirm docs URLs for Lovable and Replit Agent; the vendor doc paths change frequently -->

### 3. Single-component / UI-first generators (v0 by Vercel, Figma Make)

- **What they are.** Tools that generate one high-quality UI component, screen, or short flow from a prompt or a design.
- **Sweet spot.** Iterating on a single screen, a single component, a small flow. v0 produces React/Tailwind code you can lift into an existing codebase; Figma Make produces designs that export cleanly back to Figma or forward to a frontend.
- **Failure mode.** Trying to build an app. These tools want to produce one screen very well, not a system. If you find yourself opening ten tabs of v0 outputs, you want Lovable.
- **What a PM uses it for.** "The empty state is wrong, show me three options." "Rewrite this form with inline validation." "What if the search had filters on the left?"
- **Primary docs.** [v0.app/docs](https://v0.app/docs) · [help.figma.com](https://help.figma.com) (search for "Figma Make")<!-- needs-research: confirm Figma Make documentation URL; feature was renamed from "Figma AI" and docs URL may have shifted -->

### 4. Model-chat with code execution (Claude, ChatGPT, Gemini with code interpreter)

- **What they are.** The browser chat window where a PM pastes a brief, a dataset, or a screenshot and asks for a one-off answer, a script, or a quick plot.
- **Sweet spot.** Fastest feedback loop that exists. No deployed UI, but for exercising the brief itself — [Chapter 4 of mod-003](../mod-003-prds-and-briefs-as-agent-context/04-brief-prototype-brief-the-new-loop.md) — the paste-and-read loop is often the right first move.
- **Failure mode.** Mistaking this for a real prototype. There is no URL, no state, no shareable artefact; the output lives in your chat history. Fine for exercising a brief; wrong when the deliverable is "something a user can click."
- **What a PM uses it for.** Sanity checks on the brief, one-off scripts to generate synthetic test data, "does my acceptance criterion catch this edge case?" style checks.
- **Primary docs.** [docs.anthropic.com](https://docs.anthropic.com) · [platform.openai.com/docs](https://platform.openai.com/docs)

## The daily stack a PM actually picks from

The claim of this chapter is that a PM in the current market needs **one tool from each of the first three categories** in daily rotation, plus a model chat window always open. A reasonable default:

- **One repo-aware coding agent** (pick Claude Code or Cursor based on your team's conventions).
- **One from-brief fullstack tool** (Lovable or Replit Agent, roughly equivalent; pick the one your org already pays for).
- **One single-component generator** (v0 for web UI; Figma Make if your design team lives in Figma and you want outputs that re-import).
- **A model chat** (whichever vendor your SSO is already wired to).

You do not need all seven tools in your bookmarks bar. You need three tools in muscle memory. The combinatorics of "which tool for which task" collapse very quickly once the daily stack is picked.

A worked example: a PM gets the ask "we want a dashboard that lets support agents see the last five AI escalations per customer so they can call them back faster." The honest decomposition:

- **Does the dashboard exist?** No → start in Lovable or Replit Agent, get a URL you can share with support in 90 minutes.
- **Does the data exist?** If yes, wire the prototype to it; if no, the model-chat window generates synthetic rows and the prototype uses those first.
- **Does a specific component need iteration after the first prototype?** Pop that component into v0, generate three variants, pick one, paste back.
- **Does the real support team's internal tooling repo need a small change to expose the data?** That is a Claude Code or Cursor change, likely a PM-authored PR per [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md), or a brief to engineering if the change is load-bearing.

The decomposition took 30 seconds because the stack is picked. If you were comparing all seven tools for each task, the first prototype would not exist by end of day.

## Where each tool wins — and loses

The hire bar is the *opinion*, not the inventory. Below is the shape a defensible opinion takes — not a template to memorise, but the dimensions a hiring panel listens for.

**Claude Code / Cursor wins when:**
- The change touches more than one file in a codebase you already ship from.
- The output must pass your team's lint, type-check, and tests before merging.
- You want the agent to run commands and read test output as part of its loop.

**Claude Code / Cursor loses when:**
- There is no repo yet. Scaffolding one just to prototype is often slower than starting in Lovable.
- The task is UI-exploration rather than code change — v0 is faster for "show me three empty-state variants."

**Lovable / Replit Agent wins when:**
- You have an intent, not a codebase.
- You need a URL in under two hours to show someone.
- You are comfortable throwing the output away after the learning lands.

**Lovable / Replit Agent loses when:**
- The prototype needs to connect to real production data behind auth.
- You are tempted to evolve the prototype into the real feature. (Chapter 7's anti-pattern lives here.)

**v0 / Figma Make wins when:**
- You know what one screen or component should do, and you want to see three or five variants fast.
- You need the output to drop cleanly into a design system or codebase that already exists.

**v0 / Figma Make loses when:**
- You are trying to build an app. The seams between generated components get expensive quickly.
- You need backend behaviour, not just UI.

**Model chat (Claude/ChatGPT/Gemini) wins when:**
- The loop is "paste brief, read output, judge, edit brief." No UI involved.
- You need a one-off script or dataset.

**Model chat loses when:**
- The deliverable is anything you want to hand to a non-model observer. A chat transcript is not a prototype; a URL is.

That is the honest shape. Your own opinions will diverge — they *should* — after you run [Exercise 01](exercises/exercise-01-build-the-same-prototype-in-three-tools-and-compare.md) on a feature in your actual work.

## Picking your stack — the one-week drill

If you do not have a daily stack yet, the week-one move is cheap:

1. **Day 1.** Pick one tool from each of the first three categories. Do not optimise this pick; use whatever your org already pays for or what your peers use. (Switching cost is low; stack choice is reversible.)
2. **Day 2.** Run the first prototype loop ([Chapter 3](03-intent-to-prototype-loop.md)) in the from-brief tool.
3. **Day 3.** Rebuild the same prototype in your repo-aware agent against a real repo.
4. **Day 4.** Iterate one screen from day 3's output in your single-component tool.
5. **Day 5.** Write a one-page comparison note. This is the opinion the hire bar is asking about.

The point of running it as a week-drill rather than a one-day workshop is that the fluency is distributed over *several* encounters with each tool. One encounter teaches you the login flow and the first-prompt syntax; the second shows you the failure modes; the third is where the opinion starts to form.

## Common mistakes

- **Chasing tool launches.** The field moves fast; the *categories* above are stable enough to bet on. Switching tools inside a category every quarter is a tax; switching categories because your work changed shape is sensible.
- **Picking the hyped tool over the one your team pays for.** The cheapest tool for most PMs is the one already in the stack. Novelty is a weak reason to switch.
- **Treating "I have used it once" as fluency.** The hire bar is weekly use. Running [Exercise 01](exercises/exercise-01-build-the-same-prototype-in-three-tools-and-compare.md) once is table stakes; the muscle comes from using the stack on real work across months.
- **Confusing "I can generate code" with "I should ship code."** This chapter picks the tools; [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) is the scope where a PM-authored PR is the right call. Many tool outputs *could* be shipped and should not be.

## Summary

- The field decomposes into four tool categories: repo-aware coding agents, from-brief fullstack tools, single-component generators, and model chat. The categories outlive the specific vendors.
- A PM's daily stack is usually one tool from each of the first three categories plus a model chat always open — three tools in muscle memory, not seven on a shortlist.
- The hire bar is the *opinion* on where each tool wins and loses, produced by a lab ([Exercise 01](exercises/exercise-01-build-the-same-prototype-in-three-tools-and-compare.md)), not by reading marketing pages.
- Your stack is reversible; pick a default, run the one-week drill, then revise. The fluency compounds from weekly use, not from the pick.

Next: [Chapter 3 — The Intent-to-Prototype Loop in Under Two Hours](03-intent-to-prototype-loop.md).
