## Codex
- Offer in one line, ask first, never auto-run: plan review for risky plans before approval; `/codex:review` (or `/codex:adversarial-review` for payments, auth or data) before committing non-trivial changes; blind diagnosis after 2 failed debugging hypotheses; `/codex:transfer` near my usage limit.
- Always report what Codex returned as a table: finding | verdict (verified at file:line, or false positive and why) | action.
- `codex:codex-rescue` only on explicit request; read-only unless told to write; writes go in a separate worktree.
- Stop-review gate stays off.
