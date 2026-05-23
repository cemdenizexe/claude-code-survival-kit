# Claude Code Survival Kit

> Real Claude Code errors, their causes, and one-line fixes — with permanent guardrails so neither you nor Claude Code repeats them. Less trial-and-error, fewer wasted tokens.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

Claude Code is great until you hit a cryptic error, paste it back, and watch it retry the same broken command — burning tokens, going in circles. The root cause: **Claude Code has no memory between sessions.** If a fix isn't written into a file it reads every session, it's forgotten.

This kit fixes that two ways:

- **Copy-paste snippet** for your project's `CLAUDE.md` — zero install.
- **Claude Code skill** — auto-triggers when relevant, no manual paste.

Most Claude Code guides assume macOS or Linux. This one pays special attention to **Windows + bash**, where the sharpest edges live.

## Quick start

### Option A — Snippet (zero install)

Copy [`snippets/CLAUDE.md.snippet`](snippets/CLAUDE.md.snippet) and paste it at the bottom of your project's `CLAUDE.md`. Claude Code reads `CLAUDE.md` every session, so the guardrails are now permanent.

### Option B — Skill (auto-triggered)

Copy the [`skill/survival-kit/`](skill/survival-kit/) folder into your project's `.claude/skills/` directory. Claude Code loads it automatically and applies the rules when it recognizes a relevant situation.

Use both for belt-and-suspenders.

## What's inside

| Path | Purpose |
|------|---------|
| [`errors/`](errors/README.md) | Searchable catalog. Hit an error? Ctrl+F the exact message — the fix is there. |
| [`snippets/`](snippets/CLAUDE.md.snippet) | The paste-in guardrail block. |
| [`skill/`](skill/survival-kit/SKILL.md) | The auto-triggered skill version. |

## Covered errors

- `FINDSTR: Cannot open R:/` — using Windows findstr in bash
- `cannot be launched inside another Claude Code session` — lingering CLAUDECODE env var
- Compound `cd && git` blocked — bare-repository protection gate
- Heredoc commit messages blocked — same gate
- Backslash paths silently broken in bash

## Contributing

Hit a Claude Code error not covered here? Open an issue or PR with: the exact error text, your OS/shell, what triggered it, and the fix that worked. **Reproduced, real errors only — no speculative tips.**

## License

[MIT](LICENSE). Use it, fork it, ship it.

---

If this saved you a debugging session, a star helps others find it.
