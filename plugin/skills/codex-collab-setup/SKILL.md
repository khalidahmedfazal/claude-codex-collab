---
name: codex-collab-setup
description: Set up Claude Code and Codex as peer reviewers on this machine. Installs the Codex plugin for Claude Code, gives Codex the read-only claude-peer skill, adds the approval rule, and adds the peer rules to both agents. Use when the user asks to set up, install, update, repair or check Codex collaboration or the claude-peer skill.
---

<!-- AI-drafted, unreviewed (2026-12-18) -->

# Codex collab setup

Two directions:
- Claude → Codex: the official `codex` plugin (`/codex:review`, `/codex:adversarial-review`, `codex:codex-rescue`).
- Codex → Claude: the `claude-peer` Codex skill runs `claude -p` read-only (Read, Grep, Glob).

The files to install are in `kit/` next to this file. Copy them; never retype them.

## Rules
- Do one step at a time. Show what will change (file and lines), and wait for the user's yes.
- A step already done: say so and skip it. A file that exists and differs from the kit: show the diff, ask before replacing.
- Write UTF-8 without BOM. Codex skips a skill file that has one. In Windows PowerShell 5.1, copy files with `Copy-Item`; append text with `[IO.File]::AppendAllText($path, $text, (New-Object Text.UTF8Encoding $false))`.

## 0. Check
- `claude --version`, `codex --version`, `codex login status`.
- Missing or logged out: stop and tell the user what to install or run.

## 1. Codex plugin for Claude Code
Slash commands: the user types them.
```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/codex:setup
```
- Keep the stop-review gate off.
- Done when `/codex:setup` reports Codex ready.

## 2. claude-peer skill for Codex
Copy `kit/claude-peer` to `~/.agents/skills/claude-peer`.
- Windows: `New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null; Copy-Item -Recurse -Force "<kit>\claude-peer" "$HOME\.agents\skills\"`
- macOS/Linux: `mkdir -p ~/.agents/skills && cp -R "<kit>/claude-peer" ~/.agents/skills/`
- Done when the installed `SKILL.md` matches the kit and does not start with bytes `EF BB BF`.

## 3. Approval rule for Codex
Append `kit/snippets/codex-default.rules` to `~/.codex/rules/default.rules` (create the file if missing).
- Skip if a `prefix_rule` for `claude` / `claude.cmd` is already there.
- Done when `codex execpolicy check --rules ~/.codex/rules/default.rules -- claude.cmd -p` (macOS/Linux: `claude -p`) returns `"decision":"prompt"`.

## 4. Peer rules for both agents
| Snippet | Goes into |
|---|---|
| `kit/snippets/AGENTS.md-peer-section.md` | `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` |
| `kit/snippets/CLAUDE.md-codex-section.md` | `~/.claude/CLAUDE.md` only (Codex must not read it) |

- Heading already there: show the difference from the kit, change nothing unless the user asks.
- If `~/.codex/AGENTS.md` is a link to `~/.claude/AGENTS.md` and `~/.claude/CLAUDE.md` imports it with `@AGENTS.md`, put the peer section once in `~/.claude/AGENTS.md`.
- Offer, don't push: one shared file. Make `~/.codex/AGENTS.md` a link to `~/.claude/AGENTS.md` and add `@AGENTS.md` to `~/.claude/CLAUDE.md`. A file link on Windows needs an admin PowerShell or Developer Mode.

## After
- Report a table: step | done, skipped or already there | check result.
- Tell the user to restart Claude Code and Codex so both load the rules.
- Use: in Claude, "ask Codex to review this". In Codex, "get Claude's opinion on this plan or diff".
