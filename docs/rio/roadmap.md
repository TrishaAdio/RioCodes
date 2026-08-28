# Build Order

Each phase ends at something runnable. No phase is "infrastructure only".

## Phase 0 — Sign-off (now)

Lock the name, mark, palette, and the dock-vs-centre decision. Everything downstream inherits these, so changing them later is expensive.

Deliverable: these five documents, approved or marked up.

## Phase 1 — Brand and identity

- `logo.svg`, `mark-mono.svg`, app `.ico` at 16/32/48/256, installer bitmaps
- `product.json`: names, `applicationName` `riocodes`, `dataFolderName` `.riocodes`, URL protocol `riocodes`, fresh Windows AppId GUIDs
- Design tokens as a real stylesheet consumed by every Rio surface
- `rio-dark` colour theme registered as the default, overriding the inherited default
- Inter and JetBrains Mono bundled

Runnable: the app launches branded, in our palette, with our mark in the rail.

## Phase 2 — Shell

- Splash window with the logo draw
- Home screen replacing the stock welcome page, which is removed
- Rail cut to five items with our glyphs
- Custom title bar with the project switcher
- Status bar with the model indicator and the attribution item
- Motion tokens wired; transitions 1–7 implemented
- Reduced-motion path working from day one, not retrofitted

Runnable: launch → splash → home → open a folder → branded shell. Unrecognisable as a stock editor before a single AI feature exists.

## Phase 3 — Settings and connection

- Rio settings page: provider, key, model, limits
- `SecretStorage` key handling and the `settings.json` migration
- `Test connection` doing a real round trip and reporting latency
- `Select Model` from the live `/models` endpoint
- Permissions section
- Home status strip reflecting real connection state

Runnable: paste a key, test it, see the model list. No chat yet, but the plumbing is provably correct.

## Phase 4 — Conversation

- Agent dock, three states
- Streaming with the normalised event stream
- Markdown rendering, code blocks with copy and "apply to editor"
- Sessions: new, switch, persist per workspace
- Stop, token counter, error states, rate-limit countdown
- Motion 10–12, 24–27

Runnable: a genuinely useful streaming chat that knows the open file.

## Phase 5 — Agent

- Read-tier tools first, shipped and verified
- Diff gate and the review tab
- `write_file`, `str_replace`, `rename_file`
- `run_command` in a real terminal
- Approval cards, blocklist, permission tiers
- Checkpoints and session revert
- Steering directory
- Motion 13–23

Runnable: "add rate limiting to the API" completes end to end, every change reviewed, one action to undo.

## Phase 6 — Polish

- Command bar as its own surface
- Project overview tab
- Every empty and error state
- Light theme
- Onboarding on first launch
- Context compaction
- 60fps audit on integrated graphics
- Full keyboard path, screen-reader labels on all Rio surfaces

## Phase 7 — Windows release

- `vscode-win32-x64` build in CI, on `windows-2022`
- Inno Setup system and user installers, branded wizard
- Portable zip
- File associations and Start menu entry
- Update feed
- Code-signing slot, unsigned until a certificate exists
- Release notes and a README that describes RioCodes, not Code-OSS

## First vertical slice

Before Phase 4, prove the whole path end to end at minimum depth:

> Launch → splash with the animated mark → home screen → open a folder → branded shell → open the Rio dock → paste an API key → "what does this project do?" → Rio reads real files and answers.

One provider, one model, three read-only tools, no diff gate. It touches brand, shell, settings, secure storage, streaming, tools, and the dock — every seam in the product. Seams are where this kind of project fails, and they fail cheaply now instead of expensively in Phase 6.

## Deliberately out of scope for 1.0

Named so they don't creep in: multi-file autocomplete, inline ghost-text completion, MCP servers, extension marketplace of our own, remote/SSH workspaces, collaborative sessions, macOS and Linux installers, telemetry, accounts, billing.

MCP and inline completion are the strongest 1.1 candidates.
