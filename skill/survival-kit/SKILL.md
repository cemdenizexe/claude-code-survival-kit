---
name: survival-kit
description: >
  Cross-platform guardrails for Claude Code that prevent recurring, token-wasting
  mistakes — especially on Windows with bash. Use whenever running shell commands,
  searching files, committing with git, or launching scripts. Triggers on: findstr,
  grep, git commit, compound commands with &&, heredoc, CLAUDECODE, "cannot be
  launched inside another Claude Code session", "bare repository", path errors,
  backslash paths, or any command that just failed and is about to be retried.
---

# Claude Code Survival Kit

Apply these rules to avoid repeating known failures. They cost nothing to follow and save tokens by preventing failed-retry loops.

## Shell & command execution

**Never chain commands with `&&`.** Compound commands such as `cd <path> && git commit` trigger Claude Code's bare-repository protection and may terminate the session. Run each command as a separate tool call.

**Never use heredoc commit messages.** `git commit -m "$(cat <<'EOF' ... EOF)"` is a compound command and hits the same protection gate. Use a single-line message instead: `git commit -m "feat: short summary"`. If a longer body is needed, commit the one-liner first, then amend.

**Use forward slashes in all paths**, even on Windows (`src/lib/db`, not `src\lib\db`). Backslashes are mangled when bash forwards them to subprocesses.

## File searching

**Do not use `findstr` in a bash environment.** It is a Windows CMD builtin. Under bash:
- Backslash paths like `src\components\settings\` collapse into `srccomponentssettings`.
- `/R` regex invocations fail with `FINDSTR: Cannot open R:/`.

**Use `grep` with forward slashes:**

```
grep -rE "pattern" src/components
```

**Always append `|| echo "clean"`** for verification checks, because grep returns exit code 1 on no-match, which would otherwise be read as a failed command:

```
grep -rE "console\.log" src || echo "clean"
```

## Launching scripts / sessions

The `CLAUDECODE=1` environment variable persists in any terminal spawned from inside a Claude Code session. Running a script that launches `claude` from such a terminal throws:

```
Error: Claude Code cannot be launched inside another Claude Code session.
```

Fix: launch from a fresh standalone terminal, or clear the variable first — `unset CLAUDECODE` (bash) or `Remove-Item Env:CLAUDECODE` (PowerShell).

## Failure handling

Memory is file-based. Claude Code retains nothing between sessions unless it is written to a file read each session (`CLAUDE.md`, a skill, or a learnings doc).

When a command fails for an environment reason — wrong tool for the shell, wrong path format, a protection gate — **do not retry it unchanged.** Identify the cause and change the approach. Repeating an identical failing command wastes tokens and fails again.

When you discover a new recurring mistake during a session, suggest adding it to the project's `CLAUDE.md` so it persists.
