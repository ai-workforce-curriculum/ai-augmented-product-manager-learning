# The Build-vs-Buy Call for AI Capabilities

> **Chapter 5 of 7 · Module 05: AI Product Strategy and Roadmap**

Every bet on the roadmap depends on at least one AI *capability* — summarisation, classification, retrieval, speech-to-text, image generation, agentic tool use. For each capability, the PM has a choice: call a frontier API, fine-tune on a base, train a small specialised model in-house, or route to a specialised vendor. The choice is a strategic bet of its own. This chapter is the rubric for making it.

## Motivation

The build-vs-buy call is not a one-time call. It gets relitigated every time a frontier model releases, every time a vendor shifts pricing, and every time your eval harness surfaces a regression. If the roadmap depends on "we'll figure it out," it will be figured out under duress during a quarterly review, not during planning.

Making the call deliberately in advance does three things: (a) it sizes the infra budget honestly for chapter 4, (b) it names the lock-in you are taking on, and (c) it gives you a trigger for revisiting — so the next model release does not force a six-week scramble.

## The four buckets

| Bucket | What it is | When it wins | What it locks in |
|---|---|---|---|
| **A — Frontier API** | A general-purpose model from a frontier provider, called over an API | You need near-SOTA capability; you don't have proprietary data; time-to-market matters | Vendor leverage (pricing, deprecation, availability); SLA and data-handling as published; capability ceiling = whatever the vendor ships next |
| **B — Fine-tune** | Adapter/LoRA/instruction fine-tune on an open or hosted base model | You have data an off-the-shelf model can't see; voice or domain style needs tight control; your eval shows the base model is close but not there | Training-pipeline debt; re-fine-tune cycle on each base refresh; model-ops cost; possible dependency on the open-weight ecosystem's trajectory |
| **C — Small specialised model** | In-house trained on your data for one narrow task | High-volume, narrow task; latency and per-call cost are product constraints; the model *is* the product; the data advantage is durable | Full model-ops burden (training, serving, monitoring); labelling pipeline; specialist hiring; longer time-to-first-run; best long-term cost at scale when it fits |
| **D — Specialised vendor** | A company whose product is this one capability (OCR, STT, translation, recommendations, detection, moderation) | The capability is commoditised, matured against your use case, and not a differentiator for you | Vendor contract; integration surface risk; usually the right call for commoditised capabilities, wrong for strategic ones |

Four observations before the rubric.

- **A is the default unless there is a reason to leave it.** Frontier APIs are where most tier-1 and many tier-2 bets land. The buckets below exist because sometimes A does not win.
- **B is the second resort, not the first.** PMs who have not shipped a fine-tune before systematically under-estimate how far prompting plus retrieval plus a long-context window carries you on bucket A. Fine-tune when you have *evidence* the base model is a specific kind of wrong on your task, not when you suspect it might be.
- **C is a specialist bucket.** Small specialised models are the right call for a narrow class of problems (very high volume, tight latency, stable task) and the wrong call for most product capabilities a PM at this level touches. Do not reach for C because it sounds impressive.
- **D is the honest-cost bucket for commoditised capabilities.** OCR, STT, translation, image moderation — the market has specialists who have spent years on them. Routing to one of them is usually cheaper and more reliable than building your own.

## The five-axis rubric

Score the capability on five axes, 1-3.

### Axis 1 — Capability frontier distance

How close to state-of-the-art does the capability need to be?

- **3 — Right at the frontier.** The product only works if the model is as good as the best thing shipping this year. Advanced agentic tool use, long-context reasoning, novel multimodal tasks.
- **2 — Comfortably within the frontier.** Last year's models would do the job; this year's are just more reliable. Most drafting, summarising, classification into complex taxonomies.
- **1 — Well-understood task, matured in the market.** Classical OCR, speech-to-text, translation into common language pairs, embedding-based retrieval.

**Interpretation.** 3 → A. 2 → A or B. 1 → D is live; A is overkill.

### Axis 2 — Data advantage

Do you have proprietary data a generic model has not seen?

- **3 — Yes, durably.** Years of task-specific interactions, hand-labelled corner cases, a style guide the model should internalise. The data is yours and does not leak to a competitor the next quarter.
- **2 — Some, but it's prompt-paste-able.** A few hundred examples that fit in a long context or a RAG index.
- **1 — None that a generic model couldn't learn in a shot.** The task is domain-generic; your data is not a moat.

**Interpretation.** 3 → B or C get interesting. 2 → A with retrieval is usually enough. 1 → A or D.

### Axis 3 — Differentiation

Is the model itself part of the product?

- **3 — Yes.** The model's behaviour is a user-visible differentiator. A domain-specific voice, a safety profile competitors cannot match, a response style users come for.
- **2 — Mixed.** The model is a load-bearing ingredient but not the differentiator. Competitors could match the capability by swapping to the same bucket.
- **1 — No.** The model is a utility; swapping it for a different provider would not change the product's positioning.

**Interpretation.** 3 → B or C (the behaviour is yours). 2 → A, with investment in the surrounding UX as the real differentiator. 1 → A or D.

### Axis 4 — Cost / latency sensitivity per call

Is per-run economics or latency a product constraint?

- **3 — Yes, decisively.** Sub-100-ms latency requirement, or per-call cost needs to be an order of magnitude below frontier-API pricing at scale.
- **2 — It matters at scale.** Costs sting at projected volume; latency is user-visible but not product-breaking.
- **1 — Low volume; latency-tolerant.** The bet works even at the top of the frontier-API price list.

**Interpretation.** 3 → C or D (smaller, specialised models usually win on latency/cost). 2 → A with a routing layer that sends easy cases to a smaller model; sometimes B. 1 → A.

### Axis 5 — Governance / data-boundary constraints

Can the data leave the trust boundary (customer-owned, regulated, sovereign)?

- **3 — No, hard constraint.** Data cannot leave the customer's tenant, your SOC-2 boundary, or the region. Specific regulatory regime applies (healthcare, finance, defence, public sector).
- **2 — Depends on data-handling terms and the vendor's audit posture.** You can go to a vendor with the right agreement, but the diligence is non-trivial.
- **1 — Any provider is fine.** No PII, no regulated data, no strategic customer sensitivity.

**Interpretation.** 3 → B or C on your own infra with open weights; sometimes a vendor with a VPC/dedicated-tenant mode. 2 → A with the right contract, or B/C if diligence is cheaper than the contract review. 1 → any bucket.

Detailed regulatory framing (EU AI Act product obligations, NIST AI RMF product-scope reads, disclosure norms) lives in [mod-009](../mod-009-responsible-ai-at-product-scope/README.md). This chapter only needs the axis.

### Reading the scores together

A simple default: look at the highest-scoring axis and let it nominate the bucket. If two axes nominate different buckets, read the capability as borderline and pick the bucket that minimises lock-in you cannot easily reverse.

```
axis 1 = 3        → A
axis 2 = 3        → B or C
axis 3 = 3        → B or C
axis 4 = 3        → C or D
axis 5 = 3        → B or C (on your infra) or a dedicated-tenant D
```

Two bets with the same bucket can still differ sharply on which axes drove the call. Writing the driver down keeps the decision auditable when the trigger for revisiting fires six months later.

## What each bucket locks in

The bucket you pick carries forward. Before committing, name the lock-in explicitly.

**A — Frontier API.** Pricing can change without warning. Models can deprecate. Behaviour can shift under you when the provider updates the backing model, even at the same version string. The capability ceiling is whatever the provider ships next — you get the upgrades for free, but you cannot steer them. Data-handling is on the provider's terms as published.

**B — Fine-tune.** You own the adapter and (often) the training data. You do not own the base model; when the base is refreshed, you re-fine-tune or stay on an aging base. Model-ops cost is ongoing. The training-data pipeline becomes a second product — if the pipeline degrades, the model degrades.

**C — Small specialised model.** Full ownership and full responsibility. You own the training, the serving infrastructure, the monitoring, the incident response, the specialist hiring. Long-term cost per call is often the lowest. Time-to-first-run is the longest.

**D — Specialised vendor.** The vendor's product trajectory is now part of your product trajectory. If they raise prices or get acquired, you have a procurement problem, not a research project. Integration surface is the hidden cost — SDKs, auth, observability integrations, and the engineer time to keep them current.

**Common blind spot.** Teams pricing A against C for a new capability often price the capability but not the *cost of being locked in to A*. Build the lock-in into the risk-cost axis from [Chapter 4](04-sequencing-bets-across-the-continuum.md); it is a real ongoing cost, not a one-time one.

## Worked example — a release-notes-draft capability

A B2B SaaS product ships release notes to customers every two weeks. Today, an engineering manager hand-writes them from the commit log; it takes a day per cycle and the backlog of unshipped notes is three weeks deep.

Capability: *generate a first-draft release notes document from the commit log, with a human review before publishing.*

Score:

| Axis | Score | Reasoning |
|---|---|---|
| Frontier distance | 2 | Current frontier models summarise commit logs well; last year's models mostly did too. |
| Data advantage | 2 | Some prior release notes in our voice; small corpus. Pastes in context fine. |
| Differentiation | 1 | Release notes are a hygiene artefact, not a competitive surface. |
| Cost / latency | 1 | Low volume (one draft per two weeks); latency irrelevant. |
| Governance | 1 | Public artefact; commit messages do not contain customer data. |

**Verdict: bucket A (frontier API).** Reasoning: no axis is pointing at a bucket other than A. The small voice-corpus can live in the prompt; fine-tune is overkill; a specialised vendor does not exist for this task at the product level. The ongoing lock-in to A is tolerable because the capability is cheap to re-point at a different provider.

**When this might escalate to bucket B.** If voice-fidelity turns out to matter (customers complain the notes do not sound like us), and a prompt-plus-few-shot approach has measurably hit a ceiling, a fine-tune on our historical release notes becomes defensible. Not before.

## Counter-example — on-device transcription in a regulated industry

A medical-record product offers doctor-patient conversation transcription that must stay on the hospital's infrastructure.

| Axis | Score | Reasoning |
|---|---|---|
| Frontier distance | 1 | STT is a mature capability. |
| Data advantage | 2 | Specialist vocabulary and acoustics matter. |
| Differentiation | 2 | Transcription quality is a key feature, but not the only one. |
| Cost / latency | 3 | Real-time or near-real-time on-device. |
| Governance | 3 | Hard constraint; data cannot leave the hospital tenant. |

**Verdict: bucket D (specialised vendor with on-device/VPC deployment) or bucket C (small specialised model on our own infra).** Not A — governance forbids. Not B — fine-tuning a general-purpose foundation model for STT is harder and less reliable than reaching for the mature STT specialists. The call between C and D is then a time-to-market vs. long-term-cost question.

**Lock-in to name.** If D, the vendor's deployment story on hospital tenants is now part of our product story. If C, the specialist-hiring and model-ops burden is part of our engineering plan.

## Triggers for revisiting

Build-vs-buy is not final. Name the triggers that would force a re-evaluation; put them on the quarterly brief from [Chapter 6](06-industry-watch-as-a-strategy-input.md).

- **Price shift.** Provider raises per-call pricing by more than N%. Re-score axis 4.
- **Deprecation.** Provider announces end-of-life for the model version on which the bet depends. Non-negotiable trigger.
- **Capability frontier moves.** A new frontier model demonstrably does the task a tier better. Re-score axis 1; sometimes this is the signal to move *toward* A, not away from it.
- **Regulatory change.** A new obligation makes the current bucket untenable (e.g., data-locality requirement). Re-score axis 5.
- **Eval drift.** The eval harness ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) shows an unexplained quality drop that correlates with a provider-side change. Trigger a re-eval across buckets.
- **Team ops maturity.** The team grows a sustained ML-ops function. Buckets B and C open up.

## Two traps

### Trap 1 — Fine-tuning too early

The seductive mistake. The prompt looks long; the retrieval is finicky; the team is tempted to "fix it with fine-tuning." Usually the prompt was not the bottleneck — retrieval quality, data labelling, or eval design was.

**Rule of thumb.** Do not fine-tune until (a) you have an eval that reliably distinguishes "good enough" from "not yet," (b) the eval has flagged a specific, stable failure mode the base model cannot fix with prompting, and (c) you have at least a few hundred clean labelled examples. Without those, fine-tuning is expensive placebo.

### Trap 2 — Lock-in blind spot

Teams on bucket A often assume the integration is portable because the API shape looks similar across providers. It is not. Prompts that work on one provider break on another; tool-calling schemas differ in subtle ways; safety classifiers and refusal patterns diverge.

**Mitigation.** Build the integration as if swapping providers is a weeks job, not a quarter job:

- Abstract the prompt interface — keep prompts in versioned files, not inlined in code.
- Keep tool-calling schemas provider-neutral where possible.
- Invest in the eval harness ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) so a provider swap is a comparison, not a hope.
- Keep retrieval and routing layers provider-agnostic.

None of this is free, but it pays for itself the first time a trigger fires.

## Summary

- Four buckets: **frontier API (A)**, **fine-tune (B)**, **small specialised model (C)**, **specialised vendor (D)**. A is the default; the others exist because sometimes A does not win.
- Five axes to score each capability: frontier distance, data advantage, differentiation, cost/latency sensitivity, governance.
- Each bucket locks something in. Name it. Build the lock-in into the risk-cost column of the bet (chapter 4).
- Two traps: fine-tune too early, and assume frontier-API integrations are more portable than they are.
- Build-vs-buy is not final. Name the revisit triggers; wire them into the industry-watch brief (chapter 6).

Next: [Chapter 6 — Industry Watch as a Strategy Input](06-industry-watch-as-a-strategy-input.md).
