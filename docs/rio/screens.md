# Screen Map

## Shell layout

The structural break from a stock editor: a **narrow icon rail**, a **context panel**, the **workspace**, and a **dockable agent** that can sit right or take over the centre.

```
┌──────────────────────────────────────────────────────────────────────┐
│ ◈ RioCodes    project-name ▾            ⌘K search        ─  □  ✕    │  38px titlebar
├────┬───────────────────┬──────────────────────────┬──────────────────┤
│    │                   │                          │                  │
│ ◈  │  EXPLORER         │   editor tabs            │  RIO             │
│ ⌕  │                   │                          │                  │
│ ⑂  │  src/             │   ┌────────────────────┐ │  session ▾       │
│ ⚠  │    App.tsx        │   │                    │ │                  │
│ ▶  │    main.ts        │   │      Monaco        │ │  ┌────────────┐  │
│    │  package.json     │   │                    │ │  │ tool card  │  │
│    │                   │   └────────────────────┘ │  └────────────┘  │
│    │                   │                          │                  │
│    │  ── OUTLINE ──    ├──────────────────────────┤  ┌────────────┐  │
│ ⚙  │                   │   terminal / problems    │  │ ask rio…   │  │
│ ♥  │                   │                          │  └────────────┘  │
├────┴───────────────────┴──────────────────────────┴──────────────────┤
│ ⑂ main  ✓ 0  ⚠ 2   ◈ sonnet · 12k    UTF-8  TS         ♥ Anirban    │  26px status
└──────────────────────────────────────────────────────────────────────┘
  48px      260px              flex                   380px
```

Rail icons, top to bottom: Rio, Search, Source Control, Problems, Run. Bottom: Settings, About. Five items, not eleven — anything else lives in the command bar.

The agent dock has three states, cycled with `Ctrl+Shift+I`:

| State | Behaviour |
|---|---|
| Docked | 380px right panel, default |
| Focus | Agent takes the centre, editor collapses to a 40% preview beside it. For long agent runs |
| Hidden | Rail icon shows a pulse dot when the agent has output |

## 1. Splash

Frameless 420×260 window, `--rio-bg`, no title bar.

Mark draws its three strokes left to right over 560ms, they converge, the wordmark fades up, then "Made with love by Anirban" at 11px. A 2px `--rio-flow` progress line sits at the bottom edge. Total ceiling 1.4s — if the app is ready sooner it cross-fades out immediately.

## 2. Home

Shown when no folder is open. Replaces the stock welcome page entirely; the stock one is removed, not hidden.

```
                          ◈
                      RioCodes

              Start building something great


   ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
   │  ⊕  New project  │  │  ⊞  Open folder  │  │  ⑂  Clone repo   │
   └──────────────────┘  └──────────────────┘  └──────────────────┘


   RECENT
   ● riocodes            ~/dev/riocodes              2 hours ago
   ● telegram-bot        ~/dev/telegram-bot          yesterday
   ● portfolio           ~/dev/portfolio             3 days ago


   ┌────────────────────────────────────────────────────────────┐
   │ ◈  Rio is ready · anthropic · claude-sonnet    Configure → │
   └────────────────────────────────────────────────────────────┘

   1.0.0 · Made with love by Anirban                    Settings
```

The agent status strip is the important element. Three states:

- **Ready** — accent dot, provider and model named, "Configure" as a quiet link
- **No key** — amber dot, "Set an API key to use Rio", primary amber button "Set API key"
- **Error** — red dot, the actual failure text, "Retry" and "Settings"

A user who never opens settings still learns from the home screen whether the agent works.

Recent entries show a coloured dot per detected project type. Hovering reveals a "remove from recent" affordance. The list holds ten.

## 3. Agent dock

```
┌──────────────────────────────────────┐
│ Sessions ▾            ⊕   ◈   ⋯      │
├──────────────────────────────────────┤
│                                      │
│  ┌────────────────────────────────┐  │
│  │ You                            │  │
│  │ Add rate limiting to the API   │  │
│  └────────────────────────────────┘  │
│                                      │
│  Rio                                 │
│  I'll add a token bucket limiter…    │
│                                      │
│  ┌────────────────────────────────┐  │
│  │ ⌕  Searched 4 patterns    12 ↴ │  │
│  ├────────────────────────────────┤  │
│  │ ▤  Read src/api/router.ts      │  │
│  ├────────────────────────────────┤  │
│  │ ✎  Edited src/api/limiter.ts   │  │
│  │    +48  −2          Review →   │  │
│  └────────────────────────────────┘  │
│                                      │
│  ┌────────────────────────────────┐  │
│  │ ⚠  Needs your approval         │  │
│  │    npm install rate-limiter    │  │
│  │  [ Run ]  [ Always ]  [ Skip ] │  │
│  └────────────────────────────────┘  │
│                                      │
├──────────────────────────────────────┤
│ ┌──────────────────────────────────┐ │
│ │ Ask Rio…                         │ │
│ │ @file  #symbol           ◈ ⏎     │ │
│ └──────────────────────────────────┘ │
│ sonnet · 12.4k / 200k      ■ Stop    │
└──────────────────────────────────────┘
```

Rules:

- User messages are cards on `--rio-surface-raised`. Rio's prose is unboxed, directly on the panel — the agent speaks in the app's own voice, it doesn't sit in a bubble
- Consecutive tool calls collapse into one stacked card with hairline dividers. Completed groups collapse to a single summary line after the turn ends
- Every tool card is clickable: opens the file, the diff, the search results, or the terminal output
- Approval cards slide in with amber left border and hold focus. `Enter` runs, `Esc` skips
- The composer accepts `@file` and `#symbol` completions backed by real workspace indexes
- Stop is always present during a run, never buried

## 4. Diff review

Opens as a workspace tab, not a modal — reviewing changes is real work and deserves the full width.

```
┌─────────────────────────────────────────────────────────────┐
│ Session changes · 3 files · +91 −14      Apply all  Discard  │
├──────────────────────┬──────────────────────────────────────┤
│ ● limiter.ts   +48   │  side-by-side Monaco diff            │
│ ○ router.ts    +31-9 │                                      │
│ ○ config.ts    +12-5 │  ✓ Apply file    ✕ Reject file       │
└──────────────────────┴──────────────────────────────────────┘
```

Per-hunk apply and reject. Inline/side-by-side toggle. Keyboard: `j`/`k` between hunks, `a` apply, `r` reject.

## 5. Settings

Our own page. The stock settings editor stays reachable via the command bar for the thousands of inherited keys, but everything Rio-specific lives here.

Sections: **Appearance · Rio · Permissions · Editor · Terminal · Keybindings · Privacy · About**

The Rio section:

```
  PROVIDER
  ( ) Anthropic      (•) OpenAI      ( ) Custom endpoint

  API KEY
  ┌──────────────────────────────────┐
  │ ••••••••••••••••••••••••  ✓      │   Test  ·  Clear
  └──────────────────────────────────┘
  Stored in Windows Credential Manager. Never written to settings.json.

  ✓ Connected · 14 models available · last verified 2 min ago

  MODEL
  ┌──────────────────────────────────┐
  │ claude-sonnet-4-5             ▾  │   Refresh
  └──────────────────────────────────┘

  Max output tokens  [ 8192  ]
  Temperature        [ 0     ]  ──●────────────
  Max agent steps    [ 50    ]
```

**Test** issues a real one-token request and reports latency and the resolved model. The key field never renders its value back — once stored it shows a fixed-width mask.

The Permissions section is three radio groups matching the tiers in [agent.md](agent.md), plus the blocked-pattern list as an editable table with a "restore defaults" action.

## 6. Project overview

A tab offered on first open of an unseen folder. Skippable, never forced.

Detected stack, package scripts as run buttons, git state, current diagnostics count, and a **Summarise this project** action that runs the agent read-only and writes the result to `.rio/project.md`.

## 7. Command bar

`Ctrl+K`. Centred overlay, 640px, scales from 0.96 with a backdrop blur. Not the stock quick-input reskinned — a new surface.

One input, mode-switched by prefix: files by default, `>` commands, `@` symbols, `?` ask Rio directly, `⑂` branches. Results show a type glyph, primary label, dimmed path, and a right-aligned keybinding.

## 8. Empty and error states

Every empty region gets a mark, one line of copy, and one action. No blank panels.

| Region | Copy | Action |
|---|---|---|
| No session | "Ask Rio anything about this project" | three suggested prompts from real project files |
| No problems | "No problems detected" | — |
| No changes | "No changes this session" | — |
| Request failed | the actual provider error, verbatim | Retry · Settings |
| No key | "No API key set" | Set API key |
| Rate limited | "Rate limited · retrying in 8s" | live countdown, Cancel |

Provider errors are shown verbatim. A wrapped "Something went wrong" is worthless when a key is wrong or a model name is stale.
