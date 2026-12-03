# Example Output

## 1. Name and UI-edit check

Every generated activity name was restricted to letters, numbers, dashes, underscores and spaces. `Transform (dbt)` was renamed to `Transform dbt`. After redeploy, the pipeline and a parent that calls it can be saved in the Fabric editor.

## 2. Failure and alerting design

The On-fail path now sends the Outlook email and then runs a Fail activity with dependency `Completed`, so the run stays Failed whether or not the email was sent. A person created the Office 365 Outlook connection in the Fabric UI. The connection id and recipients are held in a gitignored environment file and injected at render time; the alert activities are omitted when those values are unset. See *Outlook alert activities* in `reference.md`.

## 3. Schedule and parameters

The Job Scheduler schedule still cannot pass parameters. The list of sources is rendered into the pipeline parameter's `defaultValue` at deploy time, and the schedule is created or updated from the environment file.

## 4. Spark session plan

Workspace high concurrency for pipelines is enabled. Consecutive notebook activities share one `sessionTag`, so they reuse a single Spark session and do not trigger HTTP 430 on the small capacity.

## 5. Lakehouse and dbt handoff

Landed JSON is read into bronze with `primitivesAsString=true`; typing is left to dbt staging so Spark's inferred types cannot break a later Delta append. After the bronze load, the SQL analytics endpoint metadata is refreshed via the API before dbt runs.

## 6. Monitoring approach

Child runs started by ExecutePipeline are not listed as job instances of the child pipeline. Monitoring reads the parent's activity runs (`queryactivityruns`), takes `output.pipelineRunId` from each ExecutePipeline activity, and recurses into that run.

## 7. Definition read-back

Not required for this change. If a UI-edited pipeline needs to be codified later, poll `getDefinition` as a long-running operation: accept 202, follow `Location` until Succeeded, then GET `<Location>/result` for the base64 definition parts.
