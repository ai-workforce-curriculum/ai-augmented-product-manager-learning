# Provenance: Raw-Quote Fidelity Per Finding

> **Chapter 3 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

This is the single most load-bearing habit of the module. Every finding carries a specific quote with a specific speaker and a specific timestamp. No exceptions, no "the users generally said", no themes that float free of the transcripts.

If you take one page of this module into your weekly practice, make it this one.

## The rule

> For every claim in a synthesis artifact, record the exact source span — who said it, where in the source, and the verbatim quote — before the claim is used anywhere downstream.

The format is boring and the discipline is what matters:

- **Who.** A participant handle (`P3`) or a ticket ID (`#TKT-1842`) or an anonymised author (`Author-SupportEng-2`). Not a role. Not "an interviewee." A specific entity you could point to again.
- **Where.** A transcript timestamp (`T:14:22`), a ticket URL, a Slack permalink, a page/line reference. Not "early in the conversation." Not "somewhere in the ticket queue."
- **The quote.** The exact words in quotation marks. Not a paraphrase. Not a summary of the quote. The quote as spoken or written, so the reader can pattern-match it against the source and see *either the same words or a mismatch*.

If any of the three is missing, the finding is **not provenance-backed**. Downstream artifacts cannot use it until it is, or it has to be dropped.

## Why this is the central discipline

Modular synthesis without provenance is the exact shape of the failure mode mod-001 named: **fluent output that passes a surface check and ships**. In discovery synthesis it looks like this — the model summarises five interviews into "users want faster onboarding", which reads reasonable, which nobody cross-checks against the transcripts, which shows up in a PRD, which engineering builds against, which turns out never to have been what the users actually said.

The verification habit from [mod-001 Chapter 5](../mod-001-the-delegation-decision/05-the-cost-of-verification.md) said: budget verification time *before* you delegate. Provenance is the same rule enforced on the artifact's shape. A finding that cites a specific quote is verifiable in thirty seconds (open the transcript at the timestamp, check the words). A finding that doesn't is a research project to check — which means in practice nobody checks it.

## What provenance looks like, in artifact form

**Unacceptable:**

> *"Users find the onboarding flow confusing and want it to be simpler."*

The sentence reads right. It is also unfalsifiable from the artifact alone. Did five users say this, or did the model generalise from one user's offhand comment? You can't tell. The engineer who implements against this has no way to interrogate it.

**Acceptable:**

> *"Three of five participants described the onboarding flow as 'confusing' — P1 (T:08:30) 'I had no idea what step I was on', P3 (T:11:00) 'it threw a term at me I had to google', P4 (T:14:20) 'I actually closed the tab and went to make coffee'. Two of the three abandoned the flow at that point; one recovered. The other two participants did not mention onboarding."*

Longer. Wordier. Also: falsifiable, defensible, tells you the strength of the evidence, flags the silent 2/5, and leaves the reader with specific quotes they can pattern-match against the transcripts.

The acceptable version is the one that survives the handoff to a brief.

## Common provenance failures in AI-assisted synthesis

The model will cheerfully violate this rule unless you *structure the prompt around it* and *verify the output structurally*, not by vibes.

### Failure 1: invented quotes

The model produces a plausible-sounding quote that is not in the transcript. This is the most dangerous failure because the quote looks right. Verification habit:

- **Spot-check 5-10 random quotes against the transcript.** If any are not literal substrings (or near-literal, allowing for filler-word cleanup), the whole artifact is suspect and needs a re-run with a stricter prompt.
- **Prefer prompts that force the model to return a character-level span** (start-and-end offsets in the transcript) rather than a free-text quote. When you ask the model to return a `(start, end, verbatim)` triple, you can programmatically verify `transcript[start:end] == verbatim` and reject outputs that fail.
- **Ask for 1-2 verbatim quotes per finding, not a paraphrase.** Paraphrases are where confabulation hides; verbatim quotes either pattern-match the transcript or don't.

### Failure 2: aggregated quotes without preserving who said what

The model blends two participants' quotes into one sentence attributed to no specific speaker. This is useless — you cannot check prevalence, cannot check segmentation, cannot tell if the "theme" is one chatty participant or a real pattern.

Insist on per-speaker attribution. If the artifact says "users mentioned X" rather than "P2 and P4 mentioned X; P1, P3, P5 did not", send it back.

### Failure 3: timestamps the model made up

Timestamps are especially easy to hallucinate because they're numeric and unverifiable without opening the transcript. If you asked for a timestamp and did not spot-check any, assume at least one is wrong.

The fix is the same as Failure 1 — ask for structured spans, verify programmatically where possible, spot-check manually where not. In audio transcription pipelines that produce word-level timestamps (Whisper's `--word_timestamps True`, Deepgram, AssemblyAI), the timestamps are reliable; ask the model to *copy* one that is present in the transcript rather than estimate.

### Failure 4: counter-evidence silently filtered

The model is trained to produce coherent summaries. Contradictions reduce coherence. So contradictions get dropped unless you explicitly ask for them.

The counter-evidence section in each artifact ([Chapter 2](02-the-three-artifacts.md)) is the structural fix. If your template has a mandatory "Counter-evidence" field and the model returns it empty, that is a signal to re-prompt — not a signal that there was no counter-evidence.

### Failure 5: the "based on the interviews" tell

Drafts that use the phrase "based on the interviews" or "across the participants" without citing specific participants are, in practice, almost always doing the general-synthesis move without provenance. Grep your own drafts for those phrases. Each hit is a finding that needs provenance appended or deletion.

## The 15-minute verification pass

For a five-interview synthesis, this is the pass that pays for itself every time:

1. Open the problem statement. Pick three findings — one from the top of the artifact, one from the middle, one from the counter-evidence section.
2. For each one, follow the chain down: problem statement → matrix row → per-interview summary line → transcript timestamp.
3. At the transcript, play the 20 seconds around the timestamp. Does the participant say what the chain claims they said, in roughly those words, with roughly that intent?

If any of the three chains breaks — the quote isn't there, the speaker is wrong, the intent is subtly different — the whole artifact gets a longer pass. If all three hold, you have a reasonable confidence floor on the rest.

Three checks, fifteen minutes. You are not reviewing the whole artifact. You are sampling the trail. The chain structure is what makes that sampling valid — if the links are sound in three random places, the artifact is probably sound in most places. If any one link is unsound, the whole thing is suspect.

## When the quote isn't verbatim-available

Not every input gives you an exact quote. Some cases and the honest conventions for each:

- **Shadowing notes** (Chapter 7) — the operator didn't say anything quotable; you observed a workflow. Cite the observation: *"Observation: P2 switched between three tools to complete step 4 (shadow note S2, 00:14:00)."* The format is the same discipline — who, where, what — just without the quote marks.
- **Interviewer-paraphrased notes** when the interviewer, not the model, summarised in-session. Tag it: *"Interviewer paraphrase (P3, T:11:40): the participant described the current export flow as 'honestly worthless'."* The reader can see which words are the participant's and which are the interviewer's summary.
- **Inferred signal from behaviour** — a ticket that was opened, escalated, closed with no customer reply. Cite the artifact (ticket ID + state transitions + dates), do not invent the customer's inner state. The inference belongs in the analysis sentence, not in the citation.

The rule generalises: **whatever the source is, cite it precisely enough that a reader could go back to it and judge the inference for themselves.** Verbatim quotes are the easiest case because the check is mechanical. The other cases need more words to meet the same bar.

## Tooling notes

- Transcription with word-level timestamps makes Failure 3 largely impossible — the timestamps are in the source, and the model is copying rather than estimating. Prefer it.
- Keep the transcripts in a path layout the artifact can link to (`transcripts/P3-2026-11-14.txt#L182`). Checking a timestamp should be one click, not an archaeological dig.
- A small verification script that reads the artifact, extracts `(speaker, timestamp, "quote")` tuples, and checks each against the transcript catches the invented-quote failure mode in seconds. If your team runs discovery at pace, write this once.
- Where you work in a tool that does the synthesis for you (Dovetail, Reduct, Grain, Notably, and similar), check what the tool stores for each AI-generated theme. If the "see sources" view shows actual transcript spans, the tool is doing the provenance work for you; if it shows a vague "this theme came from these interviews" list, you still owe the per-finding chain.<!-- needs-research: confirm the current provenance behaviour of named discovery tools before recommending by name in the paired solutions repo -->

## Summary

- Every finding = who + where + verbatim quote. Three fields, non-negotiable.
- The chain **problem statement → matrix → summary → transcript** is the shape that makes AI-accelerated synthesis safe.
- The five common failures (invented quote, aggregated speaker, hallucinated timestamp, dropped counter-evidence, "based on the interviews" without citation) are catchable by *shape-checks* on the artifact before you read it for content.
- The 15-minute three-chain verification pass is the minimum cost of using AI-accelerated synthesis responsibly.
- If a tool does provenance for you, let it; if not, you owe the discipline.

Next: [Chapter 4 — Synthesizing Interview Transcripts With AI](04-synthesizing-interviews.md).
