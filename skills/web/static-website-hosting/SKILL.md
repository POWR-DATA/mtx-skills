---
name: static-website-hosting
description: Provision and deploy a static website on Azure Static Web Apps with Bicep IaC, GitHub Actions CI/CD, deploy tokens, region choice, and multi-site layouts
author: PowerData
version: 2.7.0
license: MIT
---

# Static Website Hosting

## Purpose

Design and stand up a production-ready static website on Azure Static Web Apps — resource naming, Bicep template, deploy scripts, GitHub Actions workflow with the deploy token, and a baseline `staticwebapp.config.json` — with decisions recorded so the deployment can be reproduced or handed over. Custom domains, DNS and TLS are covered by `azure-swa-custom-domains`; routes, headers, CSP and live-site edits by `static-website-config-and-csp`.

## When to use

Use this skill when setting up a new static website, migrating one from click-ops to infrastructure-as-code, or adding a second site (subfolder or subdomain) to an existing repo. Apply it when the site needs:

- Repeatable infrastructure deployments (not click-ops)
- Automated deployment on push to main, including sites whose Azure resource does not exist yet
- Clear operator documentation for future maintenance

Also useful when auditing an existing deployment for gaps in IaC coverage or CI hygiene, or when previewing a no-build site whose pages use root-absolute assets (`/styles.css`) — those paths do not resolve from `file://`.

## Inputs expected

Provide as many of the following as available. Partial inputs are acceptable — the AI should identify gaps and ask structured follow-up questions only where needed.

- Domain name (e.g. `example.com`) and preferred primary host (default `www`)
- Hosting platform preference (default: Azure Static Web Apps Free tier) and audience location (drives region)
- Azure subscription and preferred resource group naming convention
- GitHub repository name and branch to deploy from (default: `main`)
- Static site output folder (default: `/` for pre-built HTML, or build output path); whether a second site lives in a subfolder
- Security header requirements (default: `nosniff`, `SAMEORIGIN`, `same-origin`)
- Any existing infrastructure to preserve or migrate from

## Guiding principles

- Use Infrastructure-as-Code (Bicep) from the start. Click-ops deployments create undocumented state and are hard to reproduce. Even for a Free-tier SWA, a Bicep template takes 30 minutes to write and saves hours on every future change or rebuild.
- Name resources using CAF conventions: `rg-<workload>-<env>` for resource groups, `stapp-<workload>-<env>` for Static Web Apps.
- Azure SWA is offered in only five regions (none in Australia); static content is served from a global edge network regardless, so the region choice mainly affects attached Functions. East Asia is the standard pick for Australian audiences.
- For a token-deployed SWA, omit repository properties from the Bicep entirely — `provider: 'GitHub'` + `repositoryUrl` without a `repositoryToken` adds friction, while a bare `Microsoft.Web/staticSites` deploys cleanly and is fed by the workflow's deploy token. Gate any `customDomains` child behind a bool param (`if (deployCustomDomain)`) because it fails validation until DNS exists. See *Token-deployed Bicep* in [`reference.md`](reference.md).
- Store the deployment token in GitHub Secrets — never in code. The token grants full deployment access and must be rotated if it is ever exposed. Set it with `gh secret set --body` on a trimmed variable; piping the `az` CLI output straight into `gh secret set` from PowerShell corrupted the token and produced "deployment_token provided was invalid" at deploy time.
- Gate a not-yet-provisioned deploy job with a repository VARIABLE in the job `if:` (`vars.X == 'true'`) — GitHub secrets are NOT available in `if:` conditions but repository variables are — so the workflow stays skipped (green CI) until you provision the resource and set the variable.
- Run a second independent SWA from one repo by deploying only a subfolder: a dedicated GitHub Actions workflow with `app_location: <subfolder>`, `skip_app_build: true`, its OWN deploy-token secret (never the main site's), and a `paths:` filter so a subfolder change never redeploys the whole site. See *Subfolder SWA workflow* in `reference.md`.
- Host an authenticated SPA (e.g. a Supabase-auth portal) on its OWN subdomain, not as a subdirectory of the marketing site: a subdomain is a distinct browser origin, so the SPA localStorage/PKCE tokens, CSP, and XSS blast radius are isolated, and it deploys as two independent Static Web Apps (each with its own managed TLS + CI) instead of a reverse-proxy / Front Door subpath. Caveat: a subdomain is NOT a cookie trust boundary (the registrable domain is), so use host-only / `__Host-` cookies and never wildcard the CSP to `*.yourdomain`.
- Azure SWA cancels an in-progress deployment when a newer push arrives, producing a GitHub Actions failure notification even though the site deploys correctly from the later commit. Verify no deployment is running (`gh run list --limit 3`) before pushing to avoid spurious failure alerts.
- Ship a baseline `staticwebapp.config.json` with the first deploy — security headers in `globalHeaders` (not a `/*` route), a short global `Cache-Control`, `.xml`/`.json` MIME types and an explicit `/sitemap.xml` route — then hand the file to `static-website-config-and-csp` for caching tiers, hidden files, redirects and CSP.
- Custom domains are a separate lifecycle from provisioning: publish DNS, bind and prove TLS with `azure-swa-custom-domains` after this skill's deploy is green.
- In a multi-environment system NEVER deploy a change straight to prod — always deploy to DEV first, validate there, then promote the SAME validated build to prod as a deliberate, separately-approved step. Prod sitting behind dev (dev has validated fixes prod doesn't yet) is the correct state, not drift to "fix" by pushing untested code to prod.
- For a no-build static site whose dev/prod backend switch is a single config file, keep the repo copy permanently prod and serve local dev from a staged scratch COPY (robocopy to temp excluding `.git`, overwrite the config with dev values, `npx serve` the copy): dev credentials become impossible to commit or deploy, and "local = dev, deployed = prod" is structural rather than a discipline.
- Preview a static site whose pages use root-absolute assets (`/styles.css`, `/components.js`) by serving the repo ROOT over HTTP — `python -m http.server <port> --directory <root>` — those paths do not resolve from `file://`. The plain server does NOT apply the SWA `staticwebapp.config.json` (clean-URL rewrites, redirects, CSP), so preview via `.html`/trailing-slash paths and confirm redirect/CSP/clean-URL behaviour only after deploy.
- Deploy a Vite SPA to a SEPARATE prod SWA by building with prod env overrides via a temporary gitignored `.env.production.local` (Vite loads `.local` over `.env.production`) that you DELETE right after, so an ordinary `npm run build` stays on dev config; swap a `staticwebapp.prod.config.json` (prod CSP/routes) over `dist/staticwebapp.config.json` before uploading. Deploy built output (a Vite `dist`, an Expo web export) from a workstation with the SWA CLI — `swa deploy ./dist --env production` (`npx @azure/static-web-apps-cli deploy`) — and when the machine has no stored deployment token, fetch it at deploy time with `az staticwebapp secrets list --name <swa> --resource-group <rg> --query properties.apiKey -o tsv` into an environment variable, never printed. See *SWA CLI deploy from a workstation* in `reference.md`.
- **Build once, cleanly, and smoke-test what went live.** A deploy went live with a blank map and a broken logo because overlapping, interrupted `expo export --clear` runs in one worktree left `dist` without its `public/` root files. Build once in a fresh worktree, check the required root files exist in `dist` before upload, then run a post-deploy smoke test — key assets return 200, no 4xx, main canvas/content painted — and prove it with a negative test that fails against a build without `public/`.
- **A pull request deploys a staging site that writes to production.** With the standard SWA workflow (push to `main` plus `pull_request` triggers), a PR into `main` deploys a staging environment at `<app>-<pr-number>.<region>.azurestaticapps.net` and closing the PR deletes it; the Free tier allows three. Staging applies the same `staticwebapp.config.json` (blocked internal paths still 404) and the same production config files, so any form on it writes to the production backend — say so whenever you share the link.
- **A failed first PR preview build can be a race, not a fault.** Pushing a second commit straight after opening a PR can make the first Static Web Apps build fail with "No matching Static Web App environment was found", because the preview environment is still being created. Confirm the later run on the same branch succeeded before merging rather than debugging the code.
- **Hold a go-live change on its PR branch and publish it deliberately.** Add a final publish-prep commit (visible "Last updated" dates and sitemap `lastmod` set to the publish date) before `gh pr ready` and `gh pr merge --merge --delete-branch`. Verify by polling `gh run list --json headSha,status,conclusion` for the merge sha (`gh run watch` once hung past ten minutes), then fetch each changed page with a cache-buster until the new strings appear. See *Publishing a held change* in `reference.md`.
- **A green workflow run is not proof a change is live on prod.** When the deploy workflow is bound only to the dev Static Web App and prod is promoted by a separate manual script, merging to `main` never reaches prod and prod can silently lag for weeks. Verify by fetching the live site, following every code-split chunk the entry file references, and grepping for a marker string — and note that URLs built from template literals never appear as one string in a minified bundle, so search for the fragments.
- **Pass production build variables to the build process only, never to your shell.** Vite lets process environment variables override the committed `.env.production`, so a prod build is done by exporting the prod `VITE_*` values — but in PowerShell `$env:` persists for the rest of the terminal session, so the next `npm run dev` silently talks to the production backend. Set them for a child process and restore the caller's values in a `finally` block, and add a dev-server guard that refuses to start when it sees the production URL.
- **Pass the same `--api-location` on every deploy, including web-only ones.** A `swa deploy` that omits it unlinks the Static Web App's managed API, so every `/api/*` route starts returning 500 "Backend call failure" while the secrets and code are unchanged. After each deploy, call one API route and assert its normal status (for example a 401 when unauthenticated).
- **`swa deploy <dir>` uses the FIRST `staticwebapp.config.json` it finds searching the current working directory recursively, not the one in `<dir>`.** Run from a repo root it applied another site's strict-CSP config; run from a parent of several repos it picked a BOM-encoded config and deployed an empty site (404 everywhere while reporting success). Run it from the parent of a folder that is the only one holding a config, check the "Found configuration file:" line before trusting the deploy, and never run it from inside the app folder (`deploy .` made the StaticSitesClient binary exit 1). See *SWA CLI config discovery and BOM* in `reference.md`.
- **Write `staticwebapp.config.json` without a UTF-8 BOM.** SWA rejects a config saved with a BOM ("Unexpected token"), and an agent's file-writing tool produced one; write config JSON with `printf` or `WriteAllText` with a no-BOM encoding. Allow about 2 minutes after "deployed" before a new SWA environment serves (404 meanwhile).

## Process

1. **Confirm inputs** — domain, audience region, Azure subscription, GitHub repo, single vs multi-site layout. Ask for anything missing.
2. **Design the resource structure** — resource group `rg-<workload>-<env>`; SWA `stapp-<workload>-<env>` (one per site — marketing, `go.<domain>`, portal); region East Asia for Australian audiences (edge-served regardless)
3. **Write the Bicep template** (`infra/main.bicep`)
   - Bare `Microsoft.Web/staticSites` with `sku: { name: 'Free', tier: 'Free' }`, `properties: {}` — no repository properties; optional `customDomains` child behind `if (deployCustomDomain)`, default `false`
   - Use `existing` if the resource already exists; outputs `defaultHostname`, `siteName`, `resourceGroupName`
4. **Write the parameters file** (`infra/parameters/prod.parameters.json`) — `siteName`, `location`, `skuName` (+ `deployCustomDomain`/`customDomain` if used); no secrets
5. **Write deploy scripts** (`scripts/deploy-infra.ps1` and `.sh`) — default to the CAF resource group, support `--what-if`, avoid `2>&1` on native executables in PowerShell 5.1
6. **Write the baseline `staticwebapp.config.json`** — `globalHeaders` security headers + `Cache-Control: public, must-revalidate, max-age=30`, `.xml`/`.json` MIME types, `/sitemap.xml` route; saved as UTF-8 without a BOM
7. **Configure GitHub Actions**
   - Deployment token: `az staticwebapp secrets list --name <name> --resource-group <rg>` → `$t = (…).properties.apiKey.Trim()` → `gh secret set AZURE_SWA_TOKEN --body $t`
   - Workflow: single deploy job with `app_location: "/"`, `api_location: ""`, `output_location: "/"`
   - Not yet provisioned? `if: vars.<FLAG> == 'true'` on the job; set the variable after Bicep succeeds
   - Second SWA from a subfolder: separate workflow, `app_location: <subfolder>`, `skip_app_build: true`, its own token secret, `paths:` filter
8. **Preview locally** — serve the repo root over HTTP (`python -m http.server <port> --directory <root>`) so root-absolute assets resolve; they do not from `file://`. Preview via `.html`/trailing-slash paths — the plain server does not apply `staticwebapp.config.json`. Confirm redirects, CSP and clean URLs only after deploy.
9. **Deploy and confirm** — Bicep `--what-if` then deploy; build once in a fresh worktree and check `dist` has its root files; push (or `swa deploy`, checking its "Found configuration file:" line names the intended config); poll `gh run list --json headSha,status,conclusion` for the sha; fetch `https://<defaultHostname>/` and run the smoke test (key assets 200, no 4xx, content painted)
10. **Preview and publish through pull requests** — share PR staging links with a warning that their forms write to production; for a change held until go-live, add the publish-prep commit, then `gh pr ready` and `gh pr merge --merge --delete-branch`
11. **Hand off** — custom domains, DNS and TLS → `azure-swa-custom-domains`; routing, caching, CSP, hidden files → `static-website-config-and-csp`
12. **Document the deployment** — SWA name(s), default hostname(s), secret and variable names, workflow files, subfolder layout
13. **Prove the change is live on the environment you meant.** Fetch the deployed site (not the workflow status), follow its code-split chunks, and grep for a marker; for a separately-promoted prod app, run the promotion script and re-verify.

## Output format

The AI should produce:

1. **Resource naming summary** — resource group, SWA name(s), region, default hostname(s)
2. **Bicep template** — complete `infra/main.bicep` content
3. **Parameters file** — complete `infra/parameters/prod.parameters.json` content
4. **Deploy scripts** — `deploy-infra.ps1` and `deploy-infra.sh`
5. **Baseline `staticwebapp.config.json`** — headers, cache, MIME, sitemap route
6. **GitHub Actions workflow(s)** — deploy job YAML, `vars.<FLAG>` gating, any subfolder-SWA workflow, secret/variable names
7. **Hand-off notes** — what `azure-swa-custom-domains` and `static-website-config-and-csp` pick up next
8. **Post-deployment checklist** — smoke test, and confirm each layer is live on the default hostname

## Quality checklist

- [ ] Resources named using CAF conventions; region chosen deliberately (East Asia for AU audiences)
- [ ] Bicep for a token-deployed SWA has no repository properties; any `customDomains` child gated behind a bool
- [ ] Deployment token stored via `gh secret set --body` on a trimmed value — never piped, never in a file; workstation deploys fetch it into an env var at deploy time, never printed
- [ ] Not-yet-provisioned deploy jobs gated with `vars.<FLAG> == 'true'`, not a secret
- [ ] Second subfolder SWA has its own token secret and `paths:` filter
- [ ] Authenticated SPA lives on its own subdomain/SWA, with `__Host-` cookies and no `*.domain` CSP wildcard
- [ ] Baseline config: security headers via `globalHeaders`, MIME types, `/sitemap.xml` route
- [ ] No deployment running (`gh run list`) before pushing
- [ ] Changes deployed to dev first and validated; prod promotion is a separate approved step; any `.env.production.local` deleted right after a prod build
- [ ] Root-absolute assets previewed by serving the repo root over HTTP (`python -m http.server --directory <root>`), not via `file://`; SWA-only behaviour (redirects, CSP, clean URLs) confirmed after deploy
- [ ] Site reachable on the default hostname; hand-off items listed
- [ ] Built once in a fresh worktree, `dist` root files checked before upload; post-deploy smoke test passed and proven by a negative test without `public/`
- [ ] PR staging links shared with a warning that forms on them write to the production backend
- [ ] Live-site verification done by polling `gh run list` for the sha, then fetching changed pages with a cache-buster and grepping chunks for a marker — not by a green workflow run; held changes carry a publish-prep commit (dates, sitemap `lastmod`)
- [ ] Prod build variables scoped to the build child process and restored afterwards; dev server guards against the production URL
- [ ] Every deploy, including web-only ones, passes the API location, and one API route is called afterwards to confirm its normal status
- [ ] `swa deploy` run from a parent whose only `staticwebapp.config.json` is the intended one, "Found configuration file:" checked; config JSON saved without a BOM

## Avoid

- Do not hardcode deployment tokens, subscription IDs, or DNS passwords in any committed file, or pipe `az` output straight into `gh secret set` from PowerShell — trim into a variable and use `--body`
- Do not put `repositoryUrl`/`provider: 'GitHub'` in Bicep for a token-deployed SWA — without a `repositoryToken` it only adds friction
- Do not manage the apex domain in Bicep — its validation is a separate lifecycle (see `azure-swa-custom-domains`)
- Do not gate a job on a secret in `if:` — secrets are unavailable there; use a repository variable. Do not reuse the main site's deploy token for a second SWA
- Do not host an authenticated portal as a subpath of the marketing site — give it its own subdomain and SWA
- Do not add security headers to the `/*` route — they only reach HTML responses; use `globalHeaders`
- Do not use `2>&1` on native Azure CLI commands in PowerShell 5.1 — it wraps stderr into error records and breaks `ConvertFrom-Json`
- Do not rely on the Azure portal for reproducible deployments — all configuration should be expressible as Bicep or CLI
- Do not push while an Azure SWA deployment is still running — the cancelled run reports a spurious failure; check `gh run list --limit 3` first
- Do not deploy straight to prod in a multi-env setup, or "fix" prod-behind-dev by pushing untested code — promote the validated build instead
- Do not keep dev values in the repo copy of a config-switched static site — dev lives in a scratch copy; the repo stays prod
- Do not open a site that uses root-absolute asset paths via `file://` (`/styles.css` will not resolve), or treat `python -m http.server` as a SWA preview — it does not apply `staticwebapp.config.json`; confirm redirects, CSP and clean URLs after deploy
- Do not debug a "No matching Static Web App environment was found" failure on the first PR build before checking whether the next run on the same branch passed
- Treating a green deploy workflow, or a `gh run watch` that never returns, as proof the change is live — poll `gh run list` for the sha, then fetch the live pages with a cache-buster and grep chunks for a marker
- Uploading a `dist` left by overlapping or interrupted `expo export --clear` runs — build once in a fresh worktree and check its root files
- Sharing a PR staging link without saying its forms write to the production backend
- Exporting prod `VITE_*` values into the interactive PowerShell session — the next `npm run dev` then points at production
- Running `swa deploy` from a repo root, a parent of several repos, or inside the app folder (`deploy .`): it picks the first config it finds recursively, or the StaticSitesClient exits 1
- Saving `staticwebapp.config.json` with a UTF-8 BOM, or treating a 404 in the first two minutes after "deployed" as a failed deploy

## Example usage

> I'm setting up a static HTML website at `powrdata.com.au` with the repo on GitHub. Provision it on Azure Static Web Apps with Bicep, wire up GitHub Actions with the deploy token, and lay it out so I can add a `go.` short-link site from a subfolder later. Give me the full setup — I'll do the DNS/custom domain step next.

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
