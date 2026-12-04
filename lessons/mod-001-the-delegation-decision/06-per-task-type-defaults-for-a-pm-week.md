# Per-Task-Type Defaults for a PM's Week

> **Chapter 6 of 7 · Module 01: The Delegation Decision**

The four variables and the rubric do not change. What changes per task type is the *typical profile* — the shape most instances of that task fall into. A short field guide makes the triage cheap under time pressure.

Treat this chapter as the memory cache. When a task of a familiar type lands, you read off the default, spot-check whether this instance deviates, and move. You still do the one-minute score; you just start from the default instead of from zero.

## The field guide

Scores are 1–3. Delegability = V + C + R − J. Moves assume the default profile; an instance can shift a variable and change the move.

| Task type | Typical profile | Delegability | Default move |
|---|---|---|---|
| **Meeting recap from a transcript** | V:3 C:3 R:3 J:1 | 8 | Delegate; spot-check decisions and action items. |
| **First-draft PRD for a scoped feature** | V:3 C:2–3 R:3 J:2 | 6–7 | Delegate the draft, keep the framing and the open-questions section. |
| **User-interview synthesis (coded extraction)** | V:2 C:2 R:3 J:2 | 5 | Delegate the extraction; keep the "so what." |
| **Competitive teardown of a named product** | V:1–2 C:1 R:3 J:1 | 2–4 | Delegate the structure; verify every specific claim against the competitor's own docs. |
| **Roadmap trade-off memo** | V:2 C:1 R:2 J:3 | 2 | Draft the memo yourself; ask the model what you may have missed. |
| **Customer-facing email** | V:2 C:2 R:1 J:2 | 3 | Draft or edit, but you own the voice; never send unread. |
| **Stakeholder update inside the team** | V:3 C:3 R:2 J:2 | 6 | Delegate the draft; rewrite the lede in your voice. |
| **Timeline / effort estimate** | V:1 C:1 R:1 J:3 | 0 | Don't delegate. The model has no basis for this call. |
| **Pulling evidence from a doc you already have** | V:3 C:3 R:3 J:1 | 8 | Delegate every time. The unglamorous easy win. |
| **Meeting-prep brief for a person you are meeting** | V:2 C:2 R:3 J:2 | 5 | Delegate the written-context brief; keep the strategy of the meeting. |
| **Naming / taxonomy generation** | V:2 C:2 R:3 J:1 | 6 | Delegate for breadth; keep the final pick. |
| **Competitive *snapshot* (what changed this week)** | V:2 C:1 R:3 J:1 | 5 | Delegate the sweep; verify any claim before using it in a doc. |
| **Support-ticket triage to themes** | V:3 C:3 R:3 J:1 | 8 | Delegate the clustering; keep the "what to do about it." |
| **Decision memo on a political trade-off** | V:1 C:1 R:1 J:3 | 0 | Keep. Use the model as a completeness checker on the draft. |
| **Launch-note first draft** | V:3 C:2 R:2 J:2 | 5 | Delegate the draft; edit the framing; never ship without reading end-first. |

## How to read the table

The defaults are **starting points under time pressure**, not rules. Any specific instance can shift a variable; your job is to notice when it has.

Three failure modes the table does not protect against:

1. **The familiar task type with an unfamiliar instance.** A PRD for a feature with a politically loaded scope has a higher judgment load than the table suggests. A customer-facing email where you are only forwarding a vendor's update has a *higher* reversibility than the table suggests.
2. **The task type that has drifted since you last ran it.** Competitive teardowns against a fast-moving competitor lose context availability faster than most PMs expect. Re-score when the facts under the task have shifted.
3. **The compound artefact.** A PRD is not one task. Score at the section level if the sections differ — the problem statement is V:3 C:3 R:3 J:1; the open-trade-offs section is V:1 C:1 R:1 J:3.

## Per-task-type notes

Short notes for the six most common tasks a PM delegates or should, in the order they usually show up in a week.

### Meeting recaps (delegate)

A transcript is the cleanest possible input: full context, verifiable against the source, no judgment call. The model is faster at this than you, more consistent, and will not drop action items because it was tired. Spot-check the decisions and action items against the transcript; those are where errors cluster. Everything else can be skimmed.

Under-delegation symptom: you hand-write recaps "while it's fresh in my head" and never get to them. The transcript was always going to be the fresher source than your memory three hours later.

### Pulling evidence from a doc you have (delegate)

This is the easy win nobody takes. The quotes, numbers, decisions, and risks you need are already in a doc you have. Finding them yourself is mechanical and expensive on your focus budget. Delegating is cheap and verifiable (diff the output against the source).

Under-delegation symptom: an afternoon spent re-reading transcripts for quotes you already know are there.

### First-draft PRDs for scoped features (delegate with care)

The draft is delegable; the *framing* is not, and the *open-trade-offs section* is not. Paste the brief, the user pain, the known constraints, and the acceptance-criteria template. Ask for a draft. Read it end-first — acceptance criteria before intro. Rewrite the framing paragraph in your voice. Keep the open-questions section as the thing you hand-write with your eyes on the team's constraints.

Over-delegation symptom: the acceptance criteria read confidently but don't survive contact with the engineer writing them. Fix at the brief, not at the model.

(See [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) on how to structure briefs so this delegation actually works.)

### Roadmap trade-off memos (keep)

Three of the four variables lean against delegation. Verifiability is low (no external ground truth), context is largely in your head (room tone, who said what in the last review, promises outstanding), and judgment load is maximal — the memo *is* the decision, in draft.

The useful delegation pattern: write the memo yourself, then paste it back and ask the model what the memo assumes, who it talks past, and what counter-argument it does not engage. That is a completeness check, not an author change.

### Competitive teardowns (delegate structure, verify claims)

The structure of a teardown — feature matrix, positioning, go-to-market read, likely next moves — is standard and delegable. The *specific claims* about a competitor are the error-prone part. Models fabricate plausible-sounding product details, invent pricing tiers, and misattribute features. Treat every specific claim about a named competitor as a lead to verify against the competitor's own docs, not as a fact.

Over-delegation symptom: a teardown gets quoted in a deal review and turns out to be inaccurate on a feature claim.

### Customer-facing emails (edit, don't author)

Low reversibility pulls the score down. Use the model to draft structure and surface options, but the voice and the final send are yours. Never send unread. The exception that reverses the default: forwarding a vendor's own announcement, where reversibility is actually high because you are relaying known content — the model is a formatter, not an author.

Over-delegation symptom: a customer notices the email feels slightly off. The follow-up costs an hour; the draft saved fifteen minutes.

## The decomposition move

When a task defaults to the middle band (delegability 2–4), the useful move is to decompose it. Most PM work is a compound of sub-tasks with different profiles:

- A **PRD** = (problem statement: 8) + (user journey: 7) + (acceptance criteria: 5) + (open trade-offs: 0).
- A **weekly stakeholder update** = (data summary: 8) + (project-by-project status: 7) + (headline framing: 3).
- A **user-interview synthesis** = (quote extraction: 8) + (clustering: 5) + (so-what framing: 1).
- A **competitive snapshot** = (change-log sweep: 7) + (specific-claim verification: 2) + (strategic read: 1).

Each sub-task is scored and routed separately. The high-scoring ones go to the model; the low-scoring ones stay with you. The combined artefact is produced faster than if you did all of it, and better than if you delegated all of it — because the two kinds of sub-task are getting the right treatment.

## Summary

- Defaults are a memory cache for the rubric under time pressure. They are starting points, not rules.
- The six task types most worth memorising: meeting recaps (delegate), evidence extraction (delegate), PRD drafts (delegate with care), roadmap memos (keep + completeness-check), competitive teardowns (delegate structure, verify claims), customer emails (edit).
- Compound artefacts should be scored at the section level; most PM artefacts contain sub-tasks with very different delegability scores.

Next: [Chapter 7 — Common Mistakes and What Mod-001 Does Not Cover](07-common-mistakes-and-whats-next.md).
