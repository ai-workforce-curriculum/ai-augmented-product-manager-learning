# Synthesizing Interview Transcripts With AI

> **Chapter 4 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

Now the workflow itself. You have five transcripts, each 30-60 minutes long, each with word-level timestamps. By the end of the day, you want the three artifacts from [Chapter 2](02-the-three-artifacts.md) — per-interview summaries, cross-interview matrix, problem-statement draft — with provenance intact.

The sequence matters. Do these in order, not in parallel.

## Step 0 — Prepare the inputs

Before the model touches anything:

- **One transcript per file**, consistently named (`P1-2026-11-14-45min.txt`), with the participant handle in the filename. A handle, not their name — provenance survives anonymisation.
- **Speaker labels fixed.** Most ASR tools (Whisper, Deepgram, AssemblyAI, Otter) produce `Speaker 0 / Speaker 1` labels. Fix these to `Interviewer` and `P{n}` before anything else. Models struggle to track speakers when the labels keep changing mid-transcript.
- **Word-level timestamps preserved.** This is what makes the timestamp citations in the output trustworthy ([Chapter 3](03-provenance-per-finding.md), Failure 3). If you only have per-utterance timestamps, note it — the citations in your artifacts will be less precise and the verification pass has to compensate.
- **One context sheet per project.** A short file the model sees with every call: the segment you're studying, the hypothesis you entered discovery with, the recruiting criteria, and the term glossary (what *your* team calls the thing the participants may call something else). This prevents the "the users want X" drift where the model rephrases the participants into your vocabulary.

Costs you ten minutes. Recovers hours.

## Step 1 — Per-interview summary

**Input:** one transcript + the context sheet.
**Output:** one summary file in the Chapter 2 template.
**Timing:** 1-2 minutes of model time; 10-15 minutes of your verification time.

### Prompting shape

Not a verbatim script — the point is the structure, not the words:

- **Give the model the full transcript.** Not chunks. You want it to see the arc of the conversation. Modern context windows comfortably fit a one-hour transcript many times over.
- **Give it the template.** The exact template from Chapter 2, with all the sections. Insist on **every** section, including the empty ones. An empty counter-evidence section comes back as "none found" and triggers a re-prompt; silently dropping the section is not allowed.
- **Demand the citation triple.** For every bullet: `participant handle, timestamp, verbatim quote in quotes`. Specify that the quote must be a literal substring of the transcript.
- **Ask for the top-of-mind items ranked by how often the participant returned to them**, not by what feels important in retrospect. Return-count is more honest than apparent-importance.
- **Explicitly ask for things the participant did *not* say** that you expected. "Things that did not come up" is the model's equivalent of silent counter-evidence; forcing it to produce the section brings those silences into the light.

### The verification pass (10-15 minutes)

In order, cheapest check first:

1. **Shape check.** Does the summary have every section? Are empty sections marked, not deleted? Ten seconds.
2. **Citation shape.** Does every bullet have `(P{n}, T:MM:SS, "quote")`? Any bullet missing one of the three goes back. Thirty seconds.
3. **Random spot-check.** Pick 3-5 quotes at random. Open the transcript at the timestamp. Is the quote actually there? This is where Failure 1 (invented quotes) dies. Three to five minutes.
4. **Did the summary flatten the arc?** The model loves to turn messy conversations into tidy problem statements. If the participant was frustrated-then-hopeful-then-resigned across the hour, does the summary reflect that, or does it read as one steady mood? Another five minutes with the transcript.
5. **Add anything the summary missed.** You were in the room; the model wasn't. If there was a tone, a hesitation, a thing the participant *almost* said, you have to add it. The model cannot.

Then move on.

### Why summaries first, matrix second

Two reasons. First, the summaries are the per-participant provenance layer; the matrix cites them. Writing the matrix before the summaries means the matrix cites nothing, which means the summaries get back-filled from the matrix, which is backwards (and reliably produces un-cited matrix cells).

Second, writing one summary is a self-contained verification task. You can do it, check it, close it, open the next one. Writing a matrix across five interviews is not — if anything is wrong, you have to re-open five transcripts. Order the work to fail fast.

## Step 2 — Cross-interview matrix

**Input:** the five per-interview summaries (not the raw transcripts — the summaries are already provenance-attached).
**Output:** the matrix in the Chapter 2 template.
**Timing:** 2-3 minutes of model time; 15-20 minutes of your reading + editing.

### Prompting shape

- Give the model **all five summaries at once.** It needs the cross-interview view to cluster.
- Ask it to **propose themes**, not to confirm themes you supply. A theme you suggest the model will find support for whether it's there or not — this is a form of leading the witness ([Rob Fitzpatrick, *The Mom Test*](resources.md#discovery-and-user-research-craft), extended to the model-as-interviewer). Let the model cluster first, then adjust.
- For each theme, demand **prevalence (which participants) and strength (how hard it hit)** as separate fields. Prevalence is the count; strength is the evidence intensity. [Chapter 2](02-the-three-artifacts.md#artifact-2--the-cross-interview-matrix) names why both matter.
- Demand that **every cell be a citation back to a summary**, not a paraphrase. The chain is `matrix cell → summary line → transcript timestamp`; if the matrix skips the middle link, you have lost the chain.
- Ask for **themes that appeared with some participants and were explicitly absent with others** to be flagged as segmentation signals. These are often the most actionable themes in the matrix; they deserve a scope exclusion in the problem statement rather than an average-across-everyone treatment.

### The verification pass

Order from cheapest to most expensive:

1. **Shape check.** Every cell is either a citation or an explicit `—`. Any paraphrased cells go back. Thirty seconds.
2. **Prevalence math.** The "prevalence" column should add up to the "which participants said this" list. Mechanical check. One minute.
3. **The five un-mentioned themes.** From your own memory of the interviews — not from the model's output — list five things you remember participants saying. Do they appear in the matrix? If one is missing, there is an under-coverage problem. (The matrix drops rare themes; the ones *you* remember are often the ones you need.) Five minutes.
4. **Theme over-merging.** Does any row combine two distinct things? "Onboarding is confusing and export is slow" is two rows. Split any cell that smuggles two findings.
5. **Theme over-splitting.** The opposite failure. Are two rows describing the same underlying thing in different words? Merge them if yes; the matrix gets noisier the more rows it has.

### A note on size

Five interviews produce a matrix with maybe 8-15 rows that matter. Twenty interviews produce 15-30 rows. If your matrix has 50+ rows, the model has over-split; cluster harder. If it has three rows, it has over-merged; split.

## Step 3 — Draft problem statement

**Input:** the matrix + the context sheet (the original hypothesis).
**Output:** the one-page problem statement from Chapter 2.
**Timing:** 3-5 minutes of model time; 30-45 minutes of your editing.

The model's draft is a starting point, not an output. The problem statement is the artifact the rest of the pipeline consumes — treat it as yours to defend.

### Prompting shape

- Give the model **the matrix, the context sheet, and your original hypothesis.** The hypothesis matters because the problem statement is a stance on it — reaffirmed, refined, or killed.
- Demand the template, every section, no omissions.
- Ask for **the counter-evidence section to be populated first**, before the main evidence. This flips the usual coherence pull. If the model struggles to fill counter-evidence, it is a signal the matrix lacks dissent — not a signal to proceed.
- Ask for the **"what would change this" section** — the Popper check. If the model cannot name an observation that would invalidate the statement, the statement is too vague.
- Specify that **every claim in the Evidence section cites a matrix row**, by name, not by paraphrase.

### What you do that the model cannot

The model will give you a draft that reads reasonable. Your editing pass adds four things the model cannot:

1. **The scope exclusions.** "Not for" is a judgment call about which adjacent segments you are deliberately choosing not to serve. The model can suggest candidates; you pick, and the reasoning is yours.
2. **The decision ask.** A problem statement often implies a decision for a reader — "we should build this, we should kill this, we should run one more round." State the implication. The model will not, because it does not know what is at stake for your team.
3. **The sharpening.** The sentence "users want faster onboarding" is a model draft. The sentence "new paid users on mobile Android abandon at the email-verification step; the two participants who recovered both used an incognito tab and a second email" is a PM. The model can get you partway. The specificity is yours.
4. **The "I was wrong" paragraph** when you were. Discovery routinely overturns the hypothesis you entered with. If it did, say so in the artifact. The model will not, because fluent output defaults to coherence with whatever framing you gave it.

### The verification pass

- Every claim in Evidence cites a matrix row. Five minutes.
- Pick three claims at random and run the three-chain verification from [Chapter 3](03-provenance-per-finding.md): problem statement → matrix → summary → transcript. Fifteen minutes.
- The counter-evidence section is not empty. If it is, write it from the matrix's low-prevalence rows and segment-split rows.
- Read the one-sentence problem statement out loud. If it is not falsifiable, sharpen.

## Full pipeline cost

For five 45-minute interviews, this sequence takes **three to five hours end-to-end**, not days. Of that:

- Transcription + prep: ~15 minutes.
- Five per-interview summaries, each 1-2 min model + 10-15 min verification: ~75 minutes.
- Matrix: ~25 minutes.
- Problem statement: ~40 minutes.
- Buffer for the re-runs that will happen when verification fails on something.

The model does the typing. You do the triage, the verification, and the sharpening. That ratio — model-fast on the mechanical work, human-slow on the judgment and the checks — is what AI-native-speed discovery looks like when done honestly.

## Prompts to borrow

Three prompt shapes to reach for directly. These are *shapes*, not final text — adapt the specifics.

**Per-interview summary:**

> You are summarising a user interview transcript. Follow the template below exactly, filling in every section — if a section genuinely has no content, write "None observed" rather than deleting the section. For every finding, cite: (participant handle, transcript timestamp, verbatim quote in quotes). The quote must be a literal substring of the transcript. Rank Top-of-mind problems by how many times the participant returned to that topic, not by apparent importance. Include a section listing things the participant did NOT mention that a reader familiar with this product might expect.
>
> [Context sheet]
> [Template]
> [Transcript]

**Cross-interview matrix:**

> You are clustering themes across five user interview summaries. Propose themes yourself; do not import themes from the context sheet. For each theme, produce: (a) which participants it appeared with, citing summary line references; (b) which participants did not mention it, as explicit `—` entries; (c) prevalence as a count out of participants; (d) strength as a one-line judgment on evidence intensity. Themes that appear with some participants and are explicitly absent with others should be tagged as potential segmentation signals.

**Problem statement:**

> You are drafting a one-page problem statement from a cross-interview matrix. Follow the template exactly. Populate the "Counter-evidence we considered" section first. Every claim in the Evidence section must cite a matrix row by name. Include a "What would change this" section naming an observation that, if true, would invalidate the statement. If the matrix evidence does not support a clean one-sentence problem statement, say so and recommend the next discovery move rather than forcing a statement.

Each prompt is explicit about: the shape, the provenance, and the failure mode to resist (silent counter-evidence drop, invented quotes, pressure-to-coherence). The prompt is the brief, and a model without a brief will drift toward the easy answer.

## Summary

- Order: per-interview summaries → cross-interview matrix → problem statement. Never the other way.
- Each step is two passes: the model's draft, then your verification. The verification is where the craft lives.
- Spend your minutes on the judgment moves the model cannot make: scope exclusions, sharpening, the "I was wrong" paragraph.
- The 15-minute provenance check from [Chapter 3](03-provenance-per-finding.md) is the minimum non-negotiable before anything leaves the three-artifact pipeline.
- Five 45-minute interviews to pod-ready problem statement in 3-5 hours is the realistic bar — not two hours, not two weeks.

Next: [Chapter 5 — Mining Support Tickets and Operator Threads](05-mining-tickets-and-threads.md).
