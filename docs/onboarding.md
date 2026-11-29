# Onboarding — First 5 minutes with Claurst

A linear path from zero to a useful prompt. Mirrors the on-page steward, written for humans and for agents indexing this repo.

## 1. Install

Pick one:

```bash
# macOS / Linux
curl -fsSL https://github.com/Kuberwastaken/claurst/releases/latest/download/install.sh | bash

# Windows (PowerShell)
irm https://github.com/Kuberwastaken/claurst/releases/latest/download/install.ps1 | iex

# npm
npm install -g claurst

# bun
bun install -g claurst
```

The installer verifies the release checksum before placing the binary on your `PATH`.

## 2. Connect a provider

```bash
claurst
# then, inside the TUI
/connect
```

Choose one of:

- **Anthropic** — API key; prompt caching and adaptive thinking are on by default
- **OpenAI** — API key
- **Google (Gemini)** — API key
- **OpenAI-compatible** — any URL that speaks the OpenAI chat-completions format (Ollama, LM Studio, vLLM, llama.cpp server, Together, Groq, Cerebras, DeepSeek, …)
- **ChatGPT / Codex** — subscription session with token refresh and reasoning replay
- **Free Mode** — experimental, picked from `/connect`
- **Local models** — see [`local-models.md`](local-models.md)

Keys live in your OS keychain. No telemetry.

## 3. Your first prompt

```
> refactor the error handling in src/foo.rs to return typed errors instead of panicking
```

Pair it with any of these when it helps:

- `/effort` — dial reasoning (low, medium, high, xhigh, max). Type `ultracode` anywhere in a prompt to run the top-effort plan-delegate-verify loop.
- `/goal <objective>` — multi-turn objective that survives past one normal turn
- `/sandbox-toggle` — turn the macOS Seatbelt shell sandbox on/off
- `/share` — publish the session to an unlisted GitHub Gist (experimental)
- `/fork` — fork the chat from here
- `/connect` — change provider mid-session

## 4. Extend — MCP, plugins, hooks, skills

- **MCP servers** — add to `settings.json` under `mcpServers`. stdio, SSE and HTTP transports. See [`mcp.md`](mcp.md).
- **Plugins** — drop under `.claurst/plugins/`. Can register commands, hooks, skills and MCP servers. See [`plugins.md`](plugins.md).
- **Hooks** — Claude Code's hook contract (JSON stdin/stdout, exit code 2, timeouts). See [`hooks.md`](hooks.md).
- **Skills** — live under `.claurst/skills/`, `.agents/skills/` or `.claude/skills/`. Listed to the model when matched.
- **Instruction files** — `AGENTS.md` and `CLAUDE.md` load from the git root down to the working directory, with `@include`.

## 5. Automate — headless & CI

```bash
# One-shot
claurst --print "summarise the diff on HEAD"

# Typed structured output
claurst --print --json-schema ./schema.json "what changed in this PR?"

# Resume the last session
claurst --continue

# Resume a specific session
claurst --resume <id>
```

Exit codes and the `stream-json` event shape are documented in [`advanced.md`](advanced.md).

## 6. When you're stuck

- Press `?` on [claurst.kuber.studio](https://claurst.kuber.studio/) to open **Rustle**, the on-page steward.
- Read [`providers.md`](providers.md), [`configuration.md`](configuration.md), or [`tools.md`](tools.md).
- Open an issue at [github.com/Kuberwastaken/claurst/issues](https://github.com/Kuberwastaken/claurst/issues) with the `area:` label that fits (`crate:tui`, `crate:api`, `crate:tools`, `crate:mcp`, `crate:acp`).

## Trust and verifiability

- **Open source** — GPL-3.0, all code in [`src-rust/`](../src-rust/).
- **No telemetry, no remote eval.** All provider traffic flows machine → provider directly.
- **Signed releases** — built in GitHub Actions from the public `main` branch, checksummed by the install scripts.
- **Sandbox** — macOS Seatbelt by default, workspace-scoped elsewhere; network denied in the shell unless toggled.
- **Agent-readable site metadata** — [`/llms.txt`](/llms.txt), [`/agents.json`](/agents.json), JSON-LD `SoftwareApplication` + `FAQPage`.
