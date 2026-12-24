# Matrix Skills

Reusable AI agent skills for data engineering, app development, web delivery, and beyond.

Matrix Skills is a public library of structured Markdown skills designed to help AI assistants, coding agents, and practitioners apply repeatable delivery methods across a growing range of domains — from data engineering and lakehouse architecture to multi-platform app development, web deployment, and domain-specific workflows.

These skills are not just prompts. They are lightweight delivery procedures that define when to use a skill, what inputs are required, what decisions need to be made, and what a useful output should look like.

---

## Tool-agnostic by design

Matrix Skills are written to the open `SKILL.md` standard, so the *same* skill runs across Claude Code, Cursor, GitHub Copilot, Windsurf, Gemini CLI, and 30+ other agents — install once with [Skillfish](https://github.com/knoxgraeme/skillfish) and they appear in every tool on your machine.

That is the difference between this library and a tool-specific marketplace:

- **Portable, not locked in.** A single-vendor plugin or tool-marketplace extension lives in one tool — switch tools and you start over. These skills move with you: go from Cursor to Claude to Copilot and your skills come too, unchanged.
- **You own the library.** Skills are plain Markdown in Git — reviewable, versionable, and diffable. No vendor-hosted black box.
- **One source, every tool.** Maintain a single set of skills; Skillfish installs them everywhere. Teams roll the same capabilities out across mixed toolchains with one command.
- **Grounded in real delivery.** Every skill is built from actual project experience through a disciplined capture-and-review workflow — not written speculatively.

Your skill library outlasts whatever tool you happen to use today.

---

## Quick navigation

**I want to use skills in my projects**

Use [Skillfish](https://github.com/knoxgraeme/skillfish) to install skills into your Claude Code projects:

```bash
npx skillfish add POWR-DATA/mtx-skills
```

See [Usage Patterns](docs/users/usage-patterns.md) for detailed instructions.

---

**I want to contribute to the library**

Run the install script once:

**macOS/Linux:**
```bash
./contribute/install.sh
```

**Windows (PowerShell):**
```powershell
.\contribute\install.ps1
```

Then see [contribute/CONTRIBUTING.md](contribute/CONTRIBUTING.md) for the full workflow.

---

## Who is this for?

- Data engineers and analytics engineers
- BI developers and data architects
- Python and mobile app developers
- Web and cloud infrastructure practitioners
- AI-assisted development practitioners
- Teams wanting repeatable AI workflows across any delivery domain

---

## What is an AI agent skill?

An AI agent skill is a structured, reusable instruction set for an AI assistant or coding agent. It defines:

- **When to use it** — the context in which the skill applies
- **What inputs are needed** — the information to provide before starting
- **What the AI should do** — a clear operating procedure, not a vague instruction
- **What the output should look like** — a consistent, predictable structure

Skills are written in Markdown and are designed to be copied into AI tools, referenced as instructions, or loaded as context in agentic workflows.

---

## Skill categories

### Data skills

| Skill | Description |
|---|---|
| [Use Case to Data Requirements](skills/data/use-case-to-data-requirements/) | Translate a business use case into structured data requirements |
| [Dimensional Model Designer](skills/data/dimensional-model-designer/) | Design star schema and dimensional models for BI and reporting |
| [Medallion Architecture Designer](skills/data/medallion-architecture-designer/) | Design bronze/silver/gold lakehouse data layers |
| [Data Pipeline Designer](skills/data/data-pipeline-designer/) | Design high-level data pipelines for source-to-target data flows |
| [Geospatial Source Database](skills/data/geospatial-source-database/) | Work with geospatial data sources (PostGIS, SQL Server, Natural Earth) and handle data-specific quirks |
| [Excel Power Query Postgres](skills/data/excel-power-query-postgres/) | Connect Excel Power Query to PostgreSQL (including Supabase) — the Npgsql driver that works, credential caching and sharing, first-load refresh, and COM-automation traps |
| [Fabric Pipelines as Code](skills/data/fabric-pipelines-as-code/) | Author Microsoft Fabric pipelines as code: UI activity-name rules, failure alerting that keeps a run Failed, UI-only Outlook connections, child-run monitoring, parameterless schedules, long-running getDefinition, Spark session sharing, service principal deploys that run as the last publisher, SQL endpoint refresh before dbt, typeless bronze JSON, and OneLake integration tests |
| [Incremental Delta Loads](skills/data/incremental-delta-loads/) | Design incremental loads into Delta tables that survive replays, late arrivals and deletes: watermark checkpoints and batch identity, SCD2 rebuilt from applied deliveries, soft deletes with snapshot guards, quarantine that does not delete keys, MERGE classification checked against operationMetrics |

### App skills

| Skill | Description |
|---|---|
| [Flet + Supabase App Framework](skills/app/flet-supabase-framework/) | Scaffold a Flet + Supabase multi-platform Python app with correct project structure and integration patterns |
| [Flet Multiplatform Build](skills/app/flet-multiplatform-build/) | Build and package Flet apps for Windows, macOS, Linux, iOS, and Android from a single codebase |
| [Flet ACA Deploy](skills/app/flet-aca-deploy/) | Deploy Flet web apps to Azure Container Apps |
| [Expo React Native App](skills/app/expo-react-native-app/) | Scaffold and configure a React Native project using Expo |
| [Expo iOS Deployment](skills/app/expo-ios-deployment/) | Build and deploy Expo apps to Apple TestFlight and the App Store |
| [EAS Build + Submit](skills/app/eas-build-submit/) | Build and submit Expo apps to Google Play and the App Store using EAS, and publish OTA updates safely — credential setup, eas.json configuration, CI/CD integration, and the EAS CLI submission and update workflow |
| [App Store Listing](skills/app/app-store-listing/) | Create effective app store listings for iOS and Google Play |
| [Google Play Listing](skills/app/google-play-listing/) | Create effective Google Play Console listings |
| [App Icon Asset Generation](skills/app/app-icon-asset-generation/) | Generate app icons and adaptive icon assets for iOS and Android |
| [Supabase Edge Functions](skills/app/supabase-edge-functions/) | Write, deploy, secure, and debug Supabase Edge Functions — Deno import constraints, CLI auth, gateway JWT, CORS and shared secrets, monitored pg_cron jobs, LLM provider integration, and cache invalidation |
| [Supabase Auth Email](skills/app/supabase-auth-email/) | Configure Supabase transactional auth email — custom SMTP, branded templates via the Management API, and reliable confirm/reset flows |
| [Supabase Marketing Backend](skills/app/supabase-marketing-backend/) | Use Supabase as the backend for a static marketing site — insert-only public forms on the anon key with RLS, a privacy-tiered page-hit beacon, reader roles, and the RLS/view leaks that bite |
| [Demo Seed Data](skills/app/demo-seed-data/) | Build demo and screenshot data that is safe to publish and repeatable to rebuild — reserved fictitious identifiers, curated content in the seed, recency-aware ordering |
| [Stripe Subscription Billing](skills/app/stripe-subscription-billing/) | Run subscription billing against Stripe from a database plan catalogue — idempotent per-environment price setup, webhook mirroring, guarded Checkout and upgrades, race-safe plan limits, complimentary access and how it ends, failed-payment suspension, Australian tax invoices, and Customer Portal settings |
| [Resend Email Sending](skills/app/resend-email-sending/) | Operate Resend as an application's email provider — API key and domain scoping, marketing vs transactional stream separation, Svix-signed delivery webhooks with suppression |
| [Supabase Postgres Guardrails](skills/app/supabase-postgres-guardrails/) | Write Supabase Postgres functions, RPCs and triggers that are safe to expose — explicit EXECUTE grants, null-safe ownership checks, server-side trust and location masking, concurrency guards, PostgREST error codes, and real SQL tests in CI |
| [Supabase Migration Promotion](skills/app/supabase-migration-promotion/) | Move Supabase schema changes between dev and production safely — checking what each project actually runs, promoting single migrations through the Management API, re-runnable migrations and rollbacks, and live function definitions as the base |
| [Rewarded Ads](skills/app/rewarded-ads/) | Add rewarded ads with working consent and server-side verification: the consent message that only shows in builds shipping the ads SDK, signature checks over the decoded callback query, the console's Verify URL probe, and per-day caps in local market time |
| [Android Emulator Smoke CI](skills/app/android-emulator-smoke-ci/) | Run Maestro smoke tests on a hosted Android emulator in CI: a retrying emulator install, whole-node selectors, clearing cached signed-in state, and honest evidence for audio and harness failures |
| [WPF Desktop App](skills/app/wpf-desktop-app/) | Build and test a WPF desktop app on modern .NET on Windows: the Adreno GPU colour swap, a bare-app memory baseline, runtime XAML smoke tests, dispatcher feedback loops, tray Efficiency Mode, csproj and test-runner traps, Smart App Control blocks |
| [Windows Desktop Release](skills/app/windows-desktop-release/) | Sign and ship a Windows desktop app with Azure Artifact Signing and Velopack: the x64 signing client on Arm64, short-lived certificates and publisher-pinned self-integrity checks, Velopack hooks at the start of Main, releases in a separate public repo |

### Web skills

| Skill | Description |
|---|---|
| [Static Website Hosting](skills/web/static-website-hosting/) | Provision and deploy a static website on Azure Static Web Apps with Bicep IaC, GitHub Actions CI/CD, deploy tokens, region choice, and multi-site layouts |
| [Azure SWA Custom Domains](skills/web/azure-swa-custom-domains/) | Bind and troubleshoot custom domains on Azure Static Web Apps — DNS, apex/subdomain validation, www canonicalisation, managed TLS, cutover, wedged-domain recovery |
| [Static Website Config and CSP](skills/web/static-website-config-and-csp/) | Configure and safely change a live static site on Azure SWA — staticwebapp.config.json routes, headers, caching, MIME types, CSP, and production front-end gotchas |
| [Website SEO and Indexing](skills/web/website-seo-and-indexing/) | Prepare a static website for search engine indexing: canonical tags, sitemap, robots.txt, structured data, Google Search Console and IndexNow submission, and a service-area Google Business Profile |
| [Web Print PDF](skills/web/web-print-pdf/) | Produce reliable print and PDF output from an HTML page with print-specific CSS |
| [Screen Recording Web Guides](skills/web/screen-recording-web-guides/) | Publish screen-recorded walkthrough videos safely — frame-by-frame redaction of real data, provable blurring, portable ffmpeg encoding, and the written text alternative |
| [Technical Article Publishing](skills/web/technical-article-publishing/) | Publish illustrated technical articles and series on a static site — an aligned single column, separate phone diagrams, an accessible dialog lightbox, tables as cards on phones, editorial clean-up, byte-identical branded images, an image spec, first-screen reviews, and a generator kept in the repo |
| [Headless Browser Review Screenshots](skills/web/headless-browser-review-screenshots/) | Capture trustworthy review screenshots with headless Edge or Chrome over the DevTools protocol — true phone-width emulation, overflow checks, closing the real browser so stale caches are not reused, and full-page captures without stamped sticky headers or blank lazy images |
| [Web Filter Recategorisation](skills/web/web-filter-recategorisation/) | Diagnose and fix a corporate web filter blocking a young domain — proving it is the filter not the site, and requesting a category from each major vendor |
| [Branded Link QR Service](skills/web/branded-link-qr-service/) | Build a permanent branded short-link and QR code service on a static host — 302 indirection, link registry, CI drift checks, validated QR generation |
| [Marketing Email Campaign](skills/web/marketing-email-campaign/) | Design, test and send a marketing email campaign — bulletproof HTML template, seed-test protocol, Spam Act compliance, scanner-safe unsubscribe, deliverability forensics, warm-up batching |
| [Email Address Obfuscation](skills/web/email-address-obfuscation/) | Protect published email addresses from scrapers on a static site — JavaScript-assembled mailto links, accessible fallbacks, CSP-clean implementation, payload verification |
| [Server-Side Map Images](skills/web/server-side-map-images/) | Render static map images on the server for share cards and previews, covering tile licensing, in-house styling, full tile coverage and versioned cache keys |

### Infrastructure skills

| Skill | Description |
|---|---|
| [Docker Compose Database Lab](skills/infra/docker-compose-database-lab/) | Set up local Docker Compose database environments with correct volume mounts, configuration, and network access |
| [GitHub Org Repository Setup](skills/infra/github-org-repository-setup/) | Set up a new GitHub repository in an organisation with correct access, security, and baseline branch protection |
| [Git Secret Remediation](skills/infra/git-secret-remediation/) | Remove committed secrets from Git history safely and verify remediations across local and remote repositories |
| [M365 Email Authentication](skills/infra/m365-email-authentication/) | Enable DKIM, SPF and DMARC for a Microsoft 365 custom domain — Defender portal path, per-domain CNAME values, negative-cache delays, cross-resolver DNS verification |
| [GitHub Actions Scheduled Automation](skills/infra/github-actions-scheduled-automation/) | Run time-sensitive scheduled work on GitHub Actions — external dispatch when cron slips, idempotency guards for every trigger, per-job secrets, safe comment chatops |
| [Windows CLI Gotchas](skills/infra/windows-cli-gotchas/) | Run native CLIs reliably from PowerShell 5.1 and Git Bash on Windows — quoting, JSON payloads, stderr and exit codes, MSYS path mangling, which shell for which tool |
| [Azure Encrypted Database Backups](skills/infra/azure-encrypted-database-backups/) | Run encrypted, immutable Postgres backups on Azure — a scheduled Container Apps job with Key Vault credentials, age encryption to two recipients, locked blob retention, restore rehearsal, and alerts that do not page falsely |
| [Cloudflare R2 Static Data](skills/infra/cloudflare-r2-static-data/) | Publish large versioned static datasets on Cloudflare R2 — bulk sync by key prefix, immutable caching on versioned keys, a custom domain instead of r2.dev, and completeness checks before a release points at the data |
| [GitHub Actions Azure OIDC Deploy](skills/infra/github-actions-azure-oidc-deploy/) | Deploy to Azure from GitHub Actions with OIDC federated credentials in a public repository: immutable-id subjects and AADSTS700213, environment secrets and log masking, job gating on a repository variable, testing from a branch |

### Domain-specific skills

| Skill | Description |
|---|---|
| [Time Series Use Case Assessment](skills/domain/time-series-use-case-assessment/) | Assess whether a use case is suitable for time series analysis and select an appropriate approach. See it in practice: [Time-series ingestion at scale (POWR DATA Insights)](https://www.powrdata.com.au/insights/time-series-ingestion-remote-sites) |
| [App Terms and Policies](skills/domain/app-terms-and-policies/) | Draft and publish Terms of Service and policy pages for a subscription app — unlisted preview publishing, price-proof billing wording, insurance-aware liability terms, versioned acceptance flows |

### AI skills

| Skill | Description |
|---|---|
| [AI Social Content Pipeline](skills/ai/ai-social-content-pipeline/) | Build an automated LLM pipeline that drafts, fact-checks and renders social posts — validation on every edit, defensible risk classification, correct typography, image briefs and spend tracking |
| [Remote MCP Server](skills/ai/remote-mcp-server/) | Run a public remote MCP server for AI connector directories — a custom-domain proxy in front of the server, domain verification, tool annotations, MCP Apps widgets, output sanitisation and spoof-proof rate limits |
| [Unattended Claude Code Runner](skills/ai/unattended-claude-code-runner/) | Run Claude Code headless on a schedule in a separate clone to work a GitHub issue queue: rules that project memory does not carry, a commit-msg hook, tool allow and deny lists, oldest-first ordering, an owner summary, a once-a-day guard |

---

## Repository structure

```
mtx-skills/
├── README.md (this file)
├── docs/
│   ├── README.md (documentation hub)
│   ├── users/ (for skill users)
│   ├── contributors/ (for skill developers)
│   └── reference/ (background reading)
├── contribute/
│   ├── README.md (contributor setup)
│   ├── CONTRIBUTING.md (full contributor workflow)
│   ├── install.sh / install.ps1 (setup scripts)
│   ├── commands/ (Claude Code commands — /mtx)
│   └── templates/ (skill template)
├── skills/ (the skill library)
│   ├── data/
│   ├── app/
│   ├── web/
│   ├── infra/
│   ├── domain/
│   └── ai/
└── .github/ (CI and PR templates)
```

---

## Learn more

- [Roadmap](docs/reference/roadmap.md) — planned features
- [Databricks Genie Integration](docs/reference/databricks-genie-code.md) — Genie-specific patterns
