# Exercise 04: Write the Industry-Watch Brief Your Team Can Act On

**Module:** [Module 05: AI Product Strategy and Roadmap](../README.md) · **Time:** 2 hours · **Output:** a one-page quarterly brief with primary-source citations and action items tied to a specific bet

## Problem statement

The industry-watch loop from [Chapter 6](../06-industry-watch-as-a-strategy-input.md) only pays its cost when it produces an artefact the team reads and acts on. Reading model cards and pricing pages privately is useful but invisible; the deliverable is the quarterly brief itself. This exercise is to write one.

You are not trying to be comprehensive. You are trying to produce three artefacts:

- A one-page quarterly brief with four sections: changed-since-last-time, so-what-for-our-roadmap, action items, appendix of sources.
- Factual deltas cited to primary sources — model cards, provider pricing pages, regulator publications. No tweets, no vendor marketing before shipped product, no "sources say" pieces.
- At least one action item tied to a specific bet from your own roadmap (ideally a bet from [Exercise 02](exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md)).

The brief fits on a page. The constraint is part of the discipline.

## Prerequisites

- You have read [Chapter 6 — Industry Watch as a Strategy Input](../06-industry-watch-as-a-strategy-input.md). You know the five categories to track, the three categories to ignore, and the three signal filters.
- Ideally you have completed [Exercise 02](exercise-02-sequence-three-ai-bets-with-eval-success-criteria.md). The bets you sequenced there are the natural targets for the brief's action items.
- [Mod-007](../../mod-007-llm-technical-fluency-for-pms/README.md) is a parallel reference if you cannot yet read a model card without hand-waving. A brief that cannot read primary sources turns into a hype-cycle feed.
- Pick the quarter you are writing for. If this is the first brief, you are writing about "what has changed in the frontier since roughly ninety days ago." If you are continuing an existing brief, name the prior brief's date so the delta is anchored.

## Steps

1. **Pick the product surface the brief is for.** A single surface, the same one you used in exercise 02 if possible. The brief is not a general industry update; it is specifically about what changed for *this* surface.
2. **Set the brief's audience.** The team: engineering, design, applied AI / ML engineering, PM leadership. Write for people who will read it once and then act or not. If the audience is you, you are writing a private notebook, not a brief — and the discipline of the exercise is lost.
3. **Gather the raw material from primary sources.** Over the last roughly ninety days:
   - Frontier model releases (model cards, release notes, published capability deltas)
   - Pricing and context-window shifts (provider pricing pages)
   - Benchmark moves (with heavy skepticism — see chapter 6)
   - Provider deprecations and SLA changes (deprecation schedules, trust centers)
   - Regulatory and policy signals (regulator publications, bar-association bulletins)
   Keep a scratch list of ten to twenty items.
4. **Apply the three signal filters.** For each item on the scratch list:
   - **Filter 1:** Does it move the capability frontier for *my* task? (Can you name an eval case from [Mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) it would move?)
   - **Filter 2:** Does it change the economics of a bet we have?
   - **Filter 3:** Does it change what a competitor can do cheaply enough to matter?
   Items that survive one or more filters go into the brief body; items that fail all three go into the appendix with one line or get dropped entirely.
5. **Write "Changed since last time."** Three to five bullets. Each bullet is a factual delta with a citation to a primary source, a date, and specifics. Not "models got better" — "Provider X published model version Y on [date]; context window expanded from N to M tokens; per-input-token price changed from A to B."
6. **Write "So what for our roadmap."** One to three bullets. Each names a specific bet from your roadmap by name and the implied move. Not generic framings. "Bet 'Support ticket deflection at tier 2' assumed a two-stage retrieval chain for context length; the context expansion makes a single-call variant feasible; potential infra-cost reduction." The "so what" without a named bet is a newsletter, not a brief.
7. **Write "Action items."** Zero to three. Each is concrete, owned, and dated. "Spike the single-call retrieval variant in the next two weeks; compare on held-out eval; decision by [date]." Zero action items in a quarter is a legitimate outcome — write it as such if nothing in your roadmap needs to change.
8. **Write the "Appendix: sources."** One line each: source, date, URL (or stable reference). Items that failed the filters but you want to keep around can also live here with one line of context.
9. **Fit it on a page.** If it is longer than a page, cut the "so what" and "action items" first; the appendix can spill onto a second page if it must.

## Starter guidance

- **Sources first, hot takes never.** A brief whose deltas cannot be cited to a primary source will decay into vibes within one cycle. Start the exercise by gathering the primary sources; write the analysis around them, not the other way around.
- **The filters are strict on purpose.** Chapter 6 lists what *not* to include; apply it. If an item does not survive the three filters, it is appendix at best and noise at worst. Discipline the filter, not the brief.
- **"So what" bullets must name a bet.** This is the test of whether the brief is strategic or informational. Informational is fine — it belongs in a group chat, not in the brief.
- **Resist the urge to be exciting.** The right brief this quarter might be "the frontier moved; here are the deltas; none of our bets need to change." Writing that boring brief is harder than it looks and more honest than a forced action item.
- **Date-stamp everything.** The brief is a time capsule. The delta is only meaningful with a date on it.
- **Audit the "so what" claims.** Each "so what" bullet claims a bet-level implication from a primary-source delta. Walk the chain: does the delta really move the economics of the bet, or did you want it to? If you cannot defend the chain to the eng lead, drop the bullet.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **The brief fits on one page** (plus a longer appendix if needed).
- **"Changed since last time" has three to five bullets, each factually verifiable against a cited primary source.** Not "models got better." Each bullet names a specific provider, model, date, and the measurable change.
- **"So what" bullets each name a specific bet from the roadmap.** Generic industry framings fail the acceptance check.
- **At least one action item is attached to a real bet.** Concrete, owned, dated. If your roadmap does not include the bet named in the action item, make one up that is believable for the surface — and keep it consistent.
- **The three signal filters have been applied.** Bullets that fail the filters are not in the body; they are in the appendix (or dropped).
- **The brief is written for the team.** If the eng lead and designer cannot act on it, it is a private notebook and the exercise did not happen.
- **Primary sources only.** Tweets, vendor marketing before shipped product, and "sources say" pieces do not count. Model cards, provider pricing pages, regulator publications, and reproduced benchmark releases do.

## Stretch goals

- **Publish the brief.** In Notion, Slack, Google Docs — wherever your team reads briefs. Log reactions the following week. Whether the team actually acted is more informative than any one brief's content.
- **Write the counter-brief.** What would the brief have said if you had written it *last* quarter, and what have you learned about your calibration since? Even a two-paragraph retrospective is useful.
- **Write the brief's implication for the most-at-risk tier-3 bet.** Of all your long-term bets, which is most exposed to a frontier shift this quarter? One paragraph on the exposure and the response.
- **Wire the revisit triggers from [Exercise 03](exercise-03-build-vs-buy-decision-for-one-ai-capability.md) into the brief.** Each build-vs-buy call you have committed to has a trigger that could fire on signals the brief surfaces. Make the connection explicit: the appendix should enumerate the triggers that are "live" this quarter.

## Keep it

Save the brief. In a quarter, write the next one and reference this one by date. The brief's value compounds: by the third or fourth cycle, your team is reading a trend — not an announcement — and the roadmap updates feel incremental rather than reactive.

The watch loop is one of the few PM crafts whose cost structure is almost entirely in the discipline of showing up. Showing up is the exercise; the artefact is the forcing function.
