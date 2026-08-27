# RioCodes — Design Plan

RioCodes is an AI-native coding workspace for Windows. It runs on the Code-OSS engine (editor, language servers, terminals, extensions) but the entire surface the user touches is ours: our shell, our layout, our brand, our agent, our motion language.

Made with love by Anirban.

## Documents

| Doc | Locks down |
|---|---|
| [prototype.html](prototype.html) | **Runnable UI.** Five switchable palettes, live agent turn |
| [brand.md](brand.md) | Name, mark, palette candidates, type, voice, attribution |
| [screens.md](screens.md) | Every screen, what's on it, how you get there |
| [motion.md](motion.md) | Animation tokens, every transition, reduced-motion rules |
| [observability.md](observability.md) | Model selector, thinking blocks, token usage, credits |
| [agent.md](agent.md) | Tools, permission tiers, diff review, session revert |
| [roadmap.md](roadmap.md) | Build order and the first vertical slice |
| [timeline.md](timeline.md) | How long this takes, and what could blow the estimate |
| [token-budget.md](token-budget.md) | Token and cost estimate, and how to cut it 3–5× |

## The honest constraint

At the source level this stays a Code-OSS fork, and it must keep the MIT notice — that's the licence, not a compromise. What makes it *not a copy* is that we replace every layer a user can perceive:

- Different shell layout (rail + workspace + agent dock, not sidebar + editor)
- Different startup (animated home, not an empty editor with a tips page)
- Different palette, mark, iconography, and type
- Different agent model (diff-gated, checkpointed, permission-tiered)
- Different vocabulary throughout

Nobody looking at the running app should be able to name what it was built from. Nobody reading the source will be confused about it either. Both of those are fine.

We copy nothing from Kiro: not its layout, colours, icons, copy, animations, or interaction patterns.

## One-line pitch

> RioCodes — an AI coding workspace built for focused creation.
