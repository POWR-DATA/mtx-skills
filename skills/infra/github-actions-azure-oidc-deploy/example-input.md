# Example Input

## Context

A small team maintains `<owner>/<repo>`, a public repository that deploys Microsoft Fabric items and an alerting integration into their Azure tenant from GitHub Actions. The workflow uses `azure/login` with an Entra app registration and a federated credential. The repository was created this year.

## Input provided

**Current set-up:**

- Federated credential subject: `repo:<owner>/<repo>:environment:production`
- Tenant id, client id and the workspace name are repository variables; the alert email is hard-coded in the workflow
- The deploy script prints each item it creates, including the id returned by the API
- The deploy job has `if: vars.DEPLOY_ENABLED == 'true'`, with `DEPLOY_ENABLED` set as an environment variable on `production`
- The `production` environment only allows the `main` branch

**What went wrong:**

1. `azure/login` fails with AADSTS700213
2. A reviewer found the workspace name and several GUIDs in a public run log
3. The deploy job is always skipped
4. Last week someone disabled the alert integration in their local `.env` and ran a deploy by hand; the next CI deploy turned it back on

**Ask:** fix the login, make the logs safe, and let us test the workflow from `feat/deploy-rework` before merging.
