# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`AGENTS.md` also applies: it covers module layout, code style, manual-testing expectations, and commit/PR conventions. This file focuses on the big-picture architecture and the non-obvious mechanics that span multiple files. Read both.

## What Prism is

A single web page fans one prompt out to **Claude**, **Gemini**, and **ChatGPT**, side by side. It does this by shelling out to each vendor's official CLI (`claude`, `agy`, `codex`), not by calling any model API. There are no API keys; the CLIs authenticate with the user's existing subscription logins. Consequences that shape the whole codebase:

- The three CLIs must be installed, on `PATH`, and logged in on the host machine. A missing or signed-out CLI is a normal runtime state the code handles gracefully, not an error to crash on.
- The responders are coding **agents** that can use tools (web search, file reading), not bare chat endpoints. This is why isolation (below) matters.

## Commands

```bash
npm install          # Express + vendored browser libs
node server.js       # http://localhost:3000  (PORT=3001 node server.js to change port)
```

No build step, no linter, no working test command (`npm test` intentionally exits 1). Verify changes manually in the browser: model streaming, conversation save/load/delete, settings persistence, file attachments, temporary chats.

For the macOS LaunchAgent deployment, apply server changes with:
```bash
launchctl kickstart -k gui/$(id -u)/com.dongwookim.aggregationai   # restart
tail -f server.log server.err.log                                  # logs
```

## Architecture

Two files hold essentially everything:

- **`server.js`** (~940 lines, CommonJS Node/Express): routes, conversation persistence, settings, CLI process spawning, and per-model stream parsing.
- **`public/index.html`** (~2270 lines, vanilla JS, no framework/bundler): the entire single-page UI (HTML + CSS + browser JS). Browser deps are vendored in `public/vendor/` (`marked`, `mathjax`, `purify`) and loaded without a build step.

Keep server behavior in `server.js` and UI behavior in `public/index.html` unless a larger refactor is explicitly justified.

### The `MODELS` map is the core abstraction

In `server.js`, `MODELS` maps each provider id (`claude` / `gemini` / `codex`) to `{ label, cmd, args(prompt, ctx), parse(line) }`. `args` builds the CLI invocation; `parse` pulls plain text out of one line of that CLI's stdout (or is `null` when the CLI prints plain text to forward as-is). **To add, remove, or change how a model is invoked, edit this map** — the UI builds its panes from `GET /models`, and `/ask`, `/criticize`, `/regenerate` all iterate it.

Provider-specific quirks encoded there:
- **Claude**: `--output-format stream-json` deltas; `--dangerously-skip-permissions` (enables all tools headlessly); `--strict-mcp-config` (ignore the user's global `~/.claude.json` MCP servers, which can hang); unselected skills disabled via `--disallowedTools Skill(name)`, which must stay LAST because it is variadic.
- **Gemini**: runs through **Antigravity (`agy --print`)**, not the Gemini CLI (Google ended that free tier). `--model` is REQUIRED or it hangs headlessly. Plain-text stdout, forwarded as-is.
- **Codex**: `codex exec --json --sandbox read-only`. Prompt must precede `-i` image args (variadic). No per-skill CLI flag exists, so enabled skills are steered through a prompt preamble (`codexSkillPreamble`), not a flag.

### Conversation data model (tree of thoughts)

A conversation is a **forest of response nodes**, persisted as one JSON file per chat under `data/` (gitignored). Shape (`version: 3`):
- A **group** is one prompt expansion: one node per answering model, created together.
- Each **node** carries its own `parentId` (the answer it continues from). Branching from a single answer makes all new nodes share that parent (convergent); continuing from a prompt/group gives each model its own parent (parallel lineages).
- `mode` is `linear` (Standard: side-by-side panes) or `tree` (node graph). A chat keeps the mode it was created in.
- `selected` is `{kind: 'node'|'group', id}` or null, and drives what the next prompt builds on.

`normalizeConv()` migrates older on-disk formats to v3 non-destructively (v1 linear `turns`, v2 `group.parentNodeId`); the file is only rewritten in v3 when next edited. **The client (`convModel` in index.html) mirrors this exact structure** and does its own tree layout/rendering, so server and client node/group/parentId semantics must stay in sync.

### Request/stream protocol

`/ask`, `/criticize`, `/consensus`, `/regenerate` stream **newline-delimited JSON** to the browser as CLIs produce output: events `{type: 'saved'|'chunk'|'done', model, ...}`. The server spawns all requested CLIs in parallel and interleaves their chunks. The group is saved to disk up front (so it appears immediately) and re-saved on completion with parsed answers. Group-wide derived results, `synthesis` (`/compare`), `critiques`/`critiquesOf` (`/criticize`), and `consensus` (`/consensus`, one judge model merging all answers into one, for Standard-mode Consensus chats), are persisted on the group object so they survive reloads.

## Non-obvious mechanics (know these before editing)

- **Scratch-dir isolation**: agent CLIs run with `cwd` set to `$TMPDIR/aggai-scratch` (or a per-request `uploads/<uuid>` subdir for attachments) so they never touch real projects. `ensureScratch()` re-creates it before every spawn because macOS purges `$TMPDIR`. **Never point an agent CLI at a real directory**; preserve this isolation.
- **`\x1e` (U+001E) block separator**: a single answer can contain several text blocks (reasoning/tool-call preambles, then the final answer). The server prefixes each new block with `\x1e`; the client renders all-but-last as muted meta. Applies to Claude (`content_block_start`) and Codex (multiple `agent_message` items).
- **`<<<SUMMARY>>>` marker**: every `/ask` prompt asks the model to end with a one-line summary used as its tree card. `parseSummary()` splits body from summary.
- **`<<<R>>>…<<</R>>>` fences**: `/compare` and `/humanize` run a one-shot `claude --model sonnet` with agentic tools disabled (`--disallowedTools Skill Task Bash`) and fence their structured output in these tags so metrics/preamble get stripped.
- **Gemini sign-out handling**: `agy` can block on an interactive sign-in, which the server can't answer. `AGY_LOGIN_RE` detects the prompt in stdout/stderr, kills the process, and returns a clean note instead of hanging.
- **CLI self-update watcher**: a long-running process can't spawn a CLI binary that was swapped underneath it. A 30s interval fingerprints the CLI binaries and `process.exit(0)`s on change so launchd respawns a fresh process.
- **Settings** live in `data/settings.json`: default models, per-service base-model override, standing `customInstructions` (personalization prepended to every prompt), and per-provider skill enable/disable.
- **Update banner**: `GET /version` compares the running commit against `origin/main` via GitHub's public compare API, so it works under launchd without git fetch or ssh keys.
- **Path-traversal guard**: conversation ids are sanitized by `safeId` before touching the filesystem. `data/` holds user conversations and settings and must never be committed.
