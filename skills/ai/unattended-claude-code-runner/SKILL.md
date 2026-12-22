---
name: unattended-claude-code-runner
description: Run Claude Code headless on a schedule in a separate clone to work a GitHub issue queue, covering rules that project memory does not carry, a commit-msg hook for attribution, tool allow and deny lists, oldest-first issue ordering, an owner summary in place of missing notifications, a once-a-day weekday guard, and handing queued issues back to a person
author: PowerData
version: 1.0.0
license: MIT
---

# Unattended Claude Code Runner

## Purpose

Run Claude Code non-interactively (`claude -p`) on a schedule, in its own clone of a repository, so it works through a labelled GitHub issue queue while nobody is watching. The traps are rules that silently do not load in the clone, tools the runner should never use, a queue processed in the wrong order, work the owner never hears about, and duplicate work when a person takes an issue over.

## When to use

When setting up a scheduled, unattended Claude Code job that picks issues from a queue label and raises pull requests, or when such a runner breaks a project rule, runs at the wrong time, processes issues newest first, or duplicates work someone else picked up. For scheduling on GitHub Actions instead of a local scheduler, see `github-actions-scheduled-automation`.

## Inputs expected

Partial inputs are fine.

- The repository, and where the runner's separate clone lives
- The queue label (for example `daily`) and how issues are chosen
- Project rules the runner must follow (attribution, branching, what it must never touch)
- Commands it must never run (deploys, `gh api`, `az`, force push)
- The scheduler (for example Windows Task Scheduler) and when runs should happen
- How the owner wants to review what the runner did

---

## Guiding principles

- **Project memory does not follow the clone.** A headless `claude -p` run in a separate clone gets a different project-memory key, so rules saved in the main checkout's memory (for example "no AI attribution") do not load there. Put every rule in the runner prompt.
- **Enforce what matters with a hook, not only a prompt.** Strip attribution with a local `commit-msg` hook in the clone, so a commit cannot carry it even if the prompt is ignored.
- **Restrict tools explicitly.** Use `--allowedTools` and `--disallowedTools`; deny deploy commands, `gh api`, `az` and force push. Dry-run the permissions before the first scheduled run.
- **Ask for the order you want.** `gh issue list` returns the newest issues first, so an oldest-first queue needs `--search "sort:created-asc"`.
- **Write your own report.** GitHub does not notify you about pull requests and merges made under your own account, so the runner needs its own log or summary for the owner to review.
- **Guard the schedule in the script.** Run at most once a day and skip weekends. The task also fires at logon to catch up after a missed run, so the once-a-day guard is what prevents a second run.
- **Take issues out of the queue before taking them over.** Remove the queue label first (`gh issue edit <n> --remove-label daily`), or the next run duplicates the work in its separate clone.

## Process

1. **Create the separate clone** for the runner, never the checkout a person works in.
2. **Install a local `commit-msg` hook** in the clone that strips attribution lines.
3. **Write the runner prompt** with every project rule spelled out, because the clone's project memory is empty of them.
4. **Set the tool lists**: allow only what the work needs; deny deploy commands, `gh api`, `az` and force push.
5. **Dry-run the permissions** with a harmless prompt and confirm denied commands are refused.
6. **Select issues oldest first** with `gh issue list --label <label> --search "sort:created-asc"`.
7. **Write a run log and summary** of issues taken, branches, pull requests and merges, where the owner will read it.
8. **Schedule the task** daily and at logon, with a guard that exits if it already ran today or it is a weekend.
9. **Document the handover rule**: before working a queued issue yourself, remove its queue label.

See [`reference.md`](reference.md) for the hook, the invocation flags, the queue query and the guard.

## Output format

1. **Clone and memory**: clone location, and the rules moved from memory into the prompt
2. **Attribution enforcement**: the `commit-msg` hook and where it is installed
3. **Tool permissions**: allowed and denied tools, and the dry-run result
4. **Issue queue**: label, ordering query, and selection rule
5. **Owner reporting**: log and summary location and contents
6. **Schedule and guard**: triggers, once-a-day and weekday rules
7. **Handover rule**: how a person takes over a queued issue

## Quality checklist

- [ ] The runner works in its own clone, not a person's checkout
- [ ] Every project rule is in the runner prompt; none relies on project memory
- [ ] A local `commit-msg` hook in the clone strips attribution
- [ ] Deploy commands, `gh api`, `az` and force push are denied, and the denial was dry-run
- [ ] The queue query uses `--search "sort:created-asc"`
- [ ] The runner writes a log or summary the owner reviews
- [ ] The scheduled task runs at most once a day, skips weekends, and tolerates the logon trigger
- [ ] The handover rule (remove the queue label first) is written down where people will see it

## Avoid

- Assuming rules saved in the main checkout's memory apply in the runner's clone
- Relying on the prompt alone to keep attribution out of commits
- Running headless with unrestricted tools, or scheduling before dry-running the permissions
- Using plain `gh issue list` for an oldest-first queue
- Expecting GitHub notifications for pull requests and merges made under your own account
- A schedule that can run twice in a day after a logon catch-up, or on weekends
- Picking up a queued issue by hand without removing its queue label

## Example usage

> "I want Claude Code to work through issues labelled `daily` every weekday morning in a separate clone and open pull requests. Last week it added AI attribution despite my memory rule, started with the newest issue, ran twice on Monday, and duplicated an issue I had already started. Set it up properly."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
