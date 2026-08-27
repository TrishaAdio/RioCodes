# Brand Specification

## Name

**RioCodes.** Wordmark sets "Rio" at 600 weight and "Codes" at 400 in the same size and colour — one word, two weights, no space.

*Rio* means river. That is the whole brand idea: code flows, the agent moves with the current, work converges into one stream. Every visual and motion decision traces back to flow.

## Mark

Three strokes entering from the left and converging to a single point on the right — a river delta read backwards, or a merge. It is:

- Legible at 16px (activity rail) and 512px (installer)
- Trivially animatable (draw the strokes left→right, converge)
- Not a ghost, not a sparkle, not an infinity ribbon, not a hexagon

Two variants ship:

| Variant | Use |
|---|---|
| `logo.svg` | Gradient stroke, teal→azure. Splash, home, About, installer |
| `mark-mono.svg` | `currentColor`, single weight. Activity rail, status bar, favicons |

Clear space around the mark equals the stroke gap. Never place the mark on the accent gradient. Never rotate it.

## Palette

Deliberately not violet. Every AI product in 2026 is violet. We go cool teal-slate with an azure lift and a warm amber for anything that needs a human decision.

### Base surfaces

| Token | Hex | Use |
|---|---|---|
| `--rio-bg` | `#0B1015` | App background, furthest back |
| `--rio-surface` | `#111A21` | Panels, rail, dock |
| `--rio-surface-raised` | `#17232C` | Cards, inputs, tool cards |
| `--rio-surface-overlay` | `#1D2C37` | Modals, popovers, command bar |
| `--rio-border` | `#22323E` | Hairlines, 1px |
| `--rio-border-strong` | `#2E4250` | Focused input borders |

### Text

| Token | Hex | Use |
|---|---|---|
| `--rio-text` | `#E8EFF4` | Primary |
| `--rio-text-muted` | `#8FA3B0` | Secondary, labels |
| `--rio-text-faint` | `#5E7382` | Timestamps, hints, disabled |

### Accent

| Token | Hex | Use |
|---|---|---|
| `--rio-accent` | `#2ED3BE` | Primary action, active state, agent identity |
| `--rio-accent-2` | `#4C9AF5` | Gradient partner, links |
| `--rio-accent-soft` | `#2ED3BE1F` | Tinted backgrounds, selection |
| `--rio-flow` | `linear-gradient(100deg, #2ED3BE, #4C9AF5)` | Mark, progress, focus ring |

### Semantic

| Token | Hex | Use |
|---|---|---|
| `--rio-approve` | `#F0A62E` | **Needs your approval.** Amber, unmissable, not alarming |
| `--rio-added` | `#3FB950` | Diff additions |
| `--rio-removed` | `#E5534B` | Diff removals, destructive |
| `--rio-danger` | `#F85149` | Blocked commands, errors |

Amber for approvals is a load-bearing decision. Approval is neither success nor failure — it is the app waiting on a human. It gets its own colour and nothing else uses it.

### Light theme

Ships in Phase 6, not Phase 2. Same tokens, inverted ramp, accent darkened to `#12A392` for contrast on white. Dark is the default and the one we design against.

## Typography

| Role | Face | Size / Line |
|---|---|---|
| Display (home hero) | Inter, 600 | 34 / 40 |
| Title (panel headers) | Inter, 600 | 15 / 20 |
| Body (chat, UI) | Inter, 400 | 13 / 20 |
| Label (metadata) | Inter, 500 | 11 / 16, +0.02em |
| Code | JetBrains Mono, 400 | 12.5 / 20 |

Fall back to `Segoe UI Variable` on Windows if Inter is unavailable. Both faces bundle with the app so the UI never reflows on first paint.

## Shape and depth

- Radius: 6px inputs and buttons, 10px cards and tool blocks, 14px modals and the home hero, 0px editor surfaces
- Elevation is **light, not shadow**: raised surfaces get a `1px` top inner border at 6% white. One real shadow exists, on modals: `0 16px 48px #0006`
- Focus ring: 2px `--rio-flow`, 2px offset. Never removed, never a browser default

## Voice

Short. Present tense. Declarative. The app states what it did or what it needs.

| Write | Not |
|---|---|
| "Reading 4 files" | "I'm now going to read some files for you!" |
| "Needs your approval" | "Rio would like permission to continue" |
| "Reverted 6 files" | "Successfully reverted all of the changes!" |
| "No API key set" | "Oops! It looks like you haven't configured a key yet 😅" |

No exclamation marks. No emoji in product chrome. No apologising. No explaining how to undo the thing we just told the user about — the control is right there, they can see it.

The agent is called **Rio** in conversation. Never "the AI", never "the assistant", never "we".

## Attribution

"Made with love by Anirban" appears in four places, and nowhere else:

1. **Splash screen** — under the mark, `--rio-text-faint`, 11px, fades in after the logo draw completes
2. **Home screen** — bottom-left footer, beside the version string
3. **About RioCodes** — its own line under the version block
4. **Installer** — publisher metadata and the welcome page of the setup wizard

Plus one optional persistent mark: a status bar item on the right reading `♥ Anirban`, tooltip "RioCodes — made with love by Anirban", opening About on click. On by default, hideable via `rio.showAttribution`.

It never appears inside the editor viewport, never over code, never as a translucent overlay on content. A watermark that interrupts work cheapens the product it's signing.

### About copy

> **RioCodes** `1.0.0`
> An AI-powered coding workspace built for focused creation.
>
> Made with love by Anirban.
>
> Built on Code-OSS. MIT licensed.

## Naming inside the product

| We say | Not |
|---|---|
| Workspace | Window |
| Rail | Activity bar |
| Agent dock | Chat sidebar / secondary side bar |
| Command bar | Command palette |
| Session | Conversation / thread |
| Checkpoint | Undo point |
| Steering | Rules / instructions / custom prompt |
| Home | Welcome / Get Started |
