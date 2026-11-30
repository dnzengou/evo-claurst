# Roadmap

Concrete next-up items for evo-claurst, ordered by impact-to-effort. Each item names the crate, the concrete surface to touch, and the inspiration (with licence notes where it matters).

## P0 — safe to ship, direct user value

### 1. Provider failover chain (`crates/api`)

Claurst already routes across providers; what it doesn't do is **fall over** when the primary is 5xx / rate-limited / timing out. A failover chain is a config-level feature, no new dependency.

- Config: `providers.failover = ["anthropic", "openai", "google"]` in `settings.json`.
- Trigger on: HTTP 429/5xx, provider-reported overload, three consecutive stream resets.
- Attribution in the chat transcript: `[failover: anthropic → openai, reason=overload_529]` so the user sees it.
- Tests: `crates/api/tests/failover.rs` with mocked error bodies.

Inspired by mudler/LocalAI's model failover chains (MIT). Not a copy — a parallel idea at a different layer.

### 2. Budget caps for headless + `/goal` (`crates/cli`, `crates/commands`)

Token-count, dollar-cost, tool-call-count and session-turn limits. Prevents runaway CI jobs and unexpected bills.

- CLI flags: `--max-tokens`, `--max-cost-usd`, `--max-tool-calls`, `--max-turns`.
- `/goal` respects them silently; `--print` hard-fails with a non-zero exit when breached.
- Prices come from `llm-prices` (already a dependency after #538).
- Document in `docs/advanced.md` next to the headless section.

Inspired by HarnessLab's claw-code-agent budget system (Python).

### 3. Plan mode (`crates/commands`)

A read-only plan. Writes to `plans/<slug>.md` in the repo and **cannot** touch product code. Pair with a `/start-work` that iterates the plan's checklist until every box is checked.

- `/plan <objective>` → produces `plans/<yyyymmdd-slug>.md` with: problem, affected files, step-by-step tasks, test strategy, open questions.
- `/start-work plans/<slug>.md` → consumes the plan file as the goal, uses `/goal` under the hood.
- The plan-mode turn is sandboxed to `Read`, `Grep`, `Glob` and `Bash --dry-run` only.

Inspired by lazycodex's plan mode (MIT). Steals the shape, not the code.

## P1 — meaningful quality bumps

### 4. Preflight context-length check with auto-compact (`crates/api`)

Right now context compaction fires after the provider errors. Compute `prompt_tokens + estimated_completion` before the call; if it exceeds the model's window from the registry, compact first.

- Shared pre-send hook in `crates/api/src/provider.rs`.
- Respects `supports_thinking` and reasoning budgets.
- Avoids a cycle of error → retry → compact → retry.

Inspired by claw-code-agent's preflight length check.

### 5. Status-line event states (`crates/tui`)

A small, useful UX win: map the agent loop's lifecycle to a single status-line glyph + verb. `thinking` while a provider call is in flight, `editing` during Edit/Write, `shelling` during Bash, `juggling(N)` with ≥2 live subagents, `idle` otherwise, `done` for one frame after turn-end.

- Hook into the existing event bus in `crates/tui/src/events.rs`.
- No new deps.
- Keyboard-inspectable only; no desktop pet, no system tray, no AGPL dependency.

Inspired by the state model in rullerzhou-afk/clawd-on-desk (AGPL — do not pull code; only the state taxonomy, which is not copyrightable).

### 6. Remote approval for long headless runs (`crates/cli`, new optional feature)

For long `--print` or `/goal` runs on CI/servers: send permission requests to a configured channel and wait for Allow/Deny.

- Feature-flagged behind `--remote-approve <channel-url>`.
- Backends to start with: a plain HTTPS webhook you host, and `ntfy.sh` (free, zero account).
- Default-off. Not a dependency of the main binary.

Inspired by clawd-on-desk's Telegram/Feishu approval — reimagined as a generic webhook, not a vendor integration.

## P2 — lower impact, still useful

### 7. `claurst doctor` (`crates/cli`)

Health check that reports: provider auth state, model registry hits, writable config path, sandbox mode, MCP server reachability, disk free, update availability. Non-interactive, exit-code driven, friendly to CI.

Inspired by lazycodex's `doctor`.

### 8. Per-skill `allowed-tools` enforcement (`crates/plugins`)

Honour `allowed-tools:` in a skill's frontmatter at the executor boundary, not just at the listing layer. A skill that doesn't declare `Bash` cannot shell out even if the model tries.

Inspired by Clawd-Code's SKILL.md contract (but **not** its code — that project has leaked-source provenance; we only borrow the contract shape, which is also the Claude Code / Agent SDK public contract).

## Non-goals (explicit)

Flagged after reading the reference set. These are things we will **not** adopt:

- **Leaked-source provenance.** Any code or wire format copied from a project that was itself built from leaked TypeScript. Our `spec/` + `src-rust/` chain stays clean-room.
- **Desktop pet / sprite art.** Clawd's art is Anthropic's property per upstream's own README.
- **AGPL dependencies.** Would force Claurst's effective licence to AGPL downstream.
- **Base64 key "obfuscation."** It's not obfuscation.
- **Donation wallets, personal promo, or AI-persona maintainers** in docs or UI.
- **Sprawling integrations** (30+ third-party agents, 80+ model backends, P2P, Kubernetes, Discord). Claurst is a terminal coding agent, not a platform.
- **Free-text plugin hooks injected into the system prompt.** Hooks already have a typed JSON stdin/stdout contract — don't weaken it.

## How we'll ship this

- One PR per P0 item, each ≤ 500 lines of diff.
- Each PR adds tests before implementation (AGENTS.md rule: run the test you write until it passes).
- No speculative refactors around the change.
- No commits to `src-rust/` from a session without explicit user approval.
