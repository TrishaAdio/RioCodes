# Token Budget

How many tokens it takes to build this with an AI agent, and how to spend far fewer.

Treat the ranges as ±40%. Token estimates for agentic work are unreliable because debugging loops dominate and nobody can predict how many of those there will be.

## Calibration anchor

The planning work already in this repo — five documents, the runnable prototype, the branch and PR — cost roughly **0.3M tokens**. Useful anchor: the full build is about **350× to 700×** that.

## Why input dwarfs output

The intuition that "writing 10,000 lines of code" is the cost is wrong. Final code is maybe **3M output tokens** across the whole project. Input is 30–50× larger, for three reasons:

1. **Every turn resends the conversation.** A 60-turn debugging session on one file re-sends the accumulated context 60 times.
2. **Tool results are enormous.** One 2,000-line VS Code source file is ~25k tokens. Phase 2 needs dozens of them. Build logs, stack traces, and failing test output all land in context.
3. **Rewrites.** Final code is 2.5–4× less than what gets generated, because drafts get replaced.

So the number to optimise is input tokens, and the lever is prompt caching.

## Route B — full 1.0

| Phase | Turns | Input | Output |
|---|---|---|---|
| 1 · Brand | 30–60 | 1.5–3M | 0.05–0.1M |
| 2 · Shell | 300–600 | **25–60M** | 0.6–1.2M |
| 3 · Settings | 80–150 | 5–12M | 0.2–0.4M |
| 4 · Chat | 200–350 | 14–30M | 0.5–0.9M |
| 5 · Agent | 400–700 | **30–70M** | 1.0–1.8M |
| 6 · Polish | 250–450 | 18–40M | 0.6–1.1M |
| 7 · Release | 100–200 | 7–18M | 0.2–0.5M |
| **Total** | **1,400–2,500** | **100–235M** | **3.2–6M** |

**≈ 105M to 240M tokens.**

Phases 2 and 5 are ~55% of the spend, matching where the engineering effort is. Phase 2 is expensive specifically because the agent must read large VS Code internals to modify them safely.

## Route A — agent-first

Phases 1, 3, 4, 5 plus light polish:

**≈ 57M to 128M tokens** — roughly 45% of the full project.

## Cost translation

Assuming a 70% prompt-cache hit rate, which is achievable with a stable system prompt and steering files:

| Model tier | Route A | Full 1.0 |
|---|---|---|
| Haiku-class | ~$40 | ~$70 |
| **Sonnet-class** | **$100–250** | **$250–600** |
| Opus-class everywhere | $500–900 | $1,000–1,800 |
| Mixed — Sonnet default, Opus for design and hard debugging | ~$180 | ~$400 |

**Without prompt caching, multiply the input side by ~2.7×.** On a flat-rate subscription the marginal cost is zero, but rate limits become the constraint instead of money.

The mixed row is what I'd actually recommend: a cheap model handles mechanical work, an expensive one handles architecture and the debugging sessions that go in circles.

## How to spend 3–5× less

Ordered by impact.

| Lever | Saving | Why |
|---|---|---|
| **Prompt caching on** | 2.5–3× | Single biggest factor. Nothing else comes close |
| **Scoped reads, not whole files** | 1.5–2× | `grep` for a symbol and read 80 lines, not a 2,000-line file. Matters enormously in the VS Code tree |
| **Cheap model for mechanical work** | 1.5–2× | Boilerplate, tests, renames, JSON don't need a frontier model |
| **Short sessions, compact often** | 1.3–1.5× | A 200k-token session re-sends 200k every turn. Finish a task, start fresh |
| **Small PRs** | 1.2–1.4× | One phase per PR. Big PRs mean long review loops with full context each round |
| **Steering files** | 1.2–1.3× | Conventions written once stop the agent re-deriving them and stop you correcting the same thing repeatedly |
| **Reuse the prototype CSS verbatim** | ~0.3M output | It's already written and validated. Port it, don't regenerate it |
| **Route A first** | defers 45% | Spend nothing on the expensive shell until the agent proves useful |

Applied together these are multiplicative, so a naive **$600** build lands nearer **$150–200**.

## The single most expensive mistake

Letting the agent explore the VS Code source tree unscoped. It is ~18,000 files. A handful of "read this directory to understand it" turns can burn several million tokens and produce nothing. Every read into `src/vs/**` should be preceded by a grep that names the target.

Second most expensive: long debugging loops where the same failing build output is re-sent 40 times. Cap it — after three failed attempts at the same error, stop, summarise, and start a fresh session with just the relevant facts.
