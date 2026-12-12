# Module 04: Prototyping with AI as a PM

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 01](../mod-001-the-delegation-decision/README.md), [Module 02](../mod-002-team-scale-evaluation-of-ai-features/README.md), [Module 03](../mod-003-prds-and-briefs-as-agent-context/README.md)

[Mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) ended with the **brief → prototype → brief** loop and left the prototype step as a black box. This module opens that box. The hire bar for the role now treats prototyping as a daily motion — not an occasional set piece — and the interview is explicit that you will be asked to show you have built things, not told about them. GreenSky's post for this role names it plainly: *"Personal, hands-on experience building and shipping required; not theoretical knowledge. Must demonstrate during interviews."* The muscle only shows up on the day if it was used the week before.

The goal of this module is a working prototyping craft: a stack you use daily, an intent-to-prototype loop that completes in under two hours, a clean split between the features the prototype replaces the PRD for and the ones where it doesn't, the small scope where a PM-authored PR is the responsible move, and the dogfood-plus-log-triage habit that keeps the prototype honest. Along the way the module names the anti-pattern that burns most of the hours this skill saves — the "infinite loop with a slot machine" — and ties it back to mod-001's under-delegation failure mode.

**Estimated effort:** 16 hours

## Learning objectives

By the end of this module you will be able to:

1. Build daily-use fluency with a prototyping tool stack — Claude Code, Cursor, v0, Figma Make, Replit Agent, Lovable, Codex, or equivalents — such that you can demonstrate hands-on building during interviews (GreenSky: *"Personal, hands-on experience building and shipping required; not theoretical knowledge. Must demonstrate during interviews."*).
2. Operate the **intent → prototype → dogfood → keep/kill → logged learning** loop end-to-end, with a first prototype in under two hours and an explicit kill criterion written before the build.
3. Distinguish **prototype-first** from **spec-first** workflows — when the prototype replaces the PRD (narrow, concrete, fast-to-verify features) and when it does not (cross-surface roadmap bets, regulated features, high-reversibility outputs, anything that needs an eval set first per [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)).
4. Ship PRs directly as a PM when that is faster than writing them up (Wisdom: *"shipping PRs when it's faster than writing them up"*) — and name the small, concrete scope where this is responsible, plus the boundaries where it is not.
5. Hold defensible, specific opinions on where each tool wins and loses (Faros AI: *"you have seriously experimented with modern AI-native tools... and have opinions on where each of them wins and loses"*), grounded in the tool-comparison lab rather than in marketing copy.
6. Dogfood aggressively and dig into logs when an agent fails (Faros AI) — the PM owns the diagnosis loop, not just the build. Produce a short agent-failure write-up from logs on at least one real run.
7. Detect and exit the **"infinite loop with a slot machine"** anti-pattern — when prototyping fluency becomes busywork that displaces the harder judgment work. Tie the exit back to mod-001's under-delegation failure mode.
8. Place the hand-off to **IC-level AI-assisted engineering depth** (Cursor patterns, repo-aware coding, large-refactor workflows) correctly — in scope for the `ai-assisted-software-engineer` track, not for this module.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Why Prototyping Is Now a PM Skill, Not an Occasional Set Piece](01-why-prototyping-is-now-a-pm-skill.md) | What changed when the brief-to-running-UI cost fell by a factor of 20; why the role now treats prototyping as a weekly motion; the interview bar that assumes it. |
| 2 | [The Modern Prototyping Stack and What Each Tool Is Actually Good At](02-the-modern-prototyping-stack.md) | Claude Code, Cursor, v0, Figma Make, Replit Agent, Lovable, Codex — the honest shape of each tool's sweet spot and failure mode, and the small daily stack a PM should pick from. |
| 3 | [The Intent-to-Prototype Loop in Under Two Hours](03-intent-to-prototype-loop.md) | Capture customer intent, generate a first prototype, dogfood it, decide keep/kill, log the learning. The five-step loop, the two-hour budget, and the kill criterion written before the build. |
| 4 | [Prototype-First vs. Spec-First: When the Prototype Replaces the PRD](04-prototype-first-vs-spec-first.md) | The features where a working prototype is the PRD (narrow, concrete, fast-to-verify); the features where it is not (cross-surface, regulated, high-reversibility); how this slots next to the `evals-before-specs` ordering from mod-002. |
| 5 | [Shipping PRs as a PM — Responsibly](05-shipping-prs-as-a-pm-responsibly.md) | Wisdom's "ship PRs when it's faster than writing them up" taken seriously — the narrow scope where it is responsible, the review etiquette that keeps engineers on side, and the boundaries (data migrations, auth paths, anything load-bearing) where it is not. |
| 6 | [Dogfood Aggressively; Diagnose From Logs](06-dogfood-and-log-triage.md) | The PM-owned diagnosis loop when the agent fails — reading traces and tool-call logs, isolating the broken step, writing the one-paragraph failure summary, and the hand-off conversation that follows. |
| 7 | [The "Infinite Loop With a Slot Machine" Anti-Pattern](07-infinite-loop-slot-machine.md) | How prototyping fluency turns into busywork; the symptom set (hours in the tool with no keep/kill decision, forty prompts to a tool-chosen UI, Slack-shaped excitement without a written learning); the tie back to mod-001's under-delegation failure mode and the exit move. |
| 8 | [Common Mistakes and What Mod-004 Does Not Cover](08-common-mistakes-and-whats-next.md) | Anti-patterns the module did not spend a full chapter on; the explicit hand-off to `ai-assisted-software-engineer` for IC-level depth (Cursor patterns, repo-aware coding, large-refactor workflows); the thread pick-ups in mods 005–010. |

## Exercises

- **[Exercise 01: Build the Same Prototype in Three Tools and Compare](exercises/exercise-01-build-the-same-prototype-in-three-tools-and-compare.md)** — take one concrete feature from your current work, build a prototype of it in three tools from Chapter 2, and write the where-each-wins-and-loses note the interview will ask for. *4 hours.*
- **[Exercise 02: Intent to Prototype in Under Two Hours](exercises/exercise-02-intent-to-prototype-in-under-two-hours.md)** — run the five-step loop from Chapter 3 end-to-end on one real customer intent, with the two-hour clock and the pre-written kill criterion. Keep the dogfood notes and the keep/kill decision log. *3 hours.*
- **[Exercise 03: Ship a PM-Authored PR Responsibly](exercises/exercise-03-ship-a-pm-authored-pr-responsibly.md)** — pick a change that passes the Chapter 5 responsibility check, open the PR yourself, run it through the normal review, and write the reflection on when you'd do this again and when you would not. *3 hours.*
- **[Exercise 04: Dogfood Log Triage for One Failed Agent Run](exercises/exercise-04-dogfood-log-triage-for-one-failed-agent-run.md)** — take one real agent failure (your own or a captured sample), work through the Chapter 6 diagnosis loop from the logs, and produce the one-paragraph failure write-up plus the fix the brief needs. *2 hours.*

## Resources

See **[resources.md](resources.md)** for primary sources — tool documentation (Claude Code, Cursor, v0, Figma Make, Replit Agent, Lovable, Codex), prototype-first PM writing, and the small body of durable commentary on PM-authored code that is worth citing.

## Before you move on

The craft is only installed after you have gone around the intent-to-prototype loop on real work and found at least one of your prototypes you should have killed sooner. Do Exercises 02 and 04 at minimum before starting [mod-005](../mod-005-ai-product-strategy-and-roadmap/README.md); the strategy module assumes you can prototype a bet cheaply enough to use prototyping as a discovery move, not just a delivery one. Exercises 01 and 03 harden the opinion set and the PR-authoring judgment the interview will probe directly.

The IC-level depth beyond this module — repo-aware Cursor patterns, large-refactor workflows, long-running agent harnesses — is a deliberate hand-off to the `ai-assisted-software-engineer` track. You should know enough to commission that work and review it; you should not be learning it here.

Next: **[Module 05 — AI Product Strategy and Roadmap](../mod-005-ai-product-strategy-and-roadmap/README.md).**
