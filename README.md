# Claude Code ↔ Codex collaboration

<!-- AI-drafted, unreviewed (2026-12-18) -->

## Install (Claude Code plugin)
```
/plugin install codex-collab --marketplace khalidahmedfazal/claude-codex-collab
```
Then ask Claude: "set up Codex collaboration". The `codex-collab-setup` skill walks through the steps below, one approval at a time.

Update later: `/plugin marketplace update claude-codex-collab`.

The kit files live in `plugin/skills/codex-collab-setup/kit/`. Manual steps below use paths relative to that folder.

Two directions:
| Direction | How |
|---|---|
| Claude → Codex | Official `codex` plugin for Claude Code (`/codex:review`, `/codex:adversarial-review`, `codex:codex-rescue`) |
| Codex → Claude | `claude-peer` Codex skill: runs `claude -p` read-only (Read/Grep/Glob) for a second opinion |

## Prereqs
- Claude Code and Codex CLI installed and logged in.

## 1. Claude → Codex (plugin)
In Claude Code:
```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/codex:setup
```
Keep the stop-review gate off.

## 2. Codex → Claude (skill)
Copy `codex-skills/claude-peer` to `~/.agents/skills/claude-peer`.
- Windows: `Copy-Item -Recurse codex-skills\claude-peer "$HOME\.agents\skills\"`
- macOS/Linux: `cp -r codex-skills/claude-peer ~/.agents/skills/`
- Keep SKILL.md UTF-8 **without BOM** (Codex skips BOM'd skills).

## 3. Codex approval rule
Append `snippets/codex-default.rules` to `~/.codex/rules/default.rules`. Every Claude call then needs your approval.

## 4. Rules for both agents
- Paste `snippets/AGENTS.md-peer-section.md` into `~/.codex/AGENTS.md` (Codex) and your `~/.claude/CLAUDE.md` (Claude).
- Paste `snippets/CLAUDE.md-codex-section.md` into `~/.claude/CLAUDE.md` (when Claude offers Codex).
- Tip: one shared file — make `~/.codex/AGENTS.md` a symlink to `~/.claude/AGENTS.md` and add `@AGENTS.md` to `~/.claude/CLAUDE.md`.

## Use
- In Claude: "ask Codex to review this" → `/codex:review`.
- In Codex: "get Claude's opinion on this plan/diff" → uses `claude-peer`.
