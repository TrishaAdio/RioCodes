# Timeline

Straight answer up front:

| Target | Estimate |
|---|---|
| Demoable vertical slice | **1 to 1.5 weeks** |
| Daily-drivable alpha you actually code in | **7 to 9 weeks** |
| Polished public 1.0 with a signed Windows installer | **3 to 4 months** |

That assumes a steady pace with me writing the code and you reviewing and testing on real Windows hardware. It is not a promise; it's an estimate with the risky parts named below.

## Two routes, very different costs

The plan in these documents is Route B. Route A exists because it gets you something you can use in a month instead of a quarter.

| | Route A — Agent-first | Route B — Full custom shell |
|---|---|---|
| Scope | Rio agent as a built-in extension, rebranded product, custom welcome page as a webview | Everything in `screens.md`: custom shell, rail, splash, home, command bar |
| Touches VS Code internals | Barely | Extensively |
| Time to daily use | **3 to 5 weeks** | 7 to 9 weeks |
| Time to polished 1.0 | 6 to 8 weeks | **3 to 4 months** |
| Looks like a fork? | Somewhat — recognisable layout | No |
| Upstream rebase pain | Low | Permanent |

**My recommendation: A then B.** Ship the agent first inside a rebranded shell. You get a tool you use every day in about a month, and the shell work — the expensive, risky part — happens afterwards without blocking anything useful. If we do B first, you wait two months before the agent works at all, and the brand can still change after you've built on it.

Everything in Route A is reused by Route B. Nothing is thrown away.

## Route B by phase

Working days, not calendar days.

| Phase | Work | Days |
|---|---|---|
| 1 | Brand assets, `product.json`, icons, theme registration | 2–3 |
| 2 | Splash, home, rail, titlebar, status bar, motion wiring | **12–18** |
| 3 | Settings page, secret storage, provider connect, model fetch | 4–6 |
| 4 | Chat, streaming, sessions, model selector, thinking, usage, credits | 8–12 |
| 5 | Tools, diff gate, approvals, blocklist, checkpoints, steering | **15–20** |
| 6 | Command bar, project overview, light theme, empty states, a11y, perf | 10–15 |
| 7 | Windows installer, portable, associations, updates, signing | 5–10 |
| | **Total** | **56–84 days ≈ 11–17 weeks** |

Phases 2 and 5 are two thirds of the project. Phase 2 because modifying the workbench is genuinely hard; Phase 5 because a diff-gated agent with checkpoints has a lot of correct-by-construction edge cases.

Phases 3 and 4 are the cheapest and the most visibly valuable — the fastest path to something that feels real.

## What can blow the estimate

Named so they're not surprises.

**1. The first successful Windows build — 1 to 5 days on its own.** Building Code-OSS on Windows needs Visual Studio Build Tools, Python, and working native module compilation. This routinely eats days before a single line of our code runs. Do it in week one, before anything else, so we find out early.

**2. Workbench internals have no stable API.** Every custom-shell change is either a contribution point (safe) or a patch to core files (fast now, painful at every rebase). Where a screen can be a webview instead of a core patch, it should be — that single decision is the difference between a 12-day and a 25-day Phase 2.

**3. Upstream rebases — 0.5 to 2 days each, forever.** VS Code ships monthly. Once we've modified core, every merge has conflicts. This is a permanent tax, not a one-off.

**4. Code signing — money and waiting.** An OV/EV certificate is roughly $200–600 a year and identity verification takes 3 to 10 business days. Without it Windows SmartScreen warns on every download, which makes the app feel untrustworthy no matter how good it is. Start the paperwork during Phase 5, not Phase 7.

**5. Auto-updates need a server.** Add 3 to 5 days plus hosting. Or ship without it in 1.0 and let users download new versions manually — an honest trade for a first release.

**6. Model provider drift.** APIs change, models get deprecated. Fetching the model list instead of hardcoding it (already in the plan) is what stops this becoming recurring maintenance.

## What is genuinely fast

- Provider adapters, streaming, SSE parsing: days, not weeks. No SDKs, plain `fetch`.
- The tool implementations themselves: VS Code hands us the filesystem, diagnostics, git, search, and terminals. We're wiring, not building.
- Theming: it's a JSON colour map plus our token stylesheet.
- The UI: the prototype is already the spec, and its CSS ports almost directly into the webviews.

## Suggested week one

1. Get a clean `vscode-win32-x64` build on your Windows machine. **Nothing else matters until this works.**
2. Land the Phase 1 rebrand so the thing that builds is already called RioCodes.
3. Stand up the vertical slice: key in settings → one provider → three read-only tools → ask a question about the open project.

If week one lands, the rest of the estimate holds. If the Windows build fights us, we'll know immediately and can re-plan rather than discovering it in month three.
