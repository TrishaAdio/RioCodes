# Models, Thinking, Tokens, Cost

Four related surfaces. The principle behind all of them: **the user always knows which model is answering, what it thought, what it cost, and what's left.** No hidden spend, no mystery model.

## Model selector

Lives in two places, same popover: the dock header (`◈`) and the composer meta row, which shows the active model at all times. Never buried in settings.

```
┌──────────────────────────────────────────────┐
│ Models available to your key      ↻ Refresh  │
├──────────────────────────────────────────────┤
│ ANTHROPIC                                    │
│ ✓ claude-sonnet-4-5            [THINKING]    │
│     200k ctx · $3 / $15 per Mtok             │
│   claude-opus-4-1              [THINKING]    │
│     200k ctx · $15 / $75 per Mtok            │
│   claude-haiku-4                             │
│     200k ctx · $0.80 / $4 per Mtok           │
│ VIA OPENROUTER                               │
│   gpt-5-codex                  [THINKING]    │
│   deepseek-v3                                │
│ LOCAL · OLLAMA                               │
│   qwen3-coder:30b                            │
│     32k ctx · free, on-device                │
├──────────────────────────────────────────────┤
│ Fetched live from your provider.             │
└──────────────────────────────────────────────┘
```

Rules:

- **The list is fetched, never hardcoded.** `GET /v1/models` on the configured provider. A baked-in enum is stale within weeks and produces 404s the user can't diagnose.
- Grouped by source, so a user running Anthropic direct, OpenRouter, and a local Ollama sees all three in one list.
- Context window and per-Mtok pricing shown inline. Pricing comes from the provider where exposed (OpenRouter returns it in `/models`) and from a bundled table otherwise, marked as approximate.
- A `THINKING` badge marks models with exposed reasoning. Selecting one enables the thinking block; selecting one without it hides that UI entirely rather than showing an empty section.
- Switching mid-session is allowed and recorded as a system row in the log: `Switched to claude-opus-4-1`. Cost attribution stays correct per message because usage is recorded per request, not per session.
- Per-workspace override, so a heavy repo can default to a cheaper model.

## Thinking

For models that expose reasoning, Rio streams it into a collapsible block **above** the answer.

```
┌────────────────────────────────────────────┐
│ ▾  Thinking                       — tok    │   ← live, shimmering label
├────────────────────────────────────────────┤
│ The router has no limiter today. Two       │
│ options: middleware per route, or a shared │
│ bucket in the app factory…                 │
└────────────────────────────────────────────┘

  collapses on completion to:

┌────────────────────────────────────────────┐
│ ▸  Thought for 3.4s              842 tok   │
└────────────────────────────────────────────┘
```

Rules:

- Expanded and streaming while it happens, so a long pause is never silent. The user sees the model working.
- **Auto-collapses the moment the answer starts.** Reasoning is diagnostic, not the deliverable. It should not push the actual answer off screen.
- Collapsed row states duration and reasoning token count. Both are things users ask for when a request feels slow or expensive.
- Re-expandable forever; kept in session history.
- The label shimmers along the accent gradient while live, then becomes static text. That is the only shimmer in the product.
- Thinking tokens are counted and priced separately, because providers bill them as output.
- On providers that only return a reasoning *summary*, the block is labelled `Thought for 3.4s · summary` so the user knows they aren't seeing raw reasoning.
- Reasoning effort, where the provider supports it, is a setting: `rio.thinking` = `off` / `low` / `medium` / `high`.

## Token usage on every output

Every assistant message carries a usage row. Every tool group carries a footer.

```
Rio
A shared token bucket in src/api/limiter.ts, wired once
into the router. In-memory is fine — single-process.

  ↑ 1.2k   ↓ 148   ◈ 842 thinking   · 4.1s        $0.0043
```

```
┌────────────────────────────────────────┐
│ ⌕ Searched rate|throttle|limit  ✓ 12   │
│ ▤ Read src/api/router.ts        ✓ 84   │
│ ✎ Edited src/api/limiter.ts     ✓      │
│   +48 −2                    Review →   │
├────────────────────────────────────────┤
│ 3 tool calls          +2.4k · $0.0072  │
└────────────────────────────────────────┘
```

- `↑` input, `↓` output, `◈` thinking, wall-clock seconds, then cost right-aligned.
- Tool groups show their own token cost, because tool results are usually the largest input contributor and users are consistently surprised by this.
- Cached input is reported separately when the provider distinguishes it: `↑ 1.2k (0.9k cached)`. Prompt caching can cut cost 10× and the user should see it working.
- Composer meta row shows the session running total. Status bar shows total plus context fill as a percentage.
- At 75% context fill the percentage turns amber; compaction fires at that threshold and drops a `Earlier turns compacted` divider in the log.

Every number comes from the provider's `usage` payload. Nothing is estimated where a real number exists.

## Credits and cost

This is where I have to be precise, because the providers differ and a widget that shows a confident wrong number is worse than no widget.

| Provider | What we can actually show | How |
|---|---|---|
| **OpenRouter** | True remaining credits | [`GET /api/v1/key`](https://openrouter.ai/docs/api_reference/limits) returns usage and remaining limit for the key. `/api/v1/credits` gives purchased vs used with a management key |
| **Anthropic** | Historical org spend, opt-in | No per-key balance endpoint exists. The [Usage & Cost Admin API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) returns historical cost but needs a separate Admin key. There are open requests to expose a balance; until then, none exists |
| **OpenAI** | Local estimate only | No public balance endpoint |
| **Ollama / local** | `Local · free` | No cost to report |

So the footer adapts rather than lying:

```
  Real balance available (OpenRouter):
  ┌──────────────────────────────────────────────┐
  │ Credits  $18.42  of $25.00    26% used · Top up │
  │ ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
  └──────────────────────────────────────────────┘

  Estimate only (Anthropic / OpenAI):
  ┌──────────────────────────────────────────────┐
  │ Spend  $6.58 today · $41.20 this month  ⓘ    │
  │ ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
  └──────────────────────────────────────────────┘
     ⓘ "Estimated from token usage. Your provider
        does not expose a balance."

  Local:
  ┌──────────────────────────────────────────────┐
  │ Local model · no metered cost                │
  └──────────────────────────────────────────────┘
```

Rules:

- The word **Credits** is used only when a real balance was returned. Otherwise it says **Spend**, with an info affordance stating it's estimated. The label carries the guarantee.
- Estimates are computed locally: recorded per-request token counts × the model's price, summed per day and per month, persisted in global state so the figure survives restarts.
- The bar turns amber under 20% remaining and shows a one-time toast at 10%. Never a modal — running out of credits mid-task should not steal focus.
- A `Rio: Spend Breakdown` view lists cost by day, by model, and by session, sourced from the same records.
- **A future first-party RioCodes API becomes a fourth row in that table with a real balance.** The UI is already built for it; only the adapter is new.
- `rio.showCost` hides the entire footer for anyone on a flat plan who doesn't want to see it.

Nothing is sent anywhere to compute any of this. Usage records are local.
