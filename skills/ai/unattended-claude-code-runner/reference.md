# Unattended Claude Code Runner: Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative, load-bearing lines only; replace `<...>` placeholders.

---

## commit-msg hook in the runner's clone

```bash
#!/bin/sh
# <runner-clone>/.git/hooks/commit-msg  (local to the clone, not committed)
sed -i -e '/^Co-Authored-By: Claude/d' -e '/Generated with \[Claude Code\]/d' "$1"
```

## Headless invocation with tool lists

```bash
cd <runner-clone>
claude -p "$(cat runner-prompt.md)" \
  --allowedTools "Read" "Edit" "Write" "Bash(git:*)" "Bash(gh issue:*)" "Bash(gh pr create:*)" \
  --disallowedTools "Bash(gh api:*)" "Bash(az:*)" "Bash(git push --force:*)" "Bash(<deploy-command>:*)"
```

`runner-prompt.md` carries every project rule (no attribution, branch naming, never merge, what to leave alone), because the clone has its own project-memory key. Dry-run first with a harmless prompt that asks for a denied command and confirm it is refused.

## Oldest-first queue

```bash
gh issue list --label daily --state open --search "sort:created-asc" --limit 1 --json number,title
```

## Handover

```bash
gh issue edit <n> --remove-label daily     # before a person starts work on a queued issue
```

## Once-a-day weekday guard (PowerShell, for a task triggered daily and at logon)

```powershell
$stamp = "<runner-clone>\..\runner-last-run.txt"
$today = (Get-Date).ToString('yyyy-MM-dd')
if ((Get-Date).DayOfWeek -in 'Saturday','Sunday') { exit 0 }
if ((Test-Path $stamp) -and ((Get-Content $stamp) -eq $today)) { exit 0 }
Set-Content -Path $stamp -Value $today -Encoding ascii
# ... run claude -p, then append the summary to <log-path>
```
