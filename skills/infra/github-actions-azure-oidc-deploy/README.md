# GitHub Actions Azure OIDC Deploy

Deploy to Azure from GitHub Actions with OIDC federated credentials in a public repository, covering immutable-id subjects and AADSTS700213, environment secrets and log masking, job gating on a repository variable, testing from a branch, and configuration drift from environment secrets.

## What this skill does

Sets up a GitHub Actions deploy to Azure that signs in with a federated credential rather than a stored secret, and keeps tenant identifiers out of public workflow logs. It covers the subject format newer repositories present, what to store as secrets, how to mask ids the cloud API returns, how to gate and test the job, and why CI becomes the owner of deployed configuration.

## When to use it

- Setting up `azure/login` with a federated credential for the first time
- `azure/login` fails with AADSTS700213
- A repository that deploys to Azure is public, or about to be made public
- Workspace names, ids or emails appear in workflow logs
- A job-level `if:` on an environment variable never runs
- A local `.env` change keeps being undone after the next deploy

## Example use cases

- Rebuild a federated credential subject from the owner and repository ids
- Move tenant identifiers from variables to environment secrets and mask returned resource ids
- Gate the deploy job on a repository-level `DEPLOY_ENABLED` variable
- Dispatch the deploy workflow from a feature branch through a temporary branch policy

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts: subject lookup with `gh api`, workflow skeleton, `::add-mask::` call, GUID log scan, branch testing |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Describe the repository, its visibility, the environment and identity used, and what the deploy tool prints, then follow the structured output. Load `reference.md` for snippets. Related skills: `github-actions-scheduled-automation` for scheduled and chatops triggers, and `git-secret-remediation` if a value has already been committed.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
