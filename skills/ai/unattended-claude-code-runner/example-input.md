# Example Input

## Context

A data engineer keeps a backlog of small, well-specified issues in `<owner>/<repo>` labelled `daily`. They want Claude Code to pick up one issue each weekday morning, work it in a separate clone at `<runner-clone>`, and open a pull request for review. The machine is a Windows laptop; the job is a Windows Task Scheduler task that calls `claude -p`.

## Input provided

**Current set-up:**

- The runner prompt says "work the next `daily` issue and open a PR"
- "No AI attribution in commits" is saved in Claude Code memory from the main checkout
- No tool restrictions are set
- The script uses `gh issue list --label daily --limit 1`
- The task triggers daily at 07:00 and at logon

**What went wrong:**

1. Commits from the runner carry an AI co-author line
2. It took the newest `daily` issue rather than the oldest
3. On Monday it ran at 07:00 and again at logon; it also ran on Saturday
4. The owner only noticed two merged PRs days later
5. The owner started an issue by hand and the runner opened a duplicate PR the next morning

**Ask:** make the runner safe and predictable to leave running.
