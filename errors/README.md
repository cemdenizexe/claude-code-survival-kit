# Error Cookbook

Hit a Claude Code error? Search this page (Ctrl+F) for the exact message. Each entry: what it means, why it happens, the fix, and a permanent guardrail.

All entries are real, reproduced errors — not speculation.

---

## `FINDSTR: Cannot open R:/`  /  `FINDSTR: Cannot open srccomponents...`

**When:** Claude Code (or you) runs a `findstr` search in a bash shell, often for a verification step like checking for forbidden patterns in source files.

**Why:** `findstr` is a Windows **CMD** tool, not a bash tool. When invoked through bash:
- Backslash paths (`src\components\settings\`) lose their separators and become one mangled token (`srccomponentssettings`), so the path can't be opened.
- A `/R` flag intended as "regex mode" is interpreted as a path starting with `R:/`, which doesn't exist.

**Fix:** Use `grep`, which is bash-native, with forward slashes:

```bash
grep -rE "pattern1|pattern2" src/components
```

For verification checks that should pass when nothing matches, append `|| echo "clean"` so grep's exit-code-1-on-no-match isn't treated as a failure:

```bash
grep -rE "TODO|FIXME" src || echo "clean"
```

**Guardrail:** Add to `CLAUDE.md`: *"Never use findstr in bash; use grep -rE with forward slashes and || echo clean."*

---

## `Error: Claude Code cannot be launched inside another Claude Code session.`

Full message: *"Nested sessions share runtime resources and will crash all active sessions. To bypass this check, unset the CLAUDECODE environment variable."*

**When:** You run a script (often a start.ps1/start.sh that calls `claude`) from a terminal that was itself opened inside a Claude Code session.

**Why:** Claude Code sets `CLAUDECODE=1` in its environment. That variable is inherited by any terminal spawned from the session and lingers. Launching `claude` again sees the variable and refuses, to avoid nested sessions crashing each other.

**Fix:** Either —
- Open a **fresh standalone terminal** (not one spawned from a Claude Code session) and run the script there, or
- Clear the variable first:
  - bash: `unset CLAUDECODE`
  - PowerShell: `Remove-Item Env:CLAUDECODE`

Verify it's gone — `echo $CLAUDECODE` (bash) or `$env:CLAUDECODE` (PowerShell) should be empty.

**Guardrail:** Run session-launching scripts from a clean terminal, never from inside an active Claude Code session.

---

## Compound command blocked: `cd <path> && git commit ...`

Symptom: a command using `cd ... &&` is rejected, or the session becomes unstable, with a note about **bare repository** protection requiring approval.

**When:** Claude Code tries to chain a directory change with a git operation, e.g. `cd D:/project && git commit -m "..."`.

**Why:** Compound commands that combine `cd` with `git` are gated by Claude Code's bare-repository protection — a safeguard against a class of attacks where a malicious working directory hijacks git operations.

**Fix:** Split into separate commands, one per call. Don't change directory inside the command; rely on the working directory already being correct:

```bash
git add -A
```
```bash
git commit -m "feat: short summary"
```
```bash
git push origin main
```

**Guardrail:** *"One command per call. Never chain with &&. Never cd inside a git command."*

---

## Heredoc commit message hangs or is blocked

Symptom: `git commit -m "$(cat <<'EOF' ... EOF)"` is rejected or triggers an approval gate.

**When:** Generating a multi-line commit message via a heredoc subshell.

**Why:** The heredoc is a compound shell construct and hits the same command-safety gate as `cd && ...`.

**Fix:** Use a single-line commit message:

```bash
git commit -m "feat: concise one-line summary"
```

Need a detailed body? Commit the one-liner, then `git commit --amend` in a separate step, or keep the detail in the PR description instead.

**Guardrail:** *"Single-line commit messages only. No heredoc."*

---

## Backslash paths silently broken in bash

Symptom: a tool reports a file or directory "not found" even though it exists, and the path in the error looks like one run-together word.

**When:** Any Windows-style backslash path (`src\lib\db\schema.ts`) passed through bash to another tool.

**Why:** In bash, `\` is an escape character. `src\lib` becomes `srclib` after bash strips the backslashes before the tool ever sees them.

**Fix:** Always use forward slashes. They work on Windows too, in virtually every tool and in Node:

```bash
cat src/lib/db/schema.ts
```

**Guardrail:** *"Forward slashes in all paths, always — even on Windows."*

---

## Contributing a new entry

Open an issue or PR with:
- The **exact error text** (so others can search it).
- Your **OS and shell**.
- What **triggered** it.
- The **fix that worked**.

Reproduced, real errors only.
