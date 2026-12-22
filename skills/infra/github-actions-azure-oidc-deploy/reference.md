# GitHub Actions Azure OIDC Deploy: Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative, load-bearing lines only; replace `<...>` placeholders.

---

## Federated credential subject

```bash
owner_id=$(gh api users/<owner> --jq .id)
repo_id=$(gh api repos/<owner>/<repo> --jq .id)
echo "repo:<owner>@${owner_id}/<repo>@${repo_id}:environment:<env>"
```

A credential written as `repo:<owner>/<repo>:environment:<env>` fails with AADSTS700213 for newer repositories. If unsure, copy the subject from the failed `azure/login` output.

## Workflow skeleton

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    if: vars.DEPLOY_ENABLED == 'true'      # repository variable; a job-level if cannot read environment variables
    runs-on: ubuntu-latest
    environment: <env>
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}          # environment secrets, masked in logs
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      # ... deploy step reading workspace names and emails from secrets
```

## Masking returned ids in the deploy tool

```python
def mask(value: str) -> None:
    print(f"::add-mask::{value}", flush=True)   # before anything else prints the value

item = create_or_update(...)                     # cloud API response
mask(item["id"])
```

## Log scan

```bash
gh run view <run-id> --log > run.log
grep -Eio '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' run.log | sort -u
# expected: no output (masked values appear as ***)
```

## Testing from a branch

Settings, Environments, `<env>`, Deployment branches: add `<branch>`, dispatch the workflow on `<branch>`, then remove the rule.
