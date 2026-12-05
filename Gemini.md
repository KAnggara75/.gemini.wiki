# Gemini & Antigravity CLI Configuration

This repository serves as the **single source of truth** for personal Gemini and Antigravity CLI configurations, operational rules, statusline/title hooks, and custom agent skills.

## Repository Structure

| Path | Description |
| :--- | :--- |
| `antigravity-cli/` | Antigravity CLI settings (`settings.json`), responsive tmux statusline (`statusline.sh`), and terminal title hook (`title.sh`). |
| `config/` | Shared configuration templates (`config.json`, `mcp_config.json`). |
| `skills/` | Custom agent skills synced to `~/.agents/skills/`, `~/.gemini/antigravity-cli/skills/`, and `~/.gemini/config/skills/`. |
| `.context/` | Baseline project memory (`PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `CODEBASE_MAP.md`, `DECISIONS.md`, `TODO.md`). |
| `AGENTS.md` / `GEMINI.md` | Workspace operational rules and delivery standards. |
| `install.sh` | Installer and symlink orchestrator into `~/.gemini/` and `~/.agents/`. |

## Custom Skills

- **`ka-context`** — Bootstrap project memory and architectural documentation into `.context/` with strict evidence classification (`CONFIRMED` / `INFERRED` / `UNKNOWN`).
- **`ka-del-conversation`** — Inspect and clean up Antigravity conversation history databases (CLI, IDE, Core) via Python & SQLite.
- **`ka-git-commit`** — Conventional Commit generator and atomic commit runner (`commit A` / `commit 1/1` for per-file commits, `commit B` / `commit all` for combined commits).
- **`ka-pr`** — Automated Pull Request creation for on-premise Bitbucket Server via REST API.
- **`ka-review`** — Code reviewer and PR quality gatekeeper for Java (Quarkus, Spring Boot, Kafka) and Go.

## Operational Rules

- **RTK (Rust Token Killer)**: Standard shell commands are proxied through `rtk` via hooks to reduce token usage.
- **Context7 MCP**: Used for up-to-date library, framework, and SDK documentation (`resolve-library-id` → `query-docs`).
- **Workspace Boundary & Transparency**: Never modify files outside the active workspace without explicit user review and approval.
- **Delivery Standards**: Follow Conventional Commits (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`) and prefer contained local implementations.

## Security & Privacy

- Local credentials, conversation histories, and runtime caches are excluded via `.gitignore`.
- `config/config.json` and `config/mcp_config.json` are protected from accidental secret leaks using `git update-index --skip-worktree`.
