# Interview Ethics and Consent for AI-Assisted Capture

> **Chapter 8 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

A 2026 participant — especially a sophisticated B2B user — will ask whether their audio leaves the room. Having an answer is table stakes. Having the answer ready, in writing, with a specific data-handling note, is professional practice.

This chapter is the ethics surface for AI-assisted capture. It is deliberately shorter than the others because the content is small, but it is a mandatory prerequisite to running any of the workflows in Chapters 4-7.

## Why this chapter exists

Three things shifted at once around 2023-2026:

1. **Transcription is default-on and often cloud-hosted.** Zoom's auto-transcribe, Google Meet's auto-transcribe, Otter, Fireflies, Grain, Fathom — tools your calendar stack may have been auto-enabling for months. Your participant notices the "This meeting is being recorded and transcribed" banner.
2. **Model inference happens somewhere.** When you paste a transcript into a model's chat interface, the content goes to that provider's infrastructure. Where exactly, under what retention policy, trained-on-or-not, logged-or-not — depends on the vendor plan.
3. **Participant literacy is rising.** Enterprise users have legal departments. Consumer users have read a news article about AI training data. "Will this be used to train a model?" is a question that is actually asked now.

If you have not thought through the answers before the session, you'll freelance them under time pressure. Participants hear "um" and lose trust. Have the artifact ready.

## The three surfaces to design

### Surface 1 — The spoken consent script

What you say at the top of the session, before the real talk starts. 60-90 seconds, read verbatim the first few times until you internalise it.

Template:

> *"Thank you for taking the time today. Before we start, a few things I want to make sure we're aligned on. This session is being [recorded / not recorded]. If recorded, the recording is stored [where] for [how long], it is used [for what purposes], and it is [or is not] used to train AI models. We [will / will not] transcribe the session automatically; the transcription is processed [by what tool] and stored [where].*
>
> *The transcript and any notes I take will be used internally at [company] by the product and design team to improve [the product]. Your name and company will [not appear in any artifact we produce / appear only if you've told us explicitly it's okay].*
>
> *You can ask me to stop recording at any point, including retroactively — if you say something and want it off the record, just tell me and we'll strike it from the transcript. You can also ask to see the transcript before we use it, and withdraw consent after the fact at [contact method].*
>
> *Any questions before we get into it?"*

Four features matter:

- **It is specific.** "Stored on our Zoom tenant for 60 days" beats "stored securely." The participant can repeat the specifics to their legal team; they can't repeat vague reassurance.
- **Training is named explicitly.** The question is being asked even when it isn't spoken. Answering it before the participant has to ask is a trust move.
- **Right to withdraw is named**, and the contact method is real. If you don't have a real process for redacting a transcript after the session, don't offer it in the script.
- **The participant is invited to question.** "Any questions before we get into it?" lowers the barrier; omitting it signals the script was a formality rather than a conversation.

### Surface 2 — The written consent artifact

A one-page document the participant signs or acknowledges by email before the session. More durable than the spoken script; fills in the detail your legal/compliance team cares about. Template fields:

```markdown
# Research participation consent — [Study name] — [Date]

**Participant.** [Handle or identifier the participant chose.]
**Researcher.** [Your name and role.]
**Organisation.** [Company.]

## What this study is
[1-2 sentences. The honest version — "we are trying to understand how teams like
yours handle [workflow]" — not a sales pitch.]

## What we are capturing
- [Audio recording / video recording / written notes only — pick one, be specific.]
- [Automated transcription will / will not be used. Specific tool named.]
- [AI-assisted summarisation will / will not be used. Specific tools named.]
- [Any screen-recorded portions, if applicable.]

## Where the captured material is stored
- [Specific storage location — your drive, your research platform, your vendor.]
- [Retention period — how long it is kept, when it is deleted.]
- [Who at the organisation can access it.]

## Whether the captured material is used for AI training
[Direct yes/no for each tool in the pipeline. Transcription tool. Summarisation
model. Any vendor you fed the transcript to.]

## What will be produced from this session
- [Internal research artifact — the per-interview summary, the matrix.]
- [Any material that may be used publicly, with or without attribution.]
- [Material that will be anonymised (which fields are stripped).]

## Your rights
- You may stop the session at any time with no consequence.
- You may ask that any part of the session be marked off-the-record and deleted
  from the transcript before processing.
- You may withdraw consent after the session by emailing [contact]. The transcript
  and any artifacts derived from your session will be deleted within [N] business days.
- You may ask to see the transcript before it is used.

## Acknowledgement
By signing / replying to this email with "consent acknowledged", you confirm that you
understand the above and consent to participate on these terms.

Signature / email reply: __________________    Date: __________
```

This is not a legal contract — if your organisation has a legal team, they will provide a vetted version. This is the practitioner-level artifact that keeps the ethics surface explicit when a formal contract doesn't exist. In regulated-industry work (healthcare, finance, education), **your legal / privacy / compliance function must own this** and you consume what they give you; do not write your own consent artifact for a HIPAA-covered conversation.

### Surface 3 — The data-handling note (internal)

A short internal note that lives next to the consent artifact. Who can see the raw data, where it lives, when it gets deleted, which tools processed it. Not shared with the participant, but the artifact that lets you answer their follow-up questions six months later and the artifact an auditor will ask for.

Template fields:

- **Study identifier** and date.
- **Participants** (handles only).
- **Capture tools** used (recorder, transcriber) with versions.
- **Processing tools** used (summarisation model, provider, data-handling tier) with versions and retention commitments.
- **Storage** — specific paths and permission scopes.
- **Access list** — who can read the raw data.
- **Retention schedule** — when each artifact is deleted.
- **Scrubbing** — what PII scrubbing was applied to what inputs (see [Chapter 5](05-mining-tickets-and-threads.md)).
- **Known deviations** — anything that happened in the session that didn't match the consent artifact (participant asked something to be off the record; a recording failed and was re-captured from memory; and so on).

Six months from now, when a participant emails to withdraw consent, this is the file you reach for to find every artifact that needs to be redacted.

## The decision list to settle before you run anything

These are the specific questions the ethics surface is going to ask you to have answered. Settle them in writing *before* your first session, not in the moment.

- **Does audio leave the device?** If using Zoom's cloud recording, the audio is on Zoom's infrastructure. If using a local recorder that only uploads a transcript to a model API, the audio never leaves the device but the transcript does. If using an AI notetaker app, the audio *and* possibly the transcript are on that vendor's infrastructure, with whatever retention they have in their terms.
- **Is the transcript used to train models?** Default settings for most consumer-grade tools: sometimes yes. Default settings for enterprise plans: usually no. Check the specific plan terms; "no training" is not universal and changes between tiers.
- **What is the retention?** Days, months, "indefinite until you delete"? If you cannot delete on request, you have an ethics gap — do not offer withdrawal in the script.
- **Who at your organisation can read it?** If "anyone with the link," that is not a credential model. Pick a storage system with audit-able access controls.
- **Where is "where"?** For international participants, data residency matters. An EU participant whose audio ends up on a US provider is a GDPR surface; depending on the contract and the data categories, this may or may not be fine. Consult your legal function; do not freelance.<!-- needs-research: confirm current cross-border transfer status (adequacy decisions, standard contractual clauses) for major transcription/AI vendors before citing specifics in the solutions repo -->
- **What about the follow-up emails?** Consent to one session does not consent to indefinite follow-up. State the limit explicitly if there is a research panel or longitudinal study assumption.

## On-the-record vs. off-the-record

A good interview develops moments where the participant lowers their guard and tells you something they probably shouldn't have. The craft move is to recognise it and offer the off-the-record option in the moment:

> *"That's really useful — can I check: do you want that on or off the record?"*

If off, you strike the segment from the transcript before any synthesis pass runs, note the strike in the data-handling note, and if your model has already seen it, consider re-running the per-interview summary pass against the redacted transcript to avoid downstream leakage.

Participants who are offered this option trust you more and tend to share more. The move costs you nothing and buys professional credibility.

## What to do when the consent is thin

Sometimes you inherit a session someone else captured, or a participant signed a boilerplate consent that doesn't cover what you want to do. Honest moves:

- **Use the material at the level the consent covered.** If the consent covered "internal research use," you can use it for an internal artifact. You cannot quote it in an external blog post. The consent sets the ceiling; do not exceed it.
- **Re-consent if the use changes.** If you now want to use a session for a public artifact, email the participant, explain the new use, ask for explicit consent. If they decline, honour the decline.
- **When in doubt, ask.** The participant is the authority on what they consented to. If you're uncertain whether a use case fits, ask them. The marginal awkwardness of the email is cheaper than the actual breach.

## The product-scope framing (where this sits in the track)

This chapter is the discovery-scope treatment of consent and data-handling. The *product-scope* treatment — how an AI feature you build discloses to end users that it is AI, how it handles user-generated content with respect to training, how it fits NIST AI RMF and EU AI Act expectations — lives in **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md)**. The two chapters compose: you cannot build a trustworthy AI feature on top of research that was captured untrustworthily.

If your organisation has an AI governance function, they own the organisation-wide policy on both. Consume it; do not freelance.

## Summary

- Three artifacts to produce: a spoken consent script (60-90 seconds, specific not vague), a written consent note (one page, signed/acknowledged), a data-handling note (internal, audit-ready).
- The participant *will* ask — explicitly or implicitly — whether audio leaves the room, whether the transcript trains a model, how long it is kept, and whether they can withdraw. Know the answers in writing before the session starts.
- Offer off-the-record in the moment when the participant drifts into sensitive territory. Honour the strike.
- Regulated-industry work (healthcare, finance, education) requires your legal/compliance function; do not freelance.
- Consent sets the ceiling on use; re-consent if the use changes.
- Product-scope responsible-AI framing lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).

Next: [Chapter 9 — Common Mistakes and What Mod-008 Does Not Cover](09-common-mistakes-and-whats-next.md).
