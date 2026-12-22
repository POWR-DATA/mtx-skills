---
name: fabric-pipelines-as-code
description: Author Microsoft Fabric pipelines as code, covering UI activity-name rules, failure alerting that keeps a run Failed, UI-only Outlook connections, service principal deploys that run as the last publisher, child-run monitoring, parameterless schedules, long-running getDefinition, Spark session sharing, SQL endpoint refresh before dbt, typeless bronze JSON, and OneLake integration tests
author: PowerData
version: 1.1.0
license: MIT
---

# Fabric Pipelines as Code

## Purpose

Keep Microsoft Fabric data pipelines that are generated and deployed as code editable in the Fabric UI, observable when they fail, and safe to run on small capacities and freshly written lakehouse data. The traps are mismatches between the REST API and the UI, Monitor semantics, Spark session limits, and the SQL analytics endpoint lagging Delta writes.

## When to use

When generating, deploying or debugging Fabric pipelines as code (fabric-cicd or the REST API). Especially when a pipeline deploys and runs but cannot be saved in the UI, a failed run looks green in Monitor, a scheduled run cannot take parameters, consecutive notebooks hit HTTP 430, or dbt misses rows that just landed in the lakehouse.

## Inputs expected

Partial inputs are fine.

- The pipeline definition or generator, and how it is deployed (fabric-cicd, REST API, environment files)
- Whether anyone needs to edit the pipeline in the Fabric UI
- Alerting, scheduling and monitoring requirements
- Capacity size, and whether notebooks or dbt run after a lakehouse load

---

## Guiding principles

- **Validate generated activity names against the UI rule.** The Fabric pipeline editor rejects names containing brackets (only letters, numbers, dashes, underscores and spaces are allowed), but the REST API and fabric-cicd accept them. A generated name such as `Transform (dbt)` deploys and runs, then blocks anyone from saving that pipeline in the UI, including saving a different pipeline that calls it. An activity named with `?` (e.g. `Reconcile?`) publishes fine but every run then fails in seconds with an unexplained `BadRequest`. Restrict activity names to letters, digits, spaces, `_` and `-`, and enforce it in a repository check over the pipeline JSON, because neither publish nor the deploy tool catches it.
- **Chain a Fail activity after an On-fail alert.** Fabric marks a pipeline run Succeeded when an On-fail path handles the error, so an alert-on-failure branch on its own makes failed runs look green in Monitor. Put a Fail activity after the alert with dependency `Completed`, so the run stays Failed whether or not the email was sent. See *Outlook alert activities* in [`reference.md`](reference.md).
- **Create the Office 365 Outlook connection in the UI, then reference it in code.** The Office 365 Outlook activity needs an OAuth connection that can only be created interactively in the Fabric UI (activity Settings, Connection, Browse all, sign in); the API cannot create it. Have the user create only the connection, then write the activity in code: type `Office365Email`, with the connection id in `externalReferences.connection`. Keep the recipient and connection id in a gitignored environment file and inject them at render time, deploying no alert when they are unset.
- **Pipelines and notebooks run as whoever last published them, so plan service principal deploys around it.** Fabric refuses to share an Office 365 Outlook connection with a service principal (`DMTS_PowerBIDataMovementSensitiveConnectionSharingException`), so a CI service principal that republishes the alerting pipeline breaks the failure alert: exclude that pipeline and its schedule from CI deploys (fabric-cicd `item_name_exclude_regex`) and have a person deploy them. A CI service principal also needs `Key Vault Secrets User` for the secrets notebooks read; scope the role to the single secret, not the vault. A workspace Contributor can publish items but gets HTTP 401 on `PATCH /workspaces/{id}/spark/settings`, so only change Spark settings when they are actually off.
- **Discover child runs from the parent's activity runs.** Child runs started by an ExecutePipeline activity are not listed as job instances of the child pipeline. To show them, read the parent's activity runs (`queryactivityruns`), take `output.pipelineRunId` from each ExecutePipeline activity, and recurse into that run's activities.
- **A Job Scheduler schedule cannot pass pipeline parameters.** Render per-environment values into the parameter's `defaultValue` at deploy time, and create or update the schedule from the environment file so it is code-managed.
- **Treat `getDefinition` as a long-running operation.** Item `getDefinition` usually returns 202 with no body and a `Location` header. Poll that URL until the status is Succeeded, then GET `<Location>/result` to get the base64 definition parts. This is how to read back a pipeline someone edited in the UI before codifying it.
- **Share one Spark session across consecutive notebook activities.** Consecutive notebook activities in one pipeline each start their own Spark session, and on small capacities the second fails with HTTP 430 (capacity throttling) while the first still holds resources. Activity retries can hide this. Enable workspace high concurrency for pipelines and give the notebook activities the same `sessionTag` so they share one session.
- **Refresh the lakehouse SQL analytics endpoint before warehouse queries.** The SQL analytics endpoint can lag behind fresh Delta writes, so dbt (or any warehouse query) run straight after a bronze load may not see the new rows. Refresh the SQL endpoint metadata via the API before handing over to dbt.
- **Verify a deploy from OneLake, not from the notebooks' own evidence.** Run a feed, then read the control and target Delta tables straight from OneLake with delta-rs (`bearer_token` for the `https://storage.azure.com/.default` scope, `use_fabric_endpoint: true`). Fabric tables have deletion vectors, so read with `engine="datafusion"`, and cast its `string_view` columns to `string` before using pyarrow compute kernels. Match the run with `pipeline_run_id`: the notebook's `@pipeline().RunId` equals the job instance id the API returns. See *OneLake integration check* in `reference.md`.
- **Read landed JSON into bronze with types deferred.** Use `primitivesAsString=true` and leave typing to dbt staging. Spark's inferred types then cannot change from one batch to the next and break the Delta append.

## Process

1. **Validate names** against the UI character rule in a repository check over the pipeline JSON before deploy, so generated pipelines remain editable in the Fabric UI and runs do not fail with `BadRequest`.
2. **Design failure paths** so an On-fail alert is followed by a Fail activity on `Completed`.
3. **Wire Outlook alerts** only after a person has created the connection in the UI. Store the connection id and recipients in a gitignored environment file and inject them at render time; skip the alert when they are unset. Exclude the alerting pipeline and its schedule from service principal CI deploys so a person stays its last publisher.
4. **Render parameter defaults and schedules** from the environment file. Do not expect the Job Scheduler to pass parameters.
5. **Share Spark sessions** by enabling workspace high concurrency for pipelines (only when it is off; a Contributor gets 401 on the settings PATCH) and setting the same `sessionTag` on consecutive notebook activities. Grant the CI service principal `Key Vault Secrets User` on each secret its notebooks read.
6. **After a lakehouse load**, refresh the SQL analytics endpoint metadata before dbt or other warehouse queries, and land JSON with `primitivesAsString=true`.
7. **When codifying a UI-edited pipeline**, poll `getDefinition` as a long-running operation (202, Location, then `<Location>/result`).
8. **When monitoring**, walk ExecutePipeline child runs from the parent's activity runs (`queryactivityruns` and `output.pipelineRunId`).
9. **Verify the deploy** by running a feed and reading the control and target Delta tables from OneLake with delta-rs, matched on `pipeline_run_id`.

## Output format

1. **Name and UI-edit check**: activity names checked against the UI rule, and whether the pipeline can be saved in the editor
2. **Failure and alerting design**: On-fail path, Fail activity, Outlook connection source and env injection, and who publishes the alerting pipeline
3. **Schedule and parameters**: how defaults are rendered and how the schedule is managed in code
4. **Spark session plan**: high concurrency, shared `sessionTag`, and capacity risk
5. **Lakehouse and dbt handoff**: bronze JSON typing and SQL endpoint refresh
6. **Monitoring approach**: how child runs are discovered
7. **Definition read-back**: the `getDefinition` polling steps, when a UI pipeline is being codified
8. **Deploy identity and verification**: service principal exclusions and permissions, and the OneLake integration check

## Quality checklist

- [ ] Every generated activity name uses only letters, numbers, dashes, underscores and spaces, enforced by a repository check
- [ ] An On-fail alert is followed by a Fail activity with dependency `Completed`
- [ ] The Outlook connection was created in the UI; recipients and connection id live in a gitignored environment file
- [ ] The alerting pipeline and its schedule are excluded from service principal CI deploys
- [ ] The CI service principal has `Key Vault Secrets User` scoped to each secret, and Spark settings are patched only when off
- [ ] Schedule values are rendered into parameter defaults; the schedule is created or updated from the environment file
- [ ] Consecutive notebook activities share a `sessionTag` and the workspace has high concurrency enabled
- [ ] SQL endpoint metadata is refreshed after Delta writes and before dbt
- [ ] Bronze JSON is read with `primitivesAsString=true`; typing happens in dbt staging
- [ ] Child runs are discovered from parent activity runs, not from the child pipeline's job instance list
- [ ] `getDefinition` is polled as a long-running operation when reading a UI-edited pipeline
- [ ] The deploy is verified by reading Delta tables from OneLake with delta-rs (`engine="datafusion"`), matched on `pipeline_run_id`

## Avoid

- Shipping activity names with brackets, `?` or other characters the Fabric UI rejects, relying on publish to catch them
- Leaving an On-fail alert as the last activity, so a failed run looks Succeeded in Monitor
- Trying to create the Office 365 Outlook OAuth connection through the API
- Committing recipients or connection ids, or deploying an alert when they are unset
- Letting a CI service principal republish the alerting pipeline, or granting it Key Vault access at vault scope
- Patching Spark settings unconditionally from a Contributor identity
- Expecting ExecutePipeline child runs to appear as job instances of the child pipeline
- Assuming a Job Scheduler schedule can pass pipeline parameters
- Treating a 202 from `getDefinition` as a failed or empty response
- Running consecutive notebook activities on small capacities without a shared `sessionTag`
- Pointing dbt at the SQL analytics endpoint immediately after a bronze Delta load
- Letting Spark infer JSON types in bronze, so a later batch cannot append
- Trusting the notebooks' own evidence as proof a deploy works, or reading Fabric Delta tables without `engine="datafusion"`

## Example usage

> "Our generated Fabric pipelines deploy and run, but nobody can save them in the UI, failed runs look green after the alert email, the second notebook in the same pipeline hits HTTP 430, and dbt misses rows that just landed in the lakehouse. Fix the generator and the run design."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
