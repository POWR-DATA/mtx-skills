---
name: github-actions-azure-oidc-deploy
description: Deploy to Azure from GitHub Actions with OIDC federated credentials in a public repository, covering immutable-id subjects and AADSTS700213, environment secrets and log masking, job gating on a repository variable, testing from a branch, and configuration drift from environment secrets
author: PowerData
version: 1.0.0
license: MIT
---

# GitHub Actions Azure OIDC Deploy

## Purpose

Deploy to Azure (or services in the same tenant) from a GitHub Actions workflow using an OIDC federated credential instead of a stored client secret, without leaking tenant identifiers into public workflow logs. The traps are federated credential subjects that no longer match, values stored as variables instead of secrets, resource ids printed by the deploy tool, and configuration that CI quietly overwrites.

## When to use

When setting up or debugging a GitHub Actions deploy to Azure with `azure/login` and a federated credential, especially in a public repository. Apply before the first deploy, when `azure/login` fails with AADSTS700213, before making a repository public, when testing the workflow from a branch, and when a local configuration change keeps being undone. For scheduled workflows and chatops triggers, see `github-actions-scheduled-automation`.

## Inputs expected

Partial inputs are fine.

- The repository owner and name, and whether the repository is public
- The GitHub environment the job uses, and its deployment branch policy
- The Entra app registration or managed identity used for the federated credential
- What the deploy tool prints: resource ids, workspace names, emails
- Which configuration is deployed from environment secrets, and which lives only in a local `.env`

---

## Guiding principles

- **Copy the subject Azure was given, do not compose it.** Newer GitHub repositories present an OIDC subject with immutable ids, `repo:<owner>@<owner-id>/<repo>@<repo-id>:environment:<env>`. A federated credential written as `repo:<owner>/<repo>:environment:<env>` fails with AADSTS700213. A failed `azure/login` prints the exact subject it presented; copy that, or build it from `gh api users/<owner> --jq .id` and `gh api repos/<owner>/<repo> --jq .id`.
- **A public repository's workflow logs are public.** Store tenant identifiers (workspace names, tenant and client ids, emails) as environment secrets, which are masked, not as variables.
- **Mask what the cloud API returns.** Have the deploy tool emit `::add-mask::` for every resource id the cloud API returns, since those values never passed through a secret.
- **Prove the log is clean.** Scan a real run log for GUIDs before calling it clean.
- **Gate jobs on a repository variable.** A job-level `if:` cannot read environment variables, so gate the job on a repository-level variable such as `DEPLOY_ENABLED`.
- **Test from a branch through the branch policy, temporarily.** Add the branch to the environment's deployment branch policy, dispatch the workflow, then remove the policy.
- **Environment secrets are the source of truth for deployed configuration.** Once CI deploys configuration from environment secrets, a local-only change (for example switching off an integration in `.env`) is undone by the next CI deploy. Change the secrets as well.

## Process

1. **Create the GitHub environment** and its deployment branch policy (normally the default branch only).
2. **Store identifiers as environment secrets**: tenant id, client id, subscription id, workspace names, notification emails. Keep only non-sensitive switches as variables.
3. **Add the federated credential** on the app registration or managed identity with the subject `repo:<owner>@<owner-id>/<repo>@<repo-id>:environment:<env>`, using ids from `gh api`.
4. **Write the workflow** with `permissions: id-token: write`, `environment: <env>`, `azure/login` reading the ids from secrets, and a job-level `if:` on a repository variable such as `vars.DEPLOY_ENABLED`.
5. **Mask returned ids** by having the deploy tool print `::add-mask::<value>` for each resource id before any other output uses it.
6. **Test from the feature branch**: add it to the deployment branch policy, dispatch, inspect, remove it from the policy.
7. **If login fails with AADSTS700213**, copy the subject from the failed `azure/login` output into the federated credential and rerun.
8. **Scan the run log** for GUIDs and any identifier that should have been masked; fix and rerun until clean.
9. **Record the configuration rule**: deployed configuration changes go into the environment secrets, not only into `.env`.

See [`reference.md`](reference.md) for the subject lookup, the workflow skeleton, the mask call and the log scan.

## Output format

1. **Federated credential**: subject string with owner and repository ids, environment, how the ids were obtained
2. **Secrets and variables**: what is stored as environment secrets, what stays a variable, and why
3. **Workflow design**: permissions, environment, job gate, login step
4. **Log hygiene**: masking of returned ids, GUID scan result
5. **Branch testing**: policy change, dispatch, and removal steps
6. **Configuration ownership**: which values CI deploys from secrets and how to change them

## Quality checklist

- [ ] The federated credential subject uses the immutable-id form copied from `azure/login` or built from `gh api`
- [ ] Tenant, client and subscription ids, workspace names and emails are environment secrets, not variables
- [ ] The deploy tool emits `::add-mask::` for every resource id the API returns
- [ ] A real run log was scanned for GUIDs and found clean
- [ ] The job-level `if:` reads a repository variable, not an environment variable
- [ ] Any temporary branch added to the deployment branch policy was removed
- [ ] Local-only configuration changes have been mirrored into the environment secrets

## Avoid

- Writing the subject as `repo:<owner>/<repo>:environment:<env>` for a newer repository
- Guessing at AADSTS700213 instead of reading the subject `azure/login` printed
- Storing tenant identifiers as variables in a public repository
- Printing resource ids returned by the cloud API without masking them
- Declaring a log clean without scanning a real run for GUIDs
- Gating a job on an environment variable in a job-level `if:`
- Leaving a feature branch in the deployment branch policy after testing
- Changing deployed configuration only in a local `.env`

## Example usage

> "Our public repository deploys to Azure from GitHub Actions. `azure/login` fails with AADSTS700213 even though the federated credential matches the repo and environment, the workspace name shows up in the logs, and the job gate on `vars.DEPLOY_ENABLED` set in the environment never runs. Fix the setup and make the logs safe."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
