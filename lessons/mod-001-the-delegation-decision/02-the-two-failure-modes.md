# The Two Failure Modes

> **Chapter 2 of 7 · Module 01: The Delegation Decision**

Teams fail at the delegation call in opposite directions, and often in the same week. Both failures are **invisible from inside them**. That is the uncomfortable part: the symptoms do not feel like mistakes while you are making them.

## Over-delegate

**Definition.** You hand the model work it isn't equipped for — a decision that needs judgment about people you know, a claim that depends on domain evidence you didn't supply, a synthesis across context the model cannot see.

**What it feels like in the moment.** Fast. The model returns a fluent, well-structured output in two minutes. It reads right. You paste it, ship it, move on. Your throughput for the week looks great.

**The specific symptoms in a PM's week.**

- A roadmap trade-off memo that reads like you wrote it but misses the political constraint that makes one of the options a non-starter. Nobody catches it until the next steering review.
- A competitive one-pager with a specific-sounding claim about a competitor's pricing or feature set that is subtly, confidently wrong. Sales quotes it to a prospect. You find out on the deal-review call.
- A user-interview synthesis that groups five quotes under a theme that sounds plausible and isn't the actual theme — because the model was given the raw quotes but not the context of which customer segment each quote came from.
- A customer-facing email the model wrote in your voice that strikes a tone slightly off for the relationship. The customer notices. You spend an hour on the follow-up call.
- A PRD section where the acceptance criteria are stated with high confidence and no specific instance — because the model doesn't know which instance is the one your engineers are about to build against.

**The underlying pattern.** Fluent output passes a surface check and ships. Over-delegation errors are **end-weighted** — the problem is usually not in the first paragraph but in a specific claim or framing deeper in. They are discovered by people who have the context the model didn't: engineers, support, sales, the customer, legal.

**Why you don't see it from inside.** You see the throughput. You don't see the cost, because the cost lands on somebody else's desk days later, framed as a different problem ("sales is unhappy with how the competitive deck reads," "engineering is confused about the acceptance criteria"), not as "the PM over-delegated this three days ago."

## Under-delegate

**Definition.** You keep work the model would do faster and at least as well — recapping a meeting you have a transcript of, pulling evidence from a doc you already have, drafting a first-cut spec from a brief, turning twelve messy user quotes into a tidy table.

**What it feels like in the moment.** Careful. Responsible. You are "not just letting the AI do it." The work gets done, eventually, by you. Your calendar is full.

**The specific symptoms in a PM's week.**

- A Thursday afternoon spent reading through interview transcripts to find the five quotes you already know are in there, instead of writing the strategy section only you can write.
- A meeting recap you draft yourself the next morning — three hours after the meeting, when your memory is already degrading — rather than having the model draft it from the transcript while the meeting was fresh.
- A competitive scan you spent two days on, where the first day was gathering public pages you could have had the model pre-summarise in ten minutes before you read them.
- An important roadmap trade-off that didn't get written at all this week, because you spent your focus budget on mechanical synthesis the model would have done faster.
- A pattern across the week where the easy wins got done and the hard calls slipped.

**The underlying pattern.** The visible cost of under-delegation is slow throughput. The hidden cost — the one that actually hurts — is that your focus budget is finite and you spent it on work that did not need your judgment. The hard calls on the roadmap did not get made. The non-delegable work did not get done, because the delegable work ate the hours.

**Why you don't see it from inside.** You see the output of everything you did. You don't see the things you didn't do. Nobody writes you an angry email saying "you did not shape the roadmap this week." The symptom is a strategy or a decision that drifts, and a PM who feels permanently behind despite working hard.

## Why they appear together

A PM who over-delegates the memos they should write (strategy, roadmap, trade-off) often also under-delegates the mechanical work they could delegate (transcripts, extraction, first-draft structure). The *same* person, in the *same* week, failing in both directions.

This happens because the reflexes have inverse biases:

- **For high-visibility strategic artefacts**, the reflex is "the model can do it, let me save time" — because the artefact is scary and the model's output is reassuring. This is where over-delegation lives.
- **For low-visibility mechanical work**, the reflex is "I should be doing this myself, I'm the PM" — because the mechanical work feels like what PMs do. This is where under-delegation lives.

The rubric in the next chapters is designed to break both reflexes by asking the same four questions regardless of how the task feels.

## Which way do you drift?

Most PMs lean one direction more than the other, and it changes with workload. Under pressure, over-delegators ship more fluent-looking nonsense; under-delegators burn out while the easy wins pile up undone. Knowing which way you drift is part of the practice. Exercise 01 asks you to find one of each from your week, and the pattern across them is usually the useful signal.

## Summary

- **Over-delegate** = fluent-but-wrong output ships, caught days later by someone with context you didn't supply.
- **Under-delegate** = mechanical work eats the hours, and the work only you could do doesn't get done.
- Both failures are invisible from inside them — one looks like speed, the other like care.
- Most PMs do both in the same week, on different task types. The rubric is designed to catch both.

Next: [Chapter 3 — The Four Variables](03-the-four-variables.md).
