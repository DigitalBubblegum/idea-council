# 🏛️ Idea Council

**A Claude skill that stress-tests your ideas with a debating panel of expert subagents.**

A single "second opinion" from an AI tends to agree with you. Idea Council puts your proposal in front of 3–5 deliberately *clashing* expert personas, makes them argue (including with each other), and hands the transcript to an impartial Chair who rules on a verdict without papering over real disagreement.

Works on anything substantial enough to deserve a fight: business plans, architecture decisions, pull requests, product specs, essays, pricing changes.

---

## How it works

```
                 ┌──────────── Your proposal ────────────┐
                 ▼                                        │
         Casting: pick 3–5 domains it lives or dies on    │
         (always ≥1 skeptic, ≥1 pragmatist)               │
                 │                                        │
   ┌─────────────┼─────────────┬─────────────┐            │
   ▼             ▼             ▼             ▼            │
 Seat 1        Seat 2        Seat 3   …    Seat 5         │   Round 1: blind, independent
   │             │             │             │            │   verdicts (parallel subagents)
   └──── each sees the OTHERS' positions, never its own ──┘   Round 2: steelman → rebut/concede
                 │
                 ▼
           ⚖️  Council Chair  ── deadlock? ──► Round 3 on ONE named question
                 │
                 ▼
          Final verdict report
```

### Two modes

| Mode | Seats | Rounds | Chair | Use when |
|------|-------|--------|-------|----------|
| **Quick** (default) | 3 | 1 | No — Claude synthesizes | Most requests; fast and cheap |
| **Full** | 5 | 2 (+1 if deadlocked) | Yes | High-stakes, hard-to-reverse calls, or you ask for "the full council" |

Quick mode never silently escalates. If it surfaces a live disagreement, it asks before spending five more agent calls.

### What every seat answers, every round

```
VERDICT: Sound | Sound with conditions | Unsound
CONFIDENCE: 1-5
CORE_ARGUMENT: <2-4 sentences, in persona's voice>
KEY_RISK: <the single sharpest problem from this lens>
CHANGE_MY_MIND: <a concrete condition, not a vague hedge>
```

### Design principles

- **A chorus is not a council.** Casting builds in tension on purpose.
- **Blind first round.** Seats commit before seeing each other, so Round 2 is a real rebuttal, not a performance.
- **Steelman before you swing.** Every rebuttal restates the opponent's strongest point first.
- **Arguments, not votes.** The Chair can rule for a lone dissenter whose objection was never answered.
- **No fabricated quotes.** Personas argue from an expert's documented principles, never invented statements.
- **Graceful fallback.** With no subagent tool (e.g. plain chat), Claude plays every seat itself, but still writes all Round 1 verdicts before any rebuttal.

---

## Repo layout

```
idea-council/
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin manifest
│   └── marketplace.json     # lets people install straight from this repo
├── skills/
│   └── idea-council/
│       ├── SKILL.md         # orchestration: casting, modes, rounds
│       └── agents/
│           ├── council-member.md   # instructions for each seat
│           └── council-chair.md    # instructions for the impartial Chair
├── LICENSE
└── README.md
```

---

## Install

### Claude Code: as a plugin (recommended)

```bash
/plugin marketplace add <your-github-username>/idea-council
/plugin install idea-council@idea-council
```

### Claude Code: as a standalone skill

```bash
git clone https://github.com/<your-github-username>/idea-council.git
cp -r idea-council/skills/idea-council ~/.claude/skills/        # personal
# or
cp -r idea-council/skills/idea-council .claude/skills/          # per-project
```

### Claude.ai / Claude desktop app

Zip the skill folder and upload it under **Settings → Capabilities → Skills**:

```bash
cd skills && zip -r idea-council.zip idea-council
```

---

## Usage

Just ask naturally. The skill triggers on things like:

- *"Stress-test this plan before I commit."*
- *"Tear this PR apart."*
- *"Get me a devil's advocate on this pricing change."*
- *"Convene the full council on this architecture doc."*

It deliberately **doesn't** trigger on quick factual questions, small fixes, or anything with one obvious answer.

### Example output (Full mode, abbreviated)

> **Cast:** Unit-economics hawk (skeptic) · Distribution strategist · Staff engineer (pragmatist) · Regulatory counsel · Customer-research lead
>
> **Verdict: Sound with conditions**
> **Why:** The distribution objection was answered in Round 2; the margin objection was not.
> **Converged:** The core demand signal is real (three seats independently cited the same evidence).
> **Did not converge:** Whether a 6-week MVP is credible. Engineer says yes; skeptic says no.
> **Sharpest objection:** CAC payback exceeds runway at current pricing. Never rebutted.
> **Green light if:** a pricing test shows payback under 9 months.

---

## Customizing

- **Change the schema:** edit the block in both `SKILL.md` and `agents/council-member.md` (keep them in sync).
- **Tune the Chair:** `agents/council-chair.md` controls when Round 3 gets called and how dissent is weighted.
- **Fixed panels:** add a section to `SKILL.md` with pre-cast seats for your domain (e.g. a security review board).

---

## License

[MIT](LICENSE) © 2026 Diwakar Ghoshal
