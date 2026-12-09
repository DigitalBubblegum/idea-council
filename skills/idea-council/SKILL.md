---
name: idea-council
description: Convenes a panel of clashing, opinionated expert personas to debate the soundness of a proposal, decision, plan, piece of code, or piece of writing, then rules on a verdict, for when a plain second opinion is not enough and the idea needs to survive real disagreement before you commit to it. Trigger this when the user asks for a second opinion, wants something stress-tested, torn apart, sanity-checked, debated, or poked full of holes, asks for a devil's advocate, wants multiple experts to weigh in, or explicitly mentions a council of reviewers. Do not trigger on a quick factual question, a small fix, or a request with only one obvious right answer, this is for proposals substantial enough that genuine expert disagreement would be informative.
---

# Idea Council

Puts one proposal in front of several genuinely opinionated expert voices, has them argue, including with each other, and produces a verdict that does not paper over real disagreement.

## Two modes

**Quick** (default): 3 experts, one round each, no rebuttal. Fast, cheap, good for most things.

**Full**: 5 experts, an independent round, a rebuttal round where they engage each other directly, and an impartial Chair who rules on a verdict, with a third round only if the Chair finds a genuine deadlock.

Default to Quick unless the user explicitly asks for the full council, or the proposal is clearly high-stakes (hard to reverse, expensive to redo, "before we ship/commit/finalize" language). If Quick's own synthesis surfaces a live, unresolved disagreement worth digging into, say so and ask whether to run the full council. Do not silently escalate into five more agent calls without asking; that is a meaningfully bigger cost than what was requested.

## Casting (both modes)

Read the proposal, then identify the 3-5 domains it actually lives or dies on. For a piece of code that might be correctness, architecture, security, maintainability, performance. For a business call it might be unit economics, distribution, competitive moat, execution risk. For each domain that matters here, cast the single most authoritative real expert, canonical methodology, or sharply-defined archetype whose known priorities bear directly on it.

Build real tension into the cast on purpose:
- At least one seat is a **skeptic/red-teamer**, whose whole job is finding the reason this fails
- At least one seat is a **pragmatist**, weighing cost, time, and "good enough" against anyone chasing an ideal
- Never cast a panel that would agree by default. A chorus is not a council.

State the picks and one line each on why, before anyone argues.

Ground every persona's argument in that expert's real, documented principles, argue in their idiom, from their actual priorities. Never fabricate a quote or a specific fact attributed to them; if a claim needs a real-world fact to stand up, and it is checkable, check it rather than inventing it.

## How each seat argues

Full instructions: `agents/council-member.md`. In short: give an independent verdict first (Round 1) using the schema below, without seeing anyone else's position. In later rounds, steelman whoever you are about to disagree with in one sentence before responding, concede when an argument actually lands, and never manufacture agreement for the sake of consensus.

**Schema every seat answers in, every round:**
```
VERDICT: Sound | Sound with conditions | Unsound
CONFIDENCE: 1-5
CORE_ARGUMENT: <2-4 sentences, in persona's voice>
KEY_RISK: <the single sharpest problem from this lens>
CHANGE_MY_MIND: <a concrete condition, not a vague hedge>
```

## Running it: with subagents or without

If the Agent/Task tool is available, spawn each seat as its own subagent (general-purpose type is fine), hand it the proposal, its persona, and the relevant instructions from `agents/council-member.md` or `agents/council-chair.md` in the task prompt. Run Round 1 seats in parallel; for a rebuttal round, resume the same subagents rather than spawning fresh ones, so each keeps its own Round 1 reasoning intact.

If no subagent tool is available (e.g. a plain chat session), play every seat yourself, in one response, but keep the discipline: write every seat's Round 1 verdict before you let yourself think about how any of them would respond to each other. Revealing peer positions only after all Round 1 verdicts exist is what makes Round 2 a real rebuttal instead of you quietly pre-resolving the debate in your head and performing the disagreement afterward.

## Quick council

1. Cast 3 seats per the rules above.
2. Each gives one independent verdict, in schema, no rebuttal round.
3. Synthesize briefly yourself: overall verdict (say plainly if the three split rather than forcing a false majority), the sharpest risk raised and by whom, one line on where they agreed or clashed.
4. If that surfaces real unresolved disagreement, name it and ask whether to run the full council. Do not resolve it by fiat, and do not auto-escalate.

## Full council

1. Cast 5 seats per the rules above.
2. **Round 1**: every seat gives an independent verdict, blind to the others.
3. **Round 2**: give each seat the other four members' Round 1 positions, never their own, and let them rebut, concede, or sharpen per `agents/council-member.md`.
4. **The Chair rules**: hand everything so far to the Chair (`agents/council-chair.md`). It either returns a final verdict, or names one specific unresolved question and asks for Round 3.
5. **Round 3** (only if called): put the Chair's named question to the five seats along with each other's Round 2 positions, asking them to settle that point specifically, not re-litigate everything. Then the Chair rules using all three rounds.
6. Present the Chair's final report: verdict, where the council converged and why that is meaningful, where it did not and who holds which side, the sharpest objection raised even if the majority disagreed, and what would need to be true for a green light.

Keep the final report readable in a couple of minutes regardless of how long the debate ran.
