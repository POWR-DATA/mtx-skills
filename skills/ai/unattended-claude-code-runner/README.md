# Unattended Claude Code Runner

Run Claude Code headless on a schedule in a separate clone to work a GitHub issue queue, covering rules that project memory does not carry, a commit-msg hook for attribution, tool allow and deny lists, oldest-first issue ordering, an owner summary in place of missing notifications, a once-a-day weekday guard, and handing queued issues back to a person.

## What this skill does

Sets up a scheduled `claude -p` job that works through labelled GitHub issues in its own clone and raises pull requests without supervision. It makes sure project rules actually reach the runner, that it cannot run dangerous commands, that issues are taken oldest first, that the owner can see what happened, and that people and the runner do not work the same issue.

## When to use it

- Setting up an unattended Claude Code job against an issue queue
- The runner ignored a rule saved in project memory, such as no AI attribution
- The runner processed the newest issue first
- The scheduled task ran twice in a day or on a weekend
- You have no record of pull requests or merges the runner made
- A person and the runner both worked the same issue

## Example use cases

- Move memory rules into the runner prompt and add a `commit-msg` hook in the clone
- Deny deploy commands, `gh api`, `az` and force push, and dry-run the permissions
- Query the queue oldest first with `--search "sort:created-asc"`
- Remove the queue label before taking over an issue the runner would otherwise pick up

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts: `commit-msg` hook, `claude -p` with `--allowedTools` and `--disallowedTools`, oldest-first queue query, handover command, once-a-day weekday guard |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Describe the repository, the queue label, the project rules and forbidden commands, and the scheduler, then follow the structured output. Load `reference.md` for snippets. Related skill: `github-actions-scheduled-automation` if the schedule runs on GitHub Actions rather than a local machine.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
