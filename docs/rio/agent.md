# Agent Specification

## Shape

A tool-calling loop. Rio receives the conversation plus a tool manifest, streams a reply, and when that reply contains tool calls they are gated, executed, and fed back. It repeats until Rio answers without calling tools, or `rio.maxAgentSteps` is reached, or the user stops it.

```
send(system + steering + history + tools)
  ├─ stream text  → render into the dock
  └─ tool calls?
       ├─ no  → turn ends
       └─ yes → for each: gate → execute → collect result
                append results, loop
```

Every provider is normalised to one internal event stream: `text`, `tool_start`, `tool_args_delta`, `tool_end`, `usage`, `error`, `done`. The UI and the loop never learn which vendor is behind them.

## Providers

Three adapters, no SDK dependencies — global `fetch` plus a hand-written SSE parser. A built-in extension that pulls a vendor SDK is a supply-chain and bundle problem for no gain.

| Adapter | Endpoint | Notes |
|---|---|---|
| `anthropic` | `/v1/messages` | Native `tool_use` blocks, `x-api-key` header |
| `openai` | `/v1/chat/completions` | `tool_calls` deltas, `Authorization: Bearer` |
| `openai-compatible` | user's base URL | Same wire format, arbitrary host |

That third adapter is what makes OpenRouter, Groq, Together, vLLM, Ollama, and LM Studio work on day one without a line of per-vendor code. A first-party RioCodes endpoint later becomes a fourth adapter and a default base URL — no architectural change.

Model IDs are never hardcoded as an enum. `Select Model` calls the provider's `/models` and shows what the key can actually reach. Baked-in model lists go stale within weeks and produce 404s the user can't diagnose.

## Key storage

The key lives in `SecretStorage` — Windows Credential Manager on Windows, Keychain on macOS, libsecret on Linux. Never in `settings.json`, never in workspace state, never in logs.

`rio.apiKey` exists in settings as an entry point only. If a value appears there, it is moved to secret storage and the setting is blanked on the next activation, with a notification saying so. Settings sync would otherwise ship the key to a cloud in plain text.

Keys are redacted from every error surface, telemetry payload, and log line by a single sanitiser the transport layer applies before anything is written or shown.

## Tools

| Tool | Tier | Notes |
|---|---|---|
| `read_file` | auto | Byte-capped by `rio.contextFileMaxBytes`, offset/limit for large files |
| `list_dir` | auto | Depth-limited, respects `.gitignore` |
| `grep` | auto | ripgrep, capped results, include/exclude globs |
| `glob` | auto | Workspace file search by pattern |
| `get_diagnostics` | auto | Live language-server errors. The single highest-value tool an in-editor agent has and a CLI can't fake |
| `get_git_status` | auto | Branch, staged, unstaged, untracked |
| `get_git_diff` | auto | Working tree or staged diff |
| `write_file` | diff-gated | New files and full rewrites |
| `str_replace` | diff-gated | Exact-match surgical edit, the primary edit path |
| `rename_file` | diff-gated | |
| `delete_file` | ask | Always, regardless of tier |
| `run_command` | ask | Streams into a real terminal the user can read and interrupt |

`str_replace` is the default edit tool, not `write_file`. Rewriting a whole file to change three lines burns tokens, destroys unrelated edits, and produces a diff nobody can review.

### Boundaries

- Paths resolve inside workspace roots. Traversal outside is refused, not clamped.
- Symlinks escaping the workspace are refused.
- Binary files are refused for reads with a clear reason, not silently truncated.
- Commands inherit the workspace root as cwd and cannot change it outside the workspace.
- One command runs at a time. No parallel shell.

## Permission tiers

Set per-workspace in Settings → Permissions.

**Ask every time** — the default. Every edit shows a diff and waits. Every command waits. Nothing touches disk unapproved.

**Ask once per session** — the first approval of a given kind covers that kind for the session. Reads free, edits free after the first, commands still prompt per distinct command. This is where most users settle.

**Trusted** — reads, searches, diagnostics, and edits apply without prompting. Commands still prompt unless `rio.autoApprove.commands` is on. Checkpoints still record everything, so a bad run is one action from reverted.

No tier ever disables the blocklist.

### Blocklist

Always refused, in every tier, with the matched pattern shown:

- Recursive force deletion — `rm -rf`, `Remove-Item -Recurse -Force`
- Filesystem writes — `mkfs`, `dd if=`, `format C:`
- History destruction — `git push --force`, `git reset --hard`
- Machine state — `shutdown`, `reboot`
- Fork bombs
- Piping a remote fetch into a shell — `curl … | sh`

User-extensible via `rio.blockedCommandPatterns`. Entries can be added freely; removing a default requires confirming a dialog that names what it protects against.

A refusal is returned to the model as a tool error so it can adapt, and shown to the user as a red card naming the pattern. The model is never silently lied to about why something failed.

## Diff gate

No edit reaches disk before the user sees it, unless the tier says otherwise.

The tool result returned to the model reflects the user's actual decision — applied, partially applied, or rejected with the reason. A model told "success" when the user rejected the change will build on a file state that doesn't exist.

Card shows path, `+adds −dels`, a three-line preview, and `Review · Apply · Reject`. `Review` opens the full diff tab.

## Checkpoints

A checkpoint is taken before the first mutation of each turn: original content of every file about to change, plus creation and deletion records.

- `Revert Changes Made This Session` restores everything since the session started
- Each turn in the dock carries `Revert to here`
- Deleted files come back; created files are removed
- Reverts are announced in the dock as a system row, not a toast that disappears

Checkpoints are in-memory plus a `.rio/checkpoints` scratch dir, gitignored, cleared on session end. This is not version control and doesn't pretend to be — it's an undo for one agent run.

## Context

Assembled per request, in order:

1. **System prompt** — identity, tool contract, output rules
2. **Steering** — every `.md` in `rio.steering.directory` (default `.rio/steering`), verbatim
3. **Workspace facts** — root paths, detected stack, branch, OS, shell
4. **Open editors** — active file path and selection, other tabs by path only
5. **History** — prior turns, compacted when needed
6. **User message** — plus explicit `@file` / `#symbol` attachments

Steering files are a first-class feature, not a hidden prompt: they're project files, reviewable in git, editable by the team. `.rio/steering/` with a starter file is offered on first agent use.

Compaction triggers at 75% of the context window: oldest turns summarise into one system note, tool outputs truncate to their head and tail, file reads collapse to path plus line count. The last two turns are never compacted. The dock shows a divider reading `Earlier turns compacted` — the user always knows the agent's memory changed.

## Cancellation

`Stop` aborts the HTTP stream, sends `SIGTERM` to a running command, and leaves already-applied edits in place with a system row stating exactly what was applied before the stop. Partial state is stated, never guessed at.

## Failure surfaces

| Failure | Behaviour |
|---|---|
| 401 | "Invalid API key" + Set key action. Never a retry loop |
| 404 model | Names the model, offers Select Model |
| 429 | Exponential backoff, live countdown, cancellable, max 3 |
| Context overflow | Compact and retry once, then report |
| Malformed tool args | Returned to the model as an error to repair, max 2 attempts per call |
| Network loss | Single retry, then the raw error and Retry |
| Provider 5xx | Two retries with jitter, then the raw error |

Provider error bodies are surfaced verbatim. Wrapping a real diagnostic in friendly copy is the single most common way AI tools waste their users' time.
